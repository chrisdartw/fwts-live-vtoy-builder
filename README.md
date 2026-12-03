# fwts-live-vtoy-builder

[![Weekly monitor](https://img.shields.io/github/actions/workflow/status/chrisdartw/fwts-live-vtoy-builder/monitor-fwts-live-tags.yml?event=schedule&label=weekly%20monitor)](https://github.com/chrisdartw/fwts-live-vtoy-builder/actions/workflows/monitor-fwts-live-tags.yml?query=event%3Aschedule)
[![Build and Release](https://img.shields.io/github/actions/workflow/status/chrisdartw/fwts-live-vtoy-builder/build-and-release.yml?label=build%20and%20release)](https://github.com/chrisdartw/fwts-live-vtoy-builder/actions/workflows/build-and-release.yml)
[![Latest release](https://img.shields.io/github/v/release/chrisdartw/fwts-live-vtoy-builder?label=latest%20release&display_name=tag)](https://github.com/chrisdartw/fwts-live-vtoy-builder/releases/latest)
[![Upstream fwts-live](https://img.shields.io/github/v/release/fwts/fwts-live?label=upstream%20fwts-live&display_name=tag)](https://github.com/fwts/fwts-live/releases/latest)

GitHub Actions that turn the official [fwts-live](https://github.com/fwts/fwts-live) (Firmware Test Suite live image) releases into **Ventoy-bootable `.img.vtoy` images**, smoke-test them in QEMU, and publish them as GitHub Releases.

## Why

Since 26.07.00, fwts-live uses dracut + systemd in its initrd, so Ventoy's built-in fwts-live support no longer finds the root filesystem. These images boot through Ventoy's **vtoyboot** (Linux vDisk) path instead:

- Ventoy only maps the `.vtoy` file as a disk; the image's own GRUB and kernel do the rest.
- The vtoyboot disk-mapping hook is added as an extra initrd on the EFI System Partition. GRUB loads it right after the stock initrd.
- **Only the EFI System Partition is changed.** The rest of the image is byte-identical to the official release.

Each image also gets:

- Kernel console `console=ttyS0,115200n8 console=tty0` on the first boot entry.
- A **root autologin shell (115200 8N1) on every serial port with a real UART**: ttyS0, ttyS4, or whatever number the BIOS UART mode assigns. All fwts-live accounts are locked, so a plain login prompt would be unusable.

## Download and use

1. Get `fwts-live-<version>-x86_64.img.vtoy.xz` and `SHA256SUMS.txt` from [Releases](../../releases/latest).
2. Decompress it (7-Zip on Windows) and verify:
   ```bash
   xz -d fwts-live-26.11.00-x86_64.img.vtoy.xz
   ```
   ```bash
   sha256sum -c --ignore-missing SHA256SUMS.txt
   ```
3. Copy `fwts-live-<version>-x86_64.img.vtoy` to the Ventoy USB. **Keep the `.vtoy` extension**: it is what selects Ventoy's vtoyboot path.
4. On the machine under test: UEFI boot, **Secure Boot off**. Pick the file in Ventoy, then **Firmware Test Suite**.
   - The image itself still boots with Secure Boot on: the signed shim and GRUB are untouched, and Secure Boot does not cover `grub.cfg` or initrds.
   - But with Secure Boot on, the kernel runs in lockdown mode (`/sys/kernel/security/lockdown` shows `[integrity]`), so root cannot read `/dev/mem` and fwts quietly runs fewer checks, e.g. `Cannot mmap SMBIOS region` in `dmicheck`. They are reported as skipped or simply not run, not as failures.
   - Ventoy with Secure Boot on also needs its key enrolled in MokManager first.
5. The fwts menu runs on the screen (tty1). Each serial port gives a root shell.
6. Results are written back into the image's `fwts-result` partition. Shut down normally, then open the `.img.vtoy` with 7-Zip to get the logs.

Releases are tagged with the fwts-live version (`26.11.00`). The upstream tag is `26.11.00-x86_64`; fwts-live has only published x86_64 since 23.03. File names keep the upstream form, so each image name matches the official `.img` it was built from.

Images are xz-compressed (about 440 MB) because GitHub release assets are limited to 2 GiB and the image is 2.5 GB.

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| [`monitor-fwts-live-tags.yml`](.github/workflows/monitor-fwts-live-tags.yml) | Weekly (Fri 18:00 UTC), or manually | Finds the newest `NN.NN.NN-x86_64` tag of fwts/fwts-live. Once its `.img.xz` and `SHA256SUM.txt` entry are published and the tag differs from [`last_processed_fwts_live_tag.txt`](last_processed_fwts_live_tag.txt), it calls the build workflow, then commits the new tag to that file. |
| [`build-and-release.yml`](.github/workflows/build-and-release.yml) | Manually (comma-separated versions), or from the monitor | A draft release per version, then one parallel job per version: build, QEMU smoke test, xz, and upload straight into its draft (about 3 minutes). A last job publishes the drafts one by one, lowest version first, so the releases stay in version order. An existing release with the same tag is replaced; a version that fails is not released and its old release is kept, while the others still are. Only the highest version is marked **Latest**. |

### Build steps

1. Reject versions older than 26.07.00. Those images use initramfs-tools and boot as plain `.img` with Ventoy.
2. Download `fwts-live-<version>-x86_64.img.xz` and check it against fwts-live's `SHA256SUM.txt`.
3. Download `vtoyboot-1.0.36.iso` from [ventoy/vtoyboot](https://github.com/ventoy/vtoyboot/releases/tag/v1.0.36) and check its pinned SHA256.
4. Build the extra initrd (`vtoyrd.img`, a newc cpio):
   - The vtoyboot dracut `initqueue/settled` hook and its tools (`vtoydump`, `vtoypartx`, `vtoytool`).
   - Fallback `awk` (mawk from the image's rootfs) and `head` for the 26.07–26.09 initrds, which have neither. They are only used when the initrd lacks its own.
   - A dracut `pre-pivot` hook that writes a udev rule and a `serial-getty@` drop-in into `/run` (kept across switch-root), so the rootfs stays untouched.
5. Patch the ESP with mtools:
   - Add `EFI/UBUNTU/VTOYRD.IMG`.
   - In `grub.cfg`, load it after the stock initrd, take the disk from `$prefix` instead of a hard-coded `hd0` (for the root and for the splash background and font, which otherwise fail under Ventoy with `disk 'hd0,gpt4' not found`), and set the console arguments.

### Smoke test

The image is booted in QEMU (UEFI/OVMF, KVM when available, disk opened with `snapshot=on`) with two serial ports. The test checks:

- root autologin on ttyS0 and ttyS1
- the kernel `console=` arguments
- no getty on ttyS2, which has no UART behind it
- the `/run` files written by the pre-pivot hook
- the root filesystem is the image's `writable` partition

The serial logs are uploaded as a workflow artifact. QEMU cannot emulate Ventoy itself, so the Ventoy disk mapping still needs a test on real hardware.

### Run a build manually

**Actions** → **Build and Release fwts-live Ventoy images** → **Run workflow**. Enter one or more versions, e.g. `26.11.00` or `26.07.00,26.09.00,26.11.00`. The upstream form `26.11.00-x86_64` works too.

### Repository setup

- **Settings → Actions → General → Workflow permissions**: set to **Read and write**, so the workflows can create releases and commit `last_processed_fwts_live_tag.txt`.
- `last_processed_fwts_live_tag.txt` starts empty, so the first monitor run builds the latest fwts-live release.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Stuck at `A start job is running for /dev/disk/by-label/writable` | The Ventoy hook did not map the disk. In the emergency shell, run `dmsetup ls`, `ls /dev/mapper`, `vtoydump; echo $?` and `cat /tmp/vtoy.log`. Make sure the file name ends in `.vtoy`. |
| GRUB says `file not found` | Press `c`, then run `echo $prefix` and `ls` to see the disk name and where `vtoyrd.img` is. |
| No output on a serial port | Use 115200 8N1. Check that the port shows up as a `ttyS*` device with real hardware: `cat /sys/class/tty/ttyS4/type` should not be `0`. |
| Need verbose boot output | In the GRUB menu, press `e`, remove `quiet`, and add `systemd.show_status=1 rd.shell systemd.setenv=SYSTEMD_SULOGIN_FORCE=1`. |

## Credits and licenses

- [fwts-live](https://github.com/fwts/fwts-live) / [fwts](https://github.com/fwts/fwts) by Canonical: the images are their releases with a modified ESP.
- [Ventoy](https://github.com/ventoy/Ventoy) and [vtoyboot](https://github.com/ventoy/vtoyboot) by longpanda (GPLv3): the vtoyboot hook and tools are taken unmodified from the vtoyboot 1.0.36 release ISO, apart from two shell compatibility fixes in the hook.

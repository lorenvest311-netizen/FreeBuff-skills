---
name: kernel-driver-engineering
description: "Assess Linux kernel, hardware driver, firmware, and device compatibility for any Linux project. Use when a feature needs kernel configuration, driver support, hardware interfaces, or boot and device troubleshooting."
---

# Kernel and Driver Engineering

## Purpose
Check and improve what the Linux kernel and its drivers support in a project's target hardware, and fix what does not work. This skill applies to any Linux system or hardware integration, not one distro.

## When to use
- Choosing a kernel or variant (standard, NVIDIA, realtime, longterm) for target hardware.
- Checking support for Wi-Fi, Bluetooth, audio, GPU, webcam, keyboard backlight, fingerprint, or power management.
- Reading boot errors, `dmesg`, journal logs, or driver failures.
- Deciding what belongs in the kernel, a module, firmware, userspace, or a config tool.

## Principles
- Most devices work through the mainline kernel plus firmware. Check before writing or patching anything.
- Prefer upstream drivers and in-distro packages over out-of-tree patches. Out-of-tree code breaks on every kernel update.
- Keep firmware packages installed and current; missing firmware is the most common "driver bug".
- Match the work to the layer: kernel config and cmdline, modules, firmware, udev rules, userspace tools.
- Record the kernel, driver, and firmware versions you tested.
- A virtual machine hides GPU and some device problems. Say plainly what only real hardware can show.

## Diagnostic workflow
1. Identify the device: `lspci -k`, `lsusb`, `lshw`, `inxi -Fxxz` where available.
2. Check the bound driver and module: `lspci -k`, `lsmod`, `modinfo <module>`.
3. Read the log: `dmesg -T --level=err,warn`, `journalctl -b -p err`, and the device's own messages.
4. Check firmware: `dmesg | grep -i firmware`, `/lib/firmware`.
5. Check the kernel config: `/proc/config.gz` or `/boot/config-$(uname -r)` for needed options.
6. Search upstream before patching: kernel bug tracker, distribution wiki, hardware databases.
7. Test the smallest change, then repeat the log check.

## Kernel command line and modules
- Add kernel args through the image or boot config, never by editing signed blobs by hand.
- Load modules via `modules-load.d`, options via `modprobe.d`, blacklist with a comment saying why.
- Secure Boot requires signed modules and firmware. Plan for it; unsigned out-of-tree modules will fail.

## GPU notes
- NVIDIA: choose the correct closed or open image flavour, matching driver packages, and early KMS if needed. Verify with `nvidia-smi` on real hardware.
- AMD and Intel: use the in-tree drivers. Check mesa and Vulkan versions before blaming the kernel.
- Virtual GPUs (VirtualBox `vmwgfx`, QEMU) limit what can be tested. Mark GPU-only checks as blocked in a VM instead of failing them.

## Deliverables
A compatibility table (device, driver, firmware, status, evidence), any config changes with the reason, the log lines that prove the result, and a list of what still needs real hardware to confirm.

---
name: os-installer-development
description: "Design and build the installation flow for any Linux OS project: boot media, hardware checks, partition choice, dual-boot safety, progress reporting and recovery paths."
---

# OS Installer Development

## Purpose
Make installing a Linux system clear, safe, and hard to break. This skill covers the installer flow, storage handling, safety checks, and recovery. It applies to any Linux OS project.

## When to use
- Designing or changing an installer or first-boot setup.
- Adding hardware checks, disk selection, or dual-boot handling.
- Building or testing install media.

## Principles
- Never destroy data without explicit consent. Name the target disk and the size, and require confirmation for a destructive action.
- Detect and protect dual-boot systems. Look for existing ESPs, Windows boot entries, and other OSes; keep them intact.
- Defaults should be safe and simple. Advanced choices (manual partitioning, encryption, custom bootloader) live behind a clear option.
- Every screen has one job and plain language. No partition jargon without a short explanation.
- Show real progress. Never fake a progress bar or a status line.
- Every failure leaves a path back: retry, choose another disk, or exit without changes.
- Handle no disk space, no internet, an unsupported GPU or CPU, and a read-only USB live.

## Flow outline
1. Welcome and language.
2. Hardware and disk space check, with plain results.
3. Target disk selection with size and model shown; warn if one holds another OS.
4. What will change summary, then confirm.
5. Install with progress by stage (copy image, partitions, bootloader, users).
6. First-boot setup (account creation, time zone, network) if the project uses one.
7. Done screen with what to do next: remove the media, reboot, and where to find help.

## First-boot setup notes
- Create the user account with a clear password prompt (hidden input, typed twice) and an admin option explained plainly.
- For Secure Boot keys, use a simple documented password step, and handle "no reboot needed" refresh where possible.
- Write a first-boot log that can be read to debug failures.

## Boot media and install source
- The live ISO must boot on UEFI and Secure Boot where promised. Test both in a VM.
- Store the OS image so the installer finds it the same way every time, and verify its checksum before writing.
- Keep the volume label and boot paths consistent across BIOS/UEFI menus.

## Testing
- VM: clean install, install beside an existing OS, tiny disk, cancel mid-install, reboot to first boot.
- Check partition tables and boot entries after install.
- Real hardware only: Secure Boot enrollment, real disk write, firmware quirks. Say clearly when those are not tested.

## Deliverables
Flow spec or screens, installer code and config in the repo, test log and screenshots, and the list of what still needs real hardware.

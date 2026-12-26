---
name: linux-system-programming
description: "Write and maintain low-level Linux utilities, services, and system integrations in C, C++, Rust, Python or shell. Use for process management, IPC, permissions, hardware access, and OS helper programs in any project."
---

# Linux System Programming

## Purpose
Write correct, safe, small system programs: daemons, CLI helpers, privileged wrappers, udev rules, systemd units, and integrations between parts of a system. This skill applies to any Linux project.

## When to use
- A new service, CLI tool, or helper program.
- Privilege separation: a small root helper for one narrow job.
- systemd units, timers, sockets, and hardening.
- Process, signal, file, and IPC code.
- Reading hardware or kernel interfaces (sysfs, procfs, udev, D-Bus).

## Principles
- The smallest privilege for the shortest time. Prefer a polkit action or a tiny helper with one job over a always-running root daemon.
- Validate every input: arguments, env, paths, sizes, and anything from a device or network. Never trust it.
- Handle every return value. Check errors at the call site and report them with context.
- Free and close what you allocate. No leaks on error paths.
- No shell interpolation of untrusted text. Pass arguments as arrays.
- Make programs quiet on success and clear on failure. Exit codes are part of the interface.
- Make services restart-safe and idempotent. They will be killed at any moment.
- Write a man page or `--help` text for every user-facing tool.

## Shell rules
- `set -euo pipefail`, quote every variable, use `--` before paths.
- Avoid parsing `ls`. Use globs, `find -print0`, or tools that output machine formats.
- Check for required tools before use and fail with a clear message.
- Keep scripts idempotent so a rerun after failure is safe.

## systemd unit checklist
- `Type=` matches the program (simple, oneshot, notify, dbus).
- `ExecStart=` with absolute paths; `Restart=` only for long-running services.
- Hardening where it fits: `NoNewPrivileges=`, `ProtectSystem=strict`, `ProtectHome=`, `PrivateTmp=`, `RestrictAddressFamilies=`, `CapabilityBoundingSet=`, `DynamicUser=` for unprivileged services.
- `After=` and `Wants=` the units it really depends on.
- Test with `systemctl daemon-reload`, start, check `systemctl status`, and read the journal.

## Testing
- Unit tests for pure logic; integration tests that run the real binary.
- Test failure paths: bad arguments, missing files, no permission, killed mid-run.
- Check for warnings with sanitizers or static analyzers when available.
- Run under a non-root user where possible, and under root only for what needs it.

## Deliverables
Source, tests, unit files or install script, a short description of the interface and exit codes, and a log of test runs. Say plainly what was not tested on real hardware.

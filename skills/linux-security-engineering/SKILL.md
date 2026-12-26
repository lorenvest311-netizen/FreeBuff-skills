---
name: linux-security-engineering
description: "Design and review security for any Linux project: boot integrity, permissions, services, package provenance, update integrity, secrets handling and threat modeling."
---

# Linux Security Engineering

## Purpose
Keep a Linux system and its project trustworthy by design: who can do what, what runs at boot, where code comes from, and how updates stay intact. This skill applies to any Linux project.

## When to use
- Reviewing a system's or project's security posture.
- Adding a privileged helper, service, or boot feature.
- Handling secrets, signing keys, and package sources.
- Writing a threat model or answering a security question.

## Threat model first
Write four short answers before changing anything:
1. What are we protecting? (user data, update path, boot integrity, accounts)
2. Who attacks? (malware in user space, network attacker, malicious package, physical access)
3. Where do they enter? (browser, network services, updates, boot, removable media)
4. What stops them? (each control mapped to a threat)

## Principles
- Least privilege. Small privileged helpers with one job beat always-on root daemons.
- Validate all input at trust boundaries. Never trust arguments, env, paths, or network data.
- Secure defaults, informed consent. Ask before destructive or security-sensitive actions.
- Secrets never enter the repo, logs, screenshots, or chat. Keys go in CI secrets or a local key store with tight permissions.
- Integrity: sign what you ship (images, ISOs, packages) and verify signatures on update.
- Reproducible builds so surprises stand out.
- Patch promptly; record the versions in use.

## Boot and update
- Secure Boot: sign boot components; enroll keys with a clear, documented path; never tell users to "just disable Secure Boot" unless that is the only honest option.
- Updates: signed metadata, rollback safety (A/B or atomic images), and a check that an update can be reverted.
- Boot modes and rescue shells should require authentication.

## Services and permissions
- Hardening flags in systemd units (`NoNewPrivileges=`, `ProtectSystem=strict`, `PrivateTmp=`, capability limits).
- udev rules and polkit actions with the narrowest match.
- File permissions: configs 644, keys 600, dirs 700 where private.
- No setuid binaries unless unavoidable and audited.

## Package provenance
- Prefer distro and upstream repositories. Pin by digest.
- Check what a package installs and its maintainer before adding it.
- Third-party Flatpaks or AppImage: state the source and risk.

## Review checklist
- Any secret in git history or logs? (check before every push)
- Any service running as root that could drop privileges?
- Any place taking untrusted input without checks?
- Any update path that could be tampered with?
- Any claim of security without a test or evidence?

## Deliverables
A short threat model, a findings list with severity and fix, the changes made, and what remains as risk.

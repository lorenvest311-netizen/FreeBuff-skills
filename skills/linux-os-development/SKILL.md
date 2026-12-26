---
name: linux-os-development
description: "Plan and implement the overall architecture of any Linux-based OS, distro, or custom image project, and coordinate work across specialist areas. Use for OS-wide design decisions or cross-cutting system work."
---

# Linux OS Development

## Purpose
Own the big picture of a Linux-based operating system project: how the pieces fit, what boots, what ships, and who owns which part. Use this skill for architecture decisions and work that crosses more than one area. For deep work in one area, use that area's skill.

## When to use
- Choosing a base (Fedora Atomic, Debian, Arch, NixOS, Yocto, Buildroot), image model (immutable vs package-based), or update model (atomic image swaps, A/B, package updates).
- Designing repo layout, build pipeline, versioning, and release flow.
- Splitting work into areas: kernel, system services, desktop, branding, installer, updates, security, testing.
- Making a decision that touches several areas at once.

## Principles
- Pick the simplest base that meets the real needs. A custom distro from scratch is rarely the right answer.
- Keep the system reproducible. Every shipped artifact must be buildable from source in the repo.
- Keep the system recoverable. Updates must be reversible; boot failures must have a path back.
- Prefer upstream defaults, then layer the project's changes on top, documented and reversible.
- Separate layers: base image, layered packages, configuration, branding, user data. Branding never changes behavior.
- One source of truth per fact. Versions, names, and paths come from config files, not hardcoded copies.
- Security defaults on: no secrets in the repo, least privilege for services, signed updates where possible.
- Test on a clean virtual machine and keep evidence. A claim without a test log or screenshot is not done.

## Workflow
1. Write the goal, users, hardware targets, and non-goals in one short page.
2. Map the components and their owners. Note every interface between them.
3. Write the decision records (what, why, alternatives rejected) next to the code.
4. Build a vertical slice first: boot, log in, run one app. Then widen.
5. Automate build, validation, and test runs as scripts in the repo. Add a validator that checks the repo state and docs against the code.
6. Keep a task board and change log current with every change.
7. Before a release: run all checks, boot test on a clean VM, record evidence, tag the build.

## Quality bar
- Clean shutdown and reboot. No failed system units at idle.
- No errors on the console or in the journal that come from the project itself.
- Every feature has a test or a recorded manual check.
- A new contributor can build and boot the project from the README alone.

## Deliverables
Architecture notes, decision records, repo layout, build scripts, a task board, and a short report of what was built, what was tested, and what is left for people or hardware the environment does not have.

## Pitfalls
- Changing many layers at once so a failure can't be traced.
- Copying files by hand into a live system instead of through the build.
- Branding changes that leak into boot, login, or behavior.
- Declaring done without a clean-boot test or without updating the records.
- Hardcoding versions or names that exist in more than one place.

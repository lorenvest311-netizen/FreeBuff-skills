---
name: bazzite-bluebuild
description: "Build and customize bootable Linux OS images with BlueBuild, Bazzite, Fedora Atomic or similar image tooling. Use for base-image choice, layered packages, image recipes, and reproducible image builds for any project."
---

# Image Building with BlueBuild and Bazzite

## Purpose
Build bootable, reproducible Linux images from a recipe in the repo. This skill covers base-image choice, layering packages, adding files and services, and producing an ISO or disk image. It applies to any project that ships a custom image, including Bazzite, Fedora Atomic, ublue, or BlueBuild projects.

## When to use
- Choosing or changing a base image (standard, NVIDIA, KDE, GNOME, a custom variant).
- Adding packages, Flatpaks, services, or files to an image.
- Building an ISO, disk image, or OCI image locally or in CI.
- Debugging a failed image build.

## Principles
- The recipe is the truth. No manual edits into the image; everything comes from repo files.
- Build the image and the ISO from the same source tree so they cannot drift.
- Pin bases by digest when reproducibility matters. Record the base, driver, and kernel versions of each build.
- Prefer a small, justified package list. Every added package needs a reason.
- Keep branding and behavior separate, so a theme change never alters boot or services.
- Rebuild from current source before release; never ship an image older than the code.
- Keep secrets out of the image and the repo. Sign images in CI with keys stored as CI secrets.
- Build in a clean environment with enough disk space, and keep build logs.

## Recipe structure (BlueBuild-style)
- `recipe.yml`: base image, modules, and steps in order.
- Modules: `rpm` (packages), `default-flatpaks`, `files`, `systemd`, `script`, `fonts`, `branding`, `bling` or custom.
- Files module copies from `files/` in the repo into the image at fixed paths.
- Scripts module runs small, idempotent shell steps at build time.
- A `Makefile` or task script wraps build, image inspect, ISO build, and verification so one command does each.

## Workflow
1. Pick the base. Note its tag and digest.
2. Add layers in small steps, one change per build, so failures are traceable.
3. Build the image. Check the build log for warnings and errors from the recipe.
4. Inspect the result: package list, files, systemd units, versions.
5. Build the ISO or disk image from that image.
6. Boot-test on a clean VM. Record evidence.
7. Record build facts: image ID, base digest, driver, kernel, build time, log path, and commit.
8. Commit the recipe, records, and logs together.

## ISO notes
- Boot configs (GRUB, systemd-boot, isolinux) must match the image label and paths.
- A live installer ISO needs the image in a discoverable location (often a container archive on the ISO or a registry reference).
- Set the volume label once and in one place. Verify no tool warns about it at build time.
- Report the ISO size and SHA-256. Verify a written USB by reading it back.

## CI
- A build workflow and an ISO workflow, both calling the same recipe.
- Sign images and ISO checksums with cosign; the public key stays in the repo, the private key stays in CI secrets.
- The CI result may differ in size and hash from a local build; say so plainly instead of promising identical bytes.
- Never claim a CI workflow runs until you see its log.

## Deliverables
Updated recipe, build logs, recorded build facts, ISO or image with hashes, a VM test result, and a plain list of what was not tested (real GPU, Secure Boot hardware, other variants).

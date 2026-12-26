---
name: os-release-engineering
description: "Manage versioning, reproducible release builds, update channels, artifacts, changelogs, image signing and rollback for any software or OS project."
---

# Release Engineering

## Purpose
Ship releases the same way every time, with artifacts you can trace and undo. This skill covers versioning, builds, channels, signing, notes, and rollback for any OS or software project.

## When to use
- Cutting a release or preparing artifacts.
- Setting or fixing version numbers, channels, or update feeds.
- Writing changelogs and release notes.
- Making builds reproducible and signed.

## Principles
- One source of truth for the version. Every record reads it; nothing hardcodes a copy.
- A release is built from a tagged commit with a clean tree. If the tree is dirty, stop.
- Artifacts are immutable once published. A fix gets a new build and a new hash.
- Sign what you ship. Keep public keys in the repo and private keys in CI secrets.
- Record provenance: commit, base, build time, tool versions, and hashes.
- Changelogs are written for users: what changed and what they should do.
- Rollback is part of the release. Say how to go back and test it.

## Versioning
- Use semantic versioning for software (major.minor.patch) or a date-based scheme for OS images, and stay consistent.
- Pre-release labels (alpha, beta, rc) sort below the final release.
- Update channels (stable, testing, nightly) differ only in which build they point at.

## Release checklist
1. Full checks pass: lint, validator, unit and integration tests, build.
2. Boot or smoke test on a clean environment. Evidence recorded.
3. Version bumped and changelog updated; docs match the build.
4. Build artifacts (image, ISO, package, archive). Record sizes and SHA-256.
5. Sign artifacts and checksums. Verify the signature.
6. Write or update the release notes with install and rollback steps.
7. Tag the commit. Push the tag and artifacts. Confirm the remote has them.
8. Announce only what was tested. Name anything left for real hardware or users.

## Provenance record
Keep a small JSON or table per release: version, commit, source date, base and versions, artifact names, sizes, hashes, signer, and test result summary. Update it with every build.

## Writing release notes
- Start with one sentence: what this release is.
- Then: what is new, what changed, what was fixed, what is known to be broken.
- Include the exact file names and hashes.
- Give the rollback steps in one line.

## Deliverables
Tagged commit, built and signed artifacts, updated version and provenance records, changelog, and release notes with rollback steps.

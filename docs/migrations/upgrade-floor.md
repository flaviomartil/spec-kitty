---
title: 'Upgrading a Project Older Than 3.2.7'
description: 'Spec Kitty upgrades projects from 3.2.7 or later. Upgrade an older project through 3.2.7 first, then to the current release.'
doc_status: active
kind: How-To
audience:
- profile: external/project-owner
  guidance_text: Written for the Project Owner reader.
updated: '2026-12-11T00:00:00Z'
related:
- guides/how-to/installation/upgrade-project
- changelog/CHANGELOG
---

# Upgrading a project older than 3.2.7

Use this page when `spec-kitty upgrade` refuses with `UPGRADE_FLOOR_REFUSED`.

## What changed

The current release upgrades a project only if Spec Kitty 3.2.7 or later last upgraded it.
The upgrade steps (migrations) for older projects were removed from the current release.
They are still in the releases that shipped them, so you upgrade an older project in two
hops. The version that last upgraded a project is recorded as `spec_kitty.version` in
`.kittify/metadata.yaml`.

## Upgrade in two hops

1. Install Spec Kitty 3.2.7, the latest 3.x release:

   ```bash
   pipx install --force spec-kitty-cli==3.2.7
   ```

2. In your project, upgrade to 3.2.7 and commit the result:

   ```bash
   spec-kitty upgrade
   git status
   git add -A && git commit -m "chore: upgrade Spec Kitty project to 3.2.7"
   ```

3. Reinstall the current release and upgrade again:

   ```bash
   pipx install --force --pip-args=--pre spec-kitty-cli
   spec-kitty upgrade
   ```

If you use `pip` or `uv` instead of `pipx`, install `spec-kitty-cli==3.2.7` the same way you
installed Spec Kitty, then the current release.

## Projects from very old releases

Some early releases (for example 0.2.0 and the 2.0.x line) were never published on PyPI.
Spec Kitty 3.2.7 still contains every migration from those releases, so step 2 also upgrades a
project that one of them created. You do not need any intermediate release.

## If the refusal names a version you did not expect

The refusal reads the version from `.kittify/metadata.yaml`. If that file is out of date (for
example, it was restored from an old commit), restore the current file from your project's
history instead of reinstalling 3.2.7.

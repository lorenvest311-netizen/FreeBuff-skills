---
name: kde-plasma-development
description: "Customize and configure KDE Plasma for any Linux project: panels, widgets, global themes, session defaults, shortcuts and desktop settings. Use for Plasma desktop shell work and desktop defaults."
---

# KDE Plasma Development

## Purpose
Build and ship a consistent Plasma desktop for any Linux system: defaults, panels, themes, shortcuts, and session behavior. This skill covers configuration that ships with the project, not just changing one machine.

## When to use
- Setting default Plasma look and behavior for new users.
- Building or editing panels, widgets, launcher layouts, and desktop shortcuts.
- Shipping global themes, colour schemes, icon themes, wallpapers, and fonts.
- Fixing Plasma issues: wrong defaults, missing icons, broken panels, session problems.

## How Plasma stores config
- User config lives in `~/.config`: `kdeglobals`, `plasma-org.kde.plasma.desktop-appletsrc`, `kglobalshortcutsrc`, `kwinrc`, `kxkbrc`, `krunnerrc`, and app-specific files.
- System defaults for new users come from config files in `/etc/xdg` and skeleton files in `/etc/skel`, or from a first-login script in the image.
- Be careful: Plasma rewrites its config on exit. Editing a live session's files while it runs loses changes or causes odd behavior. Change defaults at the image level, and test in a fresh user account.
- Applet references use plugin IDs. A panel that points to a missing plugin fails silently or shows an empty area.

## Principles
- Ship defaults as files in the image, never as hand edits to a live user profile.
- Change one layer at a time and look at the result on screen.
- Keep the visual tokens in one place (colour scheme, fonts, icon theme) so a restyle is one edit.
- Keep the desktop usable with keyboard only and at different resolutions and scale factors.
- Do not copy another product's distinctive desktop layout or branding.
- Give users an easy way back. Document how to reset a panel or config file.

## Building panels and widgets
- Layout lives in `plasma-org.kde.plasma.desktop-appletsrc`: `[Containments][N]` blocks with `plugin=org.kde.panel`, `plugin=org.kde.plasma.private.systemtray`, and a list of applets in order.
- Set panel thickness, alignment, visibility, and floating state explicitly.
- Use existing Plasma or third-party widgets where possible. Write a QML widget only when nothing fits.
- Test new users: create a fresh account, log in, and check what appears.

## Customize vs create
- For a new look, start from a global theme, then change colour scheme, icons, fonts, and wallpaper.
- Name custom themes clearly and keep them in the repo with their source files.
- Keep icon assets in standard freedesktop locations (`hicolor`) with the right sizes so both Plasma and other apps find them.

## Testing in a VM
- Use a clean user account to prove defaults.
- Capture screenshots as evidence.
- Check the journal for Plasma or KWin errors from the project's changes.
- Verify the session starts, apps launch, and settings persist across logout.

## Deliverables
Config or theme files in the repo with an install step, a list of changed defaults, screenshots, and the journal check result.

---
name: roblox-integration
description: "Set up and check Roblox access on Linux for any project using current, legitimate options such as Sober, and document their unofficial status and limits clearly."
---

# Roblox Integration on Linux

## Purpose
Help users run Roblox games and Roblox Studio on Linux through current, maintained, allowed tools, without official support. Sober is the common path for playing. This skill applies to any Linux project.

## When to use
- A user wants to play Roblox on Linux.
- Documenting Roblox support for a system, FAQ, or app shortcut.
- Debugging Sober or a Roblox-related tool.

## Rules
- Research current status first. Check the tool's official site, repository, and releases for the version and limits that exist now.
- State plainly that these tools are unofficial and not from Roblox. Updates may break them.
- Never recommend exploits, bypasses, or modified Roblox clients. They break terms of service and can get accounts banned.
- Do not promise full features. List what works and what does not, as tested or as documented.
- Studio support on Linux is limited. Say what exists instead of guessing.

## Checks before recommending a tool
1. Is it maintained? Look at the latest release date.
2. Where does it come from? Official repository or site, not a random file host.
3. What are its requirements: Flatpak, specific wayland/X11, GPU, RAM?
4. What is its license and how is it distributed?
5. What does the community report recently?

## Setup notes (Sober and similar)
- Prefer the official Flatpak or repository package.
- Check that the GPU and driver support Vulkan. Software rendering will be slow.
- Record the version installed and the install command.
- Test: log in with a real account, join an experience, check input and audio.
- If login or launch fails, read the tool's log and report the exact message.

## Troubleshooting
- Launch fails: check Vulkan (`vulkaninfo`), GPU driver, and Flatpak permissions.
- Performance drops: check renderer, compositor, and background limits.
- Update breaks it: check the tool's issue tracker before trying workarounds.

## Deliverables
A short guide: what the tool is, that it is unofficial, how to install it, what works, what does not, and the date checked. End with what needs a real account or hardware to confirm.

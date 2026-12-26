---
name: linux-gaming-engineering
description: "Set up and test Linux gaming for any project: Steam, Proton, Vulkan, controllers, overlays, launch options, game compatibility and performance checks."
---

# Linux Gaming Engineering

## Purpose
Make games run well on a Linux system. This skill covers the graphics and compatibility stack, Steam and Proton, controllers, overlays, and honest compatibility reporting. It applies to any Linux project or machine.

## When to use
- Choosing or checking the graphics stack: Mesa, Vulkan, NVIDIA driver, gamescope.
- Setting Steam, Proton, Proton-GE, or a game launcher.
- Diagnosing a game that fails to start, stutters, or shows artifacts.
- Documenting which games work and how.

## Principles
- Most games work through Proton today. Check ProtonDB and the game's anti-cheat status before promising anything.
- Change one layer at a time: driver, then Vulkan, then runtime, then per-game launch options.
- Prefer distributions' packaged drivers and Steam runtime builds. Keep versions recorded.
- Never bypass anti-cheat or copy protected content. If a game's anti-cheat disallows Linux, the honest answer is that it does not run.
- Test with real hardware where possible. Virtual GPUs cannot test Vulkan games; mark those checks blocked, not failed.

## Stack checklist
- GPU driver installed and matching the kernel. Verify with `glxinfo -B`, `vulkaninfo --summary`, `nvidia-smi`.
- Vulkan ICDs present; `vulkaninfo` lists the right device.
- 32-bit libraries present if the distro splits them.
- Gamescope or the session compositor configured for VRR, HDR, or scaling where needed.
- GameMode and shader caches optional and measured before keeping.

## Steam and Proton
- Use Steam's own interface for installs. Keep `~/.steam` and libraries on a path that exists.
- Pick a Proton version per game in Properties. Prefer official Proton, then Proton-GE for fixes it does not have.
- Launch options start small: `gamemoderun %command%`, `PROTON_LOG=1 %command%`, or `gamescope -W 1920 -H 1080 -f -- %command%`.
- Logs: `PROTON_LOG=1` writes to the Steam directory. The game's own log sits under `compatdata/<id>/pfx`.

## Controllers and overlays
- Steam Input handles most pads. Check `evtest` or `jstest` for raw devices.
- udev rules for non-standard pads go through the project's config, not hand edits.
- Overlays (MangoHud, DXVK HUD) are measurement tools. Keep them off for the shipped defaults unless asked.

## Performance checks
- Measure before and after any change. Record average FPS and 1% low with the same scene and settings.
- Keep only changes with evidence. Revert the rest.

## Reporting compatibility
- State the game, Proton version, driver, kernel, and result: works, works with fixes, or does not run.
- Give the reason in plain words for failures (for example "anti-cheat blocks Linux").
- Never claim a game works without a test run or a cited current source.

## Deliverables
A configured system or repo changes, a test log with versions and results, and a compatibility note per game tested.

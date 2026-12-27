# FreeBuff Skills

26 Freebuff skills for Linux, desktop, gaming, UI, OS and Blender 3D projects. They work for any project.

## Install
1. Copy the skill folder you want into your project at `.agents/skills/<skill-name>/SKILL.md`.
2. Restart Freebuff in that project.
3. Or paste a `SKILL.md` into the skills area in Freebuff Settings.

Each skill is a `SKILL.md` file with YAML frontmatter (`name` and `description`).

## Included skills

### Agents
- `use-50-agents`: split any task over 50 agents in waves of up to 20

### Linux and OS
- `linux-os-development`: OS-wide architecture and planning
- `bazzite-bluebuild`: image recipes, layers and ISO builds
- `linux-system-programming`: services, helpers, systemd units
- `kernel-driver-engineering`: kernel, driver and firmware checks
- `kde-plasma-development`: Plasma defaults, panels and themes
- `qml-application-development`: Qt and QML apps
- `ui-ux-design`: design plans, visual direction and UI review (includes Anthropic Frontend Design, Apache-2.0, and Vercel Web Interface Guidelines, MIT)
- `branding-and-graphics`: logos, icons, wallpapers and theme kits
- `linux-gaming-engineering`: Steam, Proton, Vulkan and controllers
- `fortnite-compatibility`: current Fortnite status on Linux
- `roblox-integration`: Roblox on Linux through Sober and similar tools
- `system-performance-engineering`: measured, reversible speedups
- `linux-security-engineering`: threat models, boot and update integrity
- `os-installer-development`: installer flows and safe disk handling
- `linux-testing-and-debugging`: test plans, VM and browser checks
- `os-release-engineering`: versioning, builds, signing and rollback

### Blender 3D
- `3d-art-director`: full product shots and small scenes from a brief
- `3d-modeling`: shape, proportions, topology and procedural construction
- `3d-materials`: surface look, textures, UVs and glass
- `3d-lighting`: light setup, reflections and subject separation
- `3d-composition`: camera, framing and staging
- `3d-rendering`: render settings, color and final checks
- `3d-review`: critique renders and guide fixes
- `3d-export`: .blend handoff and glTF runtime assets
- `blender-modeler`: measured build, check, render and critique loop with helper scripts (helper scripts live in https://github.com/calebrisc/blender-modeler)

## Notes
- The skills tell the agent to check current upstream documentation, because Linux software and game compatibility change over time.
- The skills do not grant Freebuff new tools or permissions.
- `3d-art-director` helper scripts live in https://github.com/digitalkeed/blender-agent-skills .

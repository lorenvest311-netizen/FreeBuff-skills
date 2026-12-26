---
name: branding-and-graphics
description: "Create original branding and visual assets for any project: logo concepts, wallpapers, icons, boot artwork, installer graphics, posters and coherent design-system assets."
---

# Branding and Graphics

## Purpose
Create original, coherent visual assets for any project: logos, icons, wallpapers, boot and installer artwork, posters, and preview sheets. This skill merges the Frontend Design aesthetic direction, Anthropic's canvas-design philosophy approach, and theme-factory's token themes.

## When to use
- A logo, app icon, icon family, wallpaper, or boot splash.
- A poster, cover, or static art piece as PNG or PDF.
- A themed artifact (slides, doc, landing page) that needs a matching colour and font set.
- Reviewing existing assets for consistency.

## Ground rules
- Original work only. Never copy another product's logo, mascot, layout, or distinctive trade dress. Do not trace existing art.
- Keep the project's existing tokens (palette, fonts, corner radii, rim weights) unless the brief asks for a change. Branding changes must never alter behavior.
- One source master per asset (SVG or script), then render sizes from it. Never hand-edit a derivative PNG.
- Name files exactly as the project expects. Keep the same filenames and sizes when redrawing.
- No secrets, no third-party logos you lack rights to use.

## Style direction
Pick a named style in one or two words and describe it in 3 to 5 sentences: form, colour roles, scale, rhythm, composition. Then express everything through it. Avoid generic AI tells: heavy gradients, glow, drop shadows, glass blur, and random decoration. Use flat shapes, deliberate geometry, and one focal element per asset.
If the brief is a poster or pure art piece, write the philosophy as a short manifesto first, then make the work from it. Keep text minimal and never let elements fall off the canvas or overlap.

## Icons
- Design on a grid (for example 256 with a safe area), then render 32, 48, 64, 128, and 256.
- Check each icon at 32 px first. If it is not readable tiny, simplify.
- Use 1 or 2 focal colours plus a neutral. Keep silhouette distinct across the family.
- Support light and dark backgrounds: test on both, and keep an edge that holds on either.
- Avoid literal text inside icons unless it is the brand initial.

## Colour and type
- Define a small palette with roles and hex values (background, surface, text, accent, focus, warning, error).
- One type family, or two that clearly differ. Set a scale and use it consistently.
- Check contrast on every colour pair you ship.

## Theme kit
For documents, slides, or pages, define a theme: name, palette with hex roles, heading and body fonts, and one sample layout. Apply it uniformly and keep contrast readable. If a theme already exists for the project, use it instead of inventing one.

## Rendering and tooling
- Prefer vector masters plus a small render script so every size is regenerated the same way.
- If a generator handles legacy assets too, keep a legacy path so untouched assets stay byte-identical.
- Check output: correct dimensions, no clipped text, clean alpha edges, no stray pixels.

## Deliverables
Masters, rendered sizes, a preview sheet showing each asset on light and dark grounds, the render command, and the list of files touched. Say plainly what was not changed.

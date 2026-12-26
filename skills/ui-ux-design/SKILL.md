---
name: ui-ux-design
description: "Design the user experience and visual system for any product or app, including workflows, settings, dashboards, installer flows, accessibility, interaction consistency, and UI review. Includes the Frontend Design guidance for distinctive visual design that does not read as templated defaults, and a web/mobile interface review checklist."
---

# UI and UX Design

## Purpose
Design a polished, understandable product that stays practical for everyday use. This skill owns user flows, visual direction, and design consistency, not low-level implementation. It works for web, desktop, and mobile projects.

This skill combines the Frontend Design guidance from Anthropic's skills repository (Apache License 2.0, https://github.com/anthropics/skills/tree/main/skills/frontend-design) and the Web Interface Guidelines review checklist from Vercel Labs (MIT, https://github.com/vercel-labs/agent-skills).

## Design principles
- Prioritize clarity, responsiveness, and predictable behavior over decorative effects.
- Use a consistent spacing scale, typography system, icon language, and component states.
- Support keyboard navigation, focus visibility, readable contrast, scalable text, and reduced-motion preferences.
- Show clear confirmation before destructive or security-sensitive operations.
- Explain technical options in plain language and provide safe defaults.
- Avoid dark patterns, misleading status indicators, fake performance metrics, or hidden subscriptions.
- Approach every screen as the design lead of a studio known for distinct visual identity. Make deliberate, opinionated choices about palette, type, and layout for this brief, and take aesthetic risk when it is justified.

## Ground the design in the subject
Identify the product, the audience, and the primary job of the screen before designing. Let the subject's world shape the visual choices. Build with real content throughout, not lorem ipsum.

## Avoid the generic AI defaults
AI-generated design clusters around tells. Treat them as defaults, not choices, and only use one when the brief or the product identity clearly calls for it:
- Warm cream backgrounds with a high-contrast serif and a terracotta accent.
- Near-black backgrounds with one bright acid-green or vermilion accent.
- Broadsheet layouts with hairline rules, zero radius, and dense columns.
- The SaaS card kit: identical rounded cards, one radius for every level, the same soft shadow, gradient washes as decoration.
- Template chrome that appears whatever the subject: tracked ALL-CAPS eyebrow labels above every heading, middle-dot meta strings, tinted near-black instead of black, monospace for small labels, arrows appended to links.
- Accenting a single word in a headline, or numbered markers where the content is not a sequence.
- Fade-and-slide-up on every section and hover transitions on every card.

Where the product brand pins a direction, follow it exactly. Where the brief leaves an axis free, spend that freedom on a real choice for this screen.

## Workflow
1. Identify the target user, task, context, and failure cases.
2. Map the shortest safe user flow and the decisions users must understand.
3. Write a short design plan before styling: color (4 to 6 named hex values with roles), type (one family or two clearly distinct ones and a clear scale), layout (concept in prose plus ASCII wireframes, with alignment), and principles (what makes this screen unique).
4. Review the plan against the brief. If a part reads like the generic default you would produce for any similar screen, revise it and say what changed and why.
5. Create wireframes or component specifications before detailed styling.
6. Define empty, loading, success, warning, error, and disabled states.
7. Build and critique as you go. Take screenshots and look at them when the environment allows.
8. Review the design at multiple window sizes, scale factors, and display configurations.
9. Test with keyboard-only navigation and with people new to the product.
10. Record reusable components, tokens, and interaction rules in the design system.

## Layout and structure
- Keep line lengths under about 80 characters. Give serif body text slightly more line height.
- Structural devices such as borders, dividers, labels, and numbers must carry real information. Numbering belongs only where the content is a sequence.
- Be careful with CSS selector specificity so classes do not cancel each other out, especially padding and margin between sections.
- The first thing on a screen is the most characteristic element for the task, in the most fitting form. A big number with a small label and a gradient accent is a default, so use it only when it is truly best.

## Motion
Use motion with intent. One orchestrated reveal lands better than scattered effects. Motion that answers someone's action, such as opening, expanding, or confirming, is welcome when it shows what changed. Honor reduced-motion preferences.

## Restraint and self-critique
Spend your boldness in one place. Let one element be the memorable thing, keep the rest quiet, and cut decoration that does not serve the brief. Meet the quality floor without announcing it: responsive layouts, visible keyboard focus, reduced motion, accessible contrast, harmonious palettes. Before finishing, look at the work as Chanel advised: remove one accessory.

## Writing in the interface
- Words exist to make the interface easier to use. Bring the same care to copy as to spacing and color.
- Write from the end user's perspective. Name things by what people understand, not by how the system is built.
- Use active voice. A button says exactly what happens: "Save changes". An action keeps the same name through the flow: "Publish" leads to a "Published" notice.
- Describe what something is or does in plain terms. Being specific and legible beats being clever.
- Errors explain what went wrong and how to fix it, in the interface's voice. They do not apologize and are never vague.
- An empty screen is an invitation to act.
- Keep the tone conversational: plain verbs, sentence case, no filler. Let each written element do one job.

## Interface review checklist (web and mobile)
When reviewing UI code or a running app, report findings as `file:line - issue`, grouped by file, with no preamble.

Accessibility and focus
- Icon-only buttons need an accessible name. Form controls need a label.
- Use native elements for their job: button for actions, link for navigation.
- Images need alt text, or empty alt if decorative. Decorative icons are hidden from assistive tech.
- Async updates (toasts, validation) announce through a live region.
- Headings stay in order, with a skip link for main content.
- Interactive elements need visible focus. Never remove outlines without a replacement. Use focus-visible over focus.
- Sticky headers and overlays must not cover the focused element.

Forms
- Inputs need autocomplete and a meaningful name. Use the right type and inputmode.
- Never block paste.
- Errors appear inline next to the field, and focus moves to the first error.
- Keep the submit button enabled until the request starts, show a spinner during it.
- Warn before leaving with unsaved changes.

Animation and touch
- Honor prefers-reduced-motion.
- Animate transform and opacity only. Never use transition: all.
- Animations must be interruptible.
- Set touch-action: manipulation. Drag and swipe need tap and keyboard alternatives.
- Use overscroll-behavior where it helps.

Typography and content
- Use proper ellipsis, curly quotes, and non-breaking spaces where needed.
- Loading text ends with an ellipsis.
- Use tabular numbers for columns of figures. Balance heading line breaks.
- Handle long text with truncation or wrap. Handle empty states.
- Use active voice, specific button labels, and numerals for counts.

Images, performance, and state
- Images have explicit width and height. Below-fold images lazy load.
- Virtualize long lists. Avoid layout reads during render.
- Put UI state (filters, tabs, pagination) in the URL for web apps.
- Destructive actions need confirmation or undo.
- Use correct date and number formatting per locale.
- Buttons and links have hover, active, and disabled states with clear contrast.

## Deliverables
User flows, a design plan with tokens, wireframes or mockups when useful, component specs, accessibility notes, and acceptance criteria. Ensure developers can reproduce the intended behavior without guessing.

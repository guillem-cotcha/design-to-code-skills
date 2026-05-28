---
name: design-to-code-fidelity
description: Use when porting a Figma/Sketch/native design to code, especially when iterating for pixel-perfect visual fidelity or about to guess a dimension, color, or spacing value instead of pulling it from the design source. Stack-agnostic — pairs with a per-project `stack-traps` skill for framework-specific lore.
license: MIT
---

# Design-to-Code Fidelity

Most regressions in design-to-code work come from process gaps, not CSS. The framework: ask before you build, read the design before you write, verify after every change. Three blocs run in order, plus three principles.

## When to use this skill (and when not)

**Use this skill when** porting any design (Figma, Sketch, native mockup, screenshot) into code, iterating on visual fidelity, or about to guess a value instead of sourcing it.

**Defer elsewhere when:**
- The trap is stack-specific (Tailwind class quirk, SwiftUI modifier bug, Astro hydration mismatch) — go to the project's `<project>-stack-traps` skill.
- The task is asset generation, image editing, or icon design — different skill.
- The task is design critique or judging visual intent — this skill builds what's specified, it doesn't judge whether it should exist.

**Do not proceed without** the answers in Bloc 1. Guessing them costs hours.

## Bloc 1 — Ask before you build

Do not open the design file until these are nailed down.

- **Viewport target.** Which width(s) is this design pinned to? One breakpoint or several that must match exactly? An absolute value lifted from a 2560 artboard will crush a 1024 layout — confirm before sourcing any pixel.
- **Bleed and overflow intent.** Should this element stay contained, or is the overflow intentional? Bleeding wordmarks, parallax descenders, sticky elements crossing sections — all need explicit confirmation, not a guess.
- **Padding ownership.** The space between two sections: does it live inside section A, inside section B, or in an external spacer? Pick one and stick with it — yo-yoing between owners is the single most common time-sink.
- **Asset provenance.** User-provided, or pulled from the design-source MCP? If MCP, who optimizes and re-exports? What format is canonical?
- **Color tokens.** This grey — is it an existing token, a new one, or one of three near-identical greys that must stay distinct? Never collapse near-identical tokens without confirmation.

## Bloc 2 — How to read the design

Default to Figma MCP — it's the dominant case. Where you see Figma-specific calls below, map them to the equivalent in Sketch, Penpot, or any other design-source MCP if that's what's connected. If no design source is connected at all, jump to the manual-mode bullet at the bottom.

- **Fetch the parent frame first.** Call `get_design_context` on the parent before touching code. Skipping this is the number-one cause of guessed values.
- **Batch related nodes in parallel.** When multiple sibling or child frames are needed, fetch them in a single round-trip — don't drip-feed.
- **Drop the screenshot once layout is understood.** Pass `excludeScreenshot: true` on subsequent fetches to save context budget.
- **Fall back to metadata, then targeted re-fetch.** If `get_design_context` returns too much, call `get_metadata` first, identify the specific node IDs you need, then re-fetch them. Do not give up and guess.
- **Verify every downloaded asset's format.** Run `file <path>` before referencing — the design tool can return a `.png` filename for an SVG payload, and vice versa. Trust the bytes, not the extension.
- **Confirm the token, not the hex.** When two nodes share a color, check they reference the same Figma variable — matching hexes can still be distinct tokens with different semantic intent.
- **Translate opaque transforms into legible code.** `top: 964px + -translate-y-full` inside a 644-tall container is `bottom: -320px`. Normalize the math before committing.
- **Manual mode (no MCP connected).** Ask the user for: a screenshot per breakpoint, exact pixel values for any custom dimension, the token names for every color. Don't proceed with "looks like" estimates.

## Bloc 3 — Principles during work

### 1. **Source values, then translate them into intent.**

- Pull every pixel, color, line-height from the design source. Eyeballing produces 2-3px drift per element and infinite tuning loops.
- "About right" is wrong. `leading-none` ≠ `leading: normal` — that substitution compressed a line-box by ~17% and shifted a baseline 120px down the page.
- If the source genuinely lacks a value, ask the user. Don't pick something plausible to keep moving.
- Once sourced, translate to legible code. `top: 964 + -translate-y-full` in a 644 container becomes `bottom: -320px` — same visual result, but the second form survives a code review.
- Name spacing constants when the design clearly reuses them (`--gutter`, `--section-y`). A comment pointing back to the source node (`/* Figma: Hero/Wordmark, anchored to footer */`) saves the next reader a trip.
- Never collapse near-identical color tokens. Three greys at `#8e887c` / `#828c90` / `#ada89e` are three semantic roles, not noise to be deduplicated.

*The test:* Can you point at any value in this code, name the design node it came from, AND have a teammate understand the layout without opening the design file?

### 2. **One change at a time, verify visually.**

- Apply a single visual change, build, look. Then the next.
- Batching five fixes per iteration means you cannot isolate which one regressed. The fastest path is one-change-then-verify, not five-and-untangle.
- "Verify" means a real visual comparison — screenshot diff, side-by-side with the design, or a deliberate eye-pass. Not "the code compiles" or "the page loads."
- When you do batch (rare, only for clearly orthogonal changes), name each change explicitly before applying so a regression can be traced.
- After each change that touches layout, re-check every viewport you confirmed in Bloc 1 — fixes at one width frequently break another.

*The test:* If something looks wrong after this commit, can you name the one thing that caused it without re-reading the diff?

### 3. **Own padding inside the component.**

- Each section owns its own internal spacing — top, bottom, sides. No external spacers, no margin-collapsing tricks.
- This makes sections relocatable: drop section B between A and C without recalculating anyone's outer margin.
- When the design shows a 200px gap between two sections, decide once (top of B owns it, or bottom of A) and document the choice in a comment in the section component.
- Same rule horizontally: a section's `max-width` and side padding belong to the section, not the page wrapper.
- A `<main>` or page-level container should be a transparent pipe — no decorative spacing, no responsive max-width that fights its children.

*The test:* Could you reorder these sections in the markup without touching a single padding value?

### 4. **Defer to project lore for anything stack-specific.**

- The global principles end where the framework starts. "This Tailwind class overrides this HTML attribute" or "this SwiftUI modifier breaks layout in iOS 17" does not belong here.
- Check the project's `<project>-stack-traps` skill first — if the trap is listed, apply the fix; if not, debug it, fix it, then append a new entry to that skill.
- The composition is intentional: this file stays portable across stacks, the project file accumulates the codebase's specific lore.
- If you find yourself adding stack-specific guidance to this file, stop — write it to the project skill instead.

*The test:* If this skill were used on a different stack tomorrow, would every line still apply?

## Antipatterns to flag before commit

A final pass before you call the work done. If any of these is true, the work isn't done.

- Eyeballed value with no source node reference
- More than one visual change in a single iteration
- Two color tokens with similar hexes collapsed into one
- Asset referenced by filename without `file <path>` format verification
- Page-level container holding section-internal padding
- Stack-specific guidance written into THIS skill instead of the project skill
- A viewport from Bloc 1 not re-checked after the last change
- A Figma node fetched as a screenshot when metadata-then-re-fetch would have sufficed

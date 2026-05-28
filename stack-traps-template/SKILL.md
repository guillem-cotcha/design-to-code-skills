---
name: stack-traps
description: Use whenever working on this project's design-to-code tasks — surfaces stack-specific traps (framework, CSS, asset, MCP gotchas) that have bitten us before. Composes with the global `design-to-code-fidelity` skill. IF this file still contains the "TEMPLATE — not initialized" marker below, the agent MUST first run the initialization protocol — asking the user 5 questions about the project — and rewrite this skill with the answers before doing any other work.
license: MIT
---

# Stack Traps

**STATUS: TEMPLATE — not initialized.**

## Initialization protocol (run this once, then delete this section)

If you (the agent) see the `TEMPLATE — not initialized` marker above, you are running on an un-customized copy of this skill. Before doing any design-to-code work, run this protocol.

Ask the user the 5 questions below — one at a time, wait for the answer before moving on. Use a structured question UI if available.

1. **What's the project's stack?** (e.g., "Astro 4 + Tailwind 3 + Preact islands", "Next.js 14 App Router + shadcn/ui", "SwiftUI iOS 17+", "Flutter 3.19", "Vue 3 + UnoCSS")
2. **What's the design source?** (Figma, Sketch, Penpot, screenshots only, mixed sources)
3. **What are the target viewports or devices?** List them exhaustively — e.g., "1024 / 1280 / 1440 / 1920 desktop, plus iPhone 14 portrait" or "iPhone SE through iPhone 15 Pro Max, light + dark mode"
4. **Where do design tokens live?** (e.g., "Tailwind config + CSS variables in `tokens.css`", "Figma variables synced via Tokens Studio", "SwiftUI `Color` extensions", "hardcoded in components — no token system yet")
5. **What's already known to break?** List any stack-specific traps the user already remembers — these become the seed entries.

Once you have the answers, rewrite this file:

- Update the frontmatter `description` to reference the actual project name and stack — and remove the "IF this file still contains" sentence (the trigger no longer needs to gate on initialization).
- Replace the first line of the body (`STATUS: TEMPLATE — not initialized.`) with `**Stack:** <stack from Q1>. **Design source:** <Q2>. **Viewports:** <Q3>. **Tokens:** <Q4>. **Initialized:** <YYYY-MM-DD>.`
- Delete this entire "Initialization protocol" section.
- Add the seed traps from Q5 under the matching headings below (create new headings if needed).
- Save. Confirm to the user that the skill is now initialized.

---

# How to grow this file

Composes with the global `design-to-code-fidelity` skill. That skill covers the universal principles (ask before you build, source values don't guess, one change at a time, own padding, defer to project lore). This file IS the project lore — the codebase's accumulated traps.

This is not a duplicate of `CLAUDE.md` (which tells you how to *use* the project) or of any devlog (which records *what happened*). This is a curated, append-only list of *what to avoid*.

When a new trap surfaces during a session:

1. **Add an entry under the matching heading below.** Create a new heading if none fits.
2. **Use the three-part format**: a one-line **Symptom** (what you saw), a one-line **Root cause** (why it happened), a one-line **Fix** (what made it stop).
3. **One paragraph max per entry.** Keep the list scannable. If more context is needed, link out to a commit SHA, issue, or devlog entry.
4. **Append-only.** Don't rewrite history. If a trap is no longer relevant (framework upgrade, dependency removed), strike it through but leave the entry.
5. **Within a section, newest first** — frequent re-reads should land on the freshest lore.
6. **Traps only, not tips.** Things that surprised someone. If it's in the framework docs, it doesn't belong here.

## Layout & spacing traps

_No entries yet._

## Typography traps

_No entries yet._

## Color & token traps

_No entries yet._

## Asset & MCP traps

_No entries yet._

## Framework & rendering traps

_No entries yet._

---

## Entry format (delete this block once you have real entries)

### Short imperative title naming the trap
- **Symptom:** One line — what the agent or user observed.
- **Root cause:** One line — the underlying reason, not the surface symptom.
- **Fix:** One line — the smallest change that made it stop.

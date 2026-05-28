# design-to-code-skills

Two composable Claude Code skills for design-to-code work — porting Figma, Sketch, or any native mockup into code without the usual fidelity loops.

Built in the [Karpathy skill style](https://github.com/multica-ai/andrej-karpathy-skills): single `SKILL.md` per skill, behavioral principles, each closed by a "the test:" one-liner. Stack-agnostic at the global level, stack-specific via per-project lore.

## Why two skills

Most design-to-code regressions come from **process** failures (not asking the right question, batching too many changes, guessing instead of sourcing) — not CSS gotchas. But the CSS gotchas are real too, and they're framework-specific.

- **`design-to-code-fidelity/`** — global, stack-agnostic. The process discipline: when to ask, what to read, how to verify. Lives at `~/.claude/skills/`.
- **`stack-traps-template/`** — per-project. The codebase's accumulated lore: framework-specific traps that bit you, with root cause and fix. Lives at `<project>/.claude/skills/stack-traps/`.

They compose at runtime: global principles + project lore. They are deliberately not merged — merging them would pollute the global skill with stack-specific noise, and starve the project skill of the universal discipline.

## What they cover

### design-to-code-fidelity (global)

Three blocs, four principles.

- **Bloc 1 — Ask before you build.** 5 questions to nail down before opening the design file (viewport target, overflow intent, padding ownership, asset provenance, color-token policy).
- **Bloc 2 — How to read the design.** Figma-first workflow with fallback to any design-source MCP, plus a manual mode for when no MCP is connected. Includes the canonical `get_metadata` → targeted re-fetch fallback.
- **Bloc 3 — Principles during work.** (1) Source values, then translate them into intent. (2) One change at a time, verify visually. (3) Own padding inside the component. (4) Defer to project lore for anything stack-specific.
- **Antipatterns checklist** at the bottom — final pass before commit.

### stack-traps (per-project template)

Ships as a self-initializing template. On first use, the agent runs an interactive 5-question protocol with the user (stack, design source, viewports, token system, known traps), then rewrites itself with the project's specifics. After that, every new trap surfaced in a session appends to the file in a three-part format (Symptom / Root cause / Fix).

## Install

### Global skill

```bash
git clone https://github.com/guillem-cotcha/design-to-code-skills.git
mkdir -p ~/.claude/skills
cp -r design-to-code-skills/design-to-code-fidelity ~/.claude/skills/
```

### Per-project skill

For each project that does design-to-code work:

```bash
cd <your-project>
mkdir -p .claude/skills
cp -r path/to/design-to-code-skills/stack-traps-template .claude/skills/stack-traps
git add .claude/skills/stack-traps
git commit -m "Add stack-traps skill (template — will self-initialize on first use)"
```

Next time Claude Code runs in that project, it will trigger on the first design-to-code task, detect that the skill is still un-initialized, and ask you the 5 setup questions before doing the work.

## Composition

```
~/.claude/skills/
  └── design-to-code-fidelity/SKILL.md   # universal principles

<project-A>/.claude/skills/
  └── stack-traps/SKILL.md               # Astro/Tailwind/Preact traps

<project-B>/.claude/skills/
  └── stack-traps/SKILL.md               # SwiftUI iOS 17+ traps
```

The global skill explicitly defers to the project skill (Principle 4) when a trap is stack-specific. The project skill explicitly composes with the global one in its preamble. Either skill alone is incomplete; together they cover both the process discipline and the codebase lore.

## Contributing

If you ship these in a project and find a new universal trap (one that would apply across stacks), open a PR against `design-to-code-fidelity/`. Stack-specific traps belong in your own project skill, not here — that's the whole point of the split.

Karpathy-style edits only: imperative voice, concrete examples, every principle ends with a "the test:" one-liner.

## License

MIT — see [LICENSE](./LICENSE).

## Credits

Structure inspired by:

- Andrej Karpathy's [`karpathy-guidelines`](https://github.com/multica-ai/andrej-karpathy-skills) — the principle-with-test format
- OpenAI's [`figma-implement-design`](https://github.com/openai/skills/blob/main/skills/.curated/figma-implement-design/SKILL.md) — the explicit Skill Boundaries section
- Ray Fernando's [`fire-your-design-team`](https://github.com/RayFernando1337/llm-cursor-rules/blob/main/fire-your-design-team.md) — the closing antipatterns checklist
- Sen Lin's [`claude2figma`](https://github.com/senlindesign/claude2figma) — the preflight + per-write verification pattern
- The Figma MCP team's `get_metadata` → targeted re-fetch fallback, copied everywhere for good reason

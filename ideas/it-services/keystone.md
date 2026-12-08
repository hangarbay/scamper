# Keystone

**A universal, tokens-only style source that any project can import in minutes and that AI coding agents can style from without drift** | *SCAMPER: Adapt the tokens-only, multi-surface design-token model behind the current brief house style into a universal base with per-project theme overrides, magnified across every project, and combined with an agent-readable style contract.*

## Customer and problem

An independent developer shipping several small projects at once: web apps, CLI tools, docs, briefs, alert emails, terminal output. Today each project starts from a blank stylesheet, so colors, type, spacing, and terminal themes get re-decided or hand-copied every time, and the results drift apart. The problem has grown a new tail with AI coding agents: each harness styles screens from whatever context it happens to have, so agent-generated UI picks different hexes and radii than the code written by hand. A full design system is too heavy for a one-person portfolio of projects, while a stale screenshot of "the house style" is too weak. This is first-hand workflow observation, not market data; whether other multi-project developers feel the pain strongly enough to adopt a shared token base is unknown.

## The offer

Keystone is one open token source of truth, emitted to every surface a project ships: web apps, technical briefs, alert emails, CLI and agent output, and brand voice. Tokens only, zero UI components, ever. A project that wants a button builds it from imported variables; the repository stays a data primitive that cannot rot into a component library.

```text
tokens/            source of truth, W3C Design Tokens format (JSON)
  color.json       slate-blue neutrals + deck-amber scale, light/dark,
                   semantic aliases (ok / warn / crit)
  type.json        Saira Condensed 700 display, IBM Plex Sans body,
                   IBM Plex Mono labels; scale + weights
  space.json       spacing scale, radii, shadows, motion
  semantic.json    role -> token mapping (surface, ink, rule, accent)
themes/            per-project override, small (accent hue, density, font pairing)
src/               Style Dictionary (or Cobalt) emitter build
dist/              generated artifacts: web.css, brief.css, email.css,
                   cli.ansi, brand.md, agent contract snippet
```

House values carried over rather than re-invented: deck `#10151C`, amber `#FFB000` on dark and `#9A6200` on light, IBM Plex plus Saira. The base stays fixed so every surface reads as one body of work, while a one-page theme file gives each project its own personality without forking the palette or the repository.

Emitters, each gated on a live consumer: `web.css` (CSS variables, light/dark) for web apps; `brief.css` for technical brief artifacts; `email.css` (inline-safe, contrast-safe) for alert emails; `cli.ansi` (ANSI 256 plus truecolor) for CLI, SDK, and MCP log output; `brand.md` for voice, logo rules, and agent-facing conventions such as MCP tool-description style. Alongside them the build emits an agent style contract: a short section naming the canonical token file and forbidding raw hex values, pasted into a project's AGENTS.md so coding agents style from tokens instead of inventing colors.

Sequencing keeps the surface area honest. Tokens plus `web.css` first, then the brief emitter ported onto semantic tokens, then `cli.ansi` and `email.css`, then `brand.md`, and only then the adoption sweep that deletes hand-rolled CSS wherever tokens exist. License MIT; the asset is a design language, not a product dependency.

Guardrails, adopted from the hazards of every design-token repo:

- **Component creep:** the repo accepts only tokens, emitter source, and generated artifacts; anything else is rejected. Projects consume the data, never a library.
- **Token name drift:** align names with Carbon or IBM conventions where sensible, and use semantic aliases over raw values everywhere; raw hex lives only in the base and theme files.
- **Contrast regressions:** accent ink on accent background must hold AA in both themes, checked in CI over the token files.
- **Emitter rot:** a surface nobody consumes gets deleted; v0 ships only `web.css` and `cli.ansi` and earns the rest through real use.

## First execution

Author `tokens/*.json` from the existing brief house-style values, wire the emitter build, and ship `web.css` as the first usable artifact with an AA contrast check in hand. Wire two live projects with visibly different personalities, a dark terminal tool and a light docs or brief surface, measuring three things: minutes to adopt each project from zero, count of raw hex values remaining after wiring, and how often agent-generated UI drifted from tokens during a normal week of feature work with the contract in place. Decide only after that how deep a theme override needs to go, and expand the emitter set only where a second consumer actually exists.

## Path to monetization

Treat this as founder infrastructure first: the return is fast project bootstrap and a consistent brand across projects, not revenue. If released, an open-source version would follow the Catppuccin shape, one schema with ports anyone can contribute, which also keeps maintenance honest by exposing the format to outside use. Speculative paid angles, all hypotheses: onboarding and token extraction for small shops, a theme generator over the base schema, and contrast or name-drift CI checks for teams. None are required for the concept to pay off personally.

## Riskiest assumption to test

Can one universal base token set serve visually different projects through small theme overrides without each regressing to hand-rolled CSS, and does the tokens file plus agent style contract measurably reduce style drift in agent-generated UI compared with a written style guide alone?

## SCAMPER exploration

**Starting point:** the brief house style exists as one hand-maintained sheet (dark masthead with amber rule, slate-blue neutrals, Saira and IBM Plex, light/dark values), while every other project hand-rolls its own CSS and terminal theme with no shared name for anything.

- **Adapt:** lift the tokens-only, one-schema-many-surfaces model out of the brief series and apply it to the whole portfolio; the house style becomes data, and the sheet becomes a generated artifact.
- **Magnify (Modify):** grow the scope from one artifact family to every project, with the emitter list gated on live consumers so the matrix does not rot.
- **Rearrange:** layering is reversed from "one token file, centrally built" to a fixed universal base plus tiny per-project theme overrides, which reconciles a universal look with per-project identity.
- **Combine:** tokens with an agent style contract, covering the newest source of style drift, coding agents inventing colors; this is the load-bearing addition, because token enforcement otherwise only reaches code a human writes.
- **Substitute:** plain JSON files and one small emitter script substitute for heavy build tooling in v0; revisit only if multi-format emission exceeds what a ~50-line script can honestly do.
- **Eliminate:** drop components entirely, drop every emitter without a consumer, and drop hardcoded hex values from project surfaces during the adoption sweep.
- **Put to another use:** the same token set doubles as the palette for ASCII concept sketches, terminal tools, doc sites, and emails, so non-web artifacts stay on brand too.

The central hypothesis is not that tokens reduce drift in hand-written code; that is fairly well established in industry practice. The open question is whether token enforcement carries over to agent-generated UI at acceptable setup cost per project.

## Sources

- [W3C Design Tokens Community Group format](https://design-tokens.github.io/community-group/format/), the token schema.
- [Catppuccin](https://github.com/catppuccin/catppuccin), one schema, many ports.
- [Style Dictionary](https://github.com/amzn/style-dictionary), the emitter build the v0 approach deliberately defers.

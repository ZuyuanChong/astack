# astack

A customized fork of [gstack](https://github.com/garrytan/gstack) — Claude Code skills + headless browser tooling.

## Project structure

- `browse/` — headless browser CLI (Playwright-based)
- `skills/` (top-level dirs) — Claude Code slash commands
- `lib/` — shared utilities
- `scripts/` — build and codegen scripts
- `test/` — unit + eval tests

## Development

- Runtime: Bun (>= 1.0.0)
- Build: `bun run build`
- Test: `bun test`

## Conventions

- Skills are plain shell/JS files; each skill dir has a `SKILL.md` describing it.
- Do not commit `.env`, `dist/`, or `.astack/` directories.
- Keep skill files focused — one capability per skill.

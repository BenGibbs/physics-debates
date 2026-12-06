## Repo layout

This repo builds the Package. Only `package/` ships to the Debater's Vault; everything else is dev-only. `package/` has its own `CLAUDE.md` (the Debater's runtime rules) and a `Glossary/` folder of the Debater's Working Definitions. Neither is related to this repo's `CLAUDE.md` or `GLOSSARY.md`, which describe the system itself. See `docs/adr/0001`.

## Agent skills

### Issue tracker

Issues live as local markdown files under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

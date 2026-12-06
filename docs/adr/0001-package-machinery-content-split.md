# Package splits into Machinery and Content, and Machinery updates from GitHub

The Package is installed once, in person, on the Debater's Windows machine, but its skills will keep improving afterwards. To update it without ever touching the Debater's notes, every file in the Package is either **Machinery** (`CLAUDE.md`, `SETUP.md`, `.gitignore`, everything under `.claude/`), which is owned by the builder and replaced wholesale by `/update` from the `package/` folder of the GitHub repo, or **Content** (`Debater.md`, `Glossary/`, `Topics/`, `Sessions/`, `Imports/`), which is owned by the Debater and never written by `/update`. Only `package/` ships. This repo's own `CLAUDE.md`, `GLOSSARY.md` and `docs/` stay dev-only, so the system vocabulary never collides with the Debater's `Glossary/`.

## Consequences

- A new file in the Package has to be placed on one side of the line. Anything under `.claude/` is Machinery automatically.
- `Debater.md` ships as a blank template, but it is Content: `/update` never overwrites it, even when the template changes.
- Machinery lives in dot-folders where possible, so Obsidian hides it from the Debater.

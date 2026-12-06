---
name: update
description: Pull the latest skills and rules for this vault from GitHub.
disable-model-invocation: true
---

# Update the Machinery

Source repo: `https://github.com/BenGibbs/physics-debates.git`

**Machinery** is everything this skill replaces: `CLAUDE.md`, `SETUP.md`, `.gitignore`, `.claude/skills/`, `.claude/templates/` and `.claude/settings.json`. Every other path is the Debater's Content and is left exactly as it is, including `Debater.md` and `.claude/settings.local.json`.

1. If `git status --porcelain` lists anything, commit it first as `Before update`.
2. Clone the source into a temporary folder: `git clone --depth 1 https://github.com/BenGibbs/physics-debates.git "$TMP_DIR"`, where `TMP_DIR=$(mktemp -d)`.
3. Delete the local `.claude/skills/` and `.claude/templates/`, so that removed skills don't linger. Then copy each Machinery path from `"$TMP_DIR/package/"` into this folder.
4. Run `git diff --stat`. If nothing changed, say "Already up to date" and stop.
5. Commit as `Update: <short sha of the source>` (`git -C "$TMP_DIR" rev-parse --short HEAD`).
6. Read the source's recent commit messages (`git -C "$TMP_DIR" log -10 --oneline`), then delete `$TMP_DIR`. Tell the Debater in one or two plain sentences what changed, and ask them to start a new conversation so the new rules load.

Done when the commit exists and `git status --porcelain` is empty.

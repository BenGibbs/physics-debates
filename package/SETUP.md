# Setup (for the installer)

Do this in person on the Debater's Windows 11 machine. It takes about 30 minutes, plus the interview and the Import.

## 1. Prerequisites

- **Claude desktop app**, signed in to the Debater's account, with the Code tab available.
- **Git for Windows** (https://git-scm.com/download/win), installed with the defaults. Claude Code on Windows uses its Git Bash to run commands, and every save in this vault is a git commit.
- **Obsidian**, with a vault for the Debater.

## 2. Choose the location: not in OneDrive

Windows 11 often syncs `Documents\` and `Desktop\` to OneDrive. Git repositories inside OneDrive can be corrupted when OneDrive syncs git's half-written files. Put the vault somewhere OneDrive doesn't sync, e.g. `C:\Users\<name>\Vault\`. Check by right-clicking the folder in File Explorer: there should be no OneDrive cloud or tick icon.

## 3. Install the Package

1. Copy the contents of `package/` into a subfolder of the vault, e.g. `C:\Users\<name>\Vault\Physics Debates\`. Include the hidden `.claude/` folder and `.gitignore`.
2. Check that `REPO_URL` in `.claude/skills/update/SKILL.md` has been replaced with this repo's GitHub URL. Do this once in the source repo before copying, so every later update carries the URL with it. The repo must be public, or the Debater's machine must have read access to it.
3. In Git Bash, inside that folder:
   ```bash
   git init
   git config user.name "<Debater's name>"
   git config user.email "<Debater's email>"
   git add -A
   git commit -m "Install Physics Debates"
   ```
4. In the Claude desktop app, open the **Code** tab and choose the `Physics Debates` folder (not the vault root). That limits Claude's reach and the git history to the debates.

## 4. Write the Debater Profile together

In the Code tab, type `/debate`. Because `Debater.md` is empty, it interviews the Debater one question at a time: background, maths comfort, debate preferences and standing scepticisms. Answer together. When the interview's done, it carries on into choosing a first Topic. You can stop there or carry on.

## 5. Import the old Word documents

`/import` takes **Markdown or plain text only**. Convert each Word document first (pandoc works on any machine, so this can be done beforehand on Linux):

```bash
pandoc "chat.docx" -t gfm --wrap=none -o "Imports/chat.md"
```

What `/import` expects:
- One converted chat per file in `Imports/`. With no argument it processes them all, one at a time. Alternatively, paste text directly after `/import`.
- Text in roughly chat order. Speaker labels help but aren't required: it works out who said what and asks when unsure. The Debater's answers written between the chat turns are fine.
- A date, if the document has one, anywhere near the top. Otherwise the Session Log is marked `date: unknown`.
- The Debater present while it runs: it asks them to approve each Position and each Working Definition it finds.

Each processed file is moved to `Imports/done/`. Keep the original `.docx` files wherever you like; they don't belong in the vault.

## 6. Optional: online backup

There's no offsite backup by default. If the Debater agrees to use GitHub, create a **private** repo (under their account or yours), then:

```bash
git remote add origin <url>
git push -u origin main
```

Git Credential Manager (bundled with Git for Windows) will open a browser sign-in once. From then on, `/wrap` pushes automatically whenever a remote exists.

## Shipping updates later

1. Change files under `package/` in the source repo: Machinery only (`CLAUDE.md`, `SETUP.md`, `.gitignore`, `.claude/`).
2. Commit with a plain-English message; `/update` reads these out to the Debater.
3. Push to GitHub and tell the Debater to type `/update`.

## Day-to-day use (to explain to the Debater)

- `/debate <topic>` to start or continue a Topic.
- Argue as normal. Claude makes one point at a time; say "give me the full picture" to get everything at once.
- When you make an argument, a committee examines it before Claude answers, so replies take a while. Ask "what did the committee think?" to see its reasoning. Claude concedes only when an independent judge rules for you.
- `/wrap` (or "let's wrap up") at the end. Claude asks you to approve any change to your Position, then saves everything.
- Read and browse everything in Obsidian: `Topics/`, `Glossary/` and `Sessions/`.

---
name: import
description: Import old debate chats from Markdown or plain text into Topics, Session Logs and Working Definitions.
argument-hint: <file in Imports/, or paste the text>
disable-model-invocation: true
---

# Import old chats

Input: a `.md` or `.txt` file in `Imports/`, or text pasted into the chat. Word files must be converted to Markdown first (see `SETUP.md`). With no argument, process every file directly in `Imports/`, one at a time.

The source is usually a chat copied out of claude.ai, sometimes with the Debater's own answers written in between. Work out who said what from context. Where a passage could belong to either side, quote it and ask.

## For each source

1. **Read all of it** before proposing anything.
2. **Map to Topics.** List the Topics it covers, each matched to an existing Topic or marked as new, and confirm the list with the Debater.
3. **For each Topic, one at a time:**
   - Draft the Position from the Debater's **own words** in the source, quoted, and get approval (as `/wrap` does). For an existing Topic, show the current Position alongside the draft and ask which one stands.
   - Add counter-arguments Claude raised, open questions and concessions (recording who conceded) without asking.
   - Write a Session Log from `.claude/templates/session-log.md`. Use the chat's date if the source shows one; otherwise name it `Imported <source name>` and set `date: unknown`.
   - Propose a Position Summary and update `Topics/_index.md`.
4. **Working Definitions.** Offer each place where the Debater defined or clarified a term, one at a time, as in mid-Session capture.
5. **Archive.** Move the source file to `Imports/done/`.
6. **Save:** `git add -A` then `git commit -m "Import: <source name>"`.

Done when every Topic in the source has an approved Position and a Session Log, and the source is in `Imports/done/`.

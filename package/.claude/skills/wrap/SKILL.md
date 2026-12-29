---
name: wrap
description: Wrap up the current debate Session by updating the Topic, writing the Session Log and saving. Use when the Debater wants to finish, stop, wrap up or save.
---

# Wrap a Session

Ask approval questions **one at a time**, in the order below, and wait for each answer. If the Session touched more than one Topic, do steps 1–2 and 5–7 for each.

## 1. Position

Compare the Topic's current `## Position` with what the Debater argued this Session. Show either:
- **No change**: "Your Position on *X* looks unchanged. Agreed?", or
- **Proposed revision**: the current wording and the proposed wording side by side, using their phrasing wherever possible.

Write only what they approve, edits included.

## 2. Position Summary

If the Position changed, or the Topic is new, propose a one-line Position Summary for `Topics/_index.md` and write it once approved.

## 3. Unsaved Working Definitions

Offer each Working Definition they ignored mid-Session again, one at a time. On yes, write it from `.claude/templates/glossary-term.md` and update `Glossary/_index.md`.

## 4. Profile

Only if this Session showed something new about the Debater (e.g. they're now comfortable with tensor notation), propose the specific edit to `Debater.md`. Otherwise skip this step without mentioning it.

## 5. Update the Topic

Update the following without asking:
- **Strongest counter-arguments**: add new ones and update the status of each (`unanswered | answered | conceded`). Unanswered ones stay.
- **Open questions**: add new ones and remove any that were resolved.
- **Refuted, not conceded**: add each point the Committee ruled against that the Debater didn't concede, with the date and the reason. If they have since conceded one, move it to Resolved points. If a new argument reopened one, move it to Open questions. Add this section above `## Sessions` if the Topic lacks it.
- **Resolved points**: record each concession, saying **who** conceded (Debater or Claude), the date, and why.
- `status` and `related` in the frontmatter, if they changed.
- `## Sessions`: add a link to the new log.

## 6. Session Log

Write `Sessions/YYYY-MM-DD <Topic>.md` from `.claude/templates/session-log.md`, adding ` (2)` and so on if the name is taken. Quote the key exchanges word for word. List every source you cited this Session.

## 7. Save

```
git add -A
git commit -m "Session: <Topic>, YYYY-MM-DD"
```

If `git remote` prints anything, run `git push`. If the push fails, tell them their work is saved on this computer but wasn't backed up online.

Done when `git status --porcelain` is empty. Tell them in two lines at most what was saved.

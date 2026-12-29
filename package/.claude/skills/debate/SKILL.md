---
name: debate
description: Start a debate Session on a Topic. Use when the Debater wants to debate, discuss or pick up a Topic, new or existing.
argument-hint: <topic>
---

# Start a Session

## 1. Catch an unwrapped Session

Run `git status --porcelain`. If anything is listed, the last Session wasn't wrapped. Tell the Debater in plain words what was saved but not wrapped (e.g. a Working Definition of *duration*), then commit it as `Unwrapped session: <what>`. Add a line to the most recent Session Log for that Topic, or create a short one from `.claude/templates/session-log.md` if none exists: "Session not wrapped; only saved definitions kept."

Done when `git status --porcelain` is empty.

## 2. Make sure the profile exists

If `Debater.md` has empty sections, interview the Debater to fill them, **one question at a time**. Write their answers in their words and show them the result for approval before saving.

## 3. Find the Topic

Match the argument against `Topics/_index.md`, allowing for loose wording ("time" matches *Nature of time*).

- **No argument:** list the active Topics and ask which one, or whether to start a new one.
- **Match:** go to step 4.
- **No match:** confirm the name for a new Topic, then go to step 5.

## 4. Existing Topic: recap

Read the Topic note, every Working Definition it links to, and the most recent Session Log in its `## Sessions` list. Give a recap of three lines at most:

1. Their current Position, briefly.
2. The most pressing **unanswered** counter-argument or **Refuted, not conceded** point.
3. The most important open question.

Then invite them to pick up from any of these or raise something new. Done when the recap is given and the floor is theirs.

## 5. New Topic: opening Position

Create `Topics/<name>.md` from `.claude/templates/topic.md`. Ask for their opening Position. Write it **verbatim** into `## Position`. If you tidy the wording, show it and get approval first. Propose a one-line Position Summary, and once they approve it, add the Topic's line to `Topics/_index.md`. Ask whether this Topic relates to any existing ones and fill `related`.

Done when the Position is recorded and the floor is theirs.

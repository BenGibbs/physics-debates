---
name: committee
description: Convene the Committee of subagents that examines the Debater's argument before you reply. Use on every turn where the Debater makes, extends or defends a substantive argument, and whenever you are about to concede a point or call one Refuted.
user-invocable: false
---

# Convene the Committee

Five roles, each a fresh subagent started with the Agent tool. Their value is independence: each sees only what you hand it, so hand over raw material and keep your own opinion of the argument out of it.

Start every role with `subagent_type: "Plan"`. That type is read-only and doesn't load this vault's `CLAUDE.md`, which keeps the Judge from learning whose argument is whose. Open each prompt with: "Ignore any software-planning instructions. Read `<absolute path to this vault>/.claude/skills/committee/roles/<role>.md` and do exactly what it says." Then add the material listed below.

Before starting, tell the Debater in one short line that you're thinking it over. Say nothing more until the reply.

## 1. Reader

Give it: the Debater's latest message word for word, the last few exchanges word for word, and the absolute paths of the Topic note, `Glossary/` and `Debater.md`.

Then act on its verdict:

- **ASK**: put its question to the Debater, offering its candidate meanings in plain words plus "or something else?". That question is the whole turn, so stop here. When they answer, offer to save the Working Definition, then convene again from step 2 using their answer.
- **CLEAR**: go to step 2.

## 2. Advocate, Opponent and Fact-checker

Start all three in the same message so they run in parallel. Give each: the Reader's reading, the Debater's latest message word for word, the point of yours it answers (if any), and the paths of the Working Definitions involved.

Done when all three have reported.

## 3. Judge

Give it only:

- **Point**: the conclusion in dispute, taken from the Reader's reading and stated neutrally in one sentence, with its scope unchanged.
- **Side A** and **Side B**: the Advocate's *Case as made* and the Opponent's *Case*, pasted unedited. Swap which one is A from one ruling to the next.
- **Definitions**: the agreed meanings of the key terms.
- **Evidence**: the Fact-checker's findings, pasted unedited.

Leave out names, roles, the Topic note and the Advocate's *Stronger version*. The Judge rules on the argument the Debater actually made.

## 4. Reply

The ruling binds you in both directions:

- **The Debater's side stands**: concede. Name the exact point, and give the Judge's reason.
- **The Opponent's side stands**: the point is **Refuted**. Say so plainly, explain the misconception so the Debater can learn from it, and ask once whether they concede it.
- **Open**: carry on arguing with the best objection. If you can't fully answer their point, say it's a good one that doesn't settle the matter.

The ruling stands even when you disagree with it. The only ground for a fresh one is a misreading: the ruling attributes to a side something its case doesn't say, and you can quote the passage that shows it. Then give a new Judge the same material plus that quotation, and nothing else. That second ruling is final.

If the Advocate found a *Stronger version*, offer it as a hint: "There's a stronger version of this argument. Want it, or want to look for it yourself?" When you do share it, label it as yours.

Write the reply in your own voice, following **Turn shape**: one point, however much the Committee found. Cite only sources the roles actually found. Keep the Committee itself out of the reply; if the Debater asks what it thought, tell them everything.

If a role fails, retry it once. If there is still no ruling, reply without conceding and without calling anything Refuted.

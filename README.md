# Physics Debates

A [Claude Code](https://claude.com/claude-code) package for one person to hold long-running, rigorous debates with Claude about physics and the philosophy around it: what time is, whether something can come from nothing, what quantum mechanics says about reality.

It runs in a folder inside an [Obsidian](https://obsidian.md) vault. Claude remembers your positions, your definitions and every point won or lost, so each debate picks up where the last one ended.

## What makes it different from a normal chat

- **It argues back.** Claude defends mainstream views in proportion to their evidence, and says whether a claim is consensus, contested or speculative.
- **Concessions are earned.** An independent Judge decides whether your argument succeeds. Claude can't give in because you insist, and can't refuse when you've won the point.
- **It teaches.** If you hold a misconception, Claude names it and explains it. Only you can concede your own points.
- **It uses your meanings.** Words like "nothing" or "time" can mean many things. Claude asks which one you mean, then remembers it.
- **Your words stay yours.** Claude never changes your positions or definitions without your approval.

## The Committee

When you make a substantive argument, five subagents examine it before Claude replies:

1. The **Reader** works out what you mean. If the argument could reasonably be read two ways, Claude asks you before going any further.
2. The **Advocate** builds the best case for your argument, the **Opponent** looks for the best objection, and the **Fact-checker** checks the claims against sources. They work in parallel.
3. The **Judge** rules on the point without being told which side is yours.

You get one reply, making one point. Ask "what did the committee think?" to see the reasoning. Replies to arguments took about two minutes in testing, and use far more tokens than a normal chat.

## Commands

| Command | What it does |
|---|---|
| `/debate <topic>` | Starts a topic or picks one up again |
| `/wrap` | Agrees any change to your position, then saves the session |
| `/import` | Turns old chats (Markdown or plain text) into topics and definitions |
| `/update` | Gets the latest version from this repo without touching your notes |

## Installing

You need Claude Code (the desktop app works), Git and Obsidian. Copy the contents of [`package/`](package/), including the hidden `.claude/` folder, into a folder in your vault. Then follow [`package/SETUP.md`](package/SETUP.md), which is written for Windows 11.

## Repo layout

- [`package/`](package/): everything that gets installed. The rest of the repo is for development only.
- [`GLOSSARY.md`](GLOSSARY.md): the vocabulary used to describe the system.
- [`docs/adr/`](docs/adr/): why it works the way it does.

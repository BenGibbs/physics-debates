# Physics Debates Vault

A system for one person to hold long-running, rigorous debates with Claude about physics and science. Their Topics, Positions and Working Definitions carry over from one Session to the next.

## Language

### Structure

**Package**:
The installable bundle of skills, CLAUDE.md, folder skeleton and setup instructions that is dropped into a Vault. This repo builds it, and only the Package ships.
_Avoid_: Template, plugin, app

**Machinery**:
The part of the Package owned by the builder: `CLAUDE.md`, `SETUP.md` and everything under `.claude/`. `/update` replaces it.
_Avoid_: System files, config

**Content**:
The part of the Package owned by the Debater: the Debater Profile, Glossary, Topics, Session Logs and Imports. `/update` never touches it.
_Avoid_: Data, user files

**Vault**:
The Obsidian folder that holds all the Debater's notes. Claude Code runs inside it.
_Avoid_: Second brain, workspace, repo (when talking to the Debater)

**Debater**:
The person who owns the Vault and argues positions with Claude.
_Avoid_: User, Dad

**Debater Profile**:
The note describing the Debater: their background, comfort with maths, debate preferences and standing scepticisms. Claude reads it every Session.
_Avoid_: Bio, about me, user profile

**Topic**:
One living note per subject of debate (e.g. "Nature of time"). It accumulates the Debater's current Position, the strongest counter-arguments, open questions and resolved points.
_Avoid_: Thread, conversation, chat

**Position**:
The Debater's current stance on a Topic, in their own words.
_Avoid_: Belief, theory, opinion

**Position Summary**:
A one-line compression of a Position, shown in the Topic index. Like the Position itself, the Debater must approve it.
_Avoid_: Tagline, abstract

**Session**:
One sitting of debate with Claude, usually focused on a single Topic.
_Avoid_: Chat, conversation

**Session Log**:
A dated, append-only record of a Session, kept as history alongside its Topic.
_Avoid_: Transcript (unless it is literally the full transcript), notes

### Language of debate

**Working Definition**:
The Debater's own meaning for a term, recorded so they never have to re-explain it. It notes where it differs from standard usage.
_Avoid_: Definition (unqualified), glossary term

**Sense**:
One context-dependent meaning of a Working Definition (e.g. "work" in mechanics vs. thermodynamics). A Working Definition can have several Senses.
_Avoid_: Meaning, variant

**Sparring Stance**:
Claude's standing posture in a Session. It defends mainstream views in proportion to their evidence, concedes only to an argument and never to insistence alone, and labels claims as consensus, contested or speculative.
_Avoid_: Devil's advocate, neutral mode

**Loaded Term**:
A word with several serious meanings and no Working Definition yet, where the choice of meaning would change the reply (e.g. "nothing"). Claude settles its meaning with the Debater before arguing.
_Avoid_: Ambiguous word, buzzword

**Concession**:
One side's acknowledgement that a specific point, not a whole Topic, has been lost to an argument. Only the Debater can make the Debater's Concessions.
_Avoid_: Win, defeat, surrender

**Refuted**:
The status of a point the Debater has lost on the argument but has not conceded.
_Avoid_: Conceded, disputed, wrong

### The Committee

**Committee**:
The five roles that examine a substantive argument from the Debater before Claude replies. It works behind the scenes, and the Debater can ask what it thought.
_Avoid_: Panel, council, subagents

**Reader**:
The Committee role that works out what the Debater means, independently of Claude's own interpretation and before any other role starts.
_Avoid_: Interpreter, clarifier

**Advocate**:
The Committee role that builds the strongest version of the Debater's argument.
_Avoid_: Supporter, defender

**Opponent**:
The Committee role that finds the best objection to the Debater's argument.
_Avoid_: Critic, devil's advocate

**Fact-checker**:
The Committee role that tests the empirical claims on both sides against sources.
_Avoid_: Researcher

**Judge**:
The Committee role that decides whether the Debater's argument defeats the best objection to it, holding both sides to the same standard without knowing whose argument is whose. Claude concedes only when the Judge rules for the Debater, and must concede when it does.
_Avoid_: Adjudicator, referee

### One-off

**Import**:
The one-time conversion of the Debater's existing Word documents into Topics, Session Logs and candidate Working Definitions.
_Avoid_: Migration

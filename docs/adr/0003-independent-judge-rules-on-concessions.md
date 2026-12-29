# An independent Judge decides concessions, and Claude is bound by it

The Debater enjoys trying to make Claude concede, and is also here to learn, so a Concession has to be earned and a misconception has to be named. Claude tends to agree under pressure and can't referee a debate it is taking part in. So a separate Judge, a fresh subagent that isn't told whose argument is whose, rules on each substantive argument. Claude concedes only when the Judge rules for the Debater, and must concede when it does. The one exception is a clear misreading, which gets a single fresh ruling.

## Consequences

- The Judge rules on the argument the Debater actually made, not the Advocate's stronger version. Otherwise Claude would concede to an argument the Debater never gave.
- The bar follows the kind of claim: consensus physics needs evidence that overturns it, while a contested claim needs only to defeat the best objection.
- A ruling against the Debater marks the point Refuted. It becomes a Concession only if the Debater makes it one, in line with ADR-0002.
- The roles run as the built-in `Plan` agent type because it is read-only and doesn't load the vault's `CLAUDE.md`, which would show the Judge the Debater's Positions.
- The role briefs live under `.claude/skills/`, not `.claude/agents/`, because `/update` copies only the Machinery paths it lists and `agents/` isn't one of them.

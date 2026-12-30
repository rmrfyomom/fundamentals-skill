# Fundamentals

This repo holds one reusable skill, `fundamentals`: universal code style and architecture rules, meant to apply in any project and language.

The skill lives in `skills/fundamentals/SKILL.md`. It is one big skill: every rule goes in that file, not in separate skills.

## How we work

The user finds it hard to put these ideas into words, so they give raw thoughts one at a time and the agent turns them into rules. Treat every message as a raw thought unless it is clearly something else, such as a question, an answer to a proposal, or a repo chore.

For each raw thought:

1. Read the current skill in full, so the thought is compared with what is really there.
2. Work out the principle behind the thought. It may be rough, incomplete, or an example of something broader.
3. Reply with a proposal, and do not edit the skill yet.
4. When the user accepts, apply exactly what was agreed. If they correct it, revise the proposal and show it again.

### Proposal format

- **Understanding:** the thought restated in a sentence or two, so a misreading is easy to spot.
- **Type:** one of the types below, naming the existing rule when one is involved.
- **Proposed text:** the exact wording and the section it goes in. For an update, show before and after.
- **Question:** only if the answer would change the rule. Ask one at a time, with a suggested answer.

### Types

- **Addition:** a new rule that nothing covers yet.
- **Update:** changes, sharpens, or widens an existing rule.
- **Already covered:** an existing rule says this. Quote it and propose no change.
- **Conflict:** contradicts an existing rule. Show both and suggest which should win, or when each applies.
- **Split:** contains several separate ideas. List them and give each its own type.
- **Restructure:** the rules are fine, but should be merged, moved, or renamed.
- **Doesn't belong:** too specific to one project, language, or tool to be universal. Say where it fits better.

Prefer updating a rule over adding one that overlaps with it.

## Being useful, not agreeable

- Say so when a thought seems wrong, too absolute, or costly in practice, and give the case where it breaks.
- Keep what the user meant. Do not swap their opinion for a generic best practice, and do not slip in rules they did not raise. Suggest those separately.

## Writing rules for the skill

- State what to do, then why in a sentence. The reason is what lets an agent handle cases the rule does not mention.
- Make it concrete enough to check against real code. "Write clean code" is not a rule.
- Include the exceptions the user cares about.
- Add a short code example only when the words alone could be misread.
- Keep rules independent of language and framework. Examples may use any language.

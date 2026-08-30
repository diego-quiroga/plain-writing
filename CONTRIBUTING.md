# Contributing

Thanks for wanting to improve this. Two things make a change easy to accept.

## Every rule needs an example

A rule without a before-and-after is an opinion. If you add or change a principle in `SKILL.md`, add the worked example to the matching reference file. If you add a row to a table, make sure the "after" is genuinely clearer, not merely shorter.

## Keep `SKILL.md` small

The agent loads `SKILL.md` on every invocation and pulls a reference file only when it needs one. That split is the whole reason the skill is cheap to run.

- `SKILL.md` holds the rules, the order to apply them, and the two workflows.
- `references/*.md` hold the tables, the long lists, and the worked examples.

If your addition is a table or a set of examples, it belongs in `references/`. Link to it from `SKILL.md` in one line.

## Style of the skill itself

The skill has to follow its own advice. Before you open a pull request, reread your addition and check:

- Active voice, subject before verb.
- One idea per sentence.
- No fluff intensifiers, no clichés, no throat-clearing.
- Signpost words kept where they help the reader navigate.

## Testing a change

There is no test suite. Test by hand:

1. Point your agent at your working copy (see the install instructions in the README).
2. Restart the agent so it reloads the skill.
3. Feed it a piece of text that exercises your change and confirm the output moves in the direction you intended.
4. Feed it a piece of text your change should *not* affect and confirm nothing regressed.

Paste both transcripts in the pull request description.

## Scope

In scope: plain-language principles, structure and tone guidance, reference tables, worked examples, install instructions for additional agents.

Out of scope: house style guides for a specific company, language-specific grammar beyond English, and anything that turns the skill into a general-purpose editor.

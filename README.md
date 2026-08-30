# Plain Writing

An agent skill that writes and edits prose in plain language. It fixes structure first — main point on top, backstory cut, ask stated — then fixes the sentences: active voice, simple words, strong verbs, no fluff, correct grammar.

Works with any agent that supports the `SKILL.md` convention: GitHub Copilot CLI, Claude Code, and Claude Desktop.

## Why

Most writing advice stops at word choice. Word choice is the last 20%. A perfectly plain sentence in the wrong place still fails the reader, so this skill runs a structure pass before it touches a single sentence.

It also refuses the usual failure mode of "make it shorter." Concise means dense, not short. The skill never deletes a fact, a caveat, or a number to hit a length.

## Install

### GitHub Copilot CLI

```bash
git clone https://github.com/diego-quiroga/plain-writing.git ~/.copilot/skills/plain-writing
```

### Claude Code

```bash
git clone https://github.com/diego-quiroga/plain-writing.git ~/.claude/skills/plain-writing
```

Project-scoped instead of user-scoped:

```bash
git clone https://github.com/diego-quiroga/plain-writing.git .github/skills/plain-writing   # Copilot CLI
git clone https://github.com/diego-quiroga/plain-writing.git .claude/skills/plain-writing   # Claude Code
```

Restart the agent, or run `/skills` (Copilot CLI) to confirm `plain-writing` is listed.

## Use

The skill loads on its own when you ask for writing or editing help. No command to remember.

```
Rewrite this Slack message so my manager knows what I need.

Tighten this PRD — it's 900 words and nobody can find the ask.

Proofread this README and de-jargon it.

Draft a commit message for this diff.
```

It runs in one of two modes:

- **Draft mode** — you want new text. It writes it plain from the start.
- **Correct mode** — you paste existing text. It rewrites it and shows what changed.

Correct mode returns four things: the rewrite, a bullet list of what changed, any open questions it refused to guess at, and the word count before and after.

## Example

Before, 96 words, ask buried in the last clause:

> Hey! So last sprint we picked up the billing migration and I spent Monday and Tuesday going through the old Stripe webhooks, which turned out to be more tangled than we thought because there are three handlers that all write to the same table. I also looked at how the finance team reconciles this today, and talked to Priya about it on Wednesday. Anyway there's a risk we double-charge people during the cutover if we don't freeze writes, so I was thinking maybe we should decide something about that this week?

After, 54 words:

> **I need a decision by Thursday: can we freeze billing writes for the 30-minute cutover window?**
>
> Without a freeze, we risk double-charging customers during the migration.
>
> For context: three legacy Stripe webhook handlers all write to the same table, so a partial cutover is not safe. Priya confirmed finance can reconcile after a freeze.
>
> As a next step, reply with yes or no and I'll schedule the window.

More worked rewrites are in [`references/before-after.md`](references/before-after.md).

## What's in the box

| File | Contents |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill itself: two layers, five principles, both workflows |
| [`references/structure-and-tone.md`](references/structure-and-tone.md) | Main point above / context below, minimum viable backstory, signposting, robot voice, context calibration |
| [`references/word-substitutions.md`](references/word-substitutions.md) | Complex → simple word table, sentence length |
| [`references/fluff-and-redundancy.md`](references/fluff-and-redundancy.md) | Fluff, throat-clearing, clichés, redundancy tables |
| [`references/grammar-traps.md`](references/grammar-traps.md) | Agreement, prepositions, confused words, punctuation |
| [`references/before-after.md`](references/before-after.md) | Worked rewrite examples |

The agent reads `SKILL.md` up front and pulls a reference file only when it needs one, so the skill stays cheap in context.

## What it will not do

- Invent facts, numbers, names, commitments, or opinions that are not in your source.
- Strip technical precision to reach a simpler word.
- Guess at an ambiguous passage. It flags the ambiguity and asks.
- Pad a rewrite to look like it did work. If the best edit is a deletion, it deletes.
- Touch a passage that is already plain.

## Credits

The structure and tone layer draws on [Wes Kao's newsletter](https://newsletter.weskao.com/) on executive communication — being concise, signposting, minimum viable backstory, the robot voice method, and calibrating context. Individual essays are linked at the bottom of `references/structure-and-tone.md`.

The sentence-level principles follow the standard plain-language canon: active voice, simple words, strong verbs, delete what adds no meaning, fix the mechanics.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

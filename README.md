# STE Writing

Use `ste-writing` to review or rewrite technical English with ASD-STE100 writing principles. It keeps warnings, conditions, units, and labels intact. If a rewrite could change the meaning, the skill asks for clarification.

## Install in Pi

From your project directory, run these commands with a GitHub CLI account that can read this private repository:

```sh
mkdir -p .agents/skills
gh repo clone tuna1207/ste-writing .agents/skills/ste-writing
```

Run `/reload` in Pi. To use the writing rules in every reply, add the [Writing section](AGENTS.md#writing) to your project's `AGENTS.md`.

## Review or convert text

| Request | Result |
| --- | --- |
| **Review** | Quotes each problem, explains it, and gives a correction. |
| **Convert** | Returns only the rewritten text. |
| **Review and convert** | Gives the review, then the complete rewrite. |

For example, enter this request in Pi:

```text
/skill:ste-writing Convert: The switch must be turned to OFF before the cover is removed.
```

Example result: **Turn the switch to OFF before you remove the cover.**

## Word approval

This repository does not include the official ASD-STE100 dictionary. If you require approved words only, supply the dictionary. Without it, the skill can help you write clearly, but it cannot verify word approval. A project glossary does not replace the dictionary.

See the [skill instructions](SKILL.md) and [test cases](evals/evals.json) for more examples and expected results.

# STE Writing

Use `ste-writing` to review or rewrite technical English with ASD-STE100 writing principles. It keeps warnings, conditions, units, and labels intact. If a rewrite could change the meaning, the skill asks for clarification.

## Install

From your project directory, run:

```sh
npx skills add tuna1207/ste-writing
```

To install the skill for your user account across projects, add `-g` to the command.

Optional: If your agent reads `AGENTS.md`, copy the [Writing section](AGENTS.md#writing) into your project's `AGENTS.md`. This applies the writing rules to every reply.

## Review or convert text

| Request | Result |
| --- | --- |
| **Review** | Quotes each problem, explains it, and gives a correction. |
| **Convert** | Returns only the rewritten text. |
| **Review and convert** | Gives the review, then the complete rewrite. |

Example request: **Use ste-writing to convert this instruction: The switch must be turned to OFF before the cover is removed.**

Example result: **Turn the switch to OFF before you remove the cover.**

## Word approval

This repository does not include the official ASD-STE100 dictionary. If you require approved words only, supply the dictionary. Without it, the skill can help you write clearly, but it cannot verify word approval. A project glossary does not replace the dictionary.

See the [skill instructions](SKILL.md) and [test cases](evals/evals.json) for more examples and expected results.

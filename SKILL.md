---
name: ste-writing
description: Review or convert English technical text using ASD-STE100 Simplified Technical English writing rules. Use for STE reviews, rewrites, and requests to convert instructions, warnings, or technical explanations to Simplified Technical English.
---

Use the supplied text as the source. If the user did not supply text or a file path, ask for it. Return text in chat unless the user asks you to edit a file.

If the user requires only approved words or verified compliance, check for the official dictionary before you rewrite. If it is unavailable, ask for it. Offer an unchecked plain-English rewrite as an alternative, but wait for the user to choose. A glossary alone is not enough.

- **Convert, rewrite, or simplify:** Return only the rewritten text. Keep text that needs no change.
- **Review or check:** Quote each problem, explain it briefly, and give a correction. If you find no problem, say so. Report whether you checked word approval.
- **Review and convert:** Give the review first. Then give a complete rewrite that the user can copy.

Use direct commands for instructions. Use active voice when the source identifies the person or thing that acts. Keep instructions to 20 words or fewer. Split long instructions at action boundaries. Use short sentences and short paragraphs in explanations, too. Start a new paragraph when the topic changes. Use one term for each idea, but do not merge names for different parts.

Before returning a rewrite, compare it with the source. Keep warnings, action order, conditions, exceptions, negatives, uncertainty, numbers, units, and literal labels. Keep code and commands exact. Keep each condition with every action it limits. If the source is ambiguous and a rewrite requires a guess, ask one question instead.

Use the official dictionary to check a word, its meaning, and its part of speech when the user supplies it. Use a project glossary only for the terms it covers. Without a reference, do not label words approved or claim ASD-STE100 compliance. A short sentence alone does not prove compliance.

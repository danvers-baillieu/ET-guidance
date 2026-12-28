# Employment Tribunal AI Guidance (England and Wales)

An unofficial skill for Claude. It makes Claude follow the judiciary's guidance on using AI in Employment Tribunal proceedings in England and Wales whenever someone asks for help with a tribunal case.

This is not an official publication. The judiciary did not write, review or endorse it. It is not legal advice.

## What it is based on

Two documents published by the Courts and Tribunals Judiciary in December 2026:

1. [Presidential Guidance: The Use of Artificial Intelligence in proceedings before the Employment Tribunals (England and Wales)](https://www.judiciary.uk/wp-content/uploads/2026/12/Presidential-Guidance-The-Use-of-Artificial-Intelligence.pdf), in effect from 21 December 2026.
2. The judiciary's [page of prompts](https://www.judiciary.uk/guidance-and-resources/artificial-intelligence/) for people using AI tools in tribunal proceedings.

The judiciary's page gives people a standing instruction and a set of prompts to paste into an AI tool. This skill gives Claude the same rules up front, so they apply without the user having to paste anything. Read the originals: they govern, and the guidance expects parties to read them.

## What it does

With the skill turned on, Claude:

1. Applies the law of England and Wales only, links the official page for every statement of law, and does not cite a case it has not opened.
2. Does not state time limits from memory, and sends the user to Acas to check them.
3. Gives a balanced view of the case, including its weaknesses, without reassurance the facts do not support.
4. Asks for names and locations to be replaced with labels, and stops if confidential documents or other people's personal information are pasted in.
5. Arranges a witness statement from the witness's own sentences without rewording them.
6. Keeps drafts inside the default length limits in Appendix B of the Presidential Guidance.
7. Runs through the pre-sending checklist in Appendix C before a document goes to the tribunal.
8. Ends each answer with a reminder that AI can make mistakes and cannot give legal advice.

It covers the Employment Tribunals in England and Wales only. It does not cover Scotland, Northern Ireland or any other court or tribunal.

## Install

**Claude (web or desktop app).** Download `skills/employment-tribunal-ai-guidance/SKILL.md` from this repository and add it under Plugins > Add > Upload plugin. Or add this repository as a marketplace under Plugins > Add > Add marketplace.

**Claude Code.**

```
claude plugin marketplace add danvers-baillieu/ET-guidance
claude plugin install employment-tribunal-ai-guidance@et-ai-guidance
```

Then ask Claude for help with an Employment Tribunal claim or response in the usual way.

## Data

The skill is a single text file of instructions. It sends no data anywhere and connects to no service. It tells Claude to open the two judiciary pages above, when Claude has web access, to check for changes.

Anything typed into Claude is handled under the terms of the Claude account being used. The guidance says to treat whatever is put into a public AI tool as published.

## Accuracy

The text was drafted by Claude, an AI model made by Anthropic, from the two publications, and was last checked against them on 28 December 2026. It restates them in different words and may contain errors. The judiciary says its prompts may be revised, so the live pages may have moved on. Where this skill and the originals differ, the originals are right.

To report an error, open an issue on this repository and cite the paragraph of the guidance.

## Source and licence

Based on "Presidential Guidance: The Use of Artificial Intelligence in proceedings before the Employment Tribunals (England and Wales)" and the "Artificial Intelligence" guidance page published by the Courts and Tribunals Judiciary at judiciary.uk. Crown copyright. Contains public sector information licensed under the [Open Government Licence](https://www.judiciary.uk/copyright/).

To the extent this repository adds anything of its own to that material, it is dedicated to the public domain under [CC0 1.0](LICENSE). No credit is needed for the repository itself. Anyone reusing the text should keep the Crown copyright and Open Government Licence acknowledgement above, because the underlying guidance is the judiciary's. The Royal Arms and judiciary logos are not covered by the Open Government Licence and are not used here.

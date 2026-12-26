# HotSeat

Put your project in the hot seat. HotSeat turns your coding agent into a tough but fair interviewer who has read your code and grills you on it.

## Install

Open a terminal in the project you want to be interviewed on, then run:

```
npx skills add AkshatVerma087/HotSeat
```

To make it available in all your projects, add `-g` to the end.

## Use

Open your coding agent in that project and run these in order:

| Command | What it does |
|---|---|
| `/analyse` | Studies your project and checks whether the code backs up your README claims |
| `/start` | Asks your level and focus area, then grills you one question at a time until the project is covered |
| `/report` | Scores your answers with proof, improves your weakest ones and gives you a practice plan |

During the interview you can say `hint`, `repeat`, `skip` or `end`.

HotSeat follows the open Agent Skills format, so it installs for Claude Code, Cursor, Codex and other agents that support skills. In Codex, type `$` instead of `/`.

## What it asks about

Architecture, technology choices, data design, security, testing, challenges, your own role and "what if" changes. Every question is based on your real code.

## What it does not do

- It does not edit your code, run your project or open `.env` files. It only writes notes to a `.interview` folder, which git ignores.
- It is for practice, not for screening real candidates.

## Examples

- [Sample analysis](examples/analysis-proshop.md)
- [Sample report](examples/report-proshop.md)

## Status

This is an early version. If a question feels generic or wrong, please open an issue.

## License

HotSeat is open source under the [MIT License](LICENSE). Contributions are welcome.

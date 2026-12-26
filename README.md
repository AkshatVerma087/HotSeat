# HotSeat

Put your project in the hot seat. HotSeat turns your coding agent into a tough but fair interviewer who has read your code and grills you on it.

## Install

You need [Node.js](https://nodejs.org) 22.20 or newer. Open a terminal in the project you want to be interviewed on, then run:

```
npx skills add AkshatVerma087/HotSeat
```

It asks which coding agents to install for. To cover most agents without questions, use:

```
npx skills add AkshatVerma087/HotSeat --all
```

A few agents keep skills in their own folder and may be skipped by `--all`. Name yours instead, for example `-a trae` or `-a continue`.

Add `-g` to any of these commands to use HotSeat in all your projects. To get a newer version later, run the same command again.

## Use

Open your coding agent in that project and run these in order:

| Command | What it does |
|---|---|
| `/analyse` | Studies your project and checks whether the code backs up your README claims |
| `/start` | Asks your level and focus area, then grills you one question at a time until the project is covered |
| `/report` | Scores your answers with proof, improves your weakest ones and gives you a practice plan |

During the interview you can say `hint`, `repeat`, `skip` or `end`.

## Works with your agent

HotSeat follows the open [Agent Skills](https://agentskills.io) format. The installer supports more than 70 agents, and they start skills in slightly different ways:

| Agent | Type this |
|---|---|
| Claude Code, Cursor, GitHub Copilot in VS Code | `/analyse` |
| Codex | `$analyse` |
| OpenCode | `@analyse` |
| Gemini CLI | "HotSeat analyse", then approve the skill when asked |
| Windsurf, Cline, Roo Code, Kiro, Junie, Goose, Amp, Zed and others | Try `/analyse`. If nothing happens, say "HotSeat analyse" |

`start` and `report` work the same way.

If your agent has no skill support but can read your files, paste in the text of [analyse](skills/analyse/SKILL.md), then [start](skills/start/SKILL.md) with its [question guide](skills/start/references/questions.md), then [report](skills/report/SKILL.md).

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

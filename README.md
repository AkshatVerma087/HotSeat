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

Open your coding agent in that project and run the first three in order:

| Command | What it does |
|---|---|
| `/hotseat-analyse` | Studies your project and checks whether the code backs up your README claims |
| `/hotseat-start` | Asks your level, role, company type and focus area, then grills you one question at a time until the project is covered |
| `/hotseat-report` | Scores your answers with proof, improves your weakest ones and gives you a practice plan |

Then use these whenever you want:

| Command | What it does |
|---|---|
| `/hotseat-retry` | Asks again about only the topics you scored 3 or less on, from a new angle |
| `/hotseat-live` | The "change it live" round: you get a new requirement and say which files you would change and why |
| `/hotseat-resume` | Checks your resume bullets against the code and rewrites the ones that would not hold up |

During an interview you can say `hint`, `repeat`, `skip` or `end`.

### Interview styles

`/hotseat-start` asks which kind of company you are preparing for and changes how it interviews you:

- **Service company:** clear explanation, basics tied to your code, and your own part in the project
- **Product company:** deep follow-ups on design, trade-offs, failure cases and growth
- **Startup:** ownership, practical choices and what you would ship next
- **Not sure:** a mix of all three

## Works with your agent

HotSeat follows the open [Agent Skills](https://agentskills.io) format. The installer supports more than 70 agents, and they start skills in slightly different ways:

| Agent | Type this |
|---|---|
| Claude Code, Cursor, GitHub Copilot in VS Code | `/hotseat-start` |
| Codex | `$hotseat-start` |
| OpenCode | `@hotseat-start` |
| Gemini CLI | "use hotseat-start", then approve the skill when asked |
| Windsurf, Cline, Roo Code, Kiro, Junie, Goose, Amp, Zed and others | Try `/hotseat-start`. If nothing happens, say "use hotseat-start" |

The other commands work the same way.

If your agent has no skill support but can read your files, paste in the text of a command's `SKILL.md` from the [skills](skills) folder. For `/hotseat-start`, also paste its two files from `references`.

## What it asks about

Architecture, technology choices, data design, security, testing, challenges, your own role and "what if" changes. Every question is based on your real code.

## Your notes stay with you

HotSeat saves its notes in a `.interview` folder inside your project:

| File | Made by |
|---|---|
| `analysis.md` | `/hotseat-analyse` |
| `session-<date>.md` | `/hotseat-start` and `/hotseat-retry` |
| `report-<date>.md` | `/hotseat-report` |
| `live-<date>.md` | `/hotseat-live` |
| `resume-check.md` | `/hotseat-resume` |

The folder tells git to ignore it, so your notes are not committed. Delete it at any time to start fresh.

## What it does not do

- It does not edit your code, run your project or open `.env` files.
- It is for practice, not for screening real candidates.

## Examples

- [Sample analysis](examples/analysis-proshop.md)
- [Sample report](examples/report-proshop.md)
- [Sample "change it live" round](examples/live-proshop.md)
- [Sample resume check](examples/resume-proshop.md)

## Status

This is an early version. If a question feels generic or wrong, please open an issue.

## Contribute

Each command is one folder in `skills` with a `SKILL.md` file of plain-English steps, so you do not need to write code to improve one. The most useful contribution is a real mistake: open an issue with the question or score that was wrong and what you expected.

## License

HotSeat is open source under the [MIT License](LICENSE).

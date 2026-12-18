# agent-folders

**A folder layout for Claude Code agents that each work on several projects.** Each agent keeps one home with its craft. Each project keeps its own notes, which load only when the agent works on that project.

The rule underneath it: **the folder a session starts in decides what it loads.** Folders and `.gitignore` alone do not keep projects apart.

## Start here

| If you want to… | Read |
|---|---|
| See what it is for | [Use cases](Use-Cases) |
| Understand why one session per project | [What loads, and when](What-Loads) |
| Decide where a note, rule or skill goes | [Where knowledge goes](Where-Knowledge-Goes) |
| Start work on one project | [Project sessions](Project-Sessions) |
| Move an existing agent | [moving.md](https://github.com/dos2ai/agent-folders/blob/main/moving.md) |
| Check what was tested | [TEST-RESULTS.md](https://github.com/dos2ai/agent-folders/blob/main/TEST-RESULTS.md) |
| Get quick answers | [FAQ](FAQ) |

## Install in one minute

```
git clone https://github.com/dos2ai/agent-folders ~/.claude/skills/agent-folders
~/.claude/skills/agent-folders/project-session --test
~/.claude/skills/agent-folders/load-check --test
```

Then ask an agent to reorganize its folder with the `agent-folders` skill, and run `load-check` on its home and each project afterwards.

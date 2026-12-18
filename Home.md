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
| Start a new agent from the template | [The template](The-Template) |
| Move an existing agent | [moving.md](https://github.com/dos2ai/agent-folders/blob/main/skills/reorg/moving.md) |
| Check what was tested | [TEST-RESULTS.md](https://github.com/dos2ai/agent-folders/blob/ma## Install in one minute

```
git clone https://github.com/dos2ai/agent-folders ~/src/agent-folders
ln -s ~/src/agent-folders/skills/reorg ~/.claude/skills/reorg
~/src/agent-folders/skills/reorg/project-session --test
~/src/agent-folders/skills/reorg/load-check --test
```

Start a new agent by copying `agent/` ([how](The-Template)). For an existing agent, ask it to reorganize its folder with the `reorg` skill, then run `load-check` on its home and each project.

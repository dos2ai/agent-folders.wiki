# Project sessions

```
project-session ~/agents/rex shop-kit
```

It starts in `projects/shop-kit/repos/<repo>/` when there is one repo (or one named like the project), otherwise in `projects/shop-kit/`, and passes:

- `--add-dir ~/agents/rex`, so rex's core skills load. The skills search stops at the repo's top folder.
- `--settings '{"autoMemoryDirectory": ...}'`, pointing at rex's memory, so corrections follow rex.
- A first prompt: read the project's `STATE.md`, say what is open, then wait. It comes before `--add-dir`, because that flag takes a list and would swallow it.
- `MAIL_USER=$AGENT_NAME` when you export `AGENT_NAME`, for team-mail or any tool that picks identity by folder.

`-n` prints the command without running it. With no project it starts a plain home session.

## Habits
- One project per session. A new project means a new session.
- From home, look into a project through a subagent, so what it reads stays out of the main conversation.
- At the end, update the project's `STATE.md`. A general lesson goes to the agent's CLAUDE.md or a playbook.
- The first interactive start in a new repo asks once for trust. Until it is accepted, that repo's `permissions.allow` is ignored.

## This is context isolation, not a wall
`--add-dir` lets a project session read the agent's other projects. A hard wall needs deny rules or a sandbox.

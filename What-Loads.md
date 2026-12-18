# What loads, and when

Tested on Claude Code 2.1.351 and 2.1.352 with an `InstructionsLoaded` hook. `load-check` runs the same test on your folders.

| | Session in the agent's home | Session in a project's repo |
|---|---|---|
| CLAUDE.md files in the start folder and its parents | at start | at start, including the agent's and the project's |
| A project's CLAUDE.md | once a file in that project is opened, then for the rest of the session | at start |
| Another project's CLAUDE.md | once a file there is opened: projects pile up | no |
| The agent's skills | yes | only with `--add-dir <agent home>` |
| The product's skills | once a file there is opened | yes, and a same-named one hides the agent's |
| The agent's `.claude/settings.json` | yes | no: settings apply only from the start folder |
| Memory | the agent's | the repo's own, unless `autoMemoryDirectory` points at the agent's |
| `@../../file` import | | skipped until outside imports are approved for that folder |

## Three things that surprise people
- **`.gitignore` is not isolation.** It keeps product files out of the agent's commits and searches. It does not stop a project's CLAUDE.md from loading once a file there is opened.
- **`/cd` doesn't help.** Changing folder keeps the whole conversation, old project included. Start a new session.
- **Settings don't inherit.** An `env` value set in the agent's settings was present in a home session and missing in a nested repo session.

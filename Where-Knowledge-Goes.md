# Where knowledge goes

Ask these in order.

1. **True on a different project too?** The agent's. Otherwise the project's.
2. **Must it hold every time?** That level's CLAUDE.md, in one or two lines.
3. **Steps Claude should pick up by itself?** A skill. **Background for a kind of job?** A playbook in `playbooks/`.
4. **Would anyone else on the product need it?** The product repo: its CLAUDE.md, `DESIGN.md` or `docs/`. Otherwise the agent's notes in `projects/<name>/`.
5. **A limit, a "never" or a correction from the human?** The agent's CLAUDE.md, word for word, even when it is about one project.

## Why rule 5 matters
When three agents were reorganized, an independent review found eleven limits that had moved into status files and a project CLAUDE.md. Those files load only in that project's sessions, and a status file gets trimmed. Auto mode's safety check reads only the CLAUDE.md files loaded at start. A limit is copied to the agent's CLAUDE.md, with its source named, and the project copy can stay.

## What goes in each project file
| File | Holds | Doesn't hold |
|---|---|---|
| `projects/<name>/CLAUDE.md` | what it is, the owner, the repo, the design doc, limits, "read STATE.md first" | what is open now |
| `STATE.md` | what is open now, who it waits on | finished work (remove it) |
| `DECISIONS.md` | decisions in force, dated, with why and how to apply | history (git keeps it) |
| product `CLAUDE.md` | how to build, test and ship | the agent's plans |

## Memory
Each agent has one memory, shared by its project sessions. Keep it to how the human wants the agent to work, plus limits and corrections. Project facts go to that project's `DECISIONS.md`.

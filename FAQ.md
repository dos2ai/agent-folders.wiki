# FAQ

**Why not one agent per project?** Copies drift. Two agents on one setup had four of five shared skills differ within eight weeks. One agent with project sessions keeps one set of skills, one memory and one CLAUDE.md.

**Why are the notes outside the product repo?** A product can ship to customers. `projects/<name>/STATE.md` sits beside `repos/`, out of the product's history, and its CLAUDE.md still loads because it is a parent folder of the repo.

**Can I `@`-import the project file from the agent's CLAUDE.md?** No. An import loads in every session, which is what this layout avoids.

**My project CLAUDE.md imports `@../../architecture.md` and it doesn't load.** Outside imports are skipped until they are approved for that folder. A link inside the folder is skipped too; only a real copy inside loads without approval.

**The agent's skills are missing in the product repo.** Start with `project-session`, or add `--add-dir <agent home>` yourself.

**Does `load-check` change anything?** No. It runs one short Haiku session with no tools and no saved session, from the folder you name, and prints what loaded. Run it only on folders you trust: their project hooks run during the check.

**Can I move an agent's folder?** Yes, with a link at the old path. Memory, trust, worktrees, sandbox rules and scripts that compare real paths still need fixing: [moving.md](https://github.com/dos2ai/agent-folders/blob/main/skills/reorg/moving.md) lists each one.

**Does it need anything installed?** Claude Code, bash and Python 3 with its standard library. Run `project-session --test` and `load-check --test`.

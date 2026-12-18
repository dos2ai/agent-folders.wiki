# The template

[`agent/`](https://github.com/dos2ai/agent-folders/tree/main/agent) in the repo is a complete agent folder. Every folder holds a README.md that says, in plain language, what goes in it and how to organize it. README files never load into Claude's context, so they cost nothing; only CLAUDE.md files load.

## Start a new agent

```
cp -R ~/src/agent-folders/agent ~/agents/rex
cd ~/agents/rex && git init
```

1. Fill in `CLAUDE.md`: who the agent is, the rules that always hold, where knowledge lives.
2. Rename `projects/example-project/` to the first project, fill in its `CLAUDE.md`, and clone the product into its `repos/`. A project with no repo: delete `repos/`.
3. Delete the folders the agent doesn't need yet: `brand/`, `library/`, `templates/`. Each README says when a folder is worth having.
4. Run `load-check ~/agents/rex` and `load-check ~/agents/rex/projects/<project>`. The home should load only the agent's CLAUDE.md; the project should add only its own.

## What is in it

```
agent/
├─ README.md  CLAUDE.md  HANDOFF.md  .gitignore
├─ .claude/   README.md, skills/, agents/, rules/
├─ playbooks/ README.md, ref/
├─ ops/       README.md, STATE.md
├─ references/  tools/  templates/  library/  brand/  scratch/
└─ projects/
   └─ example-project/
      ├─ README.md  CLAUDE.md  STATE.md  DECISIONS.md
      ├─ references/  assets/  tools/
      └─ repos/   the product repos, kept out of the agent's git
```

`.claude/agents/` and `.claude/rules/` hold only a `.gitkeep`. Claude Code reads every `.md` file in those folders as a helper or a rule, so their README is `.claude/README.md` instead.

The `.gitignore` keeps `scratch/` and `projects/*/repos/` out of the agent's repo but keeps their README files, so a fresh clone still explains them.

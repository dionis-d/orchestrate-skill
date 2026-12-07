---
name: setup-wf
description: Use on request to configure a project so its agents use wf for repository changes.
disable-model-invocation: true
---

# Set up wf for a project

1. Make sure that the project agent can load the `wf` skill. If the skill is missing, tell the user to install it and run setup again.
2. Read the project instructions at the repository root. Look for `AGENTS.md` and `CLAUDE.md`. Read the instruction files they include.
3. Find the instruction file that the project agents read. If the agents share a file, edit that file once. If they use separate files, add the rule to each applicable file. If there is no file, create `CLAUDE.md` for a Claude-only project or `AGENTS.md` for other projects.
4. Look for a rule about `wf`. Keep an equivalent rule. If two rules give different instructions for the same task, ask the user which rule to use.
5. Add the missing rule under the existing heading for agent skills. If necessary, add the heading. Keep other project instructions and local edits.

```markdown
## Agent skills

When the user asks for a repository change or a pull request, use the `wf` skill through delivery.
Follow the project instructions and the user's approved scope.
```

Read the resulting instructions as the project agent would read them. Make sure that each applicable agent receives the rule once. Tell the user which files contain the rule.

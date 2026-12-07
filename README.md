# Superpowers

A practical software-development workflow for coding agents. It combines reusable skills and clear operating instructions to help agents plan, implement, test, debug, and review software changes.

## Installation

Install the plugin for the coding environment you use. Each environment has its own installation method.

### Claude Code

```text
/plugin marketplace add daryajj01-hgd/superpowers-engineering
/plugin install superpowers@superpowers-engineering
```

### Antigravity

```bash
agy plugin install https://github.com/daryajj01-hgd/superpowers-engineering
```

### Gemini CLI

```bash
gemini extensions install https://github.com/daryajj01-hgd/superpowers-engineering
```

### Kimi Code

```text
/plugins install https://github.com/daryajj01-hgd/superpowers-engineering
```

### OpenCode

Follow the setup instructions in `.opencode/INSTALL.md`.

### Pi

```bash
pi install git:github.com/daryajj01-hgd/superpowers-engineering
```

### Hermes Agent

```bash
hermes plugins install daryajj01-hgd/superpowers-engineering --enable
```

### Devin CLI

```bash
devin plugins install daryajj01-hgd/superpowers-engineering
```

## Core workflow

1. **Brainstorming** — clarify the goal and agree on a design before implementation.
2. **Planning** — create a detailed, verifiable implementation plan.
3. **Isolated development** — use a dedicated worktree when appropriate.
4. **Test-driven development** — write a failing test, implement the smallest fix, and verify it.
5. **Review** — inspect changes for correctness and quality.
6. **Completion** — run final checks and close out the development branch.

## Included skills

- Brainstorming and implementation planning
- Subagent-driven development and parallel agents
- Test-driven development
- Systematic debugging
- Code review and review-response workflows
- Git worktree management
- Verification before completion
- Skill authoring and workflow diagnostics

## Updating

Use the update command supported by your coding environment, or reinstall the plugin from this repository.

## License

MIT. See [LICENSE](LICENSE).

# Cleanest Code

<p align="center">
  <img src="assets/cleanest-code-lockup.svg" alt="Cleanest Code" width="520" />
</p>

**A control layer for dependable AI-assisted software delivery.**

Cleanest Code helps coding agents move from an open-ended request to a result that can be inspected, trusted, and handed over. It brings structure to the decisions surrounding code: understanding the real objective, choosing a sound approach, keeping work contained, checking behavior, and making the outcome clear.

Rather than prescribing one rigid way to work, Cleanest Code equips an agent with reusable engineering capabilities it can apply at the right moment. The result is a more deliberate development experience, with fewer unexplained changes and stronger evidence behind completed work.

## Brand identity

See [BRAND.md](BRAND.md) for the visual identity, color palette, typography, and logo usage guidelines.

## What it brings to a project

- **Clearer decisions** — turn loosely defined requests into shared context, explicit constraints, and actionable direction.
- **Controlled execution** — break complex work into manageable pieces and isolate changes when that improves safety.
- **Behavior you can check** — use tests and focused verification to establish whether a change does what it is meant to do.
- **Diagnosis over guesswork** — trace failures to their causes and make corrections that address the underlying problem.
- **Useful collaboration** — coordinate parallel work and specialist agents without losing sight of the overall result.
- **A reviewable handoff** — inspect changes, address feedback, and report what was actually verified.

## Built for real development environments

Cleanest Code provides reusable skills, agent instructions, and environment-specific integration metadata. Use it with the coding environment already part of your workflow.

## Installation

Install the plugin for the coding environment you use. Each environment has its own installation method.

### Claude Code

```text
/plugin marketplace add daryajj01-hgd/Cleanest-Code
/plugin install cleanest-code@cleanest-code
```

### Codex

Add this repository as a plugin marketplace in Codex. The marketplace manifest is `.agents/plugins/marketplace.json`; the Codex-specific plugin metadata is in `.codex-plugin/plugin.json`.

### Cursor

Install Cleanest Code from Cursor's plugin management interface using this repository. The Cursor plugin manifest is `.cursor-plugin/plugin.json`.

### Antigravity

```bash
agy plugin install https://github.com/daryajj01-hgd/Cleanest-Code
```

### Gemini CLI

```bash
gemini extensions install https://github.com/daryajj01-hgd/Cleanest-Code
```

### Kimi Code

```text
/plugins install https://github.com/daryajj01-hgd/Cleanest-Code
```

### OpenCode

Follow the setup instructions in `.opencode/INSTALL.md`.

### Pi

```bash
pi install git:github.com/daryajj01-hgd/Cleanest-Code
```

### Hermes Agent

```bash
hermes plugins install daryajj01-hgd/Cleanest-Code --enable
```

### Devin CLI

```bash
devin plugins install daryajj01-hgd/Cleanest-Code
```

## Designed around the full delivery cycle

**Understand** the request and its boundaries. **Choose** an approach that fits the codebase. **Execute** in focused, manageable changes. **Check** the behavior with relevant tests and tools. **Inspect** the final diff. **Communicate** the result, including any checks that could not be completed.

These are capabilities an agent can draw on as the task requires—not a one-size-fits-all script that every change must follow.

## Included capabilities

- Request exploration and technical design
- Implementation planning and task decomposition
- Subagent coordination and parallel execution
- Git worktree and isolated change management
- Test-driven development and targeted verification
- Root-cause debugging
- Code review and review-response workflows
- Skill authoring and workflow diagnostics

## Updating

Use the update command supported by your coding environment, or reinstall from this repository.

## Notice

See [NOTICE](NOTICE) for distribution and license information.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for the applicable copyright notice and license terms.

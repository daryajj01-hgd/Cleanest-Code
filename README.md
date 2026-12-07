# Cleanest Code

<p align="center">
  <img src="assets/cleanest-code-lockup.svg" alt="Cleanest Code" width="520" />
</p>


Cleanest Code is an engineering workflow toolkit for coding agents. It turns ideas into reliable software through deliberate planning, test-driven development, systematic debugging, collaboration, and review.

Bring a consistent engineering process to the coding environment you already use, with reusable skills and clear operating instructions across multiple agent platforms.

## Brand identity

See [BRAND.md](BRAND.md) for the visual identity, color palette, typography, and logo usage guidelines.

## Installation

Install the plugin for the coding environment you use. Each environment has its own installation method.

### Claude Code

```text
/plugin marketplace add daryajj01-hgd/Cleanest-Code
/plugin install superpowers@cleanest-code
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

## Engineering workflow

1. **Explore and clarify** — understand the goal, constraints, and expected outcome.
2. **Design and plan** — agree on an approach and create a verifiable implementation plan.
3. **Build in isolation** — use a dedicated worktree or branch when appropriate.
4. **Develop with tests** — establish the expected behavior, make the smallest change, and verify it.
5. **Debug systematically** — investigate root causes rather than applying speculative fixes.
6. **Review and deliver** — inspect the result, run final checks, and close out the work clearly.

## Included capabilities

- Idea exploration and implementation planning
- Subagent-driven development and parallel execution
- Test-driven development
- Systematic debugging
- Code review and review-response workflows
- Git worktree management
- Verification before completion
- Skill authoring and workflow diagnostics

## Updating

Use the update command supported by your coding environment, or reinstall from this repository.

## Credits and provenance

Cleanest Code is an independently maintained distribution based on the open-source [Superpowers project](https://github.com/obra/superpowers). It is not an official project of, or affiliated with, the original authors. Original copyright and attribution notices are retained in the source files and in the MIT license.

See [NOTICE](NOTICE) for the distinction between upstream copyright attribution and the current independent maintainers.

### Compatibility identifiers

Some platform manifests, package names, plugin IDs, entry-point filenames, and skill IDs still use the legacy `superpowers` identifier. These are retained where they are part of an installation contract, import path, or cross-platform integration; changing them without a platform-specific migration could break existing installs. The user-facing product name is **Cleanest Code**. These compatibility identifiers do not indicate that this repository is the upstream project or an official release from its authors.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for the complete license and copyright notice.

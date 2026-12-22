# Claude Code Plugins Marketplace

A curated marketplace of plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), providing specialized agents and development workflow skills to enhance your software engineering experience.

## Quick Start

1. Add this marketplace to Claude Code:

```bash
/plugin marketplace add marevol/claude-code-plugins
```

2. Install a plugin:

```bash
/plugin install marevol@marevol-plugins
```

## Available Plugins

### marevol

A comprehensive Claude Code plugin providing 11 specialized agents and 4 development workflow skills for software engineering teams. Agents are model-tuned: second opinions and review gates use Opus at `xhigh` effort, code investigation uses Opus at `high`, implementation agents inherit the session's model, documentation agents use Sonnet.

#### Agents

| Agent | Model | Description |
|---|---|---|
| **advisor** | opus | Second opinion on a design or a change before it is acted on |
| **code-investigator** | opus | Map architecture, call graphs, and conventions in existing codebases |
| **backend-engineer** | inherit | Server-side development across multiple languages and frameworks |
| **frontend-engineer** | inherit | Client-side development with modern web technologies |
| **code-reviewer** | opus | Verified code review findings and technical debt evaluation |
| **test-engineer** | inherit | Tests for changed or untested behavior |
| **security-engineer** | opus | Security assessment, vulnerability analysis, and threat modeling |
| **devops-engineer** | inherit | CI/CD pipelines, infrastructure as code, and cloud operations |
| **ml-engineer** | inherit | Machine learning model development, training, and deployment |
| **tech-writer** | sonnet | Technical documentation, API docs, and architecture diagrams |
| **tech-translator** | sonnet | Translate technical documents between languages preserving accuracy and formatting |

#### Skills

| Command | Description |
|---|---|
| `/create-my-commit` | Commit staged files with conventional commit messages |
| `/create-my-pr` | Create a branch from staged files and submit a pull request |
| `/security-scan` | Scan code for security vulnerabilities and hardcoded secrets |
| `/fix-ci` | Diagnose and fix GitHub Actions CI failures by fetching logs and applying fixes |

For more details, see the [marevol plugin README](plugins/marevol/README.md).

## Repository Structure

```
claude-code-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace configuration
├── plugins/
│   └── marevol/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin configuration
│       ├── agents/               # 11 specialized agent definitions
│       ├── skills/               # 4 development workflow skills
│       └── README.md             # Plugin documentation
├── LICENSE                       # Apache License 2.0
└── README.md                     # This file
```

## Contributing

Contributions are welcome! To add a new plugin:

1. Create a directory under `plugins/` with your plugin name
2. Add a `.claude-plugin/plugin.json` with your plugin metadata
3. Add agents and/or skills following the existing structure
4. Update `.claude-plugin/marketplace.json` to register your plugin
5. Submit a pull request

## License

This project is licensed under the [Apache License 2.0](LICENSE).

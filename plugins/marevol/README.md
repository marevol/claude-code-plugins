# Claude Code Plugin

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that provides specialized agents and development workflow skills for software engineering teams.

## Features

### Agents

Specialized agents that Claude Code can delegate tasks to based on context:

Agents are model-tuned for their cognitive load: second opinions and review gates use **Opus** at `xhigh` effort, code investigation uses **Opus** at `high`, implementation agents **inherit** the session's model, documentation agents use **Sonnet**. A pinned effort overrides the session's level; `xhigh` takes longer and uses more of your limits.

| Agent | Model | Description |
|---|---|---|
| **advisor** | opus | Second opinion on a design or a change before it is acted on |
| **code-investigator** | opus | Map architecture, call graphs, and conventions in existing codebases (investigation gate) |
| **backend-engineer** | inherit | Production-quality server-side code with Spring Boot, FastAPI, Go |
| **frontend-engineer** | inherit | Accessible, performant UI with React/Next.js, Vue/Nuxt, TypeScript |
| **code-reviewer** | opus | Verified review findings by severity, with a verdict (quality gate) |
| **test-engineer** | inherit | Tests for changed or untested behavior (test coverage gate) |
| **security-engineer** | opus | STRIDE threat modeling and OWASP vulnerability assessment (security gate) |
| **devops-engineer** | inherit | Terraform modules, Dockerfiles, GitHub Actions, and monitoring configs |
| **ml-engineer** | inherit | ML pipelines, model serving, RAG systems, and LLM integrations |
| **tech-writer** | sonnet | README, API docs, ADRs, and developer guides (documentation gate) |
| **tech-translator** | sonnet | Translate technical documents between languages preserving accuracy and formatting |

The **advisor** agent can stand in for the deprecated `advisor` tool. Ask to "consult the advisor" or for an "advisor review". To check what you asked for, it reads your own messages from the local session transcript when it can.

It runs on Opus at `xhigh` effort. If your settings do not allow the model, Claude Code runs the agent on another one. If your account cannot use the model, the agent may fail or run on another model; a failure is not an approval. When the session runs on an older Opus, `opus` agents run on that version.

### Skills

Slash commands for common development workflows:

| Command | Description |
|---|---|
| `/create-my-commit` | Commit staged files with conventional commit messages |
| `/create-my-pr` | Create a branch from staged files and submit a pull request |
| `/security-scan` | Scan code for security vulnerabilities and hardcoded secrets |
| `/fix-ci` | Diagnose and fix GitHub Actions CI failures by fetching logs and applying fixes |

## Installation

1. Add the marketplace:

```bash
/plugin marketplace add marevol/claude-code-plugins
```

2. Install the plugin:

```bash
/plugin install marevol@marevol-plugins
```

## License

Apache License 2.0

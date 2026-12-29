# Awesome Claude Code

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

Customize how Claude Code works in your projects. Explore extensions, reusable instructions and guides, and review any third-party code and permissions before installing it.

⭐ **Found this list useful?** Star the repository to support its continued maintenance and easily find it again.

[![Sponsor](https://pricekit.link/github/cat/MKe4Ue.svg?text=Sponsor&color=b02968&motion=1)](https://pricekit.link/MKe4Ue)

## Find a tool

| I want to… | Browse |
| --- | --- |
| Set up Claude Code in my development environment | [Getting Started](#getting-started) |
| Teach Claude a specialized task | [Skills](#skills) |
| Add a development workflow to Claude Code | [Plugins](#plugins) |
| Run scripts on Claude Code events | [Hooks](#hooks) |
| Automate a recurring development task | [Commands & Automation](#commands--automation) |
| Delegate parts of a change to other agents | [Subagents & Parallel Work](#subagents--parallel-work) |
| Connect Claude to developer services | [MCP Servers](#mcp-servers) |
| Organize work from requirements to implementation | [Project Workflows](#project-workflows) |
| Track usage and customize the terminal | [Session Tools](#session-tools) |

Entries appear once, alphabetically within their main workflow. [How we select tools](CONTRIBUTING.md#selection-criteria) · [Suggest a tool](https://github.com/stackindex/awesome-claude-code/issues/new?template=suggest-a-tool.md)

## Getting Started

- [Claude Code Quickstart](https://code.claude.com/docs/en/quickstart) - Walks through installing Claude Code, signing in and making a first change in a project.
- [JetBrains Integration](https://code.claude.com/docs/en/jetbrains) - Shows how to connect Claude Code to JetBrains editors and review changes inside the IDE.
- [Project Memory](https://code.claude.com/docs/en/memory) - Explains where to place CLAUDE.md instructions and how Claude carries project information across sessions.
- [Terminal Setup](https://code.claude.com/docs/en/terminal-config) - Covers multiline input, completion alerts and terminal display settings.
- [VS Code Extension](https://code.claude.com/docs/en/vs-code) - Shows how to install the extension and work with project files and diffs in VS Code.

## Skills

- [Anthropic Skills](https://github.com/anthropics/skills) - Provides example skills for processing documents, building interfaces and performing other repeatable tasks.
- [Cloudflare Skills](https://github.com/cloudflare/skills) - Guides development with Cloudflare Workers and the Cloudflare Agents SDK.
- [Expo Skills](https://github.com/expo/skills) - Provides guidance for building and deploying Expo applications with Expo Application Services.
- [Hugging Face Skills](https://github.com/huggingface/skills) - Covers creating datasets, training models and evaluating results on Hugging Face.
- [Microsoft Skills](https://github.com/microsoft/skills) - Supplies coding guidance and agent templates for Azure SDKs and Microsoft Foundry.
- [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) - Helps Claude edit Obsidian Markdown, Bases and JSON Canvas files.
- [Remotion Skills](https://github.com/remotion-dev/skills) - Provides conventions for building video compositions with React and Remotion.
- [Skill Creator](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator) - Creates and revises skills and evaluates their behavior on sample tasks.
- [Skills CLI](https://github.com/vercel-labs/skills) - Finds and installs reusable skills for Claude Code and other coding agents.
- [Supabase Agent Skills](https://github.com/supabase/agent-skills) - Provides development guidance for Supabase projects and PostgreSQL queries.
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - Reviews React and Next.js code against performance guidance from Vercel.

## Plugins

- [Agent SDK Dev](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/agent-sdk-dev) - Helps set up and check new projects built with the Claude Agent SDK.
- [Claude Code Setup](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup) - Examines a project and recommends relevant hooks, skills and MCP integrations.
- [Claude MD Management](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management) - Reviews CLAUDE.md files and incorporates project conventions learned during a session.
- [Code Modernization](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-modernization) - Assesses a legacy project and guides the work of modernizing it in stages.
- [Code Simplifier](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier) - Refactors recently changed code for readability while aiming to preserve behavior.
- [Feature Dev](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev) - Coordinates code exploration, architecture planning and review for a new feature.
- [Frontend Design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) - Guides Claude through building web interfaces with deliberate typography, layout and interaction choices.
- [MCP Server Dev](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev) - Helps design and implement tools exposed to Claude through an MCP server.
- [Playground](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground) - Builds a standalone HTML page with interactive controls for exploring an idea.
- [Plugin Dev](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/plugin-dev) - Provides guidance for creating Claude Code plugins with commands, hooks and agents.
- [Stripe Plugin](https://github.com/stripe/ai) - Adds Stripe integration guidance and tools for building payment features.

## Hooks

- [Claude Hooks](https://github.com/johnlindquist/claude-hooks) - Provides typed event payloads for writing Claude Code hooks in TypeScript.
- [Hook Cookbook](https://code.claude.com/docs/en/hooks-guide) - Shows how to run a formatter after edits and receive alerts when Claude needs input.
- [Hookify](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify) - Turns recurring instructions or conversation patterns into project-specific hook rules.
- [Hooks Mastery](https://github.com/disler/claude-code-hooks-mastery) - Demonstrates how hook scripts receive and respond to events throughout a coding session.
- [Multi-Agent Observability](https://github.com/disler/claude-code-hooks-multi-agent-observability) - Collects hook events from multiple Claude Code agents in a live monitoring dashboard.

## Commands & Automation

- [Claude Code Action](https://github.com/anthropics/claude-code-action) - Responds to GitHub issues and pull requests with answers or proposed repository changes.
- [CLI Reference](https://code.claude.com/docs/en/cli-reference) - Lists terminal commands and flags for running Claude Code interactively or in scripts.
- [Commit Commands](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands) - Provides slash commands for creating commits, pushing a branch and opening a pull request.
- [GitLab CI Integration](https://code.claude.com/docs/en/gitlab-ci-cd) - Shows how to run Claude Code jobs in GitLab pipelines for repository tasks.
- [Scheduled Prompts](https://code.claude.com/docs/en/scheduled-tasks) - Explains how to repeat a prompt or poll for a result during a session.
- [Slash Command Reference](https://code.claude.com/docs/en/commands) - Lists built-in interactive commands and explains when to use each one.

## Subagents & Parallel Work

- [Agent Teams](https://code.claude.com/docs/en/agent-teams) - Shows how to coordinate separate Claude Code sessions with shared tasks and direct messages.
- [Code Review](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review) - Runs multiple reviewers over a pull request and filters findings by confidence.
- [Custom Subagents](https://code.claude.com/docs/en/sub-agents) - Shows how to define a specialized agent with its own instructions and tool access.
- [Parallel Worktrees](https://code.claude.com/docs/en/worktrees) - Explains how to run separate coding sessions against independent Git working directories.
- [PR Review Toolkit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) - Provides focused reviewers for tests, error handling, comments and type design.
- [VoltAgent Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) - Collects reusable agent definitions for software development roles and specialist tasks.

## MCP Servers

- [AWS MCP Servers](https://github.com/awslabs/mcp) - Offers servers that connect Claude to AWS documentation and cloud development tools.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Lets Claude inspect a running Chrome page and record performance traces.
- [ClickHouse Loom](https://github.com/ClickHouse/loom) - Gives Claude Code a self-hosted memory server shared with teammates' agents, and flags saved lessons when the code they name changes.
- [Context7](https://github.com/upstash/context7) - Retrieves library documentation and code examples for the versions used in a project.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) - Connects Claude to repository files, issues and pull requests on GitHub.
- [Lazyform](https://lazyform.dev/docs/mcp) - Lets Claude Code create a contact form, connect it to a site and read submitted responses.
- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) - Exposes configured database queries as tools that Claude can call.
- [Memory Cloud](https://github.com/DomiAi2026/memory-cloud) - Lets Claude Code recall and save memories shared with Codex, Cursor and other Agents over MCP, where the standalone MCP server saves the memories written through its tools, while the full connector can upload session transcripts and the service does not automatically redact secrets.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Lets Claude inspect page structure and interact with a browser during UI testing.
- [Sentry Toolkit](https://github.com/getsentry/toolkit) - Includes an MCP server for investigating application errors and events in Sentry.
- [SocialMCP](https://getsocialmcp.com/) - Lets Claude Code schedule release updates from a project for X, LinkedIn and Bluesky.
- [Zipline](https://zipline.fast/docs/mcp) - Lets Claude Code list GitHub Actions runs on Zipline runners, read job logs and rerun failed jobs.

## Project Workflows

- [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) - Uses role-specific planning and development workflows to turn a product idea into implementation tasks.
- [GitHub Spec Kit](https://github.com/github/spec-kit) - Keeps a feature specification, implementation plan and task list together in a repository.
- [OpenSpec](https://github.com/Fission-AI/OpenSpec) - Records proposed changes and design decisions in files that can be reviewed before implementation.
- [Superpowers](https://github.com/obra/superpowers) - Guides Claude through design, implementation planning, test-driven development and review.

## Session Tools

- [ccstatusline](https://github.com/sirmalloc/ccstatusline) - Builds a custom Claude Code status line from configurable widgets and themes.
- [ccusage](https://github.com/ccusage/ccusage) - Summarizes token usage and estimated costs from local Claude Code session logs.
- [Claude Powerline](https://github.com/Owloops/claude-powerline) - Displays usage and Git information in a themed terminal status line.
- [CodexBar](https://github.com/steipete/CodexBar) - Shows usage across Claude Code and other coding assistants in the macOS menu bar.
- [Session Report](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/session-report) - Builds an interactive HTML report of session activity, token usage and cache efficiency.

## Contributing

[StackIndex](https://github.com/stackindex) welcomes corrections and new tools. Check the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. We review official sources and check links weekly. Inclusion does not imply hands-on testing or endorsement.

## License

[CC0 1.0](LICENSE)

# Awesome Agent Skills

<p align="center">
  <img src="assets/logo.png" alt="Awesome Agent Skills" width="700" />
</p>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome" />
  </a>
  <a href="CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" />
  </a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README_ZH.md">繁體中文</a>
</p>

A curated directory of externally maintained Agent Skills, skill collections, and supporting tools for AI-agent workflows.

> [!IMPORTANT]
> This is a links-only directory. Skills stay in their source repositories. Listing pull requests must not add `SKILL.md`, scripts, copied skill folders, or platform-specific indexes to this repository.

## Scope

This directory includes:

- **Agent Skills** — directly usable, reusable instruction packages with a public implementation.
- **Skill Collections** — repositories containing multiple usable Agent Skills.
- **Tooling & Integrations** — plugins, CLIs, MCP integrations, and related projects built for agent workflows.

This repository is not a package registry, a host for community skill files, a security audit, or an endorsement of the linked projects. Each entry remains maintained and licensed by its upstream owner.

## Browse

### Agent Skills

#### Development & Code

- [agent-architecture](https://github.com/Crabbb/agent-architecture) — Guides agent architecture discovery and evidence-based diagnosis, producing requirements, capability methods, tool and state contracts, diagrams, and acceptance criteria. `Type: Skill` · `Platforms: Codex, Claude Code`
- [agent-context-lifecycle](https://github.com/Crabbb/agent-context-lifecycle) — Preserves project decisions, reconciles affected documents, and prepares session handoffs with explicit delivery evidence. `Type: Skill` · `Platforms: Codex, GitHub Copilot`
- [Cloudish](https://github.com/cloudishai/skills/tree/main/skills/cloudish) — Deploys a Dockerfile, source folder, or container image to Cloudish and reports the live URL, using an API key the agent creates for itself. `Type: Skill` · `Platforms: Cross-platform`
- [ManualMode](https://github.com/itscloud0/manualmode-skill) — Reserves bounded tasks from real project work for manual coding practice and reports verification metadata to ManualMode. `Type: Skill` · `Platforms: Cross-platform`
- [Shipvela](https://github.com/stefanautomateed/shipvela-codex/tree/main/skills/shipvela-publish) — Publishes static websites through the hosted OAuth MCP connector with owner approval, deployment tracking, and build logs. `Type: Skill` · `Platforms: Codex, Claude Code`
- [Openhook](https://github.com/openhook-dev/openhook-inbox/tree/main/skills/openhook) — Creates webhook inboxes, inspects callbacks, and forwards events to local handlers through MCP or REST. `Type: Skill` · `Platforms: Cross-platform`
- [reverse-engineer-anything](https://github.com/morluto/rea/tree/main/.agents/skills/reverse-engineer-anything) — Inspect shipped binaries and JavaScript/Electron apps with REA evidence; deep native analysis requires separately installed Hopper, Ghidra, or IDA. `Type: Skill` · `Platforms: Codex`
- [UIZZE anti-ui-slop](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) — Builds a product-specific UI design contract and applies a pre-ship finish gate using real interface references. `Type: Skill` · `Platforms: Cross-platform`
- [what-could-break](https://github.com/stas4000/what-could-break) — Traces what an uncommitted change can break outside its own diff and requires running real code to prove the safety claim instead of describing the risk. `Type: Skill` · `Platforms: Codex, Claude Code`

#### Data & Analysis


- [AuditorProcessual](https://github.com/lucianumm/AuditorProcessual) — Guides Brazilian legal case analysis, evidence tracing, official-source research, and labor-law petition drafting. `Type: Skill` · `Platforms: Cross-platform`
- [credit-risk-model](https://github.com/W-Y-P/credit-risk-model) — Wuides credit-risk model development, validation, reporting, and strategy analysis. `Type: Skill` · `Platforms: Codex, Claude Code`
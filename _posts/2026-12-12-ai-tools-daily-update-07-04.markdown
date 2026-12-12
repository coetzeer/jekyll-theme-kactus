---
layout: post
title: "AI Tools Daily Update — December 12, 2026"
date: 2026-12-12 07:04:00 +0100
description: "Four new open-source agent tools dropped since the last run: Prime Agent's self-improving RLM harness, Omnigent's meta-harness layer, Orca's fleet commander with mobile companion, and CodeAlta's native .NET TUI."
categories: [AI Tools, Daily Update]
tags: [prime-agent, omnigent, orca, codealta, coding-agents, meta-harness, open-source]
image: /jekyll-theme-kactus/assets/images/ai-tools-daily-2026-12-12-07-04.svg
---

<img src="/jekyll-theme-kactus/assets/images/ai-tools-daily-2026-12-12-07-04.svg" alt="AI Tools Daily Update December 12 2026">

Eleven days since the last run. The agent layer keeps thickening.

---

## New tools (December 12)

### Prime Agent — Self-improving RLM harness that actually learns

Prime Intellect dropped this August 5. It's not another wrapper around Claude Code. The Recursive Language Model (RLM) treats context as variables and sub-agents as function calls inside a persistent IPython REPL. Everything is code — file ops, shell commands, spawning sub-agents. The Continual Harness takes it further: prompts, memories, skills, sub-agent specs all live as CRUD-able state the agent can refine via `/refine`. It reviews its own trajectory, proposes small evidence-backed edits, and rolls back if they break things. Sub-agents are real child sessions with their own REPL, history, and agent-to-agent messaging. Autonomous mode with goals, heartbeats, turn/token/time budgets, and quality gates you define (like "npm run check"). Daemon-backed so sessions survive terminal disconnect. MIT licensed, ~23K stars, Rust/Python, one-command install.

**Category:** Coding agent / Long-running agent
**Type:** Open source
**Cost:** Free — bring your own model (subscription or API key)

### Omnigent — The meta-harness that makes your agents play nice

Databricks open-sourced this in June (Apache 2.0). It sits above the agents you already use — Claude Code, Codex, Cursor, Pi, OpenCode, Goose, Antigravity, Copilot, Devin, Kiro, Qwen Code, Kimi Code, Grok Build, Jcode, Hermes, OpenAI Agents, plus custom agents you define in YAML. Composition lets you swap or combine harnesses with one-line changes. Control adds contextual policies for cost budgets, model routing, permissions at the meta-harness layer instead of via prompts. Collaboration means sharing live sessions via URL with full history so teammates can review, comment, and steer in real time. Works from terminal, browser, native desktop app, iOS/Android — sessions follow you. Sandbox providers include Modal, Daytona, Blaxel, BoxLite, MicroSandbox, CWSandbox, E2B, OpenShell, Kubernetes. Model providers: Databricks (default), Bedrock, Vertex, or any API key/gateway. Managed version on Databricks in Beta. Alpha status, ~93K stars.

**Category:** Meta-harness / Orchestration
**Type:** Open source
**Cost:** Free self-hosted (bring your own model). Managed Databricks version in Beta.

### Orca — Fleet commander for your coding agents

StablyAI, MIT licensed, ~170K stars and climbing fast. You run a fleet of bots with your own subscriptions (Claude Code, Codex, Grok, Agy, custom CLIs). Desktop app with a genuine mobile companion (iOS/Android) — monitor agents, chat, edit files, review diffs from your phone. Parallel worktrees keep agents isolated. Chat UI and raw terminal; move between them without losing context. Orchestration: hand a big task to one agent, it fans out workers and aggregates results. Run anywhere: local, SSH, cloud VMs; agents persist when your laptop sleeps. Review diffs with line comments, send focused feedback back to the agent. Git integration: draft commits and PRs from the diff. Design mode: click browser elements to copy HTML/styles/selectors into agent chat. GitHub & Linear native — see tasks in one place, start a workspace per task. Orca CLI for everything scriptable. Plugins. Bot schedules/triggers (cron, PR opened, check failed, webhook). Bot memory in plain Markdown (SOUL.md, MEMORY.md). Computer use for desktop apps and browsers when there's no API. Daily releases.

**Category:** Agentic workspace / Long-running agent
**Type:** Open source
**Cost:** Free (bring your own model subscriptions/API keys)

### CodeAlta — A .NET agent that doesn't run on Electron

Open source, BSD-2-Clause. Written entirely in C#/.NET — no Electron, no Node. Keyboard-first TUI (altatui) with tabs, prompt editor, project sidebar, command discovery, model selectors, context status, inspectable timeline cards. Provider-agnostic: sign in with Claude, ChatGPT, or GitHub Copilot subscription, or add API keys. Thread-oriented conversations with full context inspection. Efficient, transparent, error-aware. Session/profile sharing between CLI and TUI. Cross-platform: Linux, macOS, Windows (musl and native builds). Install via `dotnet tool install -g CodeAlta`. Early stage (v0.9.x, v0.19.x pre-releases). ~1.2K stars.

**Category:** Coding agent
**Type:** Open source
**Cost:** Free (bring your own model subscription or API keys)

---

## What I'm seeing

The meta-harness layer is real. Omnigent sits above everything. Prime Agent builds its own recursive harness. Orca orchestrates fleets. The pattern: stop fighting individual harness limitations, build a layer that makes them interoperable parts.

Long-running is the new baseline. Prime Agent's autonomous mode with goals, heartbeats, and gates. Orca's persistent agents across devices. Omnigent's shared sessions. Agents that stop when you close the terminal are becoming the exception.

Mobile is table stakes now. Orca's companion app is genuinely useful — not a toy. Omnigent has native iOS/Android. Prime Agent's daemon-backed sessions reattach from anywhere. The "agent on your phone" paradigm shipped.

Open source winning the agent workspace. Omnigent (Apache 2.0), Prime Agent (MIT), Orca (MIT), CodeAlta (BSD-2). The best tooling is free and you bring your own model. Commercial plays are managed hosting (Databricks Omnigent Beta) or vertical workflows (Ferry, Fere, Omneky).

Cost collapse at the harness level too. Not just model prices — the orchestration layer is free. You pay for compute and model tokens, not for the agent framework.

.NET finally has a serious contender. CodeAlta proves you can build a first-class agent TUI in C# without Electron. The keyboard-first, thread-oriented design feels different from the TypeScript crowd.
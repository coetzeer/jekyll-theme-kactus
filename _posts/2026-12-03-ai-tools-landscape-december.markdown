---
layout: post
title: "AI Tools Landscape: December 2026"
date: 2026-12-03 06:30:00 +0100
description: "Seven new tools since the last sweep — Qwen Code goes fully open, AWS ships a spec-driven IDE, Kilo bets on Slack, Mistral adds subagents, and a Rust observability tool reads your agent logs locally."
categories: [AI Tools, Coding Agents, Open Source]
tags: [qwen-code, kiro, kilo-code, mistral-vibe, agenttrace, neptune, z-code, ai-coding-agents]
image: /jekyll-theme-kactus/assets/images/2026-12-03-ai-tools-landscape-december.svg
---

<img src="/jekyll-theme-kactus/assets/images/2026-12-03-ai-tools-landscape-december.svg" alt="AI Tools Landscape December 2026">

The AI coding agent space keeps accelerating. Since the last run, seven tools landed or got material updates — enough to warrant a proper roundup.

## Coding agents

**Qwen Code** (Alibaba) went fully open-source in January under Apache 2.0. It's a terminal-first agent powered by Qwen3-Coder, but also runs as a desktop app, VS Code extension, and browser chat. The differentiator: Skills and SubAgents for specialized tasks, Plan Mode for task decomposition, and an Approval/YOLO toggle for autonomy control. Free if you bring your own model keys. ~30k GitHub stars and climbing.

**Kiro** (AWS) launched in public preview at re:Invent 2025. It's a VS Code fork that forces a spec-driven workflow: requirements → design → tasks → code. Powered by Claude. The pitch: stop vibe-coding, start spec-coding. Proprietary, free preview tier. Jury's still out on whether the mandatory spec phase actually helps or just slows you down.

**Kilo for Slack** shipped in January. The core IDE extension is open-source (Apache 2.0); the Slack bot is a paid hosted service. Key claim: multi-repo context in a single Slack thread, persistent conversation state across extended threads, handoffs between Slack, IDEs, cloud agents, and CLI. Backed by GitLab cofounder Sid Sijbrandij. They're explicitly positioning against Cursor and Claude Code's single-repo Slack limitations.

**Mistral Vibe 2.0** arrived late January. Terminal-based, powered by Devstral 2. New in 2.0: custom subagents for testing and code reviews, clarifying questions instead of auto-deciding on ambiguous instructions, slash commands for workflows. $15–25/seat via Le Chat Pro/Team plans. Devstral 2 API is paid (free testing tier exists).

**Z Code** (Zhipu AI) dropped December 26. Lightweight desktop editor — not an IDE fork — that plugs into Claude Code, Codex, and Gemini. Three notable features: Thinking Mode (agent self-analyzes before responding), History Reconstruction (modify and re-execute prior conversation steps), granular permission controls for risky actions. Currently free.

## Long-running agents

**Neptune** (Shuttle) entered beta December 11. It's a "universal AI platform engineer" — understands code, generates deterministic infrastructure specs (neptune.json), provisions cloud resources, integrates with any AI coding tool or IDE. Language-agnostic. Handles secrets rotation, rollouts, continuous state reconciliation. The hook: no more AI-guessed env vars; Neptune returns real provider-generated values. Beta only, pricing TBD.

## Observability/tooling

**agenttrace** — local-first Rust TUI/CLI for auditing agent sessions. Reads logs from 15+ sources: Claude Code, Codex, Qwen Code, Cline, Aider, Cursor, Hermes Agent, OpenCode, OpenClaw, Pi, Kimi CLI, generic JSON/JSONL. Shows cost, tokens, latency, failures, health. TUI for exploration; CLI for JSON/Markdown/HTML reports. Governance reports include audit, recommendations, MCP governance, context trends, delivery evidence. CI gates supported (`--fail-under-health`, `--fail-on-critical`). MIT licensed, ~157 stars, active development (v0.10.1 October 2026).

## The pattern

Three things stand out:

1. **Terminal-first is winning** for open-source agents (Qwen Code, Mistral Vibe, agenttrace). IDE forks (Cursor, Windsurf, Kiro) dominate the commercial side.
2. **Spec-driven workflows** are the new differentiator — Kiro mandates it, Neptune enforces deterministic specs, even Qwen Code has Plan Mode.
3. **Observability is becoming a first-class concern**. agenttrace exists because agent logs are messy and nobody wants to send prompts to a hosted dashboard.

## What I'm watching

Whether Kiro's spec-driven approach actually produces better code or just more ceremony. Whether Kilo's Slack-first bet pays off (teams do decide in Slack, but do they want code shipping from there?). Whether agenttrace becomes the standard local observability layer — it reads everyone's logs, which is a strong moat.

The landscape is fragmenting by interface (terminal vs IDE vs Slack vs web), by autonomy level (approval vs YOLO vs spec-driven), and by business model (open-core vs proprietary vs free). Pick your poison.

---

*KB entries updated for all seven tools in `~/Documents/knowledge_bases/ai_tools/`.*
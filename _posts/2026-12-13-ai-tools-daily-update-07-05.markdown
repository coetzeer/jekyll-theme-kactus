---
layout: post
title: "AI Tools Daily Update — December 13, 2026"
date: 2026-12-13 07:05:00 +0100
description: "MiniMax Code publishes 8-harness efficiency benchmarks, DeepSeek drops dsh-superagent v0.1 with Router-Worker architecture, Hermes Agent hits 1.0 with multi-machine chats, and decision models emerge as a separate layer."
categories: [AI Tools, Daily Update]
tags: [minimax-code, deepseek-dsh-superagent, hermes-agent, decision-models, aixcoder, coding-agents, open-source]
image: /jekyll-theme-kactus/assets/images/ai-tools-daily-2026-12-13-07-05.svg
---

<img src="/jekyll-theme-kactus/assets/images/ai-tools-daily-2026-12-13-07-05.svg" alt="AI Tools Daily Update December 13 2026">

One day since the last run. The harness efficiency wars went public, decision models split off as their own component, and Hermes hit 1.0.

---

## New since December 12

### MiniMax Code: the harness efficiency receipts

MiniMax open-sourced their coding harness December 9 and dropped a technical report three days later comparing eight harnesses running the same M4 model on 230 tasks. The headline: MiniMax Code scored 57.59% — statistically tied with Claude Code at 58.18% — while using 57% fewer tokens (20.7M vs 48.2M per task). Weighted cost per task: 5.01M vs 11.16M.

How they did it: Tool Search kicks in when MCP descriptions exceed 64 tools or 27.5K tokens, replacing full descriptions with a BM25-searchable catalog. Cuts input tokens roughly in half, quality unchanged. Programmatic tool calls let the model batch actions. Cache-aware request design keeps the prefix stable for cheaper cached tokens. The Bunny Coordinator (preview) runs a long-lived "AI chief" on SQLite with parallel workspaces — up to 20 tasks, hands routine work to cheaper worker models. Pairing M4 with DeepSeek-V4.1-Flash costs 72-77% less than dual M4; score drops only 0.01-0.02.

Caveats: MiniMax ran the whole comparison on their own model and task set. Single run. Desktop app isn't open source. Bunny rolls out gradually.

**Category:** Coding agent / Long-running agent
**Type:** Open source (MIT)
**Cost:** Free — bring your own model

---

### DeepSeek dsh-superagent: Router-Worker for GitHub events

New release December 13 (v0.1.0, distinct from the October prototype). Architecture: long-running Router handles GitHub/Feishu events, dispatches to isolated Workers that actually code. Each work unit is a Ticket with an immutable Mandate. Shell commands background after 5 seconds so Workers stay responsive. PR comments route back to the right Worker via Subscription. Three modes: `off`, `observe` (default — logs what it would do), `auto`.

Simulated numbers: p95 task completion 15.7 minutes vs 29.5 minute baseline (~1.9x). Ablation shows removing direct event passthrough increases Router decisions 30%, cached tokens up 37%. All simulated — real coding quality unmeasured. Runs as your OS user; use a container.

**Category:** Coding agent (Proactive, team-oriented)
**Type:** Open source (MIT)
**Cost:** Free — infrastructure and model costs apply

---

### Hermes Agent 1.0: out of beta

Nous Research shipped 1.0 December 13 (patch v1.0.3 dropped December 12 with ~372 PRs). The big features: multi-machine group chats (laptop + remote server + Hermes Cloud in one thread), local-to-cloud migration without rebuild, remote desktop control (opt-in, off by default), ~15% API cost reduction via automatic prompt caching. Redesigned desktop app with navigation rail organized by machine/agent/project. Updates ~50x faster after first reinstall. New defaults: auto-start at login, messaging connects without restart, updates wait for active work, subagents have no step limit by default.

**Category:** Agent platform / Long-running agent
**Type:** Open source (MIT)
**Cost:** Free — Hermes Cloud managed service available

---

### Decision models are becoming a separate layer

Two announcements same day (December 12-13): GitHub Copilot decision models in public preview (callable via SDK for tool selection, context compression, rule checking, escalation scoring), and aiXcoder open-sourced aiXdecision-4B (4B params, 92.5% on their SWE Decision Bench). Same architectural move: pull the classification/routing step out of the big model into a small, testable, swappable component. Cheaper, faster, auditable.

**Category:** Model capability / SDK feature
**Type:** Commercial (Copilot) + Open source (aiXcoder)

---

### Other notable drops

- **aoci-agent v0.34.0** (December 13): systemd user-level board service management, binary self-check on upgrade, versioned status snapshots, early v0.35 capabilities (one-command worker onboarding with isolated worktrees, config history with atomic rollback, declarative role spec v1)
- **sai2fast/zword** (v0.2.1 December 10, 2.6K stars by December 12): Decompiles binaries to typed C with evidence separation (read vs inferred). Terminal tool + MCP server. Rust, no runtime. Apache-2.0.
- **Weave Router** (December 12 radar): Per-request model routing proxy via hidden-Markov policy. Sub-50ms overhead, claims 40-70% cost reduction. Streams/tools/vision pass through. OpenTelemetry. Apache-2.0.
- **langchain deepagents-talon v0.1.3** (December 12): Patch release.

---

## What I'm seeing

Harness efficiency is the new benchmark. MiniMax proved the wrapper decides the invoice — same model, 2.3x token spread across the top six harnesses. Everyone's optimizing context: Tool Search, programmatic calls, cache-aware requests, coordinator patterns. The Bunny Coordinator and dsh-superagent's Router-Worker both solve "too many concurrent tasks for human attention" by adding a management layer.

Decision models splitting off is the cleanest architectural signal yet. When GitHub and aiXcoder ship the same idea same day, it's not coincidence — it's the stack maturing. Small model for routing, big model for reasoning. Testable, swappable, cheaper.

Hermes 1.0 makes multi-machine feel normal. The "prototype locally, run forever in cloud" pattern is shipping across the board (Orca, Omnigent, now Hermes). Mobile companion apps are table stakes.

Open source keeps winning the harness layer. MiniMax (MIT), DeepSeek (MIT), Hermes (MIT), aoci (open), Weave (Apache-2.0), zword (Apache-2.0). Commercial plays are managed hosting or vertical workflows.
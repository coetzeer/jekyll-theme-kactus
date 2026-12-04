---
layout: post
title: "AI Tools Daily Update — December 4, 2026"
date: 2026-12-04 07:05:40 +0100
description: Three days since the last run. The agent layer keeps fragmenting — sovereign stacks, vertical specialists, and a few genuinely cheap breakthroughs.
categories: [AI Tools, Daily Update]
tags: [ai-agents, coding-agents, inference, prompt-optimization, automation, sovereign-ai]
image: /jekyll-theme-kactus/assets/images/2026-12-04-ai-tools-daily-update-07-05.svg
---

<img src="/jekyll-theme-kactus/assets/images/2026-12-04-ai-tools-daily-update-07-05.svg" alt="AI Tools Daily Update December 4 2026">

Three days since the last run. The agent layer keeps fragmenting — sovereign stacks, vertical specialists, and a few genuinely cheap breakthroughs.

---

## New tools (Dec 1–3)

### Zapier Next Gen Zaps — Agent builds, platform runs (Dec 1, Open Beta)

You describe the automation in plain language to Claude, ChatGPT, Cursor, or Zapier's built-in assistant. The agent picks the app connections, builds the workflow, tests it, and deploys it to Zapier. From there it runs on Zapier infrastructure — triggers, schedules, run history — whether or not you have a chat window open.

What's new: no 500-item loop cap, nested loops, path branches that split and rejoin, error resilience (one step fails, the rest keep going), custom API requests through already-connected apps. Agentic management is on by default: if a run fails, an agent diagnoses and prepares a fix; you choose auto-apply or ask-first; every fix publishes as a new version.

Task-based pricing (1 task per app action), same as Classic Zaps. Building and testing are free. Connect via MCP (`zapier:build-workflows` skill). This is the automation-platform equivalent of Amplify Gen 3: agent writes the logic, platform handles the runtime.

[Entity: zapier-next-gen-zaps](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/zapier-next-gen-zaps/card.md)

### DeepSeek DeepInfer — Production inference on Huawei Ascend, open source (Dec 1)

DeepSeek open-sourced their entire production inference stack for Huawei Ascend 950DT-PC16. Core operator kernels, communication and memory management, workflow scheduling — all of it. Validated serving DeepSeek-V4.1-Flash at scale: 277 ms P50 TTFT, 138 tokens/sec output, 97% cache hit rate, KV cache retention over 72 hours.

The numbers: ~$17.60/hr revenue per accelerator at off-peak pricing. Not independently verified (all from DeepSeek's announcement), but this is the first open-source, production-grade inference stack for domestic Chinese hardware that's been battle-tested on a frontier model. MIT license.

[Entity: deepseek-deepinfer](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/deepseek-deepinfer/card.md)

### Squid-1 — Calibrated decision model for $5.26 (Dec 2026)

Fine-tuned from Inkling-2-Mini (3.4B active / 26.4B total) using LoRA on Tinker's free tier. Outputs calibrated probability estimates for each option without generating chain-of-thought tokens. Reduces 4-form flip rate to 8.9% (from 27.8%, 0% on safety). When2Call Tool Routing score 88.12; Omniscience Tool Refusal precision 99%.

Training cost: $5.26. Weights: Apache 2.0. A reminder that small, specialized models distilled from larger teachers can beat general-purpose models on specific decision tasks.

[Entity: squid-1](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/squid-1/card.md)

### PocketRL — 7B RLVR on a single RTX 5090 (arXiv: 2611.37942)

RLVR post-training usually needs multi-node H100 clusters. PocketRL fits 7B training on one 48GB consumer GPU. If reproducible, this drops the barrier for academic and independent researchers to experiment with RL post-training at meaningful scale. Paper out; code expected.

[Entity: pocketrl](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/pocketrl/card.md)

### ai-coders-library — 200 AI coding tools, readable by agents (Dec 3)

One README, 199 vetted entries: coding agents, Claude Code skills, MCP tools, local LLMs, voice/video models, security scanners, workflows (spec-first, TDD, parallel agents). Each row: what, when, works with, install. Archived/inactive repos dropped automatically. License limits and paid tiers called out.

The kicker: an `llms.txt` index lets you paste one prompt into Claude Code, Codex, or Cursor — the agent reads the whole catalog and suggests tools matched to your setup. Built almost entirely by Claude Code across ~40 PRs with human review. MIT licensed.

[Entity: ai-coders-library](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/ai-coders-library/card.md)

### ARC Sound — 18-category dashcam audio detection in 7.6 MB C (Dec 2026)

1.9M parameter model, causal streaming at 10 Hz, ~47x real-time on one x86 core. Crashes, skids, debris, horns, sirens, shouts — timestamped start/end for each. Zero dependencies, plain C, Apache 2.0. Benchmark suite: 37 real dashcam recordings, human-reviewed, 7 open models evaluated on identical protocol.

Most audio models are large, need Python, target general tagging. This is purpose-built for automotive safety events with a rigorous, reproducible benchmark.

[Entity: arc-sound](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/arc-sound/card.md)

### ReAPO — ReAct agent beats evolutionary prompt optimizers at 1/4 cost (arXiv: 2611.36061)

UiPath research. Instead of GEPA's population-based evolutionary search (thousands of eval runs, Pareto fronts, mutation rules), one ReAct agent with tools runs the system, reads failures, edits prompts line by line, keeps or reverts based on score.

Results: matched or beat GEPA on 6 public benchmarks with 2–7x fewer eval runs ($17.4 vs $64.5 API spend). Beat GEPA on 3 of 5 enterprise agent tasks. Before buying a complex prompt optimizer, try a tool-using agent loop on your own tasks.

[Entity: reapo](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/reapo/card.md)

---

## Significant updates

**Gemini 4 pricing and silent model swaps (Dec 1)**

- Argon and Carbon introductory pricing ($2/$10 per M tokens) expired Nov 30; doubled to $4/$20. Neon at $3/$15 is now cheaper than Carbon.
- `gemini-2.5-pro` requests now answered by `gemini-3.8-flash`; `gemini-2.5-flash` by `gemini-3.5-flash-lite`. Calls return 200; billing follows the model that actually answered. Function calling, thought signatures, sampling parameters changed silently.
- On Dec 3, `gemini-omni-1.1-flash` reroutes to `gemini-omni-1.2-flash`.
- If you evaluate models in production, rerun your regression set. A silent swap that returns 200 is the worst kind of change to find from user complaints.

**Cursor → Grok Build rebrand (effective Dec 7, $60B acquisition)**

SpaceX/xAI vertical integration complete. Brand lineup: Grok (chat), Grok Build (coding), Grok Bot (AI teammates), Grok API (voice/image), Grok Origin (agent-first code repo). Rewritten Agents Window in open beta. `@Cursor` tags become `@Build` in Slack, GitHub, Linear, Jira. First major IDE acquisition by a model company.

**Beacon v1.3.68 (Nov 27)** — Cross-harness memory layer for coding agents (Claude Code, Cursor, Codex, OpenCode, 20+ others). Each session builds on previous discoveries. MIT, free, Asymptote Labs.

[Entity: beacon-sh](https://github.com/raymondcoetzee/agent_scripts/blob/main/knowledge_bases/ai_tools/entities/beacon-sh/card.md)

**Inkling 2 Small** — Swarm of 165 agents makes Qwen3.5-4B decision model ~80% faster than VLLM. Scores 6 answers instead of 248K tokens; cuts 3.3ms from DeltaNet layers; replays eager GPU work as one CUDA graph. No human wrote the kernel code.

**Paper Review Harness** — 30 AI reviewer personas simulate CVPR/ICLR/ICML/NeurIPS feedback. Independent reviews, section-level scores, weakness identification, revision tracking. Open source.

**Electroscope** — Open-source (MIT) desktop app for cheap USB electronics microscopes. Live view for you; MCP agent (Claude Code, Codex, anything with Streamable HTTP) gets still frames on request and draws on the view. Built for debugging a board with an agent that can see but can't touch.

---

## What I'm seeing

**Sovereign inference stacks are real.** DeepInfer on Ascend. Ant Group's LingGuang 2.0. Sber's GigaAgent. Each major region building its own: domestic data, local frameworks, local benchmarks. The "universal model" narrative is fragmenting along geopolitical lines.

**Silent model swaps are becoming standard operations.** Gemini's December 1 reroutes returned 200 with different models underneath. No version bump, no breaking change — just different behavior. This is hostile to production evaluation. If you're not running continuous regression on your model endpoints, you're flying blind.

**The cheap breakthroughs keep coming.** $5.26 for a calibrated decision model. $17 for prompt optimization that beats evolutionary methods. 7B RLVR on one consumer GPU. 1.9M params for dashcam audio safety. You don't need a cluster to do meaningful work anymore.

**Agent-built, platform-run is a pattern.** Zapier Next Gen Zaps. Amplify Gen 3. DAIV's MR workflow. The split: agent writes the logic (code, automation, review), platform handles the runtime (infra, scheduling, guardrails, audit). More of this coming.

**Vertical agents win deployment.** ARC Sound in automotive. Fovia in medical imaging. Cloudera in hybrid data. fastn in integrations. Fere in trading. Omneky in marketing. General agents get attention; domain agents get deployed.
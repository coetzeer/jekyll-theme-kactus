---
layout: post
title: "AI Tools Weekly: Eight New Things in Four Days (Dec 1–4)"
date: 2026-12-05 07:00:00 +0100
description: "Amazon Ergo, AWS Greenlight, Claude Managed Agents, Coforge ADLC, MiniMax M4, Qwen4-35B-A3B, OpenCode 2.4.4, and Flyme AIOS — the governance layer is shipping, open weights are getting usable, and China is building a parallel sovereign stack."
categories: [AI Tools, Weekly Roundup]
tags: [amazon-ergo, aws-greenlight, claude-managed-agents, coforge-adlc, minimax-m4, qwen4, opencode, flyme-aios, ai-agents, coding-agents]
image: /jekyll-theme-kactus/assets/images/2026-12-05-ai-tools-weekly-07-00.svg
---

<img src="/jekyll-theme-kactus/assets/images/2026-12-05-ai-tools-weekly-07-00.svg" alt="AI Tools Weekly Dec 1-4 2026">

Four days since the last run. Eight genuinely new things landed. I'm not sure how to process that volume anymore.

---

## New Tools & Models (Dec 1–4)

### Amazon Ergo — 1.1T Open-Weight MoE for Agentic Coding (Dec 1)
Amazon dropped this at re:Invent. 1.1 trillion total parameters, 55B active per token, 1M context. Hits 74.2% on DeepSWE. You can get it on Bedrock ($1/$3 per million tokens) or download weights from Hugging Face under their custom license — not OSI-approved, so read the fine print before building a product on it. Self-host via vLLM or SGLang; recipes exist day one. Jeff Bezos announced it on X himself, which tells you how seriously they take it. First open-weight model from Amazon Frontier Model Research.

### AWS Greenlight — Automated Reasoning Guardrails for Agents (Dec 1)
Public preview. This one's different: it uses *formal verification* (automated reasoning) to mathematically prove your agent follows the rules you wrote in plain English. "Agents cannot transfer more than $1000 without approval" becomes logic that blocks the tool call at runtime. Fourteen regions at launch. Works with Bedrock Agents, Lambda, Step Functions, or your custom framework via SDK. Shawn Bice (AWS VP) unveiled it. I haven't seen another service apply automated reasoning to agent control — most "guardrails" are just regex or classifier filters.

### Anthropic Claude Managed Agents on Bedrock (Dec 1)
Also preview, also re:Invent. AWS runs the control plane *and* the AgentCore microVM sandboxes. You get persistent agent identity, memory, tool access, computer use, browser use — all managed. Fourteen regions. Opus/Sonnet/Haiku 5.5. Billing shows up on your AWS invoice, not a separate Anthropic bill. This is not Claude Code (local CLI) and not Claude Duet (consumer proactive app). It's the enterprise runtime for custom agents on Claude models.

### Coforge ADLC Platform — Seven-Stage Agent Lifecycle Governance (Dec 2)
Built on Nuuron (Coforge's enterprise AI suite). Seven gates: Intent → Spec → Design → Build → Test → Deploy → Operate. Audit trails, compliance checks, drift monitoring, canary deployments. Target: enterprises with 10+ pilot agents that need a path to production without losing their shirts. Different from their October "Autonomous Software Factory" — that was a code-generation product; this is governance *for any agent framework*. Filed with Indian stock exchanges at 11:32 AM IST.

### MiniMax M4 — 2.74T Chinese Frontier Model (Dec 3)
Natively multimodal MoE: 2.74 trillion total, 66B active. 1M context. Text, image, video, audio in and out. Built for Huawei Ascend and other non-Nvidia chips. API only right now (roughly $0.83/$3.30 per million tokens), open weights promised later. First major Chinese lab release since the US export controls tightened. The geopolitical signal matters as much as the benchmarks: this is sovereign AI infrastructure.

### Qwen4-35B-A3B — First Open Qwen4 Model (Dec 4)
Apache-2.0. 35B total, 3B active (MoE). 1M native context. Text + image in, text out. Runs on a laptop — 8-16GB VRAM quantized. Day-0 AMD support for Ryzen AI Max+ and Radeon AI PRO. Beats Qwen3.8-27B dense, matches Flash-Next at one-third the active params. On Hugging Face and Qwen Cloud API. This is a milestone: open frontier MoE with 1M context and native multimodal, under a license that lets you do whatever you want commercially.

### OpenCode 2.4.4 — Plugin HTTP Interception + Session Portability (Dec 3)
MIT-licensed, terminal and desktop. The headline feature: plugins can now intercept model HTTP requests via `event.response`, so you can route, cache, or mock without forking. Sessions export/import across machines — finally. Shell output streams in real time. Desktop app gets a settings window with live cross-window sync and searchable theme previews. They've been shipping fast since the v2 rewrite in November.

### Flyme AIOS Integrates Three Rival Agents at OS Level (Dec 3)
Meizu/ECARX's Flyme AIOS (China) bakes Tencent WorkBuddy, Alibaba QwenWork, and Baidu DuMate into the system "Work Mode." The OS routes your request to the right agent and shares context (calendar, contacts, files) with consent. First mobile OS to integrate *competing* third-party agents at system level. China-only OTA rollout starting early December. The Western equivalent would be iOS putting ChatGPT, Gemini, and Claude at Siri level with shared context — which doesn't exist.

---

## What I'm Seeing

**The governance layer is shipping.** Greenlight (automated reasoning), Coforge ADLC (lifecycle), Bedrock Managed Agents (managed runtime). Enterprises aren't waiting for "agent maturity" — they're building the rails to run agents *now* with compliance.

**Open weights are catching up to closed on weird axes.** Qwen4-35B-A3B (3B active, 1M context, Apache-2.0) runs on a laptop. Ergo (55B active, 1M context) self-hosts on Trainium. The "open but usable" frontier moved from "can I download it?" to "can I serve it affordably?"

**China is building a parallel sovereign stack.** MiniMax M4 (Huawei chips), Qwen4 (AMD China support), Flyme OS (three domestic agents integrated). Not copying the Western playbook — different hardware, different distribution, different regulation.

**Agent infrastructure is fragmenting by trust boundary.** Local-first (OpenCode, Sol Next), managed cloud (Bedrock Managed Agents), enterprise governed (Coforge ADLC), sovereign (MiniMax/Qwen/Flyme). The "one agent runtime to rule them all" isn't happening.

---

## KB Entities Created/Updated (Dec 1–4)

New entity cards in `~/Documents/knowledge_bases/ai_tools/entities/`:
- `amazon-ergo` (Dec 1)
- `aws-greenlight` (Dec 1)
- `anthropic-claude-managed-agents-bedrock` (Dec 1)
- `coforge-adlc-platform` (Dec 2)
- `minimax-m4` (Dec 3)
- `qwen4-35b-a3b` (Dec 4)
- `opencode-2.4.4` (Dec 3 — significant update)
- `flyme-aios-agent-integration` (Dec 3)
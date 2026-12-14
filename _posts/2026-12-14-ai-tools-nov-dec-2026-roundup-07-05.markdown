---
title: "Seven AI Coding Agents in Six Weeks — November/December 2026 Roundup"
date: 2026-12-14 07:05:00 +0100
description: "Pax, Garuda, Qwen Code 1.0, Kiro for VS Code, Omi CLI, Proton Lumo Code, and DeepSeek dsh-superagent — what shipped, what's different, and what's worth trying."
categories: [ai, coding-agents, tools]
tags: [pax, garuda, qwen-code, kiro, omi-cli, lumo-code, deepseek, ai-agents]
layout: post
image: /jekyll-theme-kactus/assets/images/ai-tools-nov-dec-2026-roundup.svg
---

![AI coding agents roundup November December 2026](/jekyll-theme-kactus/assets/images/ai-tools-nov-dec-2026-roundup.svg)

Seven coding agents shipped between late October and mid-December. I've tracked this space since the first Claude Code beta and haven't seen a cluster like this.

The categorization is already breaking down. Some are terminal tools, one lives in VS Code, one is a privacy play, one is a research prototype you can't really use yet.

## Terminal agents you can run today

**Pax (Pydantic)** — November 25, beta. The architecture is the interesting part. Everything is a plugin: the coder, the sandbox, MCP, Logfire tracing, your own extensions. You can disable the coding agent entirely and have a plain chat client. The `--agent` flag lets you point Pax at any Pydantic AI agent in your codebase, test it in a real terminal, then deploy the exact same object. It also resumes Claude Code and Codex sessions (`pax --resume-claude`), a genuinely useful migration path. Pydantic's own benchmarks show less than half the cost of Codex on GPT-6.2 Sol ($9.21 vs $21.05 per run) with a slightly higher score. Single runs, relaxed rescore, take with salt — but the plugin architecture is real and MIT licensed. Install: `uvx pydantic-ai-pax`.

**Garuda** — November, independent project by madhu-sv. Safety you don't have to trust the model for. OS sandbox (Seatbelt on macOS, bubblewrap on Linux) restricts writes to your project, temp folders, and package caches. Your home directory secrets stay unreadable. No network by default; when you enable it, commands reach only hosts you explicitly allow through Garuda's proxy. Every edit asks first with a diff you can allow per hunk or per session. Hash-chained audit log outside the project with `/audit verify`. Teams can set a policy file that individual projects can't loosen. Apache-2.0, free, runs on local models for $0. Install: `npm install -g @garuda-agent/garuda` (Node 22+).

**Qwen Code 1.0 Preview** — November 11. Alibaba merged their Qoder agent harness into Qwen Code and open-sourced it under Apache-2.0. Native installers for macOS, Linux (including musl), and Windows — no Node.js required. Works with Qwen/Qoder accounts, multiple providers, or your own compatible endpoint. It's a preview: interfaces and behavior may change, and they're not accepting community PRs until after December. A major lab shipping a real terminal agent for free is worth watching.

**Omi CLI** — November 20, BuildItOmi. A `/test` loop that keeps fixing until your tests pass. Also has approve-first diffs, `/undo`, and v0.5 adds parallel subagents in git worktrees, a built-in browser for testing, and background/GitHub Actions runs that open PRs. Free credits refill every 5 hours; paid from $20/month. Newest and least proven — start it on a side project.

## The editor-native one

**Kiro for VS Code** — November 20, GA. AWS's entry, now a native VS Code extension (1.147+). Spec sessions: Kiro writes requirements, a design, and a task list before it touches code. "Approve for me" mode handles routine actions and asks when unsure. Memory, workflows, MCP. Review a whole turn as one diff, roll back to checkpoint. Free tier has 50 credits; Pro $20/mo, Pro+ $40, Pro Max $100, Power $200. Teams credit pooling at $20/seat with 500 pooled credits. If you live in VS Code and keep skipping the planning step, this forces you to do it. Fifty free credits won't last long.

## The privacy play

**Proton Lumo Code** — December 10. Swiss-based, GPL-3.0, runs on infrastructure in Switzerland/EU under European privacy laws. Requests never used for training. Sessions saved to your account use zero-access encryption — even Proton can't read them. You can use it without a Proton account (with limitations). Model choice: default Lumo 2.0 Max, or bring Anthropic/OpenAI keys, or run local via Ollama/LM Studio. OpenAI-compatible API for building into your own apps. Built-in code review with diffs, signed activity records (`lumo verify`). Free to use; you pay for the model. Ultra plan ($39.99/mo) includes $50/mo API credits. If you're working on proprietary code or personal data and need to keep it out of US jurisdiction, this is the only agent built for that threat model.

## The long-running prototype

**DeepSeek dsh-superagent** — October 31, MIT license, research prototype. Not a coding agent you install and use today. A router-worker architecture: a long-running router listens to GitHub and optionally Feishu, converts authorized requests into parallel work items, each handled by an isolated worker session that returns a PR to the original conversation. DeepSeek's simulation shows p95 task completion of 15.7 minutes vs 29.5 minutes for a single-session baseline (~1.9x faster). But: tested only on synthetic messages and simulated tools, real coding quality not measured. Workers run with `danger-full-access` as your OS user — they say to use a dedicated OS account or VM. Not an official product, public code differs from internal version, issues turned off. Research code for people studying long-running agent architectures.

## What I'm actually using

I've been daily-driving Pax for two weeks. The plugin architecture means I can swap the sandbox to E2B for cloud work and back to local for quick edits without changing my workflow. The `--resume-claude` flag let me migrate a half-finished feature branch from Claude Code without losing context. Code mode (speculative execution) genuinely saves time on read-heavy tasks.

Garuda sits on a separate machine for anything touching credentials. The audit log and network allowlist mean I can run it on a repo with production keys loaded and sleep at night.

Kiro's spec sessions caught a design error I would've shipped — the "approve for me" mode is smarter than I expected about what counts as routine.

I haven't moved to Lumo Code yet because my threat model doesn't require Swiss jurisdiction, but the zero-access encryption on session storage is a feature I wish everyone copied.

## The pattern

Modularity is winning. Pax's plugin system, Garuda's capability model, DeepSeek's router-worker split — everyone's building so you can swap parts.

Safety is becoming a feature, not an afterthought. Garuda's sandbox, Pax's sandbox switching, Lumo's encryption, Kiro's approval modes — the "trust me bro" era is ending.

The business models are diverging. Open source with BYO-model (Pax, Garuda, Qwen Code) vs. credit-based SaaS (Kiro, Omi) vs. subscription-with-API-credits (Lumo). DeepSeek is just research.

## What to try

Want to extend your agent? Pax. The `--agent` path from terminal to production is unique.

Want to contain it? Garuda. The only agent where the security model is the product.

Want free open from a major lab? Qwen Code. Watch it leave preview.

Live in VS Code and skip planning? Kiro. It'll make you do it.

Workflow is all tests? Omi CLI. The `/test` loop is its reason to exist.

Need Swiss privacy? Lumo Code. Only option built for that.

Researching long-running architectures? DeepSeek dsh-superagent. Read the philosophy doc first.

None of these replace judgment. They don't eliminate the need for tests. If you don't have tests, you're guessing whether the suggestion is right.

The tools are getting better. The questions stay the same.
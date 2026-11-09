# Resources

A personal, curated list of useful links, tools, and references.

## Contents

- [AI & Machine Learning](#ai--machine-learning)
- [Engineering & Dev Tools](#engineering--dev-tools)
- [Design](#design)
- [Product & Startups](#product--startups)
- [Learning](#learning)
- [Misc](#misc)

## How to add a resource

Add one line under the right section, in this format:

```markdown
- [Name](https://example.com) - One-line description of why it's useful.
```

Keep each section sorted alphabetically. Add a new section (and a Contents link) if nothing fits.

---

## AI & Machine Learning

- [agent-desktop](https://github.com/vercel-labs/agent-desktop) - Vercel Labs' Rust CLI and C library that gives any AI agent computer use on macOS, Windows, and Linux by reading apps through the OS accessibility tree instead of guessing from screenshots. A snapshot returns JSON with a ref for every element; the agent acts on a ref (click, type, select, scroll, and 50+ more commands) and snapshots again to check. Runs headless by default (no pointer movement or focus stealing), and errors say whether a retry is safe. Install with `npm install -g agent-desktop` and add the skill with `npx skills add`. Snapshots can contain private desktop content. Apache-2.0.
- [AI Engineering Hub](https://github.com/patchy631/ai-engineering-hub) - Large collection (90+) of hands-on AI engineering projects with code, grouped by difficulty: beginner (local OCR, chat UIs, simple RAG), intermediate (agents, MCP servers, multi-agent workflows), and advanced (fine-tuning, production RAG and agent systems), plus an AI engineering roadmap for newcomers. Most projects run locally with open models like Llama, DeepSeek, Qwen, and Gemma. From the Daily Dose of Data Science team. MIT.
- [AI Job Search](https://github.com/MadsLorentzen/ai-job-search) - Fork-and-own job application framework built on Claude Code that evaluates postings, tailors LaTeX CVs and cover letters with a drafter-reviewer loop, and preps interviews.
- [Anthropic Docs](https://docs.anthropic.com) - Claude API, prompt engineering, and tool-use guides.
- [Auto Ontology](https://github.com/NVIDIA/auto-ontology) - NVIDIA's framework that builds a semantic context layer (ontology of business terms, entities, and relationships) from enterprise database metadata so agents answer data questions reliably: it maps terms like "revenue" to certified definitions, follows ontology relationships to the right joins for NL-to-SQL, checks queries against definitions and lineage, and returns provenance. Exposed via MCP, CLI, and API, with a web UI (chat, data catalog); runs on Postgres + pgvector and NVIDIA NIM (Nemotron) models via Docker Compose or Helm. Not accepting external contributions. Apache-2.0.
- [CC Switch](https://github.com/farion1231/cc-switch) - Cross-platform desktop app for managing providers, MCP servers, and skills across Claude Code, Codex, OpenCode, and other coding agents.
- [Clarity](https://github.com/addyosmani/clarity) - Addy Osmani's writing guide and Agent Skill (`npx skills add addyosmani/clarity`) with three modes: rewrite a draft, review it without editing, or interview you and co-write from your answers. Built on the idea that good writing is useful, clear, and yours; a browser editor flags AI writing tells and readability issues.
- [Claude for Financial Services](https://github.com/anthropics/financial-services) - Reference agents, skills, and data connectors for investment banking, equity research, private equity, and wealth management workflows.
- [claude-mem](https://github.com/thedotmack/claude-mem) - Persistent memory plugin for Claude Code (also Codex, OpenCode, Gemini, OpenClaw, DeepSeek Harness, and more) that records what the agent does through lifecycle hooks, compresses it into AI summaries stored in SQLite plus Chroma, and injects relevant context into future sessions. Recall uses a token-saving three-step MCP search (index, timeline, then full details only for picked IDs), with a local web viewer and `<private>` tags to keep content out. Install with `npx claude-mem install`; the default setup asks you to sign in for a hosted observer trial, but you can pass `--provider` to skip it. Apache-2.0.
- [Claude-Red](https://github.com/SnailSploit/Claude-Red) - Curated library of ~78 offensive-security skills for the Claude skills system; each SKILL.md primes Claude with expert methodology for one attack surface (web, auth, Active Directory, cloud, wireless, exploit dev, and more) for authorized red-team, bug bounty, and CTF work.
- [CLI-Anything](https://github.com/HKUDS/CLI-Anything) - Agent plugin (from HKUDS) with a 7-phase pipeline that analyzes a codebase and generates an agent-native Python CLI (Click commands, REPL, JSON output, undo/redo, tests, SKILL.md) wrapping real backends like Blender, LibreOffice, GIMP, and FFmpeg, plus CLI-Hub for sharing them.
- [Craft Anything](https://github.com/storytold/craft-anything) - Open-source, clean-room engine in pure Rust (from the pdfcraft team) that studies how a website, desktop or phone app, or game works with real inspection tools, then has a coding agent build your own version in the stack you ask for, compares it with the original (pages at three widths, self-tests, runs), and refines until it's close. Desktop app plus 314 tools exposed as both CLI commands and MCP tools, so any agent can drive it; inspection needs no AI. Early alpha. MIT/Apache-2.0.
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) - Open-source agent harness from DeepSeek with an everything-is-a-plugin architecture (developer preview).
- [DeepTutor](https://github.com/HKUDS/DeepTutor) - Self-hosted, agent-native learning workspace (from HKUDS) that combines tutoring chat, quizzes, research, visualizations, mastery paths, and cited reading of your documents and YouTube videos over RAG knowledge bases (LlamaIndex, LightRAG, GraphRAG, Obsidian vaults), with inspectable memory and hand-offs to Claude Code, Codex, and other agent CLIs.
- [dsh-superagent](https://github.com/deepseek-ai/dsh-superagent-prototype) - DeepSeek's research prototype (not an official product) of a proactive coding agent for one GitHub repo, packaged as a DeepSeek Harness bundle: it listens to GitHub (and optionally Feishu), opens a work item when an allowed person asks, works in its own session and directory, replies in the original thread (e.g. with a PR), and shows what needs a human in a web panel. Built to use as little human attention as possible; an agent walks you through setup via SETUP.md. MIT.
- [EAC-Desktop](https://github.com/Ebony-Vinyl/EAC-Desktop) - Open-source desktop app for DeepSeek Harness, built to let hundreds of DSH plugins run side by side without conflicts. Installers bundle Node.js, npm, and the dsh runtime and open a local web UI. You can start agent tasks in a project folder, review and roll back each session's file changes, and browse, install, and toggle plugins, with snapshots, health checks, and rollback. Tauri window with tray and skins. Windows, Linux, and macOS (arm64) builds. README is in Chinese, with an English version. MIT.
- [earshot](https://github.com/Leonxlnx/earshot) - CPU-only, open-source tool that gives coding agents "ears": describe what a file sounds like, score how well audio matches a description, synthesize sound effects as code and refine by listening, and grade a video's audio against pro films. CLI, Python API, or MCP server.
- [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) - Google's plugin of design-first skills for Claude Code, Codex, and Antigravity: an "elephant" agent with full project context brainstorms and drafts the design spec, then "goldfish" subagents with no prior conversation review it to surface hidden assumptions, while you resolve trade-offs and approve before any code is written. Also includes skills to bootstrap docs for an existing codebase and report drift between docs and code.
- [huashu-motion](https://github.com/alchaincyf/huashu-motion) - Agent Skill that makes launch films and motion graphics as code: each film is an HTML page (GSAP, Canvas, Three.js, SVG) with a locally composed score, and you edit it by clicking on a frame in a browser editor and saying what to change.
- [JiuwenSwarm](https://github.com/openJiuwen-ai/jiuwenswarm) - Self-hosted multi-agent system built on (Huawei-linked) openJiuwen, where a leader agent splits tasks across specialist agents that can run on multiple machines, with scripted Swarmflow workflows, self-refining skills, and access via web, terminal, or chat apps (Telegram, Slack, WeChat, Feishu). Beta.
- [Learn Harness Engineering](https://github.com/walkinglabs/learn-harness-engineering) - Project-based course (14 lectures, 8 projects) on building the instructions, tools, environment, state, and feedback loops that make AI coding agents reliable, plus breakdowns of how Claude Code, Codex, Pi, and DeepSeek build their harnesses.
- [niubigeo](https://github.com/Albert-Weasker/niubigeo) - Open-source GEO tool that reports on brand visibility and competitors in AI-generated answers.
- [Open Code Review](https://github.com/alibaba/open-code-review) - Alibaba's code review tool combining deterministic pipelines with an LLM agent for line-level comments, with built-in multi-language rules (NPE, thread-safety, XSS, SQL injection).
- [OpenMontage](https://github.com/calesthio/OpenMontage) - Open-source agentic video production system that turns an AI coding assistant into a video studio, with 12 production pipelines and 100+ tools spanning image generation, text-to-speech, FFmpeg, and Remotion.
- [Orkas](https://github.com/Orkas-AI/Orkas) - Open-source (MIT), local-first desktop app for macOS and Windows where a Commander agent turns your goal into to-dos and hands them to 16 built-in specialists (research, writing, slides, video, voice, UI, code, Office files, e-commerce) plus Claude Code, Codex, OpenCode, OpenClaw, and Hermes running as local sessions. Projects keep goals, memory, and files between chats, and scheduled automations and connectors (Gmail, Notion, Slack, Shopify, and more) keep work going. Use the built-in model or your own keys; shared projects and cloud sync are only in the packaged app.
- [PPT Master](https://github.com/hugohe3/ppt-master) - AI skill that turns documents or topics into native, editable PowerPoint decks with real shapes, charts, animations, speaker-note narration, and support for your own .pptx templates.
- [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) - K-Dense's library of 177 Agent Skills plus 100+ scientific databases for biology, chemistry, medicine, drug discovery, and more, usable from Claude Code, Codex, Cursor, and other Agent Skills hosts.
- [Security Audit Skill](https://github.com/cloudflare/security-audit-skill) - Cloudflare's coding-agent skill that runs a six-phase, sub-agent-driven security audit (recon, coverage-led hunting, adversarial validation, independent re-verification) and emits machine-readable, schema-checked findings. Repeat runs are additive; wants an OS sandbox to execute target code.
- [ub-mode](https://github.com/unclebob/ub-mode) - Uncle Bob's single-file agent skill (`/ub-mode`) that makes coding agents work in a disciplined way: first make it work (TDD, domain modeling, subtract before you add), then make it right with deterministic gates from his companion tools (CRAP score < 10 via crapper, duplication < 0.8 via dryer, mutation testing via mutator), in small ordered commits. Loosely based on poteto-mode. No license file.

## Engineering & Dev Tools

- [fli](https://github.com/punitarani/fli) - Google Flights MCP server, CLI, and Python library that queries the flights API directly instead of scraping.
- [GitHub CLI](https://cli.github.com) - Manage repos, PRs, and issues from the terminal.
- [Graphify](https://github.com/Graphify-Labs/graphify) - Turns a codebase plus its docs, schemas, configs, and PDFs into a queryable knowledge graph via local deterministic tree-sitter parsing (no vector store, every edge labeled extracted or inferred), exposed as a /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI.
- [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler) - Playwright-based scraper for Chinese social platforms (Xiaohongshu, Douyin, Kuaishou, Bilibili, Weibo, Tieba, Zhihu) that collects posts, comments, and creator profiles by reusing a logged-in Chrome session instead of reverse-engineering request signing. Non-commercial use only.
- [OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) - Open-source, in-browser PDF takeoff engine for construction and flooring estimating, measuring quantities off building plans via a canvas or 50+ MCP tools an AI agent can drive.
- [pdfcraft](https://github.com/storytold/pdfcraft) - Open-source, clean-room reimplementation of Adobe Acrobat in pure Rust.
- [Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) - Anthropic's `srt` CLI and library (the layer behind Claude Code's sandbox) that restricts any process's filesystem and network access at the OS level without a container, via Seatbelt on macOS and bubblewrap plus filtering proxies on Linux. Handy for sandboxing MCP servers.
- [Sherlock](https://github.com/sherlock-project/sherlock) - OSINT CLI that checks whether a username exists on 400+ social networks and sites, saving the profile URLs it finds to a text file per username (CSV and XLSX output optional). Search several usernames at once, limit to chosen sites, or route requests through a proxy. Install with `pipx install sherlock-project` or run the `sherlock/sherlock` Docker image. MIT.
- [XERJ](https://github.com/xerj-org/xerj) - Local-first search engine and MCP server (single Rust binary) that indexes code, docs, logs, JSONL/CSV, and PDFs for keyword, vector, hybrid, and symbol-aware code search, so agents can query files instead of reading them whole. Elasticsearch-compatible API.

## Design

- [Astryx](https://github.com/meta/astryx) - Meta's open-source React 19 design system, used internally for about eight years across 13,000+ apps: 150+ accessible components, CSS-variable theming, dark mode, templates, and a CLI. It ships pre-built CSS, so you need no build plugin, and you can override styles with Tailwind, CSS modules, or plain CSS. You can compose its internal building blocks directly or use `swizzle` to copy a component's source into your project. The docs and CLI are built so coding agents can use it as well as people. Beta. MIT.
- [Impeccable](https://github.com/pbakaus/impeccable) - Agent skill with 24 design commands (critique, audit, polish, harden, and more) that steer coding agents away from generic AI styling, plus a no-LLM CLI and browser extension with 62 rules that flag common AI design tells.
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) - Agent Skills that give coding agents an art direction, real reference images, and a browser check of their own output, so generated frontends don't look like generic AI landing pages.
- [unslop](https://github.com/heydamir/unslop) - Claude Code and Codex skill (`/unslop`) that turns vibecoded, AI-looking UI into a designed interface: it audits the slop (purple gradients, glows, emoji labels, shouty copy, uneven spacing), proposes a direction drawn from your product before editing, then fixes the screen pass by pass (spacing, color, icons, copy, type, layout, details, visuals, motion). Works in any stack or on a live site from a URL, and can render a short before-and-after video (needs Playwright and ffmpeg). CC BY 4.0.

## Product & Startups

- [Franco](https://github.com/GortexAI/franco) - Open-source outbound sales agent that runs locally on your Claude Code or Codex subscription: finds prospects, drafts sourced cold email sequences, sends from your mailbox, and handles replies, with human approval of every email by default.
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - Corey Haines' library of 50+ marketing Agent Skills for Claude Code, Codex, Cursor, and other Agent Skills hosts, covering CRO, copywriting, SEO and AI search, paid ads, A/B testing, analytics, email, pricing, launches, and sales/GTM. A shared `product-marketing` skill holds your product, audience, and positioning so every other skill reads it first, and a tools registry adds integration guides and zero-dependency CLIs for GA4, Stripe, HubSpot, Google Ads, and more. Install with `npx skills add coreyhaines31/marketingskills` or as a Claude Code plugin. Some tool integrations are paid partner listings (disclosed). MIT.

## Learning

- [Claude How To](https://github.com/luongnv89/claude-howto) - Free, visual, example-driven guide to Claude Code from basics to advanced agents, hooks, skills, and MCP, with ten tutorial modules and copy-paste templates (commands, CLAUDE.md, hooks, subagent definitions).

## Misc

- [Git for Global Law](https://github.com/lexifina/global-law) - The law of many countries as one git history, where each country's law is a submodule and every commit is one law taking effect, so you can see what a provision said on any date and which law wrote each word. Coverage varies a lot by country (some full statute books, some only samples). Comes with a CLI (`law.py show/blame/words/diff`) and a local, read-only MCP server so Claude can check citations and look up what the law said on a given date. CC0, but each country's law text keeps its own repo's terms.
- [MacNativeGames](https://github.com/ly05010419/MacNativeGames) - Runs Zelda: Tears of the Kingdom natively on Apple silicon Macs, iPhones, and iPads (not an emulator): the game's ARM64 code runs directly, a small host answers Switch system calls, and NVN graphics are rebuilt on Metal. Bring your own game dump and keys.



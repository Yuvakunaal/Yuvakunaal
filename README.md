<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0f172a,30:312e81,70:4f46e5,100:06b6d4&text=Boggavarapu%20Yuva%20Satya%20Kunaal&fontColor=ffffff&fontSize=42&fontAlignY=38&animation=fadeIn" />

</div>

<div align="center">

<a href="https://www.linkedin.com/in/boggavarapu-yuva-satya-kunaal-127817290/">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

<a href="mailto:bhavikunaal@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<a href="https://kunaal-portfolio.vercel.app/">
  <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</a>

<a href="https://dev.to/yuva_kunaal">
  <img src="https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" />
</a>

<br/>

<a href="https://dev.to/devteam/congrats-to-the-summer-bug-smash-winners-50ei">
  <img src="https://img.shields.io/badge/🏆_Best_Use_of_Google_AI-DEV_Summer_Bug_Smash_2026-4285F4?style=for-the-badge&logo=google&logoColor=white" />
</a>

</div>

---

## 💫 Who I Am

I'm **Boggavarapu Yuva Satya Kunaal** — a **B.E. AI & Data Science graduate from CBIT** with a **9.16 CGPA**.

I don't prototype and move on. I **design, build, ship, and own** end-to-end systems — from AI pipelines and data engineering to fully deployed SaaS products with real users. Over the last year, I have focused on turning ideas into practical, production-ready products.

> **From engineer → to founder. From builder → to shipper.**

---

## 🚀 What's New

### 🏛️ Founder — SQLumina *(Deployed · Pre-Launch)*

My most ambitious product yet. **SQLumina is a large-scale SQL learning SaaS platform** — designed from the ground up to be the definitive place where people go to master SQL. Not just a query tool, but a complete learning environment.

---

### 🏆 Best Use of Google AI — Winner, DEV Summer Bug Smash 2026 *(powered by Sentry)*

Won the **Best Use of Google AI** prize in DEV's *Clear the Lineup* challenge for finding, fixing and testing a **silent data-corruption bug in n8n's AI Agent node**, and for using **Gemini** and **Sentry's Seer** to cross-check the root cause. Prize: **$200** and the **"Best Google AI Usage"** winner badge on DEV.

**The bug:** with Batch Processing on (batch size ≥ 2), two items calling tools in the same round shared one tool-call history, so one item's context leaked into the other's or was dropped. No error, no warning, just a wrong answer built from someone else's data.

**Root cause:** `executeBatch.ts` kept only the first item's `previousRequests` when merging a round, and `buildSteps.ts` spliced whatever survived into *every* item's steps with no per-item filtering.

**The fix (three small, surgical changes):** tag each tool-call step with its `itemIndex` · merge every item's history instead of keeping only the first · filter each item's history by its own index on the way back in.

**Key highlights:** Wrote a deterministic failing regression test *before* touching source; 2 new tests fail on the old code and pass on the fix, with all **338 existing agent tests** still green · Demonstrated the leak with a real-code Sentry harness: warnings and `cross_item_leak_detected: true` before, zero warnings after · **Seer** independently found the same mechanism, and its autofix shipped with **no tests**, which n8n's guidelines require · **Gemini** diagnosed the bug, explained why a partial fix would trade contamination for data loss, and reviewed the final diff; I caught one non-bug in its answer · Deliberately left the shared per-item `iterationCount` as a documented follow-up to keep the diff small and reviewable

**Stack:** TypeScript · n8n (AI Agent node) · Vitest · Sentry · Seer · Gemini

[![PR](https://img.shields.io/badge/n8n_PR_%2334360-6366f1?style=flat-square&logo=github)](https://github.com/n8n-io/n8n/pull/34360)
[![Issue](https://img.shields.io/badge/Issue_%2334359-181717?style=flat-square&logo=github)](https://github.com/n8n-io/n8n/issues/34359)
[![Winners List](https://img.shields.io/badge/DEV_Winners_List-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/devteam/congrats-to-the-summer-bug-smash-winners-50ei)
[![DEV Profile](https://img.shields.io/badge/dev.to-yuva__kunaal-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/yuva_kunaal)

---

### 🧪 QueryVerdict *(Open Source · MIT · v1.1.0)*

> **Your query passed. Did your data?**

A **SQL workspace that runs entirely in your browser tab and measures what your query did to your rows.** A query can run without an error and still be wrong: a join copies some rows and drops others, a total counts a payment twice, one NULL makes `NOT IN` return nothing. QueryVerdict counts each step with **DuckDB compiled to WebAssembly** and shows the evidence. **No backend, no account, files never uploaded.**

On the bundled practice data, a revenue query that runs cleanly reports **11134.00**; counting each purchase once gives **9004.00**. QueryVerdict finds the join fan-out and shows the exact figure.

**Two analyses:**
- **Verdict:** exact, cross-validated counts for one join (matched, multiplied and dropped rows, NULL and duplicate keys) plus a check of the expectations you declare, each held, violated with evidence, or unchecked with a reason
- **Query checks:** whole-query, step-by-step measurements across CTEs, subqueries, any number of joins, `WHERE`, `GROUP BY`, `HAVING`, `QUALIFY`, `DISTINCT`, set operations and `LIMIT`

**What it catches:** inflated `SUM`/`COUNT`/`AVG` · join fan-out and many-to-many matches · rows silently dropped · `WHERE` undoing a `LEFT JOIN` · `NOT IN` meeting a NULL · `= NULL` · `LIMIT` without `ORDER BY` · `DISTINCT` hiding copies · `AVG` skipping NULLs · keys that differ by spaces or case · `TRY_CAST` failures · the step where a result went empty

**Key highlights:** Reads **DuckDB's own parse tree** and builds read-only probes from it, instead of guessing from SQL text · Findings follow a strict **taxonomy** (confirmed issue · suspicious pattern · unsupported · expectation violation); an unsupported or unanalysed query is never reported as passing, and every report says what was *not* checked · **Query Flow** drawing the join with measured row counts · **Row tracing** from a result row back to its source rows, with copies marked · **Practice traps:** eleven broken queries beside their fixes · **CaseLink:** share a query or investigation as a link or `.qvcase` file, with consent preview, strict validation and a **Reproduce** check that compares every measurement · Folders (schema-style isolation), profiler and data-quality rules, CSV/TSV/JSON/Parquet import, charts, exports, themes and full keyboard use · **Privacy by enforcement:** engine locked down before any SQL runs (no network, only imported files readable), strict CSP, DuckDB extensions pinned and checked against SHA-256 hashes

**Built with a deliberate multi-agent engineering process:** I directed **Claude Code as implementer and Codex as an independent reviewer** under a written rulebook (`AGENTS.md`) with the maintainer approving every merge · Specs, ADR-style decision log and progress log kept in `docs/` · An agent's first review came back **NO-GO** and every finding was fixed before merge · Honesty rules: no fabricated benchmarks, tested limits only, unverified browsers and screen readers listed openly

**Verification:** **~58K lines of TypeScript** across **81 commits and 20 merged PRs** · **969 unit tests** (Vitest, including real-engine tests) · **1,068 end-to-end tests** passing in Chromium, Firefox and WebKit (Playwright, axe accessibility checks) · A **brute-force Python oracle** that independently computes the expected answers for Verdict and the demo data · Import-boundary lint (the `core` engine never depends on React) and repository, artifact and credential checks in CI

**Stack:** TypeScript · React 19 · Vite · DuckDB-WASM · CodeMirror 6 · Vitest · Playwright · Python (oracle tests) · GitHub Actions

**Architecture:**
```
Your files / SQL → DuckDB-WASM (worker, locked down) → DuckDB parse tree
                                   ├─→ Verdict       (one join, cross-validated)
                                   └─→ Query checks  (read-only probes per step)
                   → Results · Charts · Profiles → CaseLink / .qvcase (only if you share)
```

> **Status:** runs locally via `npm ci && npm run build && npm run preview`. Not deployed yet; a public site follows once browser support and dataset limits are confirmed by measurement.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/queryverdict)
[![CI](https://github.com/Yuvakunaal/queryverdict/actions/workflows/ci.yml/badge.svg)](https://github.com/Yuvakunaal/queryverdict/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/licence-MIT-blue.svg?style=flat-square)](https://github.com/Yuvakunaal/queryverdict/blob/main/LICENSE)

---

### 🔒 Local AI Interviewer *(Open Source · Released · v2.0.2)*

A **private, local-first mock interview app for tech roles** — the AI runs on your own computer through Ollama, so no account, no API key, no telemetry, and your answers never leave the machine. It asks questions aloud, listens to your typed or spoken answer, asks a follow-up when one is worth asking, and ends with a scored report that explains every mark.

**Key highlights:** Evidence-checked grading — the grader must quote your own words for every mistake it claims, and an unquotable claim is shown as unverified and never counted against you · The app, not the model, decides scores, limits, follow-ups and every state transition (deterministic scoring, documented in ADRs) · Six adaptive interview strategies (progressive, deep-dive, practical, conceptual, mixed, resume-based) with a plain-language reason for every decision · Offline resume intelligence — skills with evidence-based confidence, questions tied to real resume lines, prompt-injection text flagged and never followed · Voice questions and offline Whisper spoken answers · Optional Groq cloud mode (off until you switch it on) for machines without a GPU · Dashboard, score trends, weakest-topic practice, PDF/Markdown/JSON exports · Persisted interview state machine with compare-and-set transitions — a double click or replayed request changes nothing · 746 backend tests at 94% line coverage, CI on macOS, Windows and Linux, MIT licensed

**Stack:** Python · FastAPI · Pydantic · SQLite · Ollama (qwen3.5:4b) · faster-whisper · ReportLab · React 19 · TypeScript · Vite · Vitest

**Architecture:**
```
React UI → FastAPI → State Machine → Evaluator → LLM Gateway → Ollama (local) | Groq (opt-in)
```

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/local-ai-interviewer)
[![Latest Release](https://img.shields.io/badge/Release-v2.0.2-6366f1?style=flat-square)](https://github.com/Yuvakunaal/local-ai-interviewer/releases/latest)

---

### 🔎 Repository File Count *(Launched)*

A **browser-based GitHub repository analysis tool** that turns any public repository into an instant, structured overview — without cloning the repo, installing anything, or running a single local command.

Beyond file counting, it provides a complete snapshot of how a repository is structured and maintained.

**Key highlights:** Full recursive repository file analysis · Code vs. non-code classification · Breakdown by file extension · Config/dotfile filtering · Large-tree truncation detection · Repository health snapshot · Full pull request history with progressive loading · PR velocity metrics including median merge time, merge rate & average open-PR age · GitHub-style PR search qualifiers (`is:open`, `is:merged`, `author:`, `label:`) · Markdown export · GitHub API usage tracking · Fully client-side architecture — GitHub tokens never leave the user's device

**Stack:** TanStack Start · TypeScript · React · Tailwind CSS · GitHub REST API

[![Live App](https://img.shields.io/badge/Live_App-6366f1?style=flat-square)](https://repo-file-count.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/repo-count-pro)

---

### 🎙️ AI Interview SDK *(Open Source · Published on npm)*

An **open-source TypeScript/React SDK** for embedding AI-scored interviews directly into your own product as a single component — your backend, your API keys, your database, end to end. The maintainers never see, store, or process a single candidate's answer.

**Key highlights:** One component, two modes — `client` for instant prototyping, `server` for production · Dynamic, depth-limited follow-up engine that scales difficulty to the candidate · HMAC-signed evaluation scores that can be verified, not just trusted · Interview Simulator & Bias/Consistency Harness for fairness testing before real candidates · Five provider adapters (OpenAI, Claude, Gemini, Deepgram, ElevenLabs) with automatic failover · Session persistence with `persistKey` and a typed event stream · Opt-in integrity signals (tab-switch/paste counts) — no webcam or emotion tracking

**Stack:** TypeScript · React · Node.js · OpenAI/Claude/Gemini/Deepgram/ElevenLabs adapters · Next.js examples · pnpm monorepo · CLI + local dashboard

[![Live App](https://img.shields.io/badge/Live_App-6366f1?style=flat-square)](https://ai-interview-sdk.vercel.app)
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/org/interview-sdk)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/ai-interview-sdk)

---

### 📓 Habit Ink *(Recently Launched)*

A **minimal, intentional habit tracking SaaS** built for people who want clarity over clutter. No noise, no gamification gimmicks — just a clean daily rhythm that actually sticks. Live and growing.

[![Live App](https://img.shields.io/badge/Live_App-6366f1?style=flat-square)](https://habitink.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/Habit-ink)


---

### 🔀 AI Flowchart Studio *(Launched)*

A **production-ready AI diagram generator** that turns plain English descriptions into structured flowcharts, workflow diagrams, and system design visuals — powered by Gemini AI and a **4-stage Multi-Agent pipeline**.

- **Orchestrator Agent** → validates if the prompt can be visualized as a flowchart
- **Logic Parser Agent** → decomposes text into a structured JSON graph of Nodes & Edges
- **Generator Agent** → converts the graph into optimized Mermaid.js syntax
- **Syntax Validator** → catches rendering anomalies before output reaches the browser

**Key highlights:** BYOK (Bring Your Own Key) privacy architecture · SSE real-time streaming pipeline status · 50-step undo/redo engine · Export to PNG (3x super-scaled), SVG, or Mermaid code · Dark/Light theming

**Stack:** FastAPI (Python) · Gemini AI SDK · Vanilla JS (ES6+) · Mermaid.js · html2canvas · Glassmorphic CSS3 · Vercel (frontend) · Render/Gunicorn+Uvicorn (backend)

[![Live App](https://img.shields.io/badge/Live_App-6366f1?style=flat-square)](https://ai-flowchart-studio.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/AI-Flowchart-Studio)

---

### ⚡ CommitAI *(dev.to Gemma 4 Challenge — Badge Earned ✅)*

A **local-first AI Git assistant** that eliminates the most repetitive part of every developer's workflow — writing commit messages. CommitAI reads your staged diff, sends a focused prompt to Ollama, and generates clean Conventional Commit messages.

**Key highlights:** AI-generated Conventional Commit messages · Automatic changelog generation · PR description generation (`--pr` flag) · `prepare-commit-msg` git hook integration · Multi-model support

**Stack:** Python 3.13+ · Ollama · Gemma 4 (`gemma4:e2b`) · Rich · Git hooks

**Architecture:**
```
Staged Git Diff → CommitAI → Ollama API → Gemma 4 → AI Commit Message → Git Commit
```

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/CommitAI)

---

### 🎨 Kunaal's Illustrations *(Open Source · Released)*

An **open source Agent Skill** that guides AI agents to generate clean, bizarre, hand-drawn in-text illustrations for English articles and knowledge content. Not a generic image prompt — a full visual instruction system.

**Key highlights:** Wide-composition hand-drawn illustrations · Pure white background, sparse red/orange/blue annotations · Reference Boy & Girl character IPs · Works with Antigravity + Gemini · Designed for readability and style consistency

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Yuvakunaal/kunaal-illustrations)

---

## 🌍 Open Source Contributions

### 🏆 n8n — Silent Bug Fix in the AI Agent Node

Fixed a silent cross-item data leak in **[n8n](https://github.com/n8n-io/n8n)**'s AI Agent batch processing, with regression tests. This work won **Best Use of Google AI** at DEV Summer Bug Smash 2026 (see *What's New* above).

[![PR](https://img.shields.io/badge/PR_%2334360-n8n-6366f1?style=flat-square&logo=github)](https://github.com/n8n-io/n8n/pull/34360)
[![Issue](https://img.shields.io/badge/Issue_%2334359-181717?style=flat-square&logo=github)](https://github.com/n8n-io/n8n/issues/34359)

---

### ⚡ Agenta — Open-Source Contributor

Contributed to **[Agenta](https://github.com/Agenta-AI/agenta)**, an open-source platform for building and evaluating LLM applications.

My contribution focused on strengthening API reliability through **regression and acceptance test coverage** for the mounts file/archive endpoints.

**Contribution highlights:**
- Added regression coverage for `mtime` behavior
- Added acceptance coverage for mounts file/archive API endpoints
- Worked through maintainer and CodeRabbit review feedback
- Contribution reviewed and merged into the `release/v0.106.1` branch
- Officially recognized in Agenta's **All Contributors** list

[![Merged PR](https://img.shields.io/badge/PR_%235455-Merged-8957e5?style=flat-square&logo=github)](https://github.com/Agenta-AI/agenta/pull/5455)
[![Agenta](https://img.shields.io/badge/Agenta-Contributor-6366f1?style=flat-square&logo=github)](https://github.com/Agenta-AI/agenta)
[![Contribution](https://img.shields.io/badge/Contribution-Tests-success?style=flat-square)](https://github.com/Agenta-AI/agenta#contributors-)

---

## 🧠 Core Technical Strengths

### 💻 Programming & Backend Engineering
- **Python** — Advanced backend development, automation-first architecture, production systems
- **SQL** — Expert in query optimization, window functions, CTEs, complex JOINs, analytics pipelines
- **FastAPI & Flask** — High-performance, production-ready API services
- **Git & GitHub** — Strong version control, hooks, collaborative and open-source workflows

### 🌐 Frontend & Full-Stack
- **HTML, CSS, JavaScript (ES6+)** — Responsive, production-ready, aesthetically intentional interfaces
- **Glassmorphic UI, Dark/Light Theming, SSE** — Real-time UX, modern design patterns
- **Vibe Coding** — Rapid, intuitive product iteration with a sharp sense of feel and function

### 🧪 AI Evaluation & Quality Assurance
- **LLM Output & AI Agent Evaluation** — Checking model reasoning and agent behaviour against real evidence (logs, tool calls, test output), not surface plausibility
- **Rubric-Based Scoring & Model Comparison** — Anchored scales, paired comparisons and consistent judgments with specific written rationale
- **Behavioral Issue Analysis** — Separating confirmed failures from suspicious patterns, with reproducible evidence for each
- **Critical Verification of AI Output** — Cross-checking Gemini and Seer against the real code; caught a non-bug and a missing-tests gap in AI suggestions
- **Regression Testing & Test Design** — Failing test first, known-answer fixtures, independent oracle tests, cross-browser end-to-end suites
- **Evidence-Checked Grading** — Built systems where an AI grader must quote the user's own words before it can claim a mistake (Local AI Interviewer)
- **Technical Writing** — Clear, reproducible write-ups, PR descriptions and documented follow-ups

### 🤖 AI, GenAI & LLM Engineering
- **Large Language Models** — Claude, GPT, Gemini, Mistral, DeepSeek, LLaMA, Qwen, Gemma 4
- **Multi-Agent Orchestration** — Designing intelligent pipelines with layered, specialized agent roles
- **Prompt Engineering** — Schema-aware, deterministic, structured-output prompting at production scale
- **RAG Systems** — Retrieval-augmented pipelines for grounded, accurate, hallucination-resistant AI outputs
- **Ollama** — Local LLM deployment, model selection, offline-first AI system design

### 📊 Data, Analytics & Automation
- **Data Analysis** — Pandas, NumPy, Matplotlib, business insight extraction, pattern detection
- **Snowflake** — Cloud data warehousing, SQL-driven analytics and scalable data workloads
- **Data Engineering** — ETL/ELT pipelines, data warehousing, OCR-driven data extraction, end-to-end automated workflows
- **Automation Systems** — Certificate generation, attendance monitoring, HR workflows, Make.com

### 🏗️ SaaS & Product Building
- **End-to-end SaaS architecture** — From database schema to CI/CD and live deployment
- **BYOK (Bring Your Own Key)** — Privacy-first product design philosophy
- **Vercel + Render + Firebase + Supabase** — Production hosting, CORS, CDN, ASGI workers
- **LocalStorage-first, zero server retention** — Data ownership for users by default

---

## 🛠️ All Projects

| Project | What It Does | Stack Highlights | Status |
|---|---|---|---|
| **SQLumina** | Large-scale SQL learning SaaS platform — structured lessons, practice environments, progressive challenges | SaaS · Full-Stack | 🟡 Deployed · Pre-Launch |
| **QueryVerdict** | Browser-only SQL workspace that measures what a query did to its rows: join fan-out, double-counted totals, `NOT IN` NULL traps. Verdict + Query checks, row tracing, CaseLink sharing. 969 unit + 1,068 e2e tests | TypeScript · React · DuckDB-WASM · Playwright · Vitest | 🟢 Open Source · v1.1.0 |
| **Local AI Interviewer** | Private, local-first mock interview app — evidence-checked grading, adaptive follow-ups, offline resume intelligence, voice answers, scored reports. Runs on your own machine via Ollama | Python · FastAPI · SQLite · Ollama · React · TypeScript | 🟢 Open Source · Released |
| **Repository File Count** | Browser-based GitHub repository analyzer — file composition, code/non-code breakdown, repo health, PR analytics & search | TanStack Start · TypeScript · React · Tailwind CSS · GitHub API | 🟢 Live |
| **AI Interview SDK** | Open-source SDK for embedding AI-scored, rubric-based interviews into any app — client & server modes, fairness testing built in | TypeScript · React · OpenAI/Claude/Gemini/Deepgram/ElevenLabs | 🟢 Published on npm |
| **Habit Ink** | Minimal habit tracking SaaS — clarity-first design, real daily consistency | SaaS · Full-Stack | 🟢 Live |
| **AI Flowchart Studio** | Text → diagrams via Gemini AI + 4-stage multi-agent pipeline. Export PNG/SVG/Mermaid | FastAPI · Gemini · Mermaid.js · SSE | 🟢 Live |
| **CommitAI** | Local AI Git assistant — staged diffs → Conventional Commits, changelogs, PR descriptions | Python · Ollama · Gemma 4 · Rich | 🏅 dev.to Badge |
| **Kunaal's Illustrations** | Open source Agent Skill — guides AI to generate hand-drawn in-text illustrations with consistent style and character IPs | Agent Skill · Gemini · Antigravity | 🟢 Released |
| **Query Forge AI** | Production NL→SQL engine with schema-aware prompting | FastAPI · MySQL · Mistral | ✅ Complete |
| **AnalyzeQuestion** | AI-driven coding pattern detection via RAG pipeline | RAG · LLM · Python | ✅ Complete |
| **ERP Academic Intelligence Engine** | Automated ETL + OCR system — saves 8+ hours weekly | ETL · OCR · Python | ✅ Complete |
| **ChatWithPDF** | PDF Q&A system with OCR grounding and LLM accuracy | RAG · OCR · LLM | ✅ Complete |
| **AI Voice Desktop Assistant** | Privacy-first voice agent with sub-second response time | Python · Local LLM · TTS/STT | ✅ Complete |
| **Automation Systems** | Certificate generation, attendance monitoring, HR workflow automation | Python · Make.com | ✅ Complete |

---

## 📄 Publication

**GodForge: A Hybrid Multi-agent Framework for Execution-Driven Workflow Automation in Visual Studio Code**
Yuva Satya Kunaal Boggavarapu
📚 *Intelligent Strategies for ICT* — ICTCS 2025, Springer LNNS, vol. 1983 (2026), pp. 369–386

[![DOI](https://img.shields.io/badge/DOI-10.1007%2F978--3--032--31119--1__35-blue)](https://doi.org/10.1007/978-3-032-31119-1_35)

> GodForge closes the "suggestion-only" gap in AI coding tools by turning LLMs from passive assistants into accountable executors. It pairs deterministic logic for structural tasks (file edits, Git operations, commits) with narrowly-scoped LLM use, and adds a cross-agent, snapshot-based undo system so every AI-driven action stays reversible — built as a native VS Code extension for real developer workflows.

**Keywords:** Hybrid execution model · Multi-agent systems · LLM assistance · IDE integration · Undo safety mechanisms · Workflow automation

<details>
<summary>📖 BibTeX</summary>

```bibtex
@incollection{boggavarapu2026godforge,
  title     = {GodForge: A Hybrid Multi-agent Framework for Execution-Driven Workflow Automation in Visual Studio Code},
  author    = {Boggavarapu, Yuva Satya Kunaal},
  booktitle = {Intelligent Strategies for ICT},
  series    = {Lecture Notes in Networks and Systems},
  volume    = {1983},
  pages     = {369--386},
  year      = {2026},
  publisher = {Springer, Cham},
  doi       = {10.1007/978-3-032-31119-1_35}
}
```
</details>

---

## 🏆 Competitive & Professional Credentials

- 🎓 **B.E. AI & Data Science — CBIT** · Final CGPA: **9.16 / 10**
- 💻 **200+ LeetCode problems solved** (Top 18%)
- ⭐ **HackerRank Master** — Python 5★ · Problem Solving 4★
- 🍴 **CodeChef 2★ Rated Coder**
- 🏆 **Best Use of Google AI — Winner, DEV Summer Bug Smash 2026** (powered by Sentry) · $200 prize + "Best Google AI Usage" badge · [PR #34360](https://github.com/n8n-io/n8n/pull/34360) · [Winners List](https://dev.to/devteam/congrats-to-the-summer-bug-smash-winners-50ei)
- 🏅 **dev.to Gemma 4 Challenge — Completion Badge Earned** (CommitAI)
- 📜 Certified by **HackerRank, IBM, Infosys, Salesforce, NASSCOM, IIT Hyderabad**, CBIT GenAI Program

---

## 🎯 What I'm Ready For

**Target Roles**
- AI Evaluation / AI Training Specialist
- GenAI / AI Engineer
- Data Engineer · Data Analyst
- SaaS Founder / Indie Builder
- Automation Engineer (Make.com / n8n)
- Full-Stack AI Product Developer

**What I Bring**
- End-to-end product ownership — idea → architecture → deployment → users
- Evidence-based AI evaluation: rubric scoring, behavioral issue analysis, reproducible findings
- Multi-agent AI system design and orchestration
- Production data pipelines and intelligent automation
- A sharp eye for UX, performance, and reliability
- Proven track record of shipping real, usable products

---

## 🎯 Skills and Expertise

### 🧪 AI Evaluation & QA

![LLM Evaluation](https://img.shields.io/badge/LLM_Output_Evaluation-6366f1?style=for-the-badge)
![Agent Evaluation](https://img.shields.io/badge/AI_Agent_Evaluation-4F46E5?style=for-the-badge)
![Rubric Scoring](https://img.shields.io/badge/Rubric--Based_Scoring-0EA5E9?style=for-the-badge)
![Model Comparison](https://img.shields.io/badge/Model_Comparison-06B6D4?style=for-the-badge)
![Behavioral Analysis](https://img.shields.io/badge/Behavioral_Issue_Analysis-8B5CF6?style=for-the-badge)
![Data Annotation](https://img.shields.io/badge/Data_Annotation-14B8A6?style=for-the-badge)
![Quality Assurance](https://img.shields.io/badge/Quality_Assurance-22C55E?style=for-the-badge)
![Technical Writing](https://img.shields.io/badge/Technical_Writing-F59E0B?style=for-the-badge)
![Root Cause Analysis](https://img.shields.io/badge/Root_Cause_Analysis-EF4444?style=for-the-badge)

### ⚡ Core Languages

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)


### 🚀 Backend & APIs

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)


### 🗄️ Databases & Storage

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)


### 🤖 Data Analysis

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)


### 🛠️ Developer Tools

![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![CLI](https://img.shields.io/badge/CLI-121011?style=for-the-badge&logo=gnubash&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)


### 🎨 Design & Deployment

![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Framer](https://img.shields.io/badge/Framer-000000?style=for-the-badge&logo=framer&logoColor=white)


### ☁️ Cloud & Infrastructure

![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Fly.io](https://img.shields.io/badge/Fly.io-8B5CF6?style=for-the-badge&logo=flydotio&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)


### 📨 Communication & Auth

![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white)


### ⚙️ Modern AI Stack

![Claude](https://img.shields.io/badge/Claude-F97316?style=for-the-badge&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=for-the-badge&logo=openai&logoColor=white)
![Seer](https://img.shields.io/badge/Sentry_Seer-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=for-the-badge&logoColor=white)
![Qwen](https://img.shields.io/badge/Qwen-FF6A00?style=for-the-badge&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white)
![Kimi](https://img.shields.io/badge/Kimi-4F46E5?style=for-the-badge&logoColor=white)

---

## 📊 GitHub Stats

<div align="center">

![](https://github-readme-stats.vercel.app/api?username=Yuvakunaal&theme=tokyonight&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://nirzak-streak-stats.vercel.app/?user=Yuvakunaal&theme=tokyonight&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=Yuvakunaal&theme=tokyonight&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

</div>

---

## ✍️ Dev Quote

<div align="center">

![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical&quote=Perfection%20is%20achieved%20not%20when%20there%20is%20nothing%20more%20to%20add,%20but%20when%20there%20is%20nothing%20left%20to%20take%20away.)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1,8b5cf6,06b6d4&height=100&section=footer" />

**Boggavarapu Yuva Satya Kunaal** · Building real systems. Shipping real products. Making real impact.

</div>

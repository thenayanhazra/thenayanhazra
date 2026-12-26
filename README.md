# Nayan Hazra

Security leader. I work where AI systems meet real infrastructure, and where risk has to be explained to a board as clearly as it is fixed in code.

The repositories below are an assessment kit, the governance framework it reports against, the tools it runs, a guide for people building a career in the field, and a hybrid job-discovery and fitment engine. Each one began as a question I wanted answered with evidence rather than opinion.

## Start here

- **Explore everything in one place:** Visit the interactive [**AI & Agent Security Suite Hub**](https://thenayanhazra.github.io/) for the 4-layer threat-to-control explorer, empirical studies, and all 8 live browser apps.
- **Security & platform engineers:** Try [`agentlint`](https://thenayanhazra.github.io/agentlint/) in the browser (WASM playground), install via `brew install thenayanhazra/tap/agentlint` / VS Code extension / `pre-commit` / `agentlint mcp`, or run [`ai-security-assessment`](https://github.com/thenayanhazra/ai-security-assessment) against the live [`vulnerable-ai-agent-sandbox`](https://github.com/thenayanhazra/vulnerable-ai-agent-sandbox).
- **CISOs, architects & GRC leads:** Explore the 40-control [`ai-security-governance`](https://thenayanhazra.github.io/ai-security-governance/) interactive selector, export tamper-evident EU AI Act & ISO/IEC 42001 audit packs (`ai-assess export-audit-pack`), and read the [five-stage end-to-end case study](https://github.com/thenayanhazra/ai-security-assessment/blob/main/docs/end-to-end-case-study.md).
- **Security learners & job seekers:** Browse 20 career paths and 40 interview Q&As in [`security-career-paths`](https://thenayanhazra.github.io/security-career-paths/), then match open roles in [`ai-job-crawler`](https://thenayanhazra.github.io/ai-job-crawler/).

## Selected work

| Project | What it answers | Stack |
|---|---|---|
| [**AI Security Assessment**](https://github.com/thenayanhazra/ai-security-assessment) | Is this AI agent platform safe to run, and what should we fix first? One command runs the four tools below against infrastructure, instruction files, tool servers and the model, posts sticky PR regression comments, and exports executive HTML/PDF reports plus tamper-evident EU AI Act & ISO/IEC 42001 auditor evidence packs. ([End-to-end case study](https://github.com/thenayanhazra/ai-security-assessment/blob/main/docs/end-to-end-case-study.md) · [live sample report](https://thenayanhazra.github.io/ai-security-assessment/) · [vulnerable sandbox](https://github.com/thenayanhazra/vulnerable-ai-agent-sandbox)) | Python · Docker |
| [**AI Security Governance**](https://github.com/thenayanhazra/ai-security-governance) | How should an organisation govern AI that takes actions, and how does a board know it is working? A risk framework, 40 controls mapped to NIST AI RMF, ISO 42001, the EU AI Act, OWASP and MITRE ATLAS, a board reporting pack and a supply-chain policy for MCP servers. ([Interactive control selector](https://thenayanhazra.github.io/ai-security-governance/)) | Framework · Policy · OPA |
| [**AI Threat Modelling Engine**](https://github.com/thenayanhazra/ai-threat-modelling-engine) | What can go wrong in this architecture, and what should we fix first? Turns diagrams and infrastructure-as-code into STRIDE and MITRE ATLAS AI/agentic findings, attack paths, architecture diffs, MITRE ATT&CK mappings, SARIF and an executive PDF. ([Live sample report](https://thenayanhazra.github.io/ai-threat-modelling-engine/)) | Python · FastAPI · Docker |
| [**MCP Adversarial Harness**](https://github.com/thenayanhazra/mcp-adversarial-harness) | Can a tool server talk an AI agent into acting against its user? Probes MCP servers for prompt injection, tool poisoning, rug-pull mutations and confused-deputy attacks, with SARIF output. ([Live sample report](https://thenayanhazra.github.io/mcp-adversarial-harness/) · [15-server / 239-tool Docker audit](https://github.com/thenayanhazra/mcp-adversarial-harness/blob/main/docs/ecosystem-audit-2026-12.md)) | Python · Docker |
| [**agentlint**](https://github.com/thenayanhazra/agentlint) | Is the instruction file your agent just loaded safe to trust? A Rust & WASM static analyser for SKILL.md, AGENTS.md, IDE rules and MCP configs (CLI, VS Code/Cursor extension, `pre-commit` hook, and `agentlint mcp` server) catching hidden Unicode, override attempts and exfiltration patterns. ([Live WASM playground](https://thenayanhazra.github.io/agentlint/) · [480-repo empirical study](https://github.com/thenayanhazra/agentlint/blob/main/docs/empirical-study-2026-12.md)) | Rust · WASM · VS Code · MCP |
| [**LLM Prompt Injection Fuzzer**](https://github.com/thenayanhazra/llm-prompt-injection-fuzzer) | How often does this model follow an attacker instead of its instructions? Runs 56 injection techniques across eight categories (including indirect RAG and multi-turn attacks) and reports bypass rates per category, with SARIF output. ([Live sample report](https://thenayanhazra.github.io/llm-prompt-injection-fuzzer/)) | Python |
| [**Security Career Paths**](https://github.com/thenayanhazra/security-career-paths) | Where should someone start in security, and how do they grow? Twenty paths across defence, offence, engineering, governance and AI security, with entry routes, progression, certifications, a 40-question interview prep hub and free resources for beginners and intermediates. ([Live site](https://thenayanhazra.github.io/security-career-paths/)) | Guide |
| [**AI Job Crawler**](https://github.com/thenayanhazra/ai-job-crawler) | Which open roles actually fit my profile and resume without manual board-hopping? Crawls public ATS boards and remote feeds and scores roles with a hybrid deterministic and BYOK LLM engine, runnable via CLI or zero-install browser GUI. ([Live web GUI](https://thenayanhazra.github.io/ai-job-crawler/)) | Python · FastAPI · Pages |

### How the AI security suite connects

```mermaid
flowchart LR
  subgraph Tools["Four testing layers"]
    direction TB
    T1["AI Threat Modelling Engine<br/>Architecture and IaC"]
    T2["agentlint<br/>Instruction files and configs"]
    T3["MCP Adversarial Harness<br/>MCP tool servers"]
    T4["LLM Prompt Injection Fuzzer<br/>Model and prompts"]
  end

  A["AI Security Assessment<br/>Orchestrator and<br/>executive report"]
  G["AI Security Governance<br/>40 controls, 13 KRIs and<br/>board reporting"]

  T1 & T2 & T3 & T4 --> A
  A -- "maps findings" --> G
```

**Start with the worked walkthrough:** [End-to-end case study: assessing an AI agent platform across all five layers](https://github.com/thenayanhazra/ai-security-assessment/blob/main/docs/end-to-end-case-study.md) — real commands and outputs from threat modelling, static analysis, MCP probing, prompt fuzzing, and executive governance mapping.

## What I focus on

- **AI and agent security.** Prompt injection, tool and supply-chain trust, and the guardrails that hold up in production.
- **Threat modelling at the speed of delivery.** Findings tied to evidence, ranked by consequence, and written so engineers and executives read the same page.
- **Security architecture and governance.** Turning frameworks into decisions people can act on.

## Credentials

CISM · CDPSE · TOGAF · API Security Architect · ITIL · PRINCE2 · Certified Scrum Master · Six Sigma Green Belt

## Elsewhere

[thenayanhazra.com](https://thenayanhazra.com) · [X / @thenayanhazra](https://x.com/thenayanhazra)

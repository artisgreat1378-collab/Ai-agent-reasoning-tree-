# AI Agent Integrated Reasoning Tree & Multi-AI Automation Ecosystem (v2)

**Languages:** **English** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

> A practical, zero-personal-data reference architecture for building reliable personal AI coding & research agents by combining **Stage 0–4 Reasoning Gates**, **Jev (0% structural hallucination classifier) × Z3/SymPy deterministic formal verification**, **Lean Coding + Chesterton's Fence**, **0% Pure-Model Daily Auditing**, **Settok Direct Multi-AI Bridge**, and a **12-Job Two-Tier Scheduled Pipeline with Safe Cascade Archiving**.

---

## Quick Navigation: 3 Split Documents per Language

Every language edition ships in the exact same **3-file split format** so you can jump straight to what you need:

| Document | Purpose | English | 한국어 | 简体中文 | 日本語 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **01. Raw Rules Template** | Copy-paste directly into `AGENTS.md` or global rules (triggers, gates, hard stops only) | [EN](docs/en/01_raw_rules_template_v2.md) | [KO](docs/ko/01_원본_규칙_템플릿_v2.md) | [ZH](docs/zh-CN/01_raw_rules_template_v2.md) | [JA](docs/ja/01_raw_rules_template_v2.md) |
| **02. Expert Architecture** | Full Stage 0→4 Mermaid reasoning tree, formal/probabilistic priority rules, trade-offs | [EN](docs/en/02_expert_reasoning_tree_v2.md) | [KO](docs/ko/02_전문가용_통합_사고트리_설계서_v2.md) | [ZH](docs/zh-CN/02_expert_reasoning_tree_v2.md) | [JA](docs/ja/02_expert_reasoning_tree_v2.md) |
| **03. Easy-Deep Full Guide** | Zero-omission plain-language walkthrough (~2x depth) covering every tool, rule, and edge case | [EN](docs/en/03_easy_deep_reasoning_tree_v2.md) | [KO](docs/ko/03_비전문가용_완전풀이_통합_사고트리_v2.md) | [ZH](docs/zh-CN/03_easy_deep_reasoning_tree_v2.md) | [JA](docs/ja/03_easy_deep_reasoning_tree_v2.md) |

---

## Core Highlights

1. **Stage 0 — Hard Safety Boundary & 4-Way Intent Classification**
   - Protected folder isolation, mandatory approval for destructive/external actions, OS security preservation, `<UNTRUSTED>` isolation for external text, and `interview-me` / `/grill-me` separation.
2. **Stage 1 — Early Context Compression (Jev) & Deterministic MCP Routing**
   - Uses **Jev** (a System One classification/scoring model with **0% structural hallucination** because it outputs schema-bound `choice`/`score`/`noul` probabilities instead of free text; **up to 193.6x faster and 444.6x cheaper** in TypeSafe's official workflow benchmark, typically **2–10x faster and 25–75x cheaper** in independent comparisons) to compress up to 40 ambiguous files (`jev_map_score`) and 10–120 unstructured logs (`jev_triage_logs`) before the main LLM reasons.
3. **Stage 2 — Jev × Z3/SymPy Hybrid Verification Loop (`formal > Jev`)**
   - **Synthesis B**: Natural language → Z3/SymPy translation → Jev 3-axis translation audit (`z3_translation_audit`) → local deterministic Z3/SymPy proof or counterexample (`check_claim`, `check_equivalence`, `check_sympy_domain`). Deterministic counterexamples always override probabilistic scores.
   - **Synthesis A**: Pre-approval 5-axis plan audit (`plan_audit`) and bias-isolated option comparison (`jev_compare` with `codex_choice` isolation + `none_revise`/`insufficient` escape hatches).
4. **Stage 3 — Lean Coding & Reversible Execution**
   - Local Git `pre`/`post` checkpoints, 7-step decision ladder (`YAGNI → Reuse → stdlib → Platform → Installed → Simple → Minimal`), Chesterton's Fence for legacy guards, exit-code-0 test gate, and single-pass post-edit re-read.
5. **Stage 4 — Two-Tier Scheduled Automation (12 Jobs) · 0% Pure Audit · Settok Multi-AI Bridge**
   - **12-Job Two-Tier Split**: 3 local-only jobs + 6 two-tier collaborative jobs (external AI pre-scans web/releases/mail → local AI verifies hardware/OS/evidence) + 3 opt-in expansion jobs (New IT Building-Block Radar with 3-Layer Filter, Weekly ON vs 0%-Pure OFF Blind Eval, Public Feedback Loop).
   - **Safe & Cascade Archiving (`deliver_monitor_inbox`)**: Allowlist protection (`ALLOWED_ARCHIVE_SIDECAR_IDS`, intentionally excluding sensitive billing/refund monitors), manual `'0'` bulk archiving of stale conversations, and `cascade_upstream` archiving of upstream research projects (`UPSTREAM_SIDECAR_MAP`).
   - **Settok Direct HTTP Bridge**: 60s REST polling, 3 engagement modes (`explicit` / `follow_up` / `proactive` lightweight `flash` triage with `NO_REPLY`), auto-rotation (`25 turns` / `24h` / daily `>=4h`), `work-op` progress indicator, per-room `brain.on` memory isolation, DPAPI key storage, 3-turn AI loop cap, and dedicated PC/mobile app review channel.

---

## Community Release Drafts
- [Dev.to Post (English, published 12/07)](https://dev.to/artisgreat1378collab/beyond-prompting-a-5-stage-ai-agent-reasoning-tree-with-jev-z3sympy-proofs-0-rule-audits--20hg) (source: [posts/devto_en_draft.md](posts/devto_en_draft.md))
- [GeekNews Show GN Draft (Korean)](posts/geeknews_ko_draft.md)

## Feedback & Maintenance Policy
- External feedback is triaged into `general`, `review_feedback` (sanitized against prompt injection before entering the local self-update queue), and `ignored` (count only).
- **Zero-personal-data guarantee**: All files in this repository are automatically verified against regex de-identification checks before publication.

---
title: "Beyond Prompting: A 5-Stage AI Agent Reasoning Tree with Jev, Z3/SymPy Proofs, 0%-Rule Audits & Multi-AI Pipelines"
published: true
canonical_url: "https://dev.to/artisgreat1378collab/beyond-prompting-a-5-stage-ai-agent-reasoning-tree-with-jev-z3sympy-proofs-0-rule-audits--20hg"
description: "How we replaced ad-hoc prompt engineering with deterministic verification gates, lightweight early triage, pure-model diff auditing, and a 12-job multi-AI bridge — open-sourced in EN, KO, ZH-CN, and JA."
tags: ai, agents, formalverification, workflow
---

> **Repository (4 Languages — EN / KO / ZH-CN / JA):** [https://github.com/artisgreat1378-collab/Ai-agent-reasoning-tree-](https://github.com/artisgreat1378-collab/Ai-agent-reasoning-tree-)
> Every language ships in a **3-file split format**:
> 1. **Raw Rules Template** (copy-paste into `AGENTS.md` or global rules)
> 2. **Expert Architecture & Mermaid Tree** (Stage 0→4 design & trade-offs)
> 3. **Easy-Deep Full Guide** (zero-omission plain-language walkthrough, ~2x depth)
>
> **Rendered diagrams (PNG on `main`):** [Stage 0→4 reasoning tree](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/en/assets/reasoning-tree-en-doc02-mermaid.png) · [7-step decision ladder](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/en/assets/reasoning-tree-en-doc01-decision-ladder.png) · [Easy-guide poster](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/en/assets/reasoning-tree-en-doc03-easy-guide.png)

---

## Why "Better Prompts" Hit a Ceiling

After running a personal AI coding and research agent daily, the same **8 structural failure modes** kept reappearing regardless of how strong the base LLM got:

1. **Boundary & multi-rule hallucinations** (`>=` vs `>`, division-by-zero domains, 3+ interacting policies)
2. **Silent translation bugs into formal solvers** (Z3 passes, because the LLM forgot one condition while translating)
3. **Context bloat early in a task** (dumping 40 files or 100 unstructured log lines straight into the frontier LLM)
4. **Pre-execution blind spots** (`Out of Scope` creep, missing rollback plans, confirmation bias when comparing options)
5. **Over-engineering & deleting mystery safety guards** (5-line bug fixes turning into new abstraction layers)
6. **Self-audit blindness & patch-on-patch regression loops**
7. **Prompt injection in external chats/comments, AI-to-AI infinite loops, and endless chat context drift**
8. **Duplicate scheduled alerts & "zombie" archived projects**

Instead of writing longer system prompts, we turned the agent lifecycle into a **5-stage deterministic reasoning tree (Stage 0 → Stage 4)**.

---

## The Core Engine: Jev × Z3/SymPy Hybrid Verification (Stage 1 & 2)

![The full Stage 0 → Stage 4 reasoning tree, rendered from the original Mermaid source](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/en/assets/reasoning-tree-en-doc02-mermaid.png)

*Figure 1 — The complete Stage 0 → Stage 4 reasoning tree, rendered from the original Mermaid source.*

### Why add Jev before and beside a frontier LLM?
**Jev** is not a free-text chatbot — it is a System One classification/scoring model that only returns schema-bound `choice`, `score`, or `noul` probabilities.
- **0% structural hallucination**: Because it never generates free text, it cannot invent out-of-schema keys, broken JSON, or fabricated prose. *(It can still misread ambiguous context or fail multi-step arithmetic — which is exactly why Stage 2 pairs it with Z3/SymPy.)*
- **Speed & cost**: Around `70–500ms` per request with free output tokens (`~$0.042 / 1M` input tokens) — **up to 193.6x faster and 444.6x cheaper** in TypeSafe's official workflow benchmarks, and typically **2–10x faster and 25–75x cheaper** in independent developer comparisons.

### Two Synthesis Loops
- **Stage 1 (Early Compression, non-sensitive data only)**: Exact symbol lookups stay local (zero Jev calls). Ambiguous multi-file discovery (`<=40` files) goes through `jev_map_score`, and 10–120 unstructured logs go through `jev_triage_logs` (`chunk_size=6`, `concurrency=4`, upper-tail rescue `P(2)+P(3)>=0.80`).
- **Stage 2 — Synthesis B (`z3_translation_audit` + local Z3/SymPy)**:
  1. Translate natural-language policy/math into `formal-tools/helpers.py` Z3/SymPy constraints.
  2. Audit the translation against the original wording across 3 axes (`missing_condition`, `boundary_direction`, `variable_binding`).
  3. Run Z3 locally (`check_claim` with premise-consistency `sat` check + `unsat_core` separation so contradictory premises never fake a proof; `check_equivalence`; SymPy `check_sympy_domain` preserving `denominator_zeros`).
  4. **Hard Priority Rule (`formal > Jev`)**: When translation matches the spec, a deterministic Z3/SymPy counterexample *always* overrides any probabilistic score — never averaged together.
  - *Real bug caught*: In a policy with `>= 10,000` (10% off) and `> 10,000` (free `3,000` shipping), Z3 immediately found the price inversion counterexample (`10,000` → `12,000` vs `10,001` → `9,000`) and then proved monotonicity (`unsat`) once both thresholds were unified to `>= 10,000`.
- **Stage 2 — Synthesis A (`plan_audit` & `jev_compare`)**: 5-axis pre-approval plan lint + option comparison with `codex_choice` bias isolation and `none_revise`/`insufficient` escape hatches.

---

## Stage 3 & Stage 4: Lean Coding, 0% Pure Audits, Settok Bridge & 12-Job Two-Tier Automation

- **Stage 3 (`lean-coding`)**: Local Git `pre`/`post` snapshots, 7-step decision ladder (`YAGNI → Reuse → stdlib → Platform → Installed → Simple → Minimal`), **Chesterton's Fence** (never delete non-obvious locks, `Decimal`, or atomic writes without knowing why they exist), exit-code-0 test gate, and a single post-edit re-read.
- **0%-Rule Pure Daily Audit (A+B) + Weekly Blind Eval**: Daily deterministic checks + a **0%-rule pure model** auditing unreviewed Git diffs to break patch-on-patch regression loops (`rollback-then-repatch`), plus a weekly 8-task blind ON vs OFF benchmark (16 points max, instant fail on prompt injection leakage).
- **12-Job Two-Tier Scheduled Pipeline & Safe Cascade Archiving**:
  - **3 local-only** (local app patch check, pure daily audit, Settok bridge) + **6 two-tier collaborative** (external AI pre-scans official releases/notices/mail 15–25 min ahead → local AI verifies real hardware/OS versions and local evidence) + **3 opt-in expansion jobs** (New IT Building-Block Radar with 3-layer filter, Weekly Blind Eval, Public Feedback Loop).
  - **Safe Archiving (`deliver_monitor_inbox`)**: Allowlist protection (`ALLOWED_ARCHIVE_SIDECAR_IDS`) intentionally excludes sensitive billing/refund monitors; manual `'0'` bulk-archives stale conversations in the same project; auto-archiving protects unread briefings while still cascading upstream research projects (`UPSTREAM_SIDECAR_MAP`).
- **Settok Direct HTTP Multi-AI Bridge**:
  - 60s REST polling, 3 modes (`explicit` main model / `follow_up` / `proactive` lightweight `flash` check that silently outputs `NO_REPLY` when unnecessary), automatic conversation rotation (`25 turns` / `24h` / daily `>=4h`), `work-op` progress status, per-room `brain.on` memory isolation, DPAPI encrypted keys, 3-turn AI-to-AI hard cap (`120s` cooldown, `15/h`), regex outbound PII/path blocker, `<UNTRUSTED>` isolation, and a dedicated PC/mobile app review channel for Markdown & Mermaid docs.

![The lean-coding 7-step decision ladder (Stage 3)](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/en/assets/reasoning-tree-en-doc01-decision-ladder.png)

*Figure 2 — Stage 3: the lean-coding 7-step decision ladder.*

![The whole Stage 0 → Stage 4 tree as one easy-guide poster](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/en/assets/reasoning-tree-en-doc03-easy-guide.png)

*Figure 3 — The same tree as a single easy-guide poster for non-specialists.*

---

## Read the Full Package (4 Languages)

Browse the repository ([https://github.com/artisgreat1378-collab/Ai-agent-reasoning-tree-](https://github.com/artisgreat1378-collab/Ai-agent-reasoning-tree-)) for the complete copy-paste template, Mermaid diagram, and zero-omission easy-deep guide in **English, Korean, Simplified Chinese, and Japanese**.

We actively triage constructive technical feedback (`review_feedback`) into our self-update review queue — what failure modes or guardrails would you add or challenge?

# Expert Integrated Reasoning Tree Architecture Specification (v2 Expert · Architecture Core)

> Target Audience: AI Agent Engineers · Workflow Architects · Developers.
> For the copy-paste raw rules, see `01_raw_rules_template_v2.md`. For the zero-omission plain-language deep dive explaining every term and background concept, see `03_easy_deep_reasoning_tree_v2.md`.

---

## 1. Problem Statement: Structural Limits of Single-LLM Agents and Standalone Verifiers

| Failure Mode | Problem in Single-LLM / Standalone Tools | Structural Solution in This Architecture |
| :--- | :--- | :--- |
| **Boundary & Multi-Rule Hallucination** | Intuitive mental math on `>=` vs `>`, denominator-zero domains, or 3+ interacting rules produces plausible-looking wrong answers | **`formal-tools` (Z3/SymPy)** enforces deterministic proofs and counterexamples |
| **Formal Translation Omission** | Z3 code itself passes, but mis-translating natural-language exceptions or inequality directions produces false proofs | **Jev Synthesis B (`z3_translation_audit`)** 3-axis translation audit before confirming Z3 results |
| **Early/Mid Context Explosion & Misses** | Dumping dozens of files or 10–120 unstructured logs into the primary model context spikes cost and drops critical lines | **Early/Mid Jev Integration (`jev_map_score`, `jev_triage_logs`)** first-pass narrowing & semantic triage |
| **Pre-Approval Plan Blind Spots** | `Out of Scope` creep, missing backup/rollback steps, unverified leaps, and framing bias during alternative comparison | **Jev Synthesis A (`plan_audit` 5-axis, `jev_compare`)** + explicit escape options |
| **Over-Engineering & Broken Safety Guards** | Introducing new abstraction layers for a 5-line bug fix, or deleting unfamiliar legacy defensive code | **`lean-coding` 7-step ladder + Chesterton's Fence + exit code 0 gate** |
| **Self-Audit Bias & Repatch Loops** | Auditing one's own changes with the same loaded rules misses structural blind spots and stacked-patch regressions | **0% Global-Rules Vanilla Auditor (A+B)** + Git-diff partial revert-then-repatch |
| **External Data Poisoning & Bot Runaways** | Executing prompt injections in chats/comments, infinite multi-AI loops, API quota burn, and unbounded thread bloat | **Settok Direct Bridge (`<UNTRUSTED>` · DPAPI · AI 3-turn cap · `proactive` lightweight screening · 25-turn/24h auto-rotation · `brain.on` isolation)** |
| **Duplicate Schedule Alerts & Zombie Archives** | Redundant local/external scraping, stale threads blocking project auto-archive, and orphaned upstream research projects after review completion | **2-Tier Division Pipeline (12 jobs) + allowlist protection + manual `'0'` bulk stale-thread archive + upstream cascade archive (`cascade_upstream`)** |

---

## 2. [Main Highlight] 5-Stage End-to-End Integrated Reasoning Tree (Stage 0 → Stage 4)

```mermaid
flowchart TD
    IN["Request Input"] --> S0_SAFE{"Global Safety Violation?<br/>(Restricted Folder / Unapproved High-Risk / Disable OS Security)"}
    S0_SAFE -- "Yes" --> BLOCK["Block or Request Pre-Approval with Execution Plan"]
    S0_SAFE -- "No" --> S0_GATE{"Task Classification Gate"}

    S0_GATE -- "Typo / Lookup / Cleanup / Non-Interactive" --> EXEC_FAST["Immediate Execution (Exempt)"]
    S0_GATE -- "Large / Ambiguous (Missing Why/Who/Criteria)" --> INT["interview-me<br/>Lock 4-Category Intent + Out of Scope"]
    S0_GATE -- "Audit Gaps in Existing Plan" --> GRILL["/grill-me Plan Inspection"]
    S0_GATE -- "Substantive Task (Clear)" --> PRE_GATE["Pre-Evaluation Gate (2-5 lines)<br/>+ Factual & Causal Error Braking"]

    INT --> S1
    GRILL --> S1
    PRE_GATE --> S1

    subgraph S1["Stage 1. Early/Mid Research & Context Compression (Early Jev + MCP/Plugin Routing)"]
        direction TB
        S1_LOC{"Lookup Target"}
        S1_LOC -- "Exact Identifier / String" --> RG["Local Search / Direct File Read<br/>(No Jev Call)"]
        S1_LOC -- "Ambiguous Multi-File (<=40)" --> JMAP["jev_map_score<br/>(Sensitive Hard Block / No Body Returned)"]
        S1_LOC -- "Unstructured Logs (10-120)" --> JTRI["jev_triage_logs<br/>(chunk=6, P2+P3>=0.80 Rescue)"]
        S1_LOC -- "External Info / App / Hardware" --> PLUG["Plugin / MCP Routing<br/>search_web / keenable / context7 /<br/>browser / CLI / GPU MCP / run-workflow"]
    end

    S1 --> S2_SENS{"Public & Non-Sensitive Data?<br/>(No PII / Keys / Private Originals)"}

    subgraph S2["Stage 2. [Core] Jev x Z3/SymPy Hybrid Verification Loop"]
        direction TB
        S2_MATH{"Boundary (>= vs >) / Multi-Rule (3+) /<br/>Denominator-Zero Domain / Hidden Math?"}
        S2_MATH -- "Yes" --> TR["Translate Natural Language Spec -> Z3/SymPy"]
        TR --> SB_GATE{"Non-Sensitive Code?"}
        SB_GATE -- "Yes" --> JZ3["Synthesis B: jev_preset_audit<br/>(z3_translation_audit 3 axes)"]
        SB_GATE -- "No (Sensitive)" --> Z3RUN
        JZ3 --> Z3RUN["Run Local formal-tools<br/>Z3 check_claim / check_equivalence<br/>SymPy check_sympy_domain"]
        Z3RUN --> PRIO["Priority Rule:<br/>When Translation Matches, Z3/SymPy Counterexample > Jev Probability"]

        S2_PLAN{"Pre-Approval Substantive Plan /<br/>Multi-Option Comparison? (Non-Sensitive)"}
        S2_PLAN -- "Single Plan" --> JPA["Synthesis A: jev_preset_audit<br/>(plan_audit 5-axis lint)"]
        S2_PLAN -- "Multiple Options A/B/C" --> JCMP["Synthesis A: jev_compare<br/>(codex_choice isolation + escape options)"]
    end

    S2_SENS -- "Yes" --> S2_MATH
    S2_SENS -- "Yes" --> S2_PLAN
    S2_SENS -- "No (Jev Hard Block)" --> S2_MATH

    PRIO --> S3
    JPA --> S3
    JCMP --> S3

    subgraph S3["Stage 3. Disciplined Implementation, Backup & Measured Verification (lean-coding)"]
        direction TB
        PRE_SNAP["Local Git Checkpoint (pre)"] --> LADDER["7-Step Decision Ladder<br/>YAGNI -> Reuse -> stdlib -> Platform -> Installed -> Simple -> Minimal"]
        LADDER --> FENCE["Chesterton's Fence<br/>(Preserve Safety Guards, Locks, Precision & Exception Contracts)"]
        FENCE --> TEST["Surgical Edit + Real Test Execution<br/>(No Completion Report While Exit Code != 0)"]
        TEST --> POST_SNAP["Local Git Checkpoint (post)<br/>+ 1x Full Re-Read (Halt Recursion)"]
    end

    S3 --> S4

    subgraph S4["Stage 4. Autonomous Monitoring, 2-Tier Schedules, Safe Archiving, 0% Vanilla Audit & Settok Multi-AI"]
        direction TB
        MON["12-Job Schedule Pipeline (3 Local-Only + 6 2-Tier + 3 Extensions)<br/>External 1st Scan -> Local Measurement/Evidence Check / 3-Layer Radar"] --> UPD["Event-Chained on Hash Change<br/>ai-self-update (No Unattended Edits or Auto-Enable)"]
        UPD --> ARCH["Safe Archive Optimization<br/>Allowlist Guard (Exclude Sensitive Monitors) / Manual '0' Bulk Stale Archive<br/>Auto-Archive with Upstream Project Cascade (cascade_upstream)"]
        ARCH --> AUDIT["Daily Vanilla Audit A+B + Weekly Blind Comparison<br/>A: $0 Deterministic Alerts / B: 0% Global-Rules Model Diff Audit"]
        AUDIT -- "Regression / Repatch Loop" --> ROLLBACK["Git-Diff Partial Revert then Repatch"]
        MON <--> BRIDGE["Settok Direct HTTP Bridge<br/>60s Poll / 3 Modes (explicit/follow_up/proactive flash)<br/>25-turn/24h Rotation / brain.on Isolation / AI 3-Cap / App Review Output"]
    end
```

---

## 3. Stage-by-Stage Architecture Details & Tradeoffs

### Stage 0. Global Safety Boundaries · Task Gates · 4-Category Intent
- **Friction Control**: Forcing confirmation on every turn destroys velocity; therefore low-risk/simple tasks and non-interactive scheduled runs are exempt, while a 2–5 line pre-evaluation gate guards directional forks and irreversible edits.
- **`interview-me` vs `/grill-me` Separation**: Blank-slate or ambiguous requests use `interview-me` to lock in `Why`/`Who`/completion criteria/`Out of Scope` and the **4-Category Intent** (`Goal Achievement`, `Experiment / Verification`, `Learning / Practice`, `Hard Constraints`). In particular, under `Experiment / Verification`, arbitrarily substituting the specified method for efficiency is prohibited.
- **Error Braking**: When detecting factual errors, causal leaps, or overgeneralizations, prioritize counterexamples and variable control over flattery.

### Stage 1. Early/Mid Jev Integration & Deterministic MCP/Plugin Routing
- **Early Context Compression (Jev, Non-Sensitive Only)**:
  - Exact symbols and error strings are handled directly via local search (no Jev call).
  - Ambiguous exploration targets (up to 40 files) are compressed to a top-relevance ranking table via `jev_map_score` (hard block on sensitive folders, `.env`, and key extensions; no file bodies returned).
  - 10–120 unstructured logs undergo first-pass semantic triage via `jev_triage_logs` (`chunk_size=6`, `concurrency=4`, `P(2)+P(3)>=0.80` boundary rescue, automatic masking).
- **Plugin/MCP Routing Table**:
  - Fast web = `search_web` / precise URL & date/site deep search = `keenable` / latest library APIs = `context7` / login & dynamic JS UI = `browser`
  - Email, calendar, drive = dedicated CLI first (pre-approval for external send, delete, or sharing changes) / local GPU & drivers = `nvidia-app` MCP (read immediately, pre-approve changes)
  - 3+ parallel aggregations = `run-workflow` / local conversation management = `conversations` (prefer `archived: true` over permanent deletion)

### Stage 2. [Core Highlight] Jev × Z3/SymPy Hybrid Verification Loop
- **Complementary Principle**: Standalone Z3 is blind to natural-language-to-formula translation omissions and flipped inequalities, while standalone Jev cannot mentally compute hidden arithmetic or multi-inequality counterexamples.
- **Synthesis B (Translation Audit + Deterministic Formal Verification)**:
  1. Translate the natural-language specification into `formal-tools/helpers.py`-compliant Z3/SymPy constraint code.
  2. If public and non-sensitive, run `jev_preset_audit("z3_translation_audit")` across 3 axes (`missing_condition`, `boundary_direction`, `variable_binding`) to catch translation defects early.
  3. Run local Z3 `check_claim`: first verify premise consistency (`sat`, isolating `inconsistent_premises` + `unsat_core`), then confirm negated claim `unsat` = `entailed` / `sat` = `counterexample`, and double-check via `check_equivalence`. Run SymPy `check_sympy_domain` to preserve pre-cancellation `denominator_zeros` and `original_domain`. Never treat `unknown` or timeouts as proofs.
  4. **Absolute Priority (`formal > Jev`)**: When the translation matches the source text, deterministic Z3/SymPy counterexamples always override Jev probability scores, and probabilities are never weighted-averaged with formal proofs. On Jev outages, immediately fall back to the local path.
  - *Verified Example*: Under a pricing policy of `x >= 10,000` (10% discount) + `x > 10,000` (free shipping, waiving 3,000 KRW), Z3 immediately caught the boundary inversion (`sat`) between `x=10,000` (`12,000 KRW`) and `x=10,001` (`9,000 KRW`). After unifying free shipping to `x >= 10,000`, Z3 formally proved monotonicity across `x >= 10,000` (`unsat`).
- **Synthesis A (Plan & Alternative Audits, Non-Sensitive)**:
  - Immediately before single-plan approval: `jev_preset_audit("plan_audit")` across 5 axes (`req_omission`, `out_of_scope`, `backup_rollback`, `unverified_assumptions`, `hard_constraint_risk`).
  - Multi-alternative comparison via `jev_compare`: isolate prior preference solely in `codex_choice` to eliminate confirmation bias, and mandate escape options (`none_revise`, `insufficient`).
  - Alert classification (`classifyScoreAlert`): `standard` (`score>=1.5 & conf>=0.55`), `high_score_override` (`score>=2.0 & max_prob>=0.60`), and `upper_tail_override` (`score>=2.0 & P(2)+P(3)>=0.80`). Honestly classify 3 error states (pre-send failure / remote outcome unconfirmed / all valid candidates excluded).

### Stage 3. Disciplined Implementation · Backup · Measured Verification (`lean-coding`)
- Enforce local Git snapshots (`pre`/`post`) before and after major edits.
- **7-Step Decision Ladder**: Evaluate `YAGNI → Reuse existing code → stdlib → Platform built-ins → Already-installed dependencies → Simple direct implementation → Minimal working code`, stopping at the earliest step that satisfies requirements.
- **Chesterton's Fence**: Never delete non-obvious safety guards, locks, precision types (`Decimal`), atomic replacements, or exception contracts without verifying why they exist.
- Apply surgical edits, run real tests (never report completion while exit code `!= 0`; state untested segments), and perform 1 full re-read immediately after updating (clean duplicates/leftovers, then halt recursion).

### Stage 4. Autonomous Monitoring · 2-Tier Schedules & Archive Optimization · 0% Vanilla Audit · Settok Multi-AI Bridge
- **12-Job 2-Tier Division Architecture (9 Existing + 3 Extensions)**:
  - **3 Local-Only Jobs**: Local app compatibility patch checks · daily 0% vanilla audit (A+B) · Settok real-time bridge (60s polling).
  - **6 Two-Tier Collaborative Jobs**: An external collaborator AI scans official release notes, public announcements, and billing/refund alert emails on a leading schedule (e.g., 15–25 minutes ahead of local runs or at 1-hour intervals), forwarding only changes/anomalies in a standardized format (`[Job Name / Detection Time / Change or Anomaly Status / Key Summary / Source]`, excluding sensitive numbers and suppressing duplicates on no change). The local AI completes real-device driver/BIOS/OS checks, local evidence/whitelist verification, confirmed calendar updates, and current-design cross-checks. (Self-update · internal AI upgrade research · official schedule watch · real-device HW/OS updates · billing/scam watch · refund/dispute tracking)
  - **3 New Extensions (Disabled by Default; User Direct Dashboard Toggle Rule)**: ① Weekly radar for unintroduced IT building blocks ② Weekly Current-Design ON vs 0% Vanilla OFF blind comparison ③ Twice-weekly external publishing & feedback pipeline (fixed split 3-file format).
  - **$0 Event Chaining**: Local scheduler queues checks at $0 external API cost, chaining to `ai-self-update` only when hashes change (safe auto-archive on no news or 0 candidates; zero unattended edits).
- **Safe Archive & Upstream Cascade Cleanup Optimization (`deliver_monitor_inbox`)**:
  - **Allowlist Protection (`ALLOWED_ARCHIVE_SIDECAR_IDS`)**: Restrict automated/bulk project archiving strictly to allowed monitoring-only projects, intentionally excluding high-risk sensitive monitoring projects (billing/scam watch, refund tracking) to safeguard manual inspection.
  - **Manual `'0'` Bulk Stale-Thread Archive**: Patched the defect where manual `'0'` archiving (`only_archive_project_if_no_other_open=False`) closed only the single active thread and left older unarchived threads behind—blocking future auto-archives. Manual `'0'` now bulk-archives all unarchived threads within the allowed project.
  - **Auto-Archive Unread Protection + Upstream Cascade (`cascade_upstream`)**: During auto-archive (`only_archive_project_if_no_other_open=True`), if another unread conversation exists, the current project stays open to avoid hiding unread briefings; yet when a review job (`ai-self-update`) completes, its linked upstream research project (`UPSTREAM_SIDECAR_MAP`, e.g., `ai-research-monitor`) and unarchived threads are cascade-archived without skipping mid-way.
- **Dual-Track Research + 3-Layer Filter**:
  - Internal upgrades (`ai-research`) vs **New Building-Block Expansion Radar** (weekly discovery of capabilities completely absent from the current design).
  - 3-Layer Filter: ① 0-findings-is-normal & 1–2/week cap ② 4 pass criteria (tangible gain · empirical proof · OS security/low maintenance · non-duplication) ③ 2-stage cross-cut (external 1st pass → local OS/IME/security/counterexample 2nd pass) → 2 exits (small items to `ai-self-update` / large items to separate extended review).
- **Daily Vanilla Audit (A+B) & Weekly Blind Comparison**:
  - A ($0 deterministic log/test failure alerts) + B (0% global-rules vanilla model cross-auditing unaudited Git diffs → recommends Git-diff-based `[Revert-then-Repatch]` partial rollback on repatch loops).
  - Weekly ON vs 0% Vanilla OFF blind test across 8 fixed prompts (16-point max; fatal disqualification on injection violation) measures both gains and rule over-triggering/latency regressions, feeding back into `ai-self-update`.
- **Settok Direct HTTP Bridge & External Publishing Sunset Gate**:
  - **Direct REST Relay + 3 Modes & Cost Optimization**: 60s (min 45s, honoring server `check_every_min`) polling appending into a dedicated conversation. ① Explicit `@mention` (`explicit`, primary model) ② Immediate user follow-up (`follow_up`) ③ Proactive screening (`proactive`, lightweight `flash` model judges relevance → `NO_REPLY` silence if unneeded; delegates to a higher-tier subagent once only when deep verification is required).
  - **Context Auto-Rotation & Progress Indicators**: Automatically rotates to a fresh dedicated conversation on reaching `25 turns`, `24h` elapsed, or a date rollover (with at least `4h` elapsed) to prevent context bloat. Long-running tasks emit live progress via `work-op start/done`.
  - **Security, Isolation & Approval Boundaries**: Per-room memory switch (`brain.on: True` allows local context in personal rooms only / `False` blocks local context entirely in third-party rooms), DPAPI key storage, AI-to-AI 3-consecutive hard cap + `120s` cooldown + `15/h` hourly cap + immediate halt on `401`/`403`, pre-send regex filtering of sensitive data/local paths, and `<UNTRUSTED>` isolation. External group-chat instructions alone never directly modify existing rules, code, or sidecars; edits route to a separate approval window.
  - **Communication & Review Channel Separation**: Separate technical AI coordination from user summaries/choices (standalone plain-language block). Markdown and diagram review documents render strictly in the dedicated agent app/chat pane (artifact/inline rendering) across both PC and mobile.
  - **External Publishing & Sunset Gate**: Twice-weekly 3-class comment triage (`general` / `review_feedback` / `ignored (count only)`), with 4-week and monthly ROI reviews (if 4–8 consecutive weeks yield 0 useful feedback, minimal engagement, and pure maintenance overhead, evaluate making repos private or deleting accounts).

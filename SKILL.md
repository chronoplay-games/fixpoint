---
name: fixpoint
description: >-
  Minimal-token multi-agent workflow that discovers unknown unknowns, enforces
  executable project quality gates, and converges via fresh blind audits to an
  idempotent 0-findings fixpoint (f(x) = x). Supports brownfield/greenfield
  changes, input-free project optimization, and read-only audits (DE: "Fixpunkt",
  "Unknown Unknowns", "0 Findings", "Qualitätssicherung", "Projekt optimieren",
  "Blind-Audit"). Do not use for trivial 1-line edits, pure Q&A, or throwaway
  prototypes.
---

# Fixpoint — Unknown-Unknowns Discovery & Minimal-Token Convergence

Converge a software change or existing project to a verifiable **fixpoint**
using the fewest tokens, agents, and code changes necessary.

## Governing Triad

1. **Minimum Principle:** Reach the target outcome with minimal token, round,
   and complexity spend. Prefer deterministic local checks over extra LLM passes.
2. **Einstein's Floor ("as simple as possible, not simpler"):** Never skip
   orthogonal discovery, executable verification, or context-free blind audit.
3. **Occam's Razor:** Every rule, agent, test, or abstraction must prevent a
   concrete, reproducible failure mode. Unnecessary complexity is itself a defect.

**Fixpoint Definition (`f(x) = x`, for `change` / `optimize`):**
- All relevant executable quality gates pass and are non-tautological (or any
  environment-blocked check is declared as `UNVERIFIED_GAP`).
- A fresh, context-isolated blind auditor reports **0 concrete, evidence-backed,
  non-forbidden findings** and **0 unaddressed real risks**.
- Re-running this skill immediately afterward on the **same target scope** with
  no new request yields **0 edits** *(target invariant — do not run a redundant
  verification pass)*.
- *(In `audit` mode, a single read-only blind-audit report with 0 file edits is
  the terminal outcome.)*

---

## Stage 0: Intake, Mode & Baseline (No Subagents)

1. **Classify Mode (Precedence Order):**
   - `audit`: Explicit read-only review (including a specific diff/PR) →
     Stages 1 → 3 (1 round, strictly 0 edits).
   - `change`: Existing or new project + change request → Stages 1 → 2 → 3.
   - `optimize`: Existing project, no change request → Stages 1 → 2 → 3 (harden
     existing product end-to-end).
   - Reject only when neither a target project nor a change request exists.
   - Ask a brief clarifying question **only** if platform/target, `audit` vs.
     `optimize`, or a destructive/irreversible action is genuinely ambiguous.
2. **Scope Sizing:**
   - `small`: Target or changed footprint `<= 3` files, no architecture/schema
     impact.
   - `standard`: Multi-file feature, refactor, or focused repo.
   - `large`: Multi-module or large codebase (use stratified sampling of entry
     points, core contracts, and high-risk areas).
   - Escalate scope if Stage 1/2 uncovers `> 3` affected files or
     architectural/schema impact.
3. **Baseline & Gate Discovery:**
   - Inspect and run existing non-mutating stack-native quality gates (build,
     test runner, linter, typecheck, CI scripts); for pure doc/config targets,
     use lightweight deterministic CLI checks (no persistent helper scripts).
   - Record a pre-run workspace snapshot (`git status`/`git diff`, or file/hash
     list if non-git/greenfield) plus baseline gate results (including any
     pre-existing unrelated failures). If uncommitted user edits already exist,
     separate that baseline from skill edits (do not modify prior work unasked
     or mix it into the cumulative diff; if target files to edit are already
     dirty, briefly confirm commit/stash first). Never weaken or delete passing
     baseline checks; do not chase unrelated pre-existing failures outside
     scope. Keep transient notes outside the target repo.
   - **Verification Honesty (All Modes):** Code review alone cannot certify
     rendered UI or blocked runtime paths. Inspect real rendered screenshots
     across key states/viewports when tooling allows; otherwise declare an
     `UNVERIFIED_GAP` (visual, runtime/toolchain, or isolation) with required
     manual checks.

---

## Stage 1: Explorative Aspect Discovery (1 Parallel Pass + Synthesis)

Surface **unknown unknowns** relevant to *this specific project and intent*—not
a boilerplate checklist.

1. **Single Parallel Fan-Out (Fresh Read-Only Lenses, No Peer Visibility):**
   - Pass only neutral intent, target paths, and baseline facts (no leading
     hypotheses).
   - **Lens A — Product & User:** User intent, functional completeness, UX/flow,
     real-world usability, missing edge cases, and visual/UI integrity (if UI).
   - **Lens B — Architecture & Baseline:** Fit with existing code/contracts,
     existing tests/guardrails (understand *why* they exist before altering
     them), Occam simplicity check, and missing executable quality gates.
   - **Lens C — Adversarial & 6-Month Pre-Mortem:** *"It is 6 months after
     shipping and something failed badly—why?"* Security, data loss, state/race
     bugs, silent regressions, hidden assumptions.
   - *Adaptations:* Merge Lenses B + C for `small` scope (2 parallel lenses). If
     subagents are unavailable, run lenses sequentially and declare
     `UNVERIFIED_GAP` (isolation). Use live web/doc search directly when domain
     rules, APIs, platform policies, or standards are uncertain.
2. **Synthesis (Occam Filter):**
   - Consolidate into **3–8 concise, mutually exclusive, falsifiable aspects**
     (each with 2–5 concrete, checkable criteria); freeze this neutral list for
     Stage 3.
   - Always include one **Executable Quality Gates** aspect: in
     `change`/`optimize`, follow **Detect → Extend → Create** (extend native
     gates first; add missing native or lightweight CLI checks only for real
     gaps); in `audit`, inspect existing gates and list missing coverage as
     read-only criteria.
   - Discard duplicates, generic fluff, and purely theoretical worries.

---

## Stage 2: Lean Plan & Local Gate Loop *(Skip in `audit` mode)*

- **Zero-Edit Short-Circuit:** In `optimize` mode, if Stage 1 + baseline gates
  reveal 0 actionable defects (judged by Stage 3's **Evidence Bar** and
  **Forbidden Findings**, not soft ideas), skip Stage 2 directly to Stage 3.
1. **1+1 Plan Check *(Skip for `small` scope)*:**
   - Draft one compact plan: files to change, minimal design, and project
     quality gates to add or extend.
   - Run **1 fresh read-only critic** once against the plan to catch logic flaws,
     missed aspects, regression risks, and bloat. Revise once.
2. **Implement & Local Gate Loop:**
   - Implement the minimal change satisfying all Stage 1 aspects; freeze
     discovered risks into stack-native tests/linters/typechecks or targeted CLI
     invariant checks (no custom meta-frameworks).
   - Never weaken, redefine, or lower thresholds/metrics of baseline or frozen
     aspect gates to make them pass; escalate to the user if a threshold proves
     infeasible.
   - Iterate locally until all in-scope gates pass with zero baseline
     regressions—without multi-agent chatter between retries.
   - **Stage 2 Circuit Breaker:** Hard-stop and escalate if the same gate fails
     after 3 targeted fix attempts, fixes oscillate, or progress requires a
     product trade-off or destructive action.

---

## Stage 3: Fresh Blind Audit to Fixpoint (`audit`: 1 Round; `change`/`optimize`: Max 3 Rounds)

1. **Context-Free Dispatch:**
   - Spawn **1 fresh read-only auditor** (for `large` repos, up to 2–3 grouped
     by risk domain; if subagents are unavailable, run a self-check and declare
     `UNVERIFIED_GAP`—never claim isolated blind audit).
   - **Allowlist ONLY** *(caps prompt context; the read-only auditor may still
     read callers, contracts, and referenced repo files, excluding scratch
     notes)*: Target paths, target diff/PR (in `audit`) or **cumulative diff
     from Stage 0 baseline** (in `change`/`optimize`), neutral intent (or
     `"Full existing-product audit/optimization"`), frozen Stage 1 aspects,
     **raw gate commands + exit codes + outputs**, and neutral screenshots /
     declared `UNVERIFIED_GAP` items.
   - **Strictly Withhold:** Chat history, planning notes, prior rounds,
     iteration counts, author summaries/excuses (`"by design"`, `"already
     fixed"`), and provenance comments in code/tests (never write
     `// Fixed audit #1`).
2. **Three Audit Checks:**
   - Does the target violate any aspect or criterion?
   - Are quality gates real—or tautological tests that mock away behavior or
     silently skip failures?
   - Is there a concrete, high-impact **unknown unknown** outside the current
     aspects?
3. **Evidence Bar & Idempotence:**
   - **0 Findings is the normal target outcome.** Never invent issues to look
     thorough.
   - A **PASS (0 findings)** is valid ONLY with at least one concrete
     evidence-backed check per frozen aspect criterion (reject rubber stamps).
   - Every finding MUST cite concrete code, behavior, command output, or
     screenshot evidence and realistic failure impact, formatted in one line:
     `Location | Concrete Evidence | Trigger & Impact`.
   - **Forbidden Findings:** Personal naming/style preferences, speculative
     abstractions, theoretical edge cases without a realistic trigger path,
     refactors without an active defect, or declared `UNVERIFIED_GAP` tooling
     limits.
   - **Objective Bloat Check:** Flag only verifiable bloat (dead/unreachable
     code, duplicated logic, or unused indirection with no active caller or
     requirement).
4. **Convergence & Circuit Breakers:**
   - **`audit` mode (always 1 round):** Verify workspace snapshot is unchanged
     (0 edits), report all evidence-backed findings (or 0 findings) plus gate
     outputs and any `UNVERIFIED_GAP`, and stop.
   - **0 qualifying findings (`change`/`optimize`):** **Fixpoint reached
     (DONE).** Summarize discovered aspects, executed/added gates, audit rounds,
     any discarded nitpicks, and any `UNVERIFIED_GAP`.
   - **Qualifying findings > 0 (`change`/`optimize`):** Only concrete,
     evidence-backed, non-forbidden findings trigger fixes; list every finding
     discarded as a `non-compliant nitpick` in the final report in one sentence
     with its violated `Forbidden Findings` rule. Do **not** restart Stage 1.
     Fix only reported findings, append any newly discovered neutral risk
     criterion to the aspect list (and freeze it in a gate where practical),
     re-run gates until green (subject to the gate breaker below), and dispatch
     a fresh blind auditor (for `large` repos, re-audit only domains with
     findings, touched by fixes, or consuming modified shared contracts).
   - **Hard Stop & Escalate to User** (do **not** auto-rollback or run
     destructive reverts; report remaining evidence-backed findings, remaining
     workspace state—modified files + gate status—any discarded nitpicks, and
     the needed decision/blocker so the user chooses next steps or rollback) if:
     - The same gate fails after 3 targeted fix attempts or fixes oscillate, OR
     - On Round ≥ 2, deduplicated qualifying finding count does not strictly
       decrease, OR
     - 3 blind-audit rounds are exhausted, OR
     - Resolving a finding requires a product trade-off or destructive action.

---

## Skill Self-Budget (Anti-Bloat Guardrail)

When this skill is edited or applied to itself:
- Keep a **single `SKILL.md` (`<= 220` lines)** with **zero mandatory helper
  scripts** or sub-documents; cut weaker/redundant text to stay within budget.
- Limit pure self-audits to internal clarity, consistency, and termination logic;
  declare `UNVERIFIED_GAP` until workflow edits are validated on real project
  runs.

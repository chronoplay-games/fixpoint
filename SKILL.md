---
name: fixpoint
description: >-
  Minimal-token multi-agent workflow that discovers unknown unknowns, enforces
  executable project quality gates, and converges via fresh blind audits to an
  evidence-backed 0-findings fixpoint (f(x) = x). Supports brownfield/greenfield
  changes, input-free project optimization, and read-only audits ("fixpoint",
  "unknown unknowns", "0 findings", "quality assurance", "blind audit"). Do not
  use for trivial 1-line edits, pure Q&A, or throwaway prototypes.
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

## Global Rules (All Stages)

- **Gate Integrity:** Never weaken, skip, redefine, or lower thresholds/metrics
  of any baseline gate or frozen-aspect gate to make it pass (in any stage or
  fix round). Only gates already failing in the Stage 0 baseline record may be
  treated as out of scope; a gate that passed at baseline and fails later is a
  regression. If a threshold proves infeasible, escalate.
- **Fresh Evidence:** Gate results count only if produced after the last edit on
  the final workspace state, with stale build/test artifacts cleared or rebuilt.
- **`UNVERIFIED_GAP`:** A check that cannot run in this environment. Declare it
  with the cited environment error (or missing tooling) and the manual check
  required. Never declare it for a check that ran and failed. Report a run whose
  criteria rely on gaps as **DONE (with gaps)**.
- **Escalation:** "Escalate" = stop editing and report findings, workspace state
  (modified files + gate status), and the needed decision. In non-interactive
  harnesses, emit this report as `BLOCKED` and exit. Never auto-rollback or run
  destructive reverts.

**Fixpoint Definition (`f(x) = x`, for `change` / `optimize`):**
- All relevant executable quality gates pass with fresh evidence and are
  non-tautological (or blocked checks are declared as `UNVERIFIED_GAP`).
- A fresh, context-isolated blind auditor reports **0 concrete, evidence-backed,
  non-forbidden findings** with a valid **PASS evidence table** (Stage 3).
- *Expected property (not an extra pass):* re-running this skill on the same
  scope with no new request should yield **0 edits**.
- *(`audit` mode: a single read-only blind-audit report with 0 edits is final.)*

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
   - `large`: Multiple modules/packages or a codebase too large to read in full
     (use stratified sampling of entry points, core contracts, and risk areas).
   - Re-size to `standard`/`large` if Stage 1/2 uncovers `> 3` affected files or
     architectural/schema impact.
3. **Baseline & Gate Discovery:**
   - Inspect and run existing non-mutating stack-native quality gates (build,
     test runner, linter, typecheck, CI scripts); for pure doc/config targets,
     use lightweight deterministic CLI checks (no persistent helper scripts).
   - Record a pre-run snapshot plus baseline gate results (including
     pre-existing failures): `git status`/`git diff`, or, without version
     control, a copy of the target files outside the workspace so a cumulative
     diff can be produced later. Exclude ignored and build-output paths.
   - If uncommitted user edits already exist, keep them separate from skill
     edits (do not modify or mix them into the cumulative diff; if target files
     to edit are already dirty, briefly confirm commit/stash or a copy first).
     Do not chase pre-existing failures outside scope. Keep transient notes
     outside the target repo.
   - **Verification Honesty (All Modes):** Code review alone cannot certify
     rendered UI or blocked runtime paths. Inspect real rendered screenshots
     across key states/viewports when tooling allows; otherwise declare an
     `UNVERIFIED_GAP` (visual, runtime/toolchain, or isolation).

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
     (each with 2–5 concrete, checkable criteria). This **frozen aspect list**
     is the Stage 3 audit contract; it may only grow via Stage 3.4.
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
     missed aspects, regression risks, and bloat (without subagents: one
     separate self-critique pass + `UNVERIFIED_GAP` (isolation)). Revise once.
2. **Implement & Local Gate Loop:**
   - Implement the minimal change satisfying all Stage 1 aspects; encode
     discovered risks as stack-native tests/linters/typechecks or targeted CLI
     invariant checks (no custom meta-frameworks).
   - Iterate locally until all in-scope gates pass with fresh evidence and zero
     baseline regressions—without multi-agent chatter between retries.
   - **Circuit Breaker (shared counter per gate for the whole run, Stages 2–3):**
     Escalate if the same gate fails after 3 targeted fix attempts, fixes
     oscillate, or progress requires a product trade-off or destructive action.

---

## Stage 3: Fresh Blind Audit to Fixpoint (`audit`: 1 Round; `change`/`optimize`: Max 3 Rounds)

1. **Context-Free Dispatch:**
   - Spawn **1 fresh read-only auditor** (for `large` repos, up to 2–3 grouped
     by risk domain; if subagents are unavailable, run a self-check and declare
     `UNVERIFIED_GAP`—never claim isolated blind audit).
   - **Allowlist ONLY** *(caps prompt context; the auditor may still read
     callers, contracts, and referenced repo files, excluding scratch notes, and
     may re-run non-mutating gates)*: Target paths, target diff/PR (in `audit`)
     or **cumulative diff from Stage 0 baseline** (in `change`/`optimize`),
     neutral intent (or `"Full existing-product audit/optimization"`), frozen
     aspect list, **fresh raw gate commands + exit codes + outputs**, and
     neutral screenshots / declared `UNVERIFIED_GAP` items.
   - **Strictly Withhold:** Chat history, planning notes, prior rounds,
     iteration counts, author summaries/excuses (`"by design"`,
     `"already fixed"`), and provenance comments in code/tests (never write
     `// Fixed audit #1`).
2. **Three Audit Checks:**
   - Does the target violate any aspect or criterion?
   - Are quality gates real—or tautological, mocked away, silently skipped,
     weakened, or covered by an unjustified `UNVERIFIED_GAP`?
   - Is there a concrete, high-impact **unknown unknown** outside the current
     aspects?
3. **Evidence Bar:**
   - **0 Findings is the normal target outcome;** never invent issues.
   - **PASS Evidence Table (mandatory):** A PASS (0 findings) is valid ONLY if
     it lists at least one line per frozen criterion:
     `Criterion | Check (location or command) | Result`. A PASS missing any line
     is an invalid rubber stamp: discard it and re-dispatch once (not counted as
     a round); if the re-dispatch is also incomplete, escalate.
   - Every finding MUST cite concrete evidence and realistic impact in one line:
     `Location | Concrete Evidence | Trigger & Impact`.
   - **Forbidden Findings:** Personal naming/style preferences, speculative
     abstractions, theoretical edge cases without a realistic trigger path,
     refactors without an active defect, or justified `UNVERIFIED_GAP` limits.
   - **Objective Bloat Check:** Verifiable bloat counts as an active defect:
     dead/unreachable code, duplicated logic, or unused indirection with no
     active caller or requirement.
4. **Convergence & Circuit Breakers:**
   - **`audit` mode (always 1 round):** Verify the snapshot is unchanged, report
     all findings (or 0) plus gate outputs and any `UNVERIFIED_GAP`, and stop.
   - **0 qualifying findings (`change`/`optimize`):** **Fixpoint reached —
     DONE** (or **DONE (with gaps)** / **DONE (not blind-verified)** when gaps
     or the isolation fallback apply). Summarize aspects, executed/added gates,
     audit rounds, discarded nitpicks, and every `UNVERIFIED_GAP`.
   - **Qualifying findings > 0 (`change`/`optimize`):** Only concrete,
     evidence-backed, non-forbidden findings trigger fixes; list each finding
     discarded as a `non-compliant nitpick` in the final report with its
     violated **Forbidden Findings** rule. Do **not** restart Stage 1. Fix only
     reported findings (Global Rules apply), append any newly discovered neutral
     risk criterion to the aspect list (and encode it in a gate where
     practical), re-run gates until green, and dispatch a fresh blind auditor
     (for `large` repos, re-audit only domains with findings, touched by fixes,
     or consuming modified shared contracts).
   - **Escalate** (see Global Rules) if:
     - The Circuit Breaker trips, OR
     - On Round ≥ 2, the count of qualifying findings with unique Locations
       does not strictly decrease, OR
     - Round 3 still reports qualifying findings (report them unfixed; never
       ship unaudited fixes as DONE), OR
     - Resolving a finding requires a product trade-off or destructive action.

---

## Skill Self-Budget (Anti-Bloat Guardrail)

When this skill is edited or applied to itself:
- Keep a **single `SKILL.md` (`<= 220` lines)** with **zero mandatory helper
  scripts** or sub-documents; cut weaker/redundant text to stay within budget.
- Limit self-audits to clarity, consistency, and termination logic; declare
  `UNVERIFIED_GAP` until workflow edits are validated on real project runs.

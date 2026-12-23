# fixpoint

**A single-file, minimal-token multi-agent skill for unknown-unknowns discovery, executable project quality gates, and evidence-backed 0-findings convergence (`f(x) = x`).**

Coding agents usually fail in one of two ways: single-pass prompts miss non-obvious edge cases and require repeated manual follow-ups, while heavy multi-agent frameworks burn massive token budgets on internal chatter, rigid checklists, and stylistic churn.

`fixpoint` solves both in one portable [`SKILL.md`](./SKILL.md) (≤ 220 lines, zero helper scripts, zero dependencies). It uncovers project-specific risks you have not thought of yet, encodes them into your project's own native tests and linters, and verifies the result through a fresh, context-isolated blind audit.

## Governing Triad

1. **Minimum Principle:** Reach the target outcome with the fewest tokens, rounds, and code changes possible. Prefer deterministic local checks over extra LLM passes.
2. **Einstein's Floor (*"as simple as possible, not simpler"*):** Never skip orthogonal discovery, executable verification, or context-free blind audit.
3. **Occam's Razor:** Every rule, agent, test, or abstraction must prevent a concrete, reproducible failure mode. Unnecessary complexity is itself a defect.

## Global Rules

- **Gate Integrity:** Never weaken, skip, redefine, or lower thresholds of baseline or frozen-aspect gates in any stage or fix round. Only gates already failing at baseline may be treated as out of scope.
- **Fresh Evidence:** Gate results count only if produced after the last edit on the final workspace state with stale build/test artifacts cleared or rebuilt.
- **`UNVERIFIED_GAP` Honesty:** Checks that cannot run in the current environment must be declared explicitly with the blocking error and required manual check—never used to hide a failed check. Runs with gaps report **DONE (with gaps)**.
- **Safe Escalation:** Stopping on a circuit breaker or trade-off reports findings, modified files, gate status, and the needed decision (emitting `BLOCKED` in non-interactive harnesses). Never auto-rollback or run destructive reverts.

## Workflow at a Glance

| Stage | Purpose | Key Guardrails |
| :--- | :--- | :--- |
| **Stage 0 — Intake & Baseline** | Classify mode (`audit` → `change` → `optimize`), size scope (`small` / `standard` / `large`), capture baseline snapshot & gates. | Dirty-worktree separation; non-git file-copy diff fallback; `UNVERIFIED_GAP` honesty rule. |
| **Stage 1 — Explorative Discovery** | One parallel pass of fresh read-only lenses (Product/User, Architecture/Baseline, Adversarial 6-Month Pre-Mortem) + live search. | Synthesized into 3–8 falsifiable aspects (**frozen aspect list**); always includes **Detect → Extend → Create** for native quality gates. |
| **Stage 2 — Lean Plan & Local Gate Loop** | 1+1 plan & critic check (skipped for `small`; self-critique fallback without subagents), then minimal implementation against native gates. | Zero-edit short-circuit in `optimize`; shared 3-strike circuit breaker per gate across Stages 2–3. |
| **Stage 3 — Fresh Blind Audit** | Context-free read-only auditor sees only target diff, neutral intent, frozen aspects, and fresh raw gate outputs (can still read repo callers/contracts and re-run non-mutating gates). | Mandatory **PASS Evidence Table** (`Criterion \| Check \| Result`); strict `Forbidden Findings` deadband; max 3 rounds; Round 3 findings reported unfixed. |

## Field Reports

- **Multi-Module Wear OS Game (`change` / `large`, 39 changed files):** Three isolated discovery lenses plus one plan critic prevented 6 design flaws before coding; all 3 parallel implementation lanes passed on the first attempt behind 1,008 unit tests and 12 native quality gates. In Stage 3 Round 1, context-free blind auditors—reading unmodified callers and running a targeted simulation—still caught 3 high-impact bugs the passing test suite had missed (a 33.3% gesture false-trigger cone, a combat-stall edge case, and a high-contrast UI overdraw). After fixing all 6 Round 1 findings, Round 2 converged to **0 findings** across 19/19 evidence-backed criteria (including fresh test-report timestamps), reporting physical watch ergonomics as `DONE (with gaps)`.
- **UI-Heavy Mobile App (`change` / `large`, 179 source files, 460+ assets):** Starting from two reported visual-layering bugs, Stage 1 orthogonal discovery uncovered five additional scenes sharing the same foreground-occlusion and surface-grounding failure modes plus a tint-alpha halo trap, while the 1+1 plan critic caught three layout and state bugs before any edit was written. Encoding the fixes into a shared placement contract, coordinate-inversion UI tests, and pixel-level asset gates enabled a context-free Stage 3 blind auditor to verify all 14 frozen criteria (including 12 rendered scene composites) in a single round with **0 findings**, cleanly reporting missing on-device animation and audio checks as `DONE (with gaps)`.

## Installation

Copy `SKILL.md` into your coding agent's skills directory under `fixpoint/SKILL.md`:

```bash
# Antigravity / Gemini CLI
mkdir -p ~/.gemini/config/skills/fixpoint
curl -fsSL [https://raw.githubusercontent.com/chronoplay-games/fixpoint/main/SKILL.md](https://raw.githubusercontent.com/chronoplay-games/fixpoint/main/SKILL.md) \
  -o ~/.gemini/config/skills/fixpoint/SKILL.md

# Claude Code (personal skills)
mkdir -p ~/.claude/skills/fixpoint
curl -fsSL [https://raw.githubusercontent.com/chronoplay-games/fixpoint/main/SKILL.md](https://raw.githubusercontent.com/chronoplay-games/fixpoint/main/SKILL.md) \
  -o ~/.claude/skills/fixpoint/SKILL.md

# Project-local (Codex CLI / workspace-scoped harnesses)
mkdir -p .agents/skills/fixpoint
curl -fsSL [https://raw.githubusercontent.com/chronoplay-games/fixpoint/main/SKILL.md](https://raw.githubusercontent.com/chronoplay-games/fixpoint/main/SKILL.md) \
  -o .agents/skills/fixpoint/SKILL.md
```

## Example Prompts

You don't need to specify discovery lenses, tests, or blind audits—just state your goal and `fixpoint` runs the full workflow automatically:

- **Feature or refactor (existing repo):** *"Use `fixpoint` to add offline queue persistence to the sync service."*
- **Greenfield (from scratch):** *"Use `fixpoint` to build a lightweight CLI tool that converts Markdown tables to CSV."*
- **Input-free optimization:** *"Use `fixpoint` to optimize and harden this repository."*
- **Read-only audit:** *"Use `fixpoint` to audit the current PR diff."*

## When Not to Use `fixpoint`

Skip `fixpoint` for trivial one-line edits, pure Q&A, or throwaway prototypes where multi-lens discovery and blind verification are unnecessary overhead.

## License

MIT — see [LICENSE](./LICENSE).

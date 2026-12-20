# Harnessing & Geometric Contracts

Design patterns distilled from [`google-research/harness2`](https://github.com/google-research/harness2) (recursive agent harnessing) and [`anthropics/rattle`](https://github.com/anthropics/rattle) (contract-first verification feedback loops), adapted to Forma's pure-Rust polyhedral CAD engine and `forma-mcp` workflow.

---

## 1. Geometric Contracts (`requires` / `ensures`)

Treat Forma's deterministic invariants as explicit contracts on parts, macros, and assemblies:

- **`requires`** (inputs): positive dimensions, non-zero wall thicknesses, slightly oversized through-hole cutters to avoid grazing coplanar faces, explicit `units("mm")` for print exports, and `scene: true` / `--scene` for multi-part exports.
- **`ensures`** (outputs): `WT=ok`, `NM=0`, `B=0`, expected Euler genus `g`, positive volume `vol > 0`, expected `size=[x,y,z]`, and clean `forma lint` (zero unintended floating shells, paper-thin walls, grazing gaps, or volumetric interpenetration).
- **Anti-cheat rule** (from `rattle`): never obtain a clean check by shrinking parts away, deleting failing geometry, suppressing `--critique` / `lint`, or weakening a contract unless explicitly requested. If an invariant cannot be satisfied, report the exact failing part/metric and why.

## 2. Exact-Fact Failure Diagnostics

Keep tool feedback compact and directly actionable (matching `rattle`'s `.dev --only PREFIX` ergonomics):

1. State the exact violated invariant (`WT`, `NM`, `B`, `wall_thickness`, `interpenetration`, `floating_shell`).
2. Name the exact `part` / tag / bounding box / measured value (never ask the LLM to guess a symbol or face name).
3. Support single-part drill-down (`inspect({ part: "name" })`) so incremental edits stay delta-first and low-token.
4. Provide one copy-pasteable check command (e.g., `forma lint --json script.forma`).

## 3. Experience Library (`{cue, lesson, evidence}`)

When tuning `SKILL.md`, `grammar/forma_pipe.gbnf`, macros, or `forma lint` critique rules via contrastive **Propose–Probe–Compose** (`k=1` sweeps comparing two prompt/grammar/rule variants on unseen modeling tasks without ground truth), persist winning insights with all three non-empty fields alongside the **full winning script/diff** (never a lossy summary):

```markdown
### <short-title>
- **cue**: <modeling shape, failure mode, or lint signal that triggers this lesson>
- **lesson**: <exact rule/macro/GBNF change, linking the complete winning artifact>
- **evidence**: <forma eval/lint invariant output, token count, or render comparison>
```

> **What Forma intentionally skips**: compiling or embedding the unmaintained x86-64 Linux-only `rattle` toolchain (Forma stays ~1.7 MB native / ~0.8 MB WASM), and heavy multi-rollout benchmark sweeps in CI.

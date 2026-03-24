# Federated Engine Program Catalog (v1)

## Purpose

This document describes a system-agnostic engine upgrade that extends the
single `program.md` model into a manifest-driven program catalog.

The intent is to preserve upstream usability while enabling safe multi-program
operation in larger control systems.

## Why this exists

Upstream autoresearch is intentionally minimal: one main editable instruction
surface (`program.md`) and one tight optimization loop.

That simplicity is excellent for single-loop experimentation, but complex
systems often need:

1. multiple distinct optimization programs
2. different targets with different metrics and guardrails
3. explicit run selection and lifecycle controls
4. governance-friendly evidence and rollback behavior

## Design summary

This engine introduces:

1. `programs/manifest.v1.yaml` as canonical program registry
2. one folder per program with local `program.md`
3. optional objective contract file per program
4. root `program.md` retained as compatibility fallback

Recommended structure:

```text
program.md
programs/
  manifest.v1.yaml
  model-improvement/default/program.md
  branch-optimization/<program-id>/program.md
  branch-optimization/<program-id>/objective-contract.yaml
  meta-system/<program-id>/program.md
```

## Manifest contract

Each program entry should define:

1. `program_id`
2. `status` (`active|paused|deprecated`)
3. `target_type` (`model|branch|meta`)
4. `target_branch_id` (optional)
5. `program_path`
6. `objective_contract_path` (optional but recommended)
7. `mode` (`proposal_only|shadow_apply|autopilot_candidate`)
8. `inputs`
9. `outputs`
10. `required_gates`
11. `stop_conditions`
12. `owner`
13. `priority`

## Runtime behavior

1. Load manifest.
2. Select eligible program(s).
3. Load program instructions and objective contract.
4. Run loop according to mode and stop conditions.
5. Emit artifacts and telemetry.
6. Apply promotion/rollback policy based on objective evaluation.

## Signal flow

```mermaid
flowchart TD
  A["programs/manifest.v1.yaml"] --> B["Program Selector"]
  B --> C["Load program.md (+ objective contract)"]
  C --> D["Method Loop"]
  D --> E["Proposal/Artifact Output"]
  E --> F["Decision Gate"]
  F --> G["Apply Path (shadow or gated execute)"]
  G --> H["Telemetry + Outcome Metrics"]
  H --> I["Objective Evaluation"]
  I --> J["Promote / Hold / Rollback"]
  J --> B
```

## Compatibility policy

1. Existing workflows that use root `program.md` continue to work.
2. Program catalog is additive and opt-in.
3. If no manifest-selected program is available, runner may fall back to root
   `program.md`.

## Safety and governance guidance

1. Default to `proposal_only` for new program targets.
2. Use explicit objective contracts before autonomous promotion.
3. Require deterministic preflight/gates before side-effecting execution.
4. Define hard stop conditions for budget, repeated failures, and telemetry health.

## Intended audience

This design is intended for developers integrating autoresearch loops into
larger systems that require multiple strategy programs without sacrificing
traceability and control.

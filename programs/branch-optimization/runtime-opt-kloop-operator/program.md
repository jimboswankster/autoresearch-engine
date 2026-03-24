# runtime_opt_kloop_operator program

This program adapts the autoresearch loop for a branch-optimization use case
inside the OS MAPE-K control plane.

## Mode

- `proposal_only`
- no direct branch code or ledger mutation
- decisions and apply flow are mission-control + orchestrator gated

## Scope

Target branch:
- `runtime_opt_kloop_operator`

Inputs:
- `os/data-telemetry/cron-logs/kloop-subsystem-bridge/`
- `os/data-telemetry/cron-logs/delegation-routing-outcomes/`
- `~/.openclaw/logs/runtime-telemetry.jsonl`

Reference controls:
- `os/config/mape-k/branch-ledger.v1.yaml`
- `os/config/mape-k/worktree-route-map.v1.yaml`

## Required behavior

1. Read objective contract for this program.
2. Derive one bounded improvement proposal hypothesis.
3. Emit proposal artifact only (no runtime mutation).
4. Include expected effect, risk, guardrails, and evidence refs.
5. Stop when stop conditions are reached.

## Proposal quality rules

1. Proposal must target measurable metric movement in objective contract.
2. Proposal must preserve gate-first execution model.
3. Proposal must include rollback-safe apply path.
4. Prefer simpler policy/cadence recommendations before invasive changes.

## Loop skeleton

1. Sense latest telemetry and prior outcomes.
2. Propose one ranked candidate.
3. Record proposal artifact.
4. Await mission-control decision.
5. If accepted, let orchestrator run shadow apply path.
6. Evaluate post-window metrics and record learning outcome.

## Hard constraints

- Never edit production runtime branch code directly from this program.
- Never modify `branch-ledger.v1.yaml` directly.
- Never bypass lane preflight and gate checks.
- Never promote without telemetry-health-green evidence.

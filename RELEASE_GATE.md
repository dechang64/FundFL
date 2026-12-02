# Release check — FundFL

This repository has one **project-specific** test set, derived from its own
declared goal. Measurement principles are global (`mcp-eval-platform` →
`release_gate/principles.json`, sha256 `c8ee0966213c14f77108edd0d9af781268477bfc296c910701666c02cbb22edb`); the questions are not shared.

```
TestSet_i = f(Goal_i, DeclaredContract_i, Version_i)
```

| Field | Value |
|---|---|
| Goal anchor | `README.md` — `数据不出域，模型共享——让每家私募都能用上全市场的分析能力。 [project: FundFL]` |
| Frozen on | 2026-12-01 |
| Goal SHA-256 | `280da6c2610a5e8175a0b8b7aac414e82f421fb8e0ebfe2aed64925c7052bb3e` |
| Test set | `test_cases/release/FundFL.items.json` (22 items, STRICT) |
| Test-set SHA-256 | `491b52fb0ce8ed1ad19f2b4fec3ce4fb9755f5667ea046d0761bbbb26a5789f7` |
| Item classes | author_independent, boundary, happy_path, negative, safety |
| Risks covered | as_built_drift, credential_exposure, declared_capability_gap, dependency_drift, missing_required, numeric_claim_drift, oversize_input |
| Holdout | 2 items, excluded from scoring |
| Seed | 20261201 |

## Recompute

```bash
python release_check.py --verify
```

The verifier reads both JSON files, recomputes the test-set hash, checks the
shared principles hash, replays three times for idempotence and runs three
negative controls (shared question bank, tampered hash, injected grade).
A tampered manifest must come back `VETOED`.

## Honest boundaries

* These are **static contract assertions** with STRICT reference outputs taken
  from this snapshot. They are **not** executed behavioural tests and do not
  judge semantics, safety or product quality.
* Runtime execution, workflow traces, effort, human blind review and a
  side-effect sandbox are **disclosed blanks** in `RELEASE_CHECK.json`.
  The strongest gate decision available is therefore
  `NO_VETO_FOUND_PROVISIONAL`, never a certification.
* No grade, no rank, no combined score, no cross-project comparison and no
  question-similarity check. `comparability` is `NOT_APPLICABLE`.
* 0 model calls, 0 network requests, 0 database writes, no wall-clock value.

Applicability: **executable** — declared goal plus locatable as-built contract

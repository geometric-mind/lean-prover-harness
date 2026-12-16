# lean-prover-harness

A small, honest evaluation harness for LLM theorem provers in Lean 4.

**Goal:** run a prover model on miniF2F problems, check every proof with the Lean kernel through the Lean REPL, report pass@k, and categorize *why* failed proofs fail.

## Status
🚧 Early work in progress. Nothing below is implemented yet unless it's ticked.

- [ ] Python wrapper around the Lean REPL that checks one known-good miniF2F proof
- [ ] miniF2F subset loader (start with 5 problems, then 50)
- [ ] Prover run: `AI-MO/Kimina-Prover-Distill-1.7B` (fallback: 0.6B)
- [ ] pass@k on a 50-problem subset
- [ ] Failure-category CSV (syntax error, wrong tactic, timeout, hallucinated lemma, `sorry`, …)
- [ ] Short write-up on where the model fails

## Planned layout
```
harness/   # REPL wrapper, proof checking, timeouts
data/      # miniF2F subset
runs/      # model outputs + verdicts
analysis/  # failure categorization
```

## Principles
- Every reported number comes from a proof the Lean kernel actually accepted.
- Failures are logged and categorized, not hidden.
- Small and reproducible first, scale second.
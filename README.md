# Efficient LLM Router

A design repository for the SK Telecom Efficient LLM Routing Challenge in the 2026 Open Source Developer Contest. The goal is to choose model calls that maximize answer quality under a tier-specific budget, with particular attention to the lower-cost Fast tier.

## Current status

This repository is in the planning phase. The current tree contains contest and design documents, not an executable router, training pipeline, or benchmark command. There is no setup or run command yet. The exact public dataset schema, candidate-model metadata, and simulator call contract remain open until the challenge data and interface are available.

## Challenge constraints

The planned router must meet the contest's operating constraints:

- Support Fast, Balanced, and Premium budget tiers. Lower-cost tiers receive greater weight in evaluation.
- Run as an offline router. The evaluated code must not make external API, network, or model calls.
- Return an answer produced by a candidate model that was actually called for that request.
- Use public data for training and design, then evaluate against the private simulator.

The official task description is [the SK Telecom challenge brief](https://www.kossa.kr/materials/2026/ossp/tasks-skt.html).

## Intended design

The core idea is output-quality prediction followed by budget-aware escalation, rather than selecting a model only from prompt difficulty.

1. Train a lightweight predictor from public examples pairing a prompt, a candidate model output, and its quality label.
2. Use the budget tier and available candidate information to choose an initial model call.
3. Estimate the quality of the returned candidate output. Escalate to another candidate only when the expected quality improvement justifies its additional cost and the tier budget permits it.
4. Return one of the outputs actually produced during the request.

The router is intended to decide how to use the challenge-provided candidates. It is not intended to call hosted LLM APIs itself. The precise features, candidate catalog, inference interface, and escalation thresholds depend on the data and simulator contracts, which are not finalized in the current design documents.

## Evaluation approach

The design targets the challenge's three budget tiers. Evaluation compares quality achieved within each tier's budget, with greater weight assigned to lower-budget tiers. Latency is a tie-breaker. The direction document proposes comparisons against simple routing baselines, including random choice and always-cheap or always-expensive selection, and emphasizes reproducibility and generalization.

## Repository contents

- [`docs/direction.md`](docs/direction.md): proposed technical approach, challenge constraints, evaluation priorities, and open decisions.
- [`docs/tasks.md`](docs/tasks.md): challenge tasks and evaluation details.
- [`docs/overview.md`](docs/overview.md): overview of the 2026 contest.

Read `docs/direction.md` first for the project plan. Since implementation has not started, cloning this repository alone does not provide a runnable router.

## Open decisions

The design records these items as pending:

- The dataset's exact schema and quality-label definition.
- The candidate models and their cost or other metadata fields.
- The simulator's exact input and output contract.
- The lightweight local feature or embedding model, including runtime and license fit.

These choices must be resolved against the published challenge materials before implementing or claiming benchmark results.

## License

Apache-2.0. See [`LICENSE`](LICENSE).

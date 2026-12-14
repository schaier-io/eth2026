# Agent Operating Guide

This repository is meant to be usable by teammates running Codex, Claude, or another coding agent without the local design skills installed on this machine.

## Context by task

Use [CONTEXT.md](./CONTEXT.md) for product language and [the docs index](./docs/INDEX.md) to locate relevant [decisions](./docs/adr/). For product behavior, consult the [PRD](./docs/random-jury-belief-resolution-prd.md). For sequencing or architecture gaps, check [tasks](./tasks.md) or the [architecture review](./docs/architecture-review.md) against the current implementation.

## Current Product Frame

TruthMarket is a random-jury belief-resolution protocol. It is not a fact-checking product, not an oracle, and not an external truth source.

Use this language:

- "random-jury belief resolution"
- "immutable claim/rules document"
- "committed vote"
- "selected juror"
- "risked stake"
- "slashed pool"

Avoid this language unless discussing rejected alternatives:

- "fact-checking oracle"
- "source of truth"
- "operator reveals votes"
- "Apify decides the outcome"

## Local Skills

Some earlier planning used local design skills such as:

- `grill-me`
- `to-prd`
- `improve-codebase-architecture`
- `domain-model`

Those skills are not required to work on this repo. Their outputs have been copied into versioned documentation. Do not assume a teammate has the same local skills installed.

If an agent does have similar skills available, it may use them, but repo files are authoritative.

## Implementation Guardrails

- Preserve classic commit-reveal. The operator must not be able to decrypt or reveal votes.
- Keep Swarm focused on immutable claim/rules documents.
- Keep SpaceComputer randomness central to jury selection.
- Keep Apify optional and out of the critical path.
- Treat Sourcify as optional verification hygiene.
- Do not reintroduce oracle/fact-checker framing into product docs or code comments.
- Update ADRs when a decision is hard to reverse, surprising without context, and based on a real trade-off.

## Contract behavior

Check [TruthMarket.sol](./contracts/src/TruthMarket.sol) and [contract tests](./contracts/test/) for current stake, reveal, settlement and fee behavior. For the rationale behind jury counting and nonce revocation, see [ADR 0006](./docs/adr/0006-count-based-jury-voting.md) and [ADR 0007](./docs/adr/0007-nonce-leak-revocation.md).

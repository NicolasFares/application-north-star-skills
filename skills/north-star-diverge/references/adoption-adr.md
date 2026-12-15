# Adopt the <backend | frontend> north star

## Status: accepted <!-- proposed | accepted | superseded -->

Adopts [`<path-to-spec>`](../path/to/spec.md) as the **target architecture** for
`<package or app path>`. The spec is application-agnostic by design and is **measured
against, not rewritten to match**, this repo.

The mapping and the divergence ledger change as the code moves, so they live in a page, not
in this ADR: [`docs/architecture/north-star.md`](../architecture/north-star.md) (template:
`north-star-page.md`). This ADR records the decision and stays unedited once accepted.

<!-- If the spec leaves questions open by design (wire convention, DI style, tree
     literalness), close them here as numbered decisions. A later change to one is a new
     ADR that supersedes this one. -->

1. **<Decision>** — <what was decided and why>.

## Considered options

- **<Option>** — rejected. <Why.>

## Consequences

- The lint contracts (R1) become the merge gate for the adopted layering.
- Every change follows the spec's review checklist, citing rule IDs in review rather
  than paraphrasing.

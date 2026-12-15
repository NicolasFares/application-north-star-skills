# North star: <backend | frontend>

<!-- Lives at docs/architecture/north-star.md. A living page: edit it in place as the code
     moves. The decision to adopt the spec is an ADR (adoption-adr.md), which stays
     unedited once accepted and points here. -->

Target architecture: [`<path-to-spec>`](../path/to/spec.md), adopted in
[ADR NNNN](../adr/NNNN-adopt-<backend|frontend>-north-star.md). Migration: <complete | in progress>.

## Mapping

<!-- The spec uses stand-in names. Pin the real ones here: this block is what the
     guardrail, review and audit skills read. -->

- Root package / app: `<myapp>` → `<yours>`
- Bounded contexts / features: `<ordering, billing, identity>` → `<yours>`
- Gates: `<lint-imports / eslint boundaries command>`, `<test command>`, `<budget scripts>`

## Divergence ledger

Where this repo deliberately departs from the spec. Each entry cites the rule ID, the reason,
and the trigger that would make you revisit it. An entry here is the alternative to an
exemption in the lint config: the lint config stays clean. Append entries; when one is
revisited and dropped, delete it (git keeps it).

- **(a) <Rule ID> — <one-line summary>.** <Why the departure is right for this repo.>
  Revisit when <trigger>.

# Documentation rules

## Decide what to persist

- Keep rules with the narrowest owner that covers their scope. Record current,
  durable knowledge that callers or maintainers need and that code,
  configuration, tests, and existing documentation do not already convey.
  Prefer updating the nearest existing document.
- Classify an accepted requirement by its lifetime and owner. Keep
  task-specific conclusions in the conversation or working context. Put
  observable product contracts in implementation, executable tests, and
  caller documentation where required. Put durable design constraints in the
  narrowest owning `DESIGN.md`.
- Create a `README.md` or `DESIGN.md` when its intended readers need durable
  knowledge. When a material change affects a necessary design constraint,
  update the owning document before implementation. Reconcile affected
  documentation, tests, and code in the same change.

## Caller and maintainer guides

- Write `README.md` for callers. Cover the purpose, supported interface, usage,
  guarantees, and failure modes they need. Put policy paradigms, algorithms,
  backend topology, implementation candidates, and design alternatives in
  `DESIGN.md` when they explain a durable design. Include those details in the
  caller guide only when the observable contract requires them.
- Write `DESIGN.md` for maintainers as an implementation-independent
  specification of the intended system. Record adopted durable designs or
  selected plans for material design changes using verified goals, invariants,
  ownership, seams, observable contracts, failure semantics, and necessary
  rationale. Evaluate the current implementation against this specification
  separately. Keep completion status, gaps, migration progress, and task
  tracking in the working context.
- Keep a design document within its owning module. Describe a neighboring
  module through the input, output, guarantee, or dependency direction the
  owner requires. Name the external owner of each cross-module guarantee.
- Use the project's domain vocabulary. Include adopted decisions and a
  rejected alternative's rationale when it still constrains future choices.
  Keep request chronology, restated prompts, unverified diagnoses, unadopted
  mechanisms, and illustrative examples outside the statement of the design.
- Keep both guides concise and current. Consolidate overlapping rules and
  remove stale claims. Use headings where they help readers navigate.

## Repository-wide testing guidance

- Use a root `TESTING.md` when stable, non-obvious testing guidance shared
  across modules needs its own document. Keep check configuration with its
  executable owner and individual test details with their modules.

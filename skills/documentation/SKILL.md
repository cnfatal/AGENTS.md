---
name: documentation
description: Decide where to record durable project knowledge and write or review repository or module README.md, TESTING.md, and exceptional DESIGN.md files. Keeps source code as the authoritative design record.
---

# Documentation rules

## Code carries the design

- Source code is the authoritative design record. `interface` declarations,
  type definitions, handler signatures, validation schemas, tests, and concise
  comments state the contract directly; do not keep a second contract copy in
  Markdown.
- Put durable design constraints in the owning code: interface types,
  invariants enforced by handlers and tests, and comments where the reason is
  not evident to a maintainer. Skip a separate document when code already
  explains the behavior.
- Do not create or maintain `DESIGN.md` by default. An existing design file
  may remain only for high-level approach, boundaries, or decisions that code
  comments and tests cannot carry; keep it short, link to the owning
  interfaces and tests, and delete stale material as soon as code explains it.
- Design documents and READMEs must not copy interface blocks, type fields,
  field lists, route tables, or schema definitions. Link to the owning source
  file or symbol instead; update the source `interface` and the referring docs
  together when the contract changes.

## Caller guides

- Write `README.md` for callers. Cover purpose, supported usage, minimal
  configuration, guarantees, failure modes, and concrete examples. Link to
  source interfaces when signatures are needed; keep README rules consistent
  with code and tests.
- Keep a `README.md` within its owning module for module-specific usage.
  Describe neighboring modules through the input, output, guarantee, or
  dependency direction the owner requires and name the owner of each
  cross-module guarantee.
- When a caller-visible change affects necessary usage or guarantees, update
  source interfaces, tests, and the owning README in the same change. README
  material that code or tests now establish should be shortened to the
  caller-facing rule and reference.

## Deciding what to persist

- Keep rules with the narrowest owner that covers their scope. Record current,
  durable knowledge that callers or maintainers need and that code,
  configuration, tests, and existing documentation do not already convey.
  Prefer updating the nearest existing document.
- Classify an accepted requirement by its lifetime and owner. Keep
  task-specific conclusions in the conversation or working context. Put
  observable product contracts in code, executable tests, and caller
  documentation where required. Put high-level rationale or a cross-module
  boundary decision in the owning `README.md` or an exceptional short
  `DESIGN.md`.
- If a legacy `DESIGN.md` is present, evaluate it against the current
  implementation separately. Move executable contracts into source
  interfaces/tests, review differences, and delete or shorten the document
  instead of letting it become a parallel specification.
- Keep guides concise and current. Consolidate overlapping rules and remove
  stale claims. Use headings where they help readers navigate.

## Repository-wide testing guidance

- Use a root `TESTING.md` when stable, non-obvious testing guidance shared
  across modules needs its own document. Keep check configuration with its
  executable owner and individual test details with their modules.

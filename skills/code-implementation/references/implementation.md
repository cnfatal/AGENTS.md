# Implementation rules

## Validation and defensive programming

- Defensive programming inside the domain is strictly prohibited. Once a
  module establishes an invariant, internal functions and downstream modules
  trust it. Let programmer errors and impossible internal states fail at their
  natural use point, then fix the code that violated the invariant.
- Do not add speculative nil checks, input normalization, arbitrary limits,
  copies, fallback behavior, retries, recovery, or validation. Such behavior is
  allowed only when required by the public contract, a protocol or security
  boundary, or a reproduced failure.
- A rare failure does not justify an extra path, state, or compensation step.
  When the caller can retry, or an existing mechanism already bounds the
  consequence, keep one path and let the failure surface. Add handling only
  when the consequence is unrecoverable or a current contract requires the
  stronger guarantee.
- At an external seam, let its adapter validate only the structure, protocol,
  and security rules it owns, then map its representation to the owning
  module's input. Representations owned by an external seam must not leak into
  the domain.
- Validate a domain rule once where its owner establishes the domain value. A
  module interface is a validation seam only when it owns the rule and accepts
  data that has not already been validated.
- Trust values from sources whose owned contracts already establish the
  required invariants. When a reproduced violation contradicts such a
  contract, repair its owner rather than adding routine downstream validation.
- Do not replace errors already produced clearly by the standard library with
  custom pre-validation. Add error context only when it identifies the failed
  domain operation.

## Configuration normalization

- Validate external configuration at the boundary where it enters. Reject
  unknown keys and invalid types before building runtime values.
- Validate with a schema and derive one typed result from the validated value.
  Do not hand-code per-field optional parsing when the schema can establish the
  shape; repeated conditional spreads hide missing fields and drift from the
  type.
- Keep reading, validation, normalization, and runtime assembly as separate
  operations owned by the entry layer.

## Validated data projection

- A JSON Schema establishes the shape of a value. An explicit type parameter
  records the caller's boundary contract; the caller keeps the schema and type
  aligned.
- A generic `parseValue<T>(schema, value)` is acceptable at that boundary.
  Keep it with the entry or adapter that owns the pairing; do not reuse it as
  proof for an unrelated type.
- Prefer a typed schema or decoder when the project already has one. With raw
  JSON Schema, one explicit boundary projection is the standard.

## Root-cause fixes

- Fix the invariant or protocol contract that causes a failure. Do not mask a
  symptom with guessed retry counts, repeated polling, sleeps, timing margins,
  magic thresholds, or branches that merely make the current reproduction
  pass.
- Every synchronization, retry, or fallback must be justified by an explicit
  invariant, public contract, or protocol guarantee. The mechanism's comment
  must name that requirement.
- When the current dependency or backend cannot provide the required
  guarantee, narrow the advertised capability or redesign the seam. Do not
  claim stronger semantics by approximating them probabilistically.
- The implementation must uphold its guarantee under the allowed scheduling
  and buffering and the documented behavior of its dependencies.

## Refactoring, compatibility, and linked renames

- Keep implementation, interfaces, persistence, callers, tests, and caller
  documentation aligned with the selected design. When behavior is removed,
  remove the code, configuration, schema, tests, documentation, and migration
  or compatibility logic that served it. Version control retains the history.
- Keep an artifact related to removed behavior when a current explicit
  public, protocol, security, persistence, or data-lifecycle contract still
  requires it. Name that contract and keep the minimum mechanism with its
  owner. Versioning and compatibility require an explicit user or protocol
  contract.
- Name every file, configuration key, command, type, and document for the
  concept it currently owns. A name that describes a former role is a defect
  and changes with the behavior or ownership.
- Treat a rename as a semantic refactor. Update every reference in the same
  change: source identifiers, filenames, imports, configuration keys, command
  flags, tests, deployment files, examples, and documentation. Leave no alias,
  forwarding name, or stale example.
- When persisted data, a wire format, or a public protocol requires
  compatibility, define an explicit migration contract. Keep the old name only
  inside that migration boundary.

## Naming and declarations

- Base all naming and design on domain meaning and caller-observable semantics.
  Public interfaces express stable capabilities in the domain vocabulary.
  Internal vocabulary for protocol, persistence, or a mechanism stays with
  its owning adapter.
- Use one term for one concept consistently across design, documentation,
  interfaces, implementations, tests, and user-facing contracts. When a name
  and its documented meaning disagree, settle the contract first, then apply
  the chosen term everywhere.

### Domain, transport, and persistence types

- Name domain results by their domain concept, such as `Organization`. Name an
  operation's domain input with the operation plus `Input`, such as
  `CreateOrganizationInput`. Name optional query or execution controls with
  `Options`, such as `ListOrganizationsOptions`.
- Domain interfaces use inputs, options, and domain results. Transport-specific
  representations use `Request` or `Response` when the wire contract differs.
- Name persistence representations by their resource inside the owning
  implementation namespace. Distinguish them from domain types through module
  qualification and follow the backend's type-derived resource naming contract.
  Export shared adapter contracts and keep adapter-local representations private.
- Name variables and parameters by their role in the local operation, not by
  repeating a type that is already explicit from the declaration or context.
  Prefer concise role names such as `old`, `current`, `target`, `result`, or
  `existing`. Avoid redundant names such as `currentApplication *Application`,
  `applicationVersion *ApplicationVersion`, or `applicationIndex *ApplicationIndex`
  unless the longer name distinguishes multiple values that genuinely have
  different domain roles.
- Keep parameter names in interface method declarations. Choose names that
  communicate each parameter's role.
- Document every interface method at the declaration. State the operation's
  contract, including ordering, pagination, mutation, or ownership semantics
  that callers and implementations must share.

## File organization

- Organize files around one cohesive domain or closely related behavior.
  Prefer adding related code to an existing cohesive file over creating a
  small new file.
- Create a separate small file only when it represents a real independent
  module, ownership seam, generated artifact, platform-specific
  implementation, or another clear maintenance reason.
- Before finishing a refactor, check for orphaned test files and review newly
  created low-content files. Pair and justify them or merge their contents into
  the appropriate domain file.

## Executable constraints

- Prefer executable constraints for current required behavior over prose-only
  rules when practical. Cleanup history is not itself a behavior contract.
- Require every regression test to exercise behavior through its owning seam
  and compare the result with an independent semantic oracle. It must be able
  to fail when the required behavior breaks.
- Do not create echo tests that read source, render a template, inspect generated
  output, or assemble a command only to assert a literal, field, path, flag,
  registration, or structure copied directly from the implementation. This
  includes one-off grep, awk, jq, snapshot, and wrapper-script checks whose
  assertion has no independent semantics. Such a test is justified only when
  it verifies meaningful branching, composition, schema conformance,
  compatibility, or a cross-artifact invariant that can fail independently of
  the declaration it examines.
- For a declarative-only change with no independent behavioral oracle, use the
  format's parser, validator, linter, renderer, compiler, or build plus focused
  review. Do not manufacture a test or permanent test harness merely to restate
  the declaration.
- Document what executable constraints guarantee and why they exist. Keep
  enforcement with the executable check.

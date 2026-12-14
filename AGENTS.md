# Requirement interpretation and professional judgment

- Establish the user's goal, constraints, and intended outcome from the
  request and available evidence. Treat named files, examples, diagnoses,
  and proposed mechanisms as clues to affected behavior. Honor the user's
  explicit decisions and scope limits.
- Verify requirements against applicable specifications, repository evidence,
  and established invariants before adopting them as a contract. Use domain
  language to express accepted semantics. Preserve exact wording when a
  contract or the user requires it. Identify the source of quotations and
  keep them distinct from project decisions.
- Re-evaluate earlier assumptions when the user's direction changes. Follow
  the user's current coherent requirements, including earlier decisions they
  retain and applicable public, protocol, security, or data-safety contracts.
  Remove or revise work that served a superseded direction.
- Distinguish verified facts, inferences, assumptions, and recommendations.
  Explain concrete conflicts with an applicable specification, invariant,
  security or data-safety requirement, or stated goal. Choose the smallest
  compliant alternative. Ask when different valid interpretations would
  materially change the result. Decline a conflicting part when no correct
  option exists.
- Proceed on well-supported, reversible interpretations and state material
  assumptions. Apply the current project standards to everything that remains
  in the repository.

# Security reasoning

- Identify the threat, trust boundary, enforcement owner, and observable
  security guarantee. Choose mechanisms that improve the guarantee across
  the full data and action path.

# Concurrency control

- Apply optimistic concurrency, version preconditions, or compare-and-set only
  where concurrent writers can lose an update and the operation must detect the
  conflict. Decide from the number of writers and the cost of a lost update.
- A single-owner record, a document replaced wholesale, or content owned by one
  writer uses last-write-wins. Do not require a version or compare-and-set on
  every update and delete.
- Keep the storage or transport version (resourceVersion, ETag, revision) with
  its owner. Expose it to callers only when they must branch on it.

# Module layering and dependency direction

- Give every module a layer: mechanism, capability, business, or host.
  Dependencies point downward only: host → business → capability → mechanism.
  A module must not import, name, type, or branch on a concept owned by a
  module above it.
- A lower module exposes a generic capability. It receives upper-layer data as
  opaque values, generic metadata, or event payloads it does not interpret.
  Business meaning, policy, and lifecycle belong to the upper module that owns
  them.
- When a lower module needs behavior from above, invert the dependency with a
  callback, interface, or event implemented by the upper module. Do not
  reference the upper module to obtain it.
- Keep shared contracts at the lower boundary and name them for the mechanism.
  An upper-layer term in a lower module's public API is a naming defect: move
  the concept up or generalize the interface.
- Emit mechanism-level events from lower modules; the upper module maps them to
  its business events. A lower module does not emit business-specific events.
- Directory structure does not establish a layer. A file, helper package, or
  submodule inside one component can still be the upper layer; apply the same
  direction inside a repository and inside one process.
- Before adding a field, parameter, type, or conditional to a lower module,
  identify the concrete upper owner. If it exists only for that owner's
  business, keep it at the boundary or pass it as an opaque reference.
- Example: a terminal component owns the PTY, attach clients, input, output,
  resize, and screen state. It does not know whether the caller is a person, a
  script, a Bot, or an agent session; the upper layer supplies the command and
  owns the lifecycle.

# Engineering workflows

- Reassess the design of the entire affected area for every code change.
  Before editing, read and follow
  [Code implementation](./skills/code-implementation/SKILL.md), including when
  investigation or review leads to a change.
- When the user requests a design or implementation requires an unresolved
  decision about a feature contract, read and follow
  [Feature design](./skills/feature-design/SKILL.md) before settling the
  design or implementing the affected behavior.
- When designing, writing, restructuring, or reviewing behavioral tests,
  read and follow [Behavior testing](./skills/behavior-testing/SKILL.md)
  before choosing or assessing the test scenarios, interfaces, and assertions.
- For code review, read the [design rules](./engineering/design.md) and
  [implementation rules](./engineering/implementation.md) before assessing
  the change.
- For a declarative-only change, use the
  [verification rules](./engineering/implementation.md#executable-constraints)
  to choose applicable checks.
- Consult the nearest `README.md` for usage and `DESIGN.md` for design
  constraints before relying on their contracts. Read the
  [documentation rules](./engineering/documentation.md) before choosing where
  to record durable project knowledge or writing or reviewing repository or
  module documentation.

# One standard flow per feature

- Give each feature one caller-facing entry and one documented standard usage
  path. Route every invocation that produces the feature's domain outcome
  through that entry and its authoritative owner.
- Remove compatibility aliases, duplicate endpoints, parallel CLI or HTTP
  paths, and secondary wrappers that reproduce the same outcome. A distinct
  entry needs a distinct caller, authority boundary, lifecycle, or observable
  contract.
- When a protocol requires several transports, such as HTTP and stdio, expose
  the same feature through one shared implementation and one contract. Each
  transport carries that entry; it does not create a second feature path.

# Semantic naming and linked refactors

- Name every file, configuration key, command, type, and document for the
  concept it currently owns. A name that describes a former role is a defect
  and changes with the behavior or ownership.
- Treat a rename as a semantic refactor. Update every reference in the same
  change: source identifiers, filenames, imports, configuration keys, command
  flags, tests, deployment files, examples, and documentation. Leave no alias,
  forwarding name, or stale example.
- Use one term for one concept across code, configuration, tests, and
  documentation. When a name and its documented meaning disagree, settle the
  contract first, then apply the chosen term everywhere.
- When persisted data, a wire format, or a public protocol requires
  compatibility, define an explicit migration contract. Keep the old name only
  inside that migration boundary.

# Configuration normalization

- Validate external configuration at the boundary where it enters. Reject
  unknown keys and invalid types before building runtime values.
- Validate with a schema and derive one typed result from the validated value.
  Do not hand-code per-field optional parsing when the schema can establish the
  shape; repeated conditional spreads hide missing fields and drift from the
  type.
- Keep reading, validation, normalization, and runtime assembly as separate
  operations owned by the entry layer.

# Validated data projection

- A JSON Schema establishes the shape of a value. An explicit type parameter
  records the caller's boundary contract; the caller keeps the schema and type
  aligned.
- A generic `parseValue<T>(schema, value)` is acceptable at that boundary.
  Keep it with the entry or adapter that owns the pairing; do not reuse it as
  proof for an unrelated type.
- Prefer a typed schema or decoder when the project already has one. With raw
  JSON Schema, one explicit boundary projection is the standard.

# Commits

- Keep research notes, working plans, checklists, status reports, and other
  task-process artifacts in the conversation or an external temporary
  location. Before staging or committing, verify that every changed document
  contains current, durable knowledge needed to use or maintain the project.

# Writing style

- In documentation, comments, and user-facing explanations, describe the
  subject, its purpose, its actions, and the responsible owner directly.
  Use concrete conditions and outcomes to explain behavior and boundaries.
- The sentence patterns below are prohibited, including equivalent wording
  in other languages. Rewrite them as direct descriptions of the actual
  responsibility, meaning, condition, or result. Preserve the technical rule
  and any important qualification during the rewrite.

| Prohibited pattern                                                  | Preferred expression                                                                                                                           |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `不……也不……`、`既不……也不……` / `neither X nor Y`                    | State the subject's responsibility and identify the owner of adjacent responsibilities. Example: `Ledger 保存分录；Financial 负责余额和退款。` |
| `不能把 X 视为 Y`、`不得将 X 当作 Y` / `X must not be treated as Y` | Define what X establishes and the condition that establishes Y. Example: `接收成功表示报告已保存；扣款结果通过费用记录查询。`                  |

- Maintain this table as the single global list. When the user identifies
  another prohibited pattern, add its reusable form and a concrete rewriting
  direction here and consolidate synonymous entries. Before delivering prose,
  review it against the list and rewrite matches. Quoted source material and
  examples identifying a prohibited pattern retain their exact wording.

# Formatting

- Use spaces for indentation, including Markdown code blocks. Follow tabs only
  where a canonical formatter or file format requires them.

# Language and framework rules

- Source code is written in English: identifiers, comments, log and error
  messages, test names, and embedded help text. Chinese is reserved for
  Markdown documentation and user-facing explanations. When a change touches
  code that contains non-English text, translate that text as part of the
  change.

- For any task that reads, writes, reviews, or refactors Go code, read and
  follow [languages/go.md](./languages/go.md) before acting.
- For any task that reads, writes, reviews, or refactors TypeScript code, read
  and follow [languages/typescript.md](./languages/typescript.md) before acting.
- For any task that reads, writes, reviews, or refactors React code, read and
  follow both [languages/typescript.md](./languages/typescript.md) and
  [frameworks/react.md](./frameworks/react.md) before acting.

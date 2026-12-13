---
name: feature-design
description: Design a feature when the user asks for a design or implementation requires an unresolved decision about observable behavior, interface semantics, state, failure guarantees, or compatibility. Define the contract and acceptance scenarios.
---

# Feature design

Read the [design rules](../../engineering/design.md) before choosing the
feature's contract and owner.

## Establish the behavior

Identify who initiates the operation, when it can succeed, and what its callers
need to observe. Check examples and proposed mechanisms against repository
evidence, documented contracts, and applicable specifications. Distinguish
verified requirements, assumptions, and decisions that would change the result.
Check the owning module's usage and design documents and the existing
capabilities that could fulfill the contract. Check new or ambiguous terms
against the repository's domain vocabulary. Use a concrete scenario to
resolve a term when different meanings imply different behavior.

## Choose the owner and contract

Identify each affected flow by its domain outcome. Trace how it starts, the
authoritative facts it reads, and the effects it owns. Choose the narrowest
module that can guarantee the complete outcome. Show where equivalent triggers
converge before shared decisions or effects. Name the distinct outcome,
lifecycle, or guarantee that warrants each separate flow.

Describe the inputs, results, and invariants callers need to understand.
Where relevant, specify authorization, failure outcomes, behavior on retry or
concurrent requests, and the treatment of existing callers and data. Compare
alternatives when the choice changes a guarantee or who must enforce it. Walk
one real caller through each viable interface. Compare the steps it must
coordinate, the knowledge it must carry, and which guarantees the owner can
fulfill through that interface.

For a resource that progresses across requests or processes, identify its
authoritative record and declare the conditions for progress. When those
conditions depend on child flows, name the facts each child establishes and
show how the parent uses them to determine its own outcome. If a notification
wakes a flow, name the fact the observer consults and the outcome it owns.

## Define acceptance and place the result

Use concrete acceptance scenarios to state the behavior that distinguishes a
correct implementation. Include applicable success, rejection, and failure
cases. Identify the expected result independently of the proposed implementation.
When a trigger can repeat or an effect can succeed before its result is
recorded, walk each applicable scenario through to an observable outcome.
Show how the owning flow establishes what happened, resumes the operation,
and preserves the contract under repeated triggers.

Resolve ordinary decisions from evidence and state material assumptions. Raise
decisions with the user when valid interpretations would materially change the
result and the available evidence cannot settle the choice.

Identify the caller interface where the acceptance scenarios can be exercised.
Prefer an existing interface when it can express the contract. If essential
behavior is hard to exercise through the interface, check whether the caller
is responsible for part of the guarantee. Use
[Behavior testing](../behavior-testing/SKILL.md) when turning the scenarios
into tests.

Use the [documentation rules](../../engineering/documentation.md) to decide
which conclusions belong in the current task, the product contract, or the
owning design document.

For a design request, deliver the chosen contract, acceptance scenarios, and
any open decisions. When implementation is requested, carry those conclusions
into [Code implementation](../code-implementation/SKILL.md) once the decisions
needed by the affected behavior are settled.

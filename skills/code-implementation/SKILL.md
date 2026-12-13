---
name: code-implementation
description: Implement code changes, including features with defined behavior, bug fixes, and refactors. Choose where the behavior belongs before editing, then simplify and verify the affected area.
---

# Code implementation

Read and apply the [design rules](../../engineering/design.md) and
[implementation rules](../../engineering/implementation.md) before assessing
the change. Follow applicable project, language, and framework guidance.

## Identify the flow before editing

- Start at a real caller entry point and trace it to the domain result. Name
  the flow by that result. Find where the owner reads facts, makes decisions,
  and commits effects. Read its usage and design documents and identify the
  guarantees the change must preserve.
- For a bug fix, use a reproduction or direct evidence from the affected path
  to trace the symptom to where the required guarantee fails. Fix the cause at
  its owner.
- Inventory the affected exported types, fields, and methods, all relevant
  call paths and adapters, and their tests, `README.md`, and `DESIGN.md`. Also
  inspect other implementations that may perform the same operation. For each
  item, decide what needs to change or verify why its current shape still
  belongs in the simplest design that serves the caller contract. Keep the
  inventory in the working context and repeat it when reshaping the interface.
- Choose the owning module and the point where equivalent triggers converge
  before the shared decisions or effects. Extend or merge existing paths to
  reach that point. Give a separate flow a distinct domain outcome, lifecycle,
  or guarantee that the existing flow cannot own. Settle which paths must
  change together before editing.
  For a wrapper or proposed extraction, apply the removal question in the
  [module design rules](../../engineering/design.md#module-shape) to the real
  callers. Find which guarantees and coordination the layer actually owns.
- Before adding a path or substantial custom logic, name the current contract
  or reproduced failure it serves, the existing mechanisms checked, and their
  concrete capability or ownership gap. Check supported composition before
  adding interception, synchronization, or compensation. Choose the smallest
  change at the natural owner that closes the gap. Honor correctness, security,
  and data-safety guarantees in rare cases as well.
- If the request and current contracts leave a material decision about
  caller-visible behavior, state transitions, failure guarantees, or
  compatibility unresolved, use
  [Feature design](../feature-design/SKILL.md) before implementing that
  behavior. Apply the same check when new evidence surfaces during the edit.
- When tests need to be added or changed, use
  [Behavior testing](../behavior-testing/SKILL.md) to choose where to exercise
  the behavior. For a refactor, use existing coverage or a focused scenario to
  verify the behavior the changed structure must preserve.

## Implement and reconcile the affected area

- For a change with several distinct caller scenarios, work in complete
  slices that can be verified through the real interface. When a prerequisite
  refactor moves responsibilities, verify the behavior it preserves before
  adding new behavior through the revised path.
- Apply the selected design to every affected interface, implementation,
  adapter, test, and document in the same change. Keep the scope tied to the
  requested behavior and its invariants.
- When a change adds a branch or coordination, recheck the flow's contract.
  Express variations that share its decisions and effects as inputs or
  conditions. Replace redundant custom logic when an existing mechanism
  supplies the required guarantees.
- Review the full diff alongside relevant code that the diff leaves in place.
  Trace the affected triggers again. Check that equivalent work converges at
  its owner, each changed fact has one mutation path, and coordination among
  child flows stays with their parent. Recheck each affected public declaration
  for caller value. Apply the design and implementation rules to extract,
  merge, reshape, remove, or retain affected logic and artifacts. Resolve the
  findings needed for consistency across the affected area.

## Verify the final behavior

Verify the result through its normal entry points after the final structural
changes. For a bug fix, check the expected caller outcome in the original
failure scenario when practical. When that scenario cannot be rerun, use the
closest check that exercises the violated guarantee. Add tests when required
or when existing coverage would miss a specific regression. Use the
[verification rules](../../engineering/implementation.md#executable-constraints)
to choose the checks. Run applicable project, language, and framework checks.
Report the behavior delivered, the checks run, and any verification gaps.

---
name: behavior-testing
description: Design, write, review, or restructure behavioral tests for features, bug fixes, and refactors. Choose the test interface and expected outcome, reproduce regressions, control dependencies, and keep coverage tied to current contracts.
---

# Behavior testing

Read and apply the
[verification rules](../../engineering/implementation.md#executable-constraints)
and the project's testing guidance, including `TESTING.md` when present.

## Choose what to prove and where

- Name the required behavior or reproduced failure and how a caller can
  observe it. Inspect existing coverage before adding a case. Add or adjust
  cases when requested, required by the project, or needed to catch a
  specific regression. Use the project's normal validators for changes
  governed only by a declarative format.
- Choose an existing caller interface that exercises the complete behavior
  with the smallest adequate setup. Test an operation directly when it owns
  the whole guarantee. Use a higher entry point when the guarantee depends
  on adapter mapping, composition, or coordination across calls. If the
  behavior cannot be exercised through an owned interface, identify the
  missing coverage and use the [module design rules](../../engineering/design.md#module-shape)
  to assess the interface before introducing a new one.
- Derive expected results from the governing contract, a worked example, or
  another independent source. Assert results and effects the contract makes
  observable, such as a value returned by a subsequent read, a domain error,
  or an event received at a boundary. Use an interaction assertion when the
  interaction itself is the guarantee, such as submitting an external charge
  at most once.

## Keep the feedback loop trustworthy

- Exercise the behavior under test and its relevant collaborators with real
  implementations. Reuse a supported local test backend when the guarantee
  depends on storage or protocol semantics. Substitute a dependency at its
  owned interface when access, isolation, time, or deterministic failure
  requires control. Check that the substitute preserves the semantics the
  assertion relies on.
- For a regression, run a focused scenario against the original behavior
  when practical. Confirm it fails for the reported symptom. After the fix,
  rerun the focused scenario and the original reproduction when they differ.
  Report an unverified reproduction or missing test interface as a gap.
  When timing or ordering matters, use the project's existing controls to
  exercise the conditions that distinguish the failing behavior.
- For test-first work, take one complete observable scenario at a time.
  Confirm the test fails for the missing behavior, make it pass, then use
  that feedback to choose the next scenario. Run focused checks during the
  work and the project's applicable checks on the final result.

## Keep coverage aligned with the design

- For behavior-preserving refactors, use the same caller scenarios before
  and after the change when practical. If the owning interface moves, carry
  the scenarios to its successor and preserve coverage at other interfaces
  with distinct guarantees.
- Remove tests for contracts that the change removes. For behavior that
  remains, remove tests tied to former internal steps after replacement
  coverage passes. Clean up fixtures that have lost their purpose. Review
  failures after a refactor for a real contract change or a test coupled to
  the former implementation before updating assertions.

# Go completion checks, migrations, and persistence models

## Completion checks

- Before finishing a Go change, run the repository's canonical formatting,
  generation, test, vet, lint, and static-analysis commands that apply to the
  affected scope. When the repository has no canonical checks, run `gofmt` on
  changed Go files, `go test ./...`, `go vet ./...`, and a maintained static
  analyzer compatible with the module's Go version, such as `staticcheck`.
- Also run the official Go `modernize` analyzers on the affected packages,
  including tests and applicable build tags. Passing tests, `go vet`, or
  Staticcheck does not establish modernization coverage. Verify the selected
  tool's available analyzers and enabled checks; `gopls` and `go fix` need not
  expose or enable the same set. Report unavailable checks as unverified.
- Review modernization diagnostics or suggested diffs before applying fixes.
  Apply changes compatible with the supported Go versions and required
  semantics, then rerun the affected checks.
- For sequential benchmarks targeting Go 1.24 or newer, prefer `for b.Loop()`
  where applicable and review `bloop` findings on `b.N` loops. Check timer
  boundaries and compiler-optimization effects, and rerun affected benchmarks
  after migration. Preserve `b.RunParallel` semantics and retain a different
  loop when the benchmark's measured behavior requires it.
- Review every diagnostic. Completion requires no unexplained finding in the
  changed scope; remove unused declarations, unreachable branches, ineffective
  assignments, stale compatibility code, and helpers orphaned by the change.
  Fix the owning code rather than suppressing a valid diagnostic.
- Inspect generated Go and schema artifacts through their owning generator.
  Regenerate them after source contract changes and verify that a second run
  produces no diff.

## Supported-version migrations

- Read the supported Go language, toolchain, and dependency versions from the
  repository's module and build configuration. Write for that declared range;
  do not preserve compatibility with older versions unless an explicit
  external contract requires it.
- Treat deprecation and version-compatibility diagnostics in the affected call
  path as migration work. Confirm the replacement against the version actually
  selected by the module, preserve observable semantics, and migrate every
  equivalent use in the affected scope.
- A language, toolchain, or dependency migration does not itself authorize
  narrowing exported names, visibility, or signatures. Preserve the supported
  public surface unless an explicit versioned contract requires a breaking
  change.
- When the supported minimum version advances, remove compatibility branches,
  wrappers, build constraints, and tests whose only purpose was the previous
  version. Update generated artifacts and caller documentation when the
  migration changes an observable contract.

## Common Store persistence models

- In packages backed by `xiaoshiai.cn/common/store`, name each persistence model
  by its resource noun, such as `store.User` or `store.Identifier`, and embed
  `commonstore.ObjectMeta`. Let common derive the collection name from that
  type. Package qualification separates it from `identity.User`.
- Keep persistence models as data containers with framework-required metadata
  methods. Implement business validation, authorization and state transitions
  in services or functions, rather than as operations on model instances.
- Use `ResourceName()` only when an explicit resource-identifier contract cannot
  be expressed by the native type-name convention. Document that contract;
  implementation prefixes such as `Stored` do not justify an override.
- Check schema registration and backend operations against the actual derived
  collection name before completing a persistence-model change.

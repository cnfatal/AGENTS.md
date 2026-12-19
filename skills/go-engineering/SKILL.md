---
name: go-engineering
description: Detailed Go engineering guidance for designing variadic operation/construction options, running Go completion and modernization checks (modernize, staticcheck, b.Loop), supported-version migrations, Common Store persistence models, and Go formatting/composition patterns.
---

# Go engineering

Use this skill alongside the core Go rules when working on Go options APIs,
completion and modernization checks, version migrations, persistence models, or
composition-root patterns.

## References

- Read [options, declarations, and style](./references/options-and-style.md)
  when designing or refactoring variadic options (operation vs. construction
  options and option naming), interface/function declarations, dependency
  assembly examples, composite literals, or call chains.
- Read [completion checks, migrations, and persistence models](./references/checks-and-migrations.md)
  before finishing a Go change (vet/staticcheck/`modernize`/`b.Loop`/generated
  artifacts), migrating Go or dependency versions, or authoring
  `xiaoshiai.cn/common/store` persistence models.

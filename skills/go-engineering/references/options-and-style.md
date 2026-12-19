# Go options, declarations, and style

## Dependency assembly example

Do not use `init()` or global singleton variables. Construct shared instances
once in the composition root (`Run`) and pass direct dependencies explicitly:

```go
// Forbidden: package variable creates a global singleton.
var defaultCache = NewCache()

// Forbidden: init performs implicit initialization outside the composition root.
func init() {
  RegisterCache(NewCache())
}

// Each structure declares only the direct dependencies it uses.
type API struct {
  Store Store
  Cache *Cache
}

type Worker struct {
  Cache *Cache
}

type Runtime struct {
  API    *API
  Worker *Worker
}

// Run is the composition root. Options contain configuration, not constructed
// dependencies. Context controls lifetime; it is not a dependency container.
func Run(ctx context.Context, options *Options) error {
  storage, err := NewStore(ctx, options.Store)
  if err != nil {
    return err
  }

  // Shared lifetime does not require a global singleton. Create one instance
  // here and inject it into every structure that directly depends on it.
  cache := NewCache(storage)

  target := &Runtime{
    API:    NewAPI(storage, cache),
    Worker: NewWorker(cache),
  }
  return target.Run(ctx)
}
```

## Function and interface declarations

- Keep a function or method declaration on one line when the complete
  declaration remains reasonably short and readable. Do not vertically expand
  parameters merely because there is more than one parameter.
- Split a declaration across lines only when the single-line form is too long
  or when the parameter structure materially benefits from grouping.
- Order interface methods by semantic capability. Keep closely related methods
  together and separate distinct groups with one blank line. Make each group
  evident through method names and contracts; group comments carry semantics
  not expressed by the methods themselves.

## Variadic options

Choose the option representation from its lifecycle and extension semantics.
Do not assume either a function or an interface is inherently faster; use
benchmarks and escape analysis for performance claims.

### Operation options

Operation options are expanded on recurring calls such as Store List, Get,
Create, Watch, or controller event processing. Model them as open interfaces
implemented by concrete values:

```go
type ListOptions struct {
  Size int
  Sort string
}

type ListOption interface {
  ApplyToList(*ListOptions)
}

type DefaultSizeOption int

func (option DefaultSizeOption) ApplyToList(options *ListOptions) {
  if options.Size == 0 {
    options.Size = int(option)
  }
}

func DefaultSize(size int) DefaultSizeOption {
  return DefaultSizeOption(size)
}
```

- Use an exported `ApplyToXxx(*XxxOptions)` method and an exported accumulator
  when external packages may define operation options. Do not seal the option
  vocabulary behind a private method or an unexported accumulator.
- Have constructors return concrete option types. Do not return a captured
  closure for an operation option.
- When one semantic option applies to several operations, use one concrete type
  that implements each applicable `ApplyToXxx` interface.
- Provide one `ApplyXxxOptions` expansion function per accumulator. Store and
  adapter implementations use it instead of repeating option loops.
- Keep option values immutable while applying them. Scalar fields may replace
  earlier values in declaration order; collection semantics must be explicit.

#### Operation option naming

- Name the accumulator `XxxOptions`, its variadic interface `XxxOption`, the
  application method `ApplyToXxx`, and the expansion function
  `ApplyXxxOptions`.
- Name a concrete option by its semantic setting as `<Stem>Option`. Do not put
  the target operation in the concrete type or constructor name. One concrete
  option implements every applicable operation interface.
- Keep the constructor suffix and concrete type stem identical:
  `WithSort` returns `SortOption`, `WithFieldRequirements` returns
  `FieldRequirementsOption`, and `DefaultSize` returns `DefaultSizeOption`.
- Use `WithXxx` to set, append, or enable a value unconditionally. Use
  `DefaultXxx` only to fill an omitted value. Use `WithXxxFromYyy` when the
  constructor converts another representation.
- Model a boolean capability as a parameterless `WithXxx()`. Do not use
  `WithXxx(bool)`. Add `WithoutXxx` only when callers currently need an
  explicit disabling operation.
- Do not duplicate a shared semantic option as operation-prefixed constructors
  such as `WithGetResourceVersion` or `WithDeleteResourceVersion`; use one
  `WithResourceVersion` constructor and implement the applicable interfaces.

### Construction options

Functional options remain appropriate for low-frequency construction and
startup configuration when callers intentionally need arbitrary accumulator
mutation or the option itself can fail:

```go
// Bad: external packages cannot add or compose options.
type ProgramOption interface {
  apply(*programOptions)
}

// Good: the option vocabulary and accumulator are open.
type ProgramOptions struct {
  Sources []Source
}

type ProgramOption func(*ProgramOptions)

func WithSources(sources ...Source) ProgramOption {
  return func(options *ProgramOptions) {
    options.Sources = sources
  }
}
```

- Use construction functional options only outside recurring request, storage,
  event, and reconciliation hot paths.
- Export both the function type and accumulator type, and export the fields
  that external construction options need to modify.
- A captured closure in a construction option is acceptable only when its
  initialization-only lifecycle makes that allocation immaterial or a
  benchmark demonstrates that it is acceptable.
- Resolve defaults first, then apply option functions once in declaration
  order. Keep validation with the module that owns the resulting settings.

## Composite literals

```go
// Good: a short two-field value stays compact.
user := UserInfo{Name: "user", Enabled: true}

// Good: expand when the value has several fields or complex nesting.
config := Config{
  Name:    "worker",
  Enabled: true,
  Policy:  Policy{Mode: "strict", Retries: 3},
  Targets: []Target{{Name: "primary", Weight: 100}},
}
```

- Keep a keyed struct literal with two or three short fields on one line when
  the complete value remains easy to scan. The same applies to short nested
  literals and short slice or map elements.
- Expand a literal when it has more than three fields, contains long
  expressions, needs comments, or its nesting makes the single-line form hard
  to read. Use one field per line at the level that needs expansion; simple
  nested values may remain compact.
- Do not expand a readable literal mechanically. When touching a dense literal,
  reformat only the level whose current shape harms readability.

## Chained calls

- Keep short, readable call chains on one line, including calls such as
  `log.FromContext(ctx).Error(err, "cache billing account")` and
  `time.Now().UTC()`.
- Split a chain across lines when its length or structure harms readability.
  Choose breaks that expose meaningful stages; format with `gofmt`.
- When editing a chain, assess the complete expression for readability rather
  than applying a fixed number of calls per line.

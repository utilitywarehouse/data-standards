# Go Style Guide
How we write Go. See [../general/naming-conventions.md](../general/naming-conventions.md) for naming rules this guide builds on.

# Contents
- [Formatting](#formatting)
- [Linting](#linting)
- [Naming](#naming)
- [Errors](#errors)
- [Logging](#logging)
- [Testing](#testing)

# Formatting
**Do**
- Run everything through `gofmt` and `goimports` before committing. `gofumpt` is a reasonable stricter option.
- Group imports in three blocks (standard library, third-party, your own module) and let the tooling order them.
- Use `any` instead of `interface{}`.

**Don't**
- Hand-order imports.

# Linting
**Do**
- Run `golangci-lint` (or similar) in CI, with one shared config at the repo root.
- Start from a broad rule set and turn off specific linters on purpose.
- Name the linter a `//nolint` is suppressing, and ideally say why.
- Add doc comments to exported identifiers, though a short, self-explanatory export doesn't need three lines restating its own name.

**Don't**
- Let `//nolint` comments pile up as a substitute for actually deciding whether a rule applies.
- Keep a separate lint config per package.

# Naming
- Package names are short, lowercase, no underscores or mixedCaps.
- `PascalCase` for exported identifiers, `camelCase` for unexported ones.
- Receiver names are short and consistent across every method on the same type.
- Acronyms keep their case: `ID`, `URL`, `HTTP`, not `Id`, `Url`, `Http`.
- Sentinel errors are package-level vars with an `Err` prefix: `var ErrNotFound = errors.New("not found")`.
- A constructor for type `T` is named `NewT`.

# Errors
**Do**
- Wrap errors by default when passing them up the stack, using `%w`:
```go
if err := doStuff(); err != nil {
    return fmt.Errorf("failed to do stuff: %w", err)
}
```
  `%w` keeps `errors.Is`/`errors.As` working for whoever's further up the call stack.
- Check errors where they happen.

**Don't**
- Thread a `(value, error)` pair further than you have to.
- Wrap an error when doing so would leak implementation detail across a boundary that shouldn't know about it. Skip the wrap there, deliberately.

# Logging
**Do**
- Use the standard library's structured logging (`log/slog`).
- Log structured key-value attributes, not formatted strings, so logs stay queryable.

**Don't**
- Reach for a third-party logger unless it's genuinely missing something you need.

# Testing
**Do**
- Use table-driven tests for anything with more than a couple of input/output cases.
- Default to `require` over `assert` when a repo uses `testify`. It stops the test on the first failure instead of letting things cascade into confusing downstream errors:
```go
// require: stops here if this fails, so the real problem is obvious
require.NoError(t, os.WriteFile(file, []byte(contents), 0o600))

// assert: the test carries on even if the write failed, and later
// assertions fail for a confusing, unrelated reason
assert.NoError(t, os.WriteFile(file, []byte(contents), 0o600))
```
  `assert` still earns its place when you want to see every independent failure from one run rather than just the first:
```go
got, err := SomeFunc()
require.NoError(t, err) // nothing else matters if this fails
assert.Equal(t, expectedFoo, got.Foo)
assert.Equal(t, expectedBar, got.Bar) // still reported even if Foo was wrong
```
- Mark and separate integration/E2E tests so the default run stays fast.

**Don't**
- Let a unit test depend on anything external.

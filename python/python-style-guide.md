# Python Style Guide
How we write Python. See [../general/naming-conventions.md](../general/naming-conventions.md) for naming rules this guide builds on.

# Contents
- [Toolchain](#toolchain)
- [Typing](#typing)
- [Style](#style)
- [Naming](#naming)
- [Errors](#errors)
- [Dependencies](#dependencies)
- [Testing](#testing)

# Toolchain
**Do**
- Pick one package manager (`uv` is a good default) and let it handle the interpreter, dependencies, virtualenvs, locking, and dev tools.
- Pin the Python version floor in version control: a `.python-version` file.
- Use one linter and formatter for both jobs (`ruff` does both), configured at the repo root.

**Don't**
- Mix pip, poetry, pdm, and conda in the same project.
- Hand-edit a lockfile. Use the package manager's own commands.
- Override the lint config per-project without a reason written down in the PR.

# Typing
**Do**
- Add type hints to every public function, method, and dataclass field.
- Let `ruff` enforce typing-related lint rules as part of the standard lint run.
- Comment a bare `Any` explaining why nothing more specific would work.
- Start typing from day one on a new project.

**Don't**
- Defer typing with the plan to add it later.

# Style
**Do**
- Reach for the standard library before a dependency: `dataclasses` over a third-party struct library, `pathlib` over string-joining with `os.path`, `logging` over `print`.
- Write the explicit version over the clever one.
- Pass dependencies in as arguments. A function that needs a database connection takes one.
- Use async where it actually earns its keep: I/O-heavy work.

**Don't**
- Use metaclasses or monkeypatch in library code.
- Give a module import-time side effects: importing it shouldn't touch the network, the filesystem, or the environment.
- Put logic in `__init__.py`. It's a re-export surface.
- Reach for a global singleton to supply a dependency.
- Mix sync and async APIs in the same module.

# Naming
- `snake_case` for modules, functions, and variables; `PascalCase` for classes; `UPPER_SNAKE_CASE` for module-level constants.
- A package's distribution name and its import name can differ. Keep the mapping between them obvious rather than inventing a new pattern per package.

# Errors
**Do**
- Raise specific exceptions internally, and turn them into a typed result at the boundary where a caller actually has to decide what to do about it.
- Re-raise an error, wrap it, or log it with enough context to debug later.

**Don't**
- Write a bare `except Exception:` that just swallows the error.

# Dependencies
**Do**
- Say what a new dependency replaces and why the standard library wasn't enough, in the PR.

# Testing
**Do**
- Use `pytest`, with tests living in the project's `tests/` directory.
- Mark integration tests explicitly (`@pytest.mark.integration`) and skip them by default.
- Ship new behaviour with tests in the same change. Start a bug fix with a test that reproduces it.
- Treat coverage as a signal.

**Don't**
- Let a unit test touch the network, the real clock, or anything outside a temp directory.
- Write a test just to nudge a coverage number.

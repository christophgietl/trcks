# Coding agent instructions for the `trcks` repository

## Project requirements

- `trcks` is a Python library for type-safe railway-oriented programming (ROP).
- `trcks` encourages returning domain errors instead of raising them.
- `trcks` provides generic return types for synchronous and asynchronous functions.
  These types are type aliases based exclusively on out-of-the-box Python types.
- `trcks` supports two distinct but equivalent programming styles:
  - OOP style for developers who prefer method chaining
  - FP style for developers who prefer function composition
- `trcks` uses similar terminology for both programming styles
  to make transitioning between them as easy as possible.
- `trcks` avoids FP jargon outside `trcks.fp` to make adoption as easy as possible.
- `trcks` includes a [skill for coding agents](https://agentskills.io/home).

## Architecture decisions

### Application layers and import contracts

The section `tool.importlinter.contracts` in [pyproject.toml](pyproject.toml)
must contain at least:

- exhaustive `layers` contracts that cover `trcks` and its subpackages
- `protected` contracts that restrict imports of private packages
  (e.g. `trcks.fp._monads`) and external packages (e.g. `typing_extensions`)

### Generic types defined in `trcks`

- The type `trcks.Result[FailureType, SuccessType]` is a discriminated union
  of `FailureType` and `SuccessType` based on `tuple`.
  It lets functions return domain errors instead of raising them.
- The other types in `trcks` are combinations of `collections.abc.Awaitable`,
  `collections.abc.Iterable`, `trcks.Result`, and `tuple`
  (e.g. `trcks.AwaitableResultTuple[FailureType, SuccessType]` and
  `trcks.ResultIterable[FailureType, SuccessType]`).

### Wrapper classes defined in `trcks.oop`

- The package `trcks.oop` provides wrapper classes for OOP-style method chaining
  (e.g. `trcks.oop.Wrapper` and `trcks.oop.ResultWrapper`).
- All wrapper classes are lightweight and immutable.
- All wrapper class methods return new wrapper instances.

### Pipelines and monads defined in `trcks.fp`

- The module `trcks.fp.composition` provides
  higher-order functions for composing functions.
- The package `trcks.fp.monads` provides type-specific mapping functions
  for `collections.abc.Awaitable`, `trcks.AwaitableResult`, `trcks.AwaitableResultTuple`,
  `trcks.AwaitableTuple`, `trcks.Result`, `trcks.ResultTuple`, and `tuple` values.

### Agent skill

- located in [skills/trcks/](skills/trcks/) for discoverability
- split into [main file](skills/trcks/SKILL.md) and
  `skills/trcks/references/*.md` files (progressive disclosure)
- included in the source distribution file and in the wheel file
  (in line with the [Library Skills](https://library-skills.io) standard)

## Code style

### Markdown code style

- Respect the `flavor` settings in `tool.rumdl` and `tool.rumdl.per-file-flavor`
  in [pyproject.toml](pyproject.toml).
- Keep headlines free of hyperlinks.
  Write package, module, class, and function names as inline code instead.

### Python code style

- Give every module a `__docformat__ = "google"` dunder.

- Place all module dunders after imports, including imports inside
  `if TYPE_CHECKING:` blocks.

- Sort module dunders alphabetically (e.g. `__all__` before `__docformat__`).

- Sort functions alphabetically within each module.

- Sort classes alphabetically within each module.

- Sort methods alphabetically within each class.

- Use the following import patterns across code and documentation:

  ```pycon
  >>> # Generic types from the main package:
  >>> from trcks import (
  ...     AwaitableResult,
  ...     AwaitableResultTuple,
  ...     Failure,
  ...     Result,
  ...     ResultTuple,
  ... )
  >>> # OOP wrapper classes:
  >>> from trcks.oop import (
  ...     AwaitableResultTupleWrapper,
  ...     AwaitableResultWrapper,
  ...     AwaitableTupleWrapper,
  ...     AwaitableWrapper,
  ...     ResultTupleWrapper,
  ...     ResultWrapper,
  ...     TupleWrapper,
  ...     Wrapper,
  ... )
  >>> # FP composition helpers:
  >>> from trcks.fp.composition import Pipeline3, compose, pipe
  >>> # FP monads (with single-letter aliases for conciseness):
  >>> from trcks.fp.monads import (
  ...     awaitable as a,
  ...     awaitable_result as ar,
  ...     awaitable_result_tuple as art,
  ...     awaitable_tuple as at,
  ...     identity as i,
  ...     result as r,
  ...     result_tuple as rt,
  ...     tuple_ as t,
  ... )

  ```

## Language style

Apply these rules in prose such as docstrings, documentation, and comments,
but not in code, paths, URLs, commands, or identifiers:

- Use the Oxford comma in lists of three or more items
  (e.g. "red, green, and blue" instead of "red, green and blue").
- Prefer active voice over passive voice
  (e.g. "No module may import X" instead of "X may not be imported").
- Prefer "and" over slashes to express combinations
  (e.g. "red and blue" instead of "red/blue").
- Prefer "or" over slashes to express alternatives
  (e.g. "success or failure" instead of "success/failure").
- Prefer "or" over "and/or"
  (e.g. "success or failure" instead of "success and/or failure").
- Prefer periods over semicolons.
- Prefer short sentences over long ones.

## Development tools

`trcks` uses `uv` for managing dependencies and tools.

```shell
# Run linting and code formatting (incl. ruff and rumdl):
uv run pre-commit run --all-files             # all hooks
uv run pre-commit run --all-files ruff-check  # one hook
# Run static type checks:
uv run --all-extras mypy
uv run --all-extras pyrefly check
uv run --all-extras pyright
# Verify type completeness:
uv run --all-extras pyright --verifytypes trcks
# Run unit tests and doctests:
uv run pytest
# Enforce rules for the imports within and between Python packages:
uv run import-linter lint
# Validate the agent skill against the agentskills.io specification:
uv run skills-ref validate skills/trcks
# Generate documentation:
uv run zensical build
# Build distribution package:
uv build
```

## Testing strategy

- The section `tool.pytest.ini_options` in [pyproject.toml](pyproject.toml) must
  enable doctest collection across all `*.md` and `*.py` files and
  require 100% coverage of `trcks`.
- Every public function in [src/trcks/](src/trcks/) must have a docstring with ≥1 example
  (except for property methods, dunder methods, and deprecated aliases).
  Reuse example functions from existing doctests.
- Mark unreachable code in [src/trcks/](src/trcks/) with `# pragma: no cover`
  (needed for deprecated aliases, not needed for `if TYPE_CHECKING` blocks).

## Documentation requirements

### Documentation website

- The documentation website is built with Zensical,
  configured in [mkdocs.yml](mkdocs.yml), and written in `docs/**/*.md`.
- Update [mkdocs.yml](mkdocs.yml) and `docs/**/*.md`
  whenever features, architecture, or UI changes.
- API docs in `docs/reference/trcks.*.md` must mirror
  the module and class structure of `trcks`
  (e.g. `trcks.fp.monads.result` → [docs/reference/trcks.fp.monads.result.md](docs/reference/trcks.fp.monads.result.md)).
  Create, delete, or rename these files to match module or class changes.
- Keep [docs/index.md](docs/index.md) in sync with [README.md](README.md).
  Note: `docs/index.md` must not have a setup section.
- Keep [the glossary](docs/glossary.md) up to date when introducing new terms.

### Further documentation

- Keep [this file](AGENTS.md) up to date when architecture or tooling changes.
- Keep [CONTRIBUTING.md](CONTRIBUTING.md) up to date when tooling changes.
- Keep [README.md](README.md) up to date when features or UI changes.
- Keep [the agent skill](skills/trcks/) up to date
  when features, architecture, or the public API changes.

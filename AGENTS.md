<!-- ppt-begin: agents -->
# Agent instructions

You are an AI agent working on speedups.
These rules apply to the code you write or change. Leave existing code that
doesn't follow them alone, because bringing it in line is separate work and
would bury your change in the diff.

[CONTRIBUTING.md](CONTRIBUTING.md) has the commands, under "Setting up" and
"Running the tests".

## Before you report it as done

- Run the tests and the checks and read their output, because a change that
  was never run is a guess.
- Cover every line and branch you add with a test, because code without a test
  breaks without anyone noticing.
- Never change or delete an existing test to make it pass. Those tests record
  behaviour that users rely on, so when one fails, fix your change.

## Compatibility

- Keep the public API working, because other people's code depends on it. A
  name that has to go gets a deprecation warning first.
- Write code that runs on every Python version that `requires-python` in
  `pyproject.toml` allows, so check the oldest one before you use a newer
  feature.
- Ask before you add a dependency, because everyone who installs
  speedups gets it as well.

## Code

- Keep lines within 79 characters, use single quotes for strings and use
  f-strings for formatting. Ruff enforces the line length and the quotes, and
  "Automatic formatting" in CONTRIBUTING.md has the command that fixes them.
- Annotate every function signature and every variable, as in
  `count: int = 0`, so a reader never has to work out a type.
- Give every function and class a docstring in Google style, tests included,
  so a reader knows what it is for before reading the body.
- Show how a public function is used with a doctest in its docstring, because
  an example is the first thing a reader looks for.
- Keep functions short. When one does two things, split it, because a short
  function can be named, tested and reused on its own.
- Import modules and reach names through them: `import pathlib` with
  `pathlib.Path`, or `from package import module`. That way every name shows
  where it comes from. Only an `__init__.py` imports names directly, to
  re-export the public API.
- In Django code, give a module an alias when apps share its name, as in
  `from app import models as app_models`.
- Write a test as a plain pytest function instead of a method on a class,
  because fixtures and parametrisation already share the setup.

## Commits and pull requests

- Branch from `develop` and open the pull request against `develop`, because
  that is where the next release is put together.
- Start the commit subject with the kind of change (`fix:`, `feat:`, `docs:`,
  `test:`, `perf:`, `refactor:`, `build:`, `ci:`, `chore:` or `style:`),
  followed by a summary in lower case. Say in the body why the change was
  needed, because the diff already shows what changed.
- Keep a pull request to one change, because a small one is reviewed sooner.
- Open a pull request, an issue or a comment only when the person you work for
  asked you to. Otherwise hand your work to them, because they are the one who
  answers for it. [AI_POLICY.md](AI_POLICY.md) has the rest.

## Writing

- Write documentation, docstrings and comments in British spelling by default,
  such as "behaviour" and "initialise". Identifiers and API names keep the
  spelling they have.
- Use plain ASCII punctuation, so straight quotes and a plain hyphen, because
  they look the same in every terminal and editor.
- Leave out emoji and sales language such as "seamless" or "powerful". Say
  what the code does and where it stops working.
<!-- ppt-end: agents -->

## speedups

- pytest collects the doctests of the `.py` modules in `speedups` only. An
  example in the docstring of a `.pyx` module is never run, so a Cython
  function still needs its test in `tests`.

# Speedups

C/Cython extension library: fast ASCII STL I/O and PostgreSQL binary
array to NumPy conversion. Python >=3.10, BSD-3-Clause.

## Build

```sh
uv sync --all-extras
```

`setup.py` is required for Cython extension compilation -- do not remove
or replace it.

## Test

```sh
uv run pytest tests/test_stl.py       # no external deps
uv run pytest tests/test_arrays.py    # requires local PostgreSQL binaries
```

The PostgreSQL integration tests use `pytest-postgresql`. Its `postgresql`
fixture starts a temporary local server. It finds `pg_ctl` by running
`pg_config --bindir`, so only `pg_config` must be available on `PATH`:

```sh
command -v pg_config
pg_config --bindir
```

An unrelated Docker container does not satisfy this fixture.

## Lint & Typecheck

```sh
uv run ruff check . && uv run ruff format --check . && uv run codespell .
uv run pyright speedups tests && uv run mypy speedups
```

Config lives in `ruff.toml` and `pyproject.toml`.

## Quality Gate

Before reporting work as complete, run the full tox suite and confirm
it passes:

```sh
uvx --with tox-uv tox -p auto
```

All environments must pass. Do not present results to the user until
tox is green -- fix issues yourself first.

Do not modify existing tests to make them pass. The existing tests are
correct and verify backwards compatibility. If a test fails, fix your
code, not the test.

## Gotchas

- `stl.pyx` uses `language_level=2` intentionally (C string ops,
  `sscanf`/`fprintf`) -- do not "upgrade" it to 3
- `psycopg_array.pyx` uses `language_level=3`
- Every `.pyx` module must have a corresponding `.pyi` type stub
- Type hints required on all new/modified `.py` files (except
  `__init__.py`, `__about__.py`)
- Use `from __future__ import annotations` in type-checked pure Python
  modules
- Dual-checker type ignore syntax:
  `# type: ignore[mypy-code, ty:ty-code]`
- Cython modules cannot be measured by Python coverage tools -- test
  indirectly via integration tests
- `hton.h` is vendored from MagicStack/py-pgproto (Apache 2.0) --
  prefer syncing from upstream; if applying a local bug-fix patch,
  keep it minimal and document in the commit message

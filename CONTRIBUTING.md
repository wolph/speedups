# Contributing

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/speedups/issues) first, then open
a [new issue](https://github.com/wolph/speedups/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/speedups/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

## Setting up

This package compiles Cython extensions while it builds. Keep `setup.py`
because the build backend calls it to compile those extensions.

Fork [speedups](https://github.com/wolph/speedups) on GitHub and clone your
fork. Install the package and every development dependency with uv. The
locked `psycopg-binary` has no wheel for Python 3.15, so the command names an
older version:

```bash
git clone git@github.com:<YOU>/speedups.git
cd speedups
uv sync --all-extras --python 3.13
```

## Running the tests

The STL tests do not need external services:

```bash
uv run pytest tests/test_stl.py
```

The low-level PostgreSQL binary array converter tests also run without a
PostgreSQL server:

```bash
uv run pytest tests/test_psycopg_array.py
```

The psycopg loader integration tests use the `pytest-postgresql` `postgresql`
fixture. The fixture finds `pg_ctl` through `pg_config` and starts a temporary
local server. Check the resolved binary directory before running the
integration tests:

```bash
command -v pg_config
pg_config --bindir
```

Once the local PostgreSQL executables are available, run:

```bash
uv run pytest tests/test_arrays.py
```

Ruff and codespell check the source and documentation. Pyright and mypy check
the typed Python API:

```bash
uv run ruff check .
uv run ruff format --check .
uv run codespell .
uv run pyright speedups tests
uv run mypy speedups
```

Run the full tox matrix before you publish changes:

```bash
uvx --with tox-uv tox
```

Tox builds the extension against every supported Python and NumPy combination,
then runs the lint and type-check environments. A successful run ends with
every environment marked `OK`.

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/speedups/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->

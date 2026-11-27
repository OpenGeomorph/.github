# OpenGeomorph Contributing Guide

## Welcome

Welcome to the OpenGeomorph Contributing Guide. OpenGeomorph develops open-source libraries and QGIS plugins for
geomorphology and sedimentology. This guide applies to every repository in the organisation. Setup, code
organisation and test commands specific to one repository are described on the *Development* page of that
repository's documentation (`docs/development`).

OpenGeomorph code is written in Python, C++ and R. The sections *Coding style* and *Checks* give a general rule
first, followed by the conventions for each language. Other languages can be added where they are the better tool;
this guide then gets a section for them.

Contributions we accept:

* **Bug reports**: wrong numerical results, broken file or format handling, crashes
* **Feature development**: new functionality agreed on in an issue first
* **Tests**: unit tests, regression tests against reference data
* **Documentation**: docstrings, user guides, this guide

At this time, we do not accept:

* Changes to scientific or methodological behaviour without a discussion in the issue tracker
  (see *Design decisions* below)
* New third-party dependencies without prior agreement

## Your first contribution

You do not need to know this whole guide to contribute. Start here:

1. **Open an issue** using one of the forms and describe what you want to change or what went wrong.
   For questions, use [GitHub Discussions](https://github.com/orgs/OpenGeomorph/discussions).
2. **Create a branch** named after the issue, for example `fix/31-nodata-at-tile-edge`, and make your change.
   If you do not have write access to the repository, fork it first and create the branch in your fork.
3. **Open a pull request** that links the issue. The automated checks tell you what is still missing.

Your first pull request does not have to be perfect. If a check fails and you are not sure why, say so in the pull
request: a maintainer will help you finish it. The full standards below apply to what is merged, not to your first
draft.

**Questions about software engineering are always welcome**: Git, tests, type checking, the automated checks, or how
to structure your code. Write to the maintainers directly at dhandy1@uni-koeln.de. Nobody is expected to know all of
this already.

The rest of this guide is a reference. Read the section you need when you need it.

## Ground rules

* **Every contribution is measured by four qualities: stability, maintainability, documentation and security.**
* Be respectful in all written communication: issues, pull requests and commit messages.
  See the [Code of Conduct](CODE_OF_CONDUCT.md).
* **Always open an issue before you start working.** The issue makes every change traceable: why it was made, what
  was decided and which pull request implemented it. It is also where the approach is agreed on before work begins.
  No pull request without an issue.
* One logical change per pull request. Do not bundle unrelated fixes.
* All new behaviour must be covered by tests.

## AI usage

> "In the kernel community we do open source because it results in
> better technology, not because of religious reasons. And so we make
> decisions primarily based on technical merit. Not fear of new tools."
>
> — Linus Torvalds, on AI-assisted contributions to the Linux kernel
> ([Ars Technica](https://arstechnica.com/ai/2026/07/linus-torvalds-to-critics-of-ai-coding-in-linux-fork-it-or-just-walk-away/), July 2026)

Using AI tools to help write code is allowed and welcomed. What counts is the result, not how the code came about:
clean code and a clean architecture that are stable, maintainable, documented and secure. Judge the code on its
merits, not on how it was produced.

AI is no reason to drop software engineering practices. It does not change any of the standards in this guide.

* **Verify by running the code, not by assuming it works.** Run the relevant tests or a short script before calling
  something done, especially for numerical output, coordinate handling and file formats. A plausible-looking value is
  not the same as a checked one.
* **Scientific and methodological choices are not the AI's to decide.** If a change has more than one defensible
  answer (a resampling method, a normalisation, a threshold, how missing data is treated), stop and open a
  `decision` issue instead of picking one and hardcoding it.
* Every AI-generated change needs a human to read and understand it before it is committed.
* AI-generated code follows the same rules as any other code, especially "no speculative abstractions" below.
* AI is well suited to keeping docstrings in sync with the code, but it must produce this project's style
  (see *Coding style*), not generic filler.

## Issue management

Issues are filed through the issue forms; blank issues are disabled.

* **Bug report**: expected and actual behaviour, the affected file and line if known, and a minimal reproduction
  (a short code snippet or a small input file).
* **Feature request**: the problem it solves, not just the desired solution, and the proposed change at the level of
  functions, parameters or data formats.
* **Design decision**: a question with more than one defensible answer. See *Design decisions*.
* **Documentation** and **Maintenance** (tests, CI, tooling, dependencies).

Questions go to [GitHub Discussions](https://github.com/orgs/OpenGeomorph/discussions).

**Security vulnerabilities are never reported in public** issues, pull requests or discussions. Report them as
described in [SECURITY.md](SECURITY.md).

## Design decisions

Questions that constrain more than one module or are expensive to reverse are discussed in a `decision` issue
before any code is written. The issue states the question, the options and their trade-offs.

Once decided, the outcome is recorded as an architecture decision record (ADR) in the repository's `docs/adr/`,
as described in that directory's `README.md`. An accepted ADR is never edited; a changed decision gets a new record
that supersedes the old one.

Methodological choices that are not the single obviously correct answer end up as an explicit parameter with a
documented default, not as a hardcoded value.

## Best practices

* **No unnecessary comments.** Only comment the *why* when it is non-obvious: a hidden constraint, a subtle
  invariant, a workaround for a specific bug. Do not describe what the code does.
* **No commented-out code.** Delete code that is no longer needed; the history keeps it.
* **No speculative abstractions.** Three similar lines are better than a premature helper. Generalise only when there
  are three or more concrete call sites.
* **No broad exception handling.** Catch only the exception types that can actually occur. Never use
  `except Exception`.
* **Scientific methods cite their source** in the documentation, and the repository's `REFERENCES.md` lists the
  full references.
* **Never commit credentials, tokens or private keys.**
* **Validate at system boundaries only.** Validate user input and data read from external files and services.
  Trust numpy, GDAL and library guarantees internally.

## Coding style

Code follows the established conventions of its language's ecosystem, with equivalent checks (formatter, linter,
static analysis, tests). The conventions for each language used in OpenGeomorph are set below. When another language
is introduced, this guide gets a section for it.

### Python

* **Type hints everywhere, clean under `mypy --strict`.** Every parameter, return type and class field. Modern syntax
  only: `list[float]`, `X | None`, `Literal[...]`, not `typing.List` or `typing.Optional`.
* **`from __future__ import annotations`** at the top of every module.
* **Google-style docstrings** where a docstring is warranted at all. Sections are included only when they add
  information the name and type hints don't already give:

  ```python
  def encode(latitude: float, longitude: float, *, precision: int = 12) -> str:
      """One-line summary of what this does, not what it's named.

      Args:
          latitude: What this parameter means, not its type.
          precision: Only explain non-obvious defaults or constraints.

      Returns:
          What the return value represents, not just its type.

      Raises:
          SomeError: Only if this function actually, deliberately raises it.

      Example:
          Only if the call itself isn't already obvious from the signature.
      """
  ```

  A docstring says what the name and the type hints do not:

  ```python
  # BAD: restates the name, Args duplicates the type hints, Raises is a guess.
  def slope(dem: NDArray[np.float32], cell_size_m: float) -> NDArray[np.float32]:
      """
      This function calculates the slope.

      Args:
          dem (NDArray): The DEM.
          cell_size_m (float): The cell size.

      Raises:
          ValueError: If the input is invalid.
      """

  # GOOD
  def slope(dem: NDArray[np.float32], cell_size_m: float) -> NDArray[np.float32]:
      """Slope in degrees from a DEM in metres, using Horn's (1981) finite differences."""
  ```

  Before committing a generated or edited docstring, re-read it and cut anything that fails this check:
  - Does the summary say something the function's name doesn't already say?
  - Does every `Args:` line add meaning beyond the type hint?
  - Is every `Raises:` entry an exception this function actually, deliberately raises, not a plausible guess?
  - Would deleting this sentence lose real information, or just make the docstring shorter?

  If nothing survives that check beyond the one-line summary, that is the correct, finished docstring.
* **Private helpers are prefixed with `_`** and not exported. Only the public API is unprefixed.
* **Tests with `pytest`.**
* **Dependencies are managed with [uv](https://docs.astral.sh/uv/)**; `uv.lock` is committed.
* `ruff check` and `ruff format --check` pass clean. Line length and rule set are configured in each repository's
  `pyproject.toml`.

### C++

* **C++20.**
* **Formatting with `clang-format`**, based on the LLVM style with 4-space indentation and a 100-column limit.
  The settings are in each repository's `.clang-format`.
* **Follow the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)**, checked
  with `clang-tidy`.

### R

* **Follow the [tidyverse style guide](https://style.tidyverse.org/)**, formatted automatically with
  [air](https://posit-dev.github.io/air/).
* **`lintr`** passes clean.
* **`R CMD check --as-cran`** passes without errors, warnings or notes, and the package follows the
  [CRAN Repository Policy](https://cran.r-project.org/web/packages/policies.html).
* **Tests with `testthat`.**

## Documentation

Each repository has a Sphinx documentation in `docs/`, for Python and C++ code alike. The API reference is generated
from the documentation comments in the code (docstrings in Python), so they are part of the documentation and are
reviewed as such.

The exception is R: R packages are documented with roxygen2 and published with pkgdown, as is standard in R.

## Contribution workflow

### Change types

Branch names and commit messages share one set of types, following
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

| Type | Use for |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fixes |
| `docs` | Documentation only |
| `test` | Test-only changes |
| `refactor` | Code changes that neither fix a bug nor add a feature |
| `perf` | Performance improvements |
| `build`, `ci` | Packaging and CI |
| `chore` | Cleanup, tooling, configuration, dependencies |

### Issues and branches

Branch from the current `main` and name the branch `<type>/<issue-number>-<short-description>`, for example
`feat/12-tpi-multiscale` or `fix/31-nodata-at-tile-edge`. If you do not have write access to the repository, fork
it first and create the branch in your fork. Never push or merge directly to `main`.

### Commit messages

```
fix: keep nodata at tile edges

The halo was filled with zeros, so edge pixels got a valid-looking slope.

Closes #31
```

* `type: summary` without a scope; summary lowercase, imperative mood, 50 characters max, no trailing period.
* The body explains *why*, not *what*.
* `Closes #<nr>` only in the commit that resolves the issue, otherwise `Refs #<nr>`.
* One logical step per commit. Tidy up the branch before review with `git rebase -i` and
  `git push --force-with-lease`. Never amend or rewrite commits on `main`.

### Pull requests

* Every pull request links its issue (`Closes #<nr>`).
* Open against `main` and fill in the pull request template.
* State how the change was tested: the relevant tests or the manual steps. "Tests pass" is not enough.
* Before requesting a review, check that:
  * new behaviour is covered by tests
  * `CHANGELOG.md` (R: `NEWS.md`) is updated
  * the pre-commit checks and CI pass
  * no commented-out code is left behind
  * pre-existing failures are named in the description
* A pull request is merged only when CI passes and at least one reviewer has approved it.
* Pull requests are squash-merged; the branch is deleted after the merge.

### Reviewing

A review checks that:

* the pull request links its issue
* new behaviour and bug fixes are covered by tests
* documentation and docstrings are updated
* `CHANGELOG.md` (R: `NEWS.md`) is updated
* no new dependency was added without agreement
* methodological choices are made explicit, not hidden in the code

### Tests

* All new behaviour is covered by tests.
* Every bug fix comes with a regression test that fails without the fix.
* Numerical tests compare against reference values with an explicit tolerance.

### Checks

Install the pre-commit hooks once per clone with `pre-commit install` (in Python repositories
`uv run pre-commit install`). They run before each commit and in CI.
Every repository runs the file hygiene checks (trailing whitespace, end of file, YAML and TOML syntax, large files,
merge-conflict markers, private keys), and each language gets its own checks. The exact commands are in each
repository's `.pre-commit-config.yaml`.

#### Python

`ruff` (lint and format), `mypy --strict`, `xenon` (complexity), `bandit` (security), `vulture` (dead code) and
`pylint` (duplicate code).

#### C++

`clang-format` (format) and `clang-tidy` (static analysis, including the C++ Core Guidelines checks).

#### R

`air` (format), `lintr` (lint) and `R CMD check --as-cran`.

## Releases and versioning

Every repository follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) and is tagged `vMAJOR.MINOR.PATCH`
on `main`. There is no fixed release cadence.

* **MAJOR:** a breaking change: a changed or removed part of the public API, a removed parameter, a changed default
  or output, a changed data format, or a raised minimum version of the language or of a required system library.
  Its upgrade steps go into the repository's `MIGRATING.md`.
* **MINOR:** new functionality that keeps existing code working.
* **PATCH:** bug fixes and dependency updates without new functionality.

Before 1.0.0, a minor release may contain breaking changes; they are listed in the changelog.

Public API is deprecated before it is removed: it keeps working and emits the language's deprecation warning
(Python: `DeprecationWarning`, R: `lifecycle`, C++: `[[deprecated]]`).
It is removed in the next major release at the earliest; before 1.0.0, it stays for at least one minor release.

* Every user-facing change goes into the `[Unreleased]` section of `CHANGELOG.md`
  ([Keep a Changelog](https://keepachangelog.com/en/1.1.0/)), with the issue or pull request number.
  R packages use `NEWS.md` instead, in the same format, as CRAN and pkgdown expect.
* When tagging a release, rename `[Unreleased]` to the new version and date, and update `version` and
  `date-released` in `CITATION.cff`.

## License

All OpenGeomorph repositories are licensed under the GNU General Public License v3.0 or later (GPL-3.0-or-later).
By contributing, you agree that your contribution is licensed under the same terms.

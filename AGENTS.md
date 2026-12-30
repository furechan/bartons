# bartons

Polars plugin providing financial/technical analysis expressions, implemented in Rust via PyO3 + Maturin. Currently exposes EMA, DEMA, TEMA, HMA, ZLEMA, ALMA, SMA, RMA, WMA, MOM, ROC, PPO, RSI, STOCH, WILLR, TRANGE, ATR, NATR, BBANDS, BBP, BBW, BOP, KELTNER, DONCHIAN, MAD, CCI, CLAG, CMF, MFI, OBV, ADL, ADOSC, AROON, AROONOSC, DMI, KER, KAMA, SAR, STREAK, STEP, the LINREG and QUADREG families, and the kernel-free MACD and price transforms (AVGPRICE, MEDPRICE, TYPPRICE, WCLPRICE).

## Architecture

Bartons has a Rust kernel layer and a Python expression layer; they serve
different roles and are not required to mirror one another. See
[docs/architecture.md](docs/architecture.md) for the source layout, boundaries,
and deliberate design choices.

## Build & test

Run `uv sync` from the root first. Review and allow the project `.envrc` so direnv supplies the virtual environment and native linker settings. Use `direnv exec .` for agent commands. The release workflow uses GitHub Trusted Publishing and needs no local PyPI token.

```sh
direnv exec . inv make          # install release extension, regenerate, test, type-check
direnv exec . inv build         # build sdist -> wheel in dist/, then test the wheel
direnv exec . inv dump          # list what went into the sdist
direnv exec . inv release       # push a release tag for CI Trusted Publishing
direnv exec . inv test          # native Rust tests, then pytest
direnv exec . inv bench         # release build, then benchmark (default: vs-native)
                                # also: --baseline=vs-talib or --baseline=vs-mintalib
direnv exec . inv stubs         # regenerate kernel and indicator package stubs
direnv exec . inv raise-ceiling # test newest polars-py and raise the ceiling if it passes
direnv exec . inv clean         # remove Rust targets and compiled .so files

# Native Rust bench/example targets must link libpython. The default
# extension-module feature deliberately does not. `.envrc` configures PyO3 and
# the runtime linker to use the project's uv-managed Python.
cargo bench --manifest-path bartons/Cargo.toml --no-default-features
```

`inv make` prepares the source tree: it installs an optimized extension into the
`.venv`, regenerates checked-in stubs and README content, then runs tests and
type checking. `inv build` is the complete artifact phase: it clears `dist/`,
creates the sdist, builds the wheel from that sdist, then installs and tests the
wheel in an isolated Nox environment. The persistent Cargo target under `.venv`
keeps subsequent source builds fast.

`extension-module` is a default Cargo feature because wheel builds are the
normal path. Cargo features are additive, so native Rust executables use
`--no-default-features`; there is intentionally no empty opposing feature.
This changes PyO3's linkage mode, not the generated Rust code: native targets
link libpython, while the Python extension resolves those symbols from its host
interpreter.

Requires the `.venv` to be active. The build tool is `uv`; use `uv sync` to set up the environment.

## Git workflow

Unless the user explicitly requests a different workflow, work directly on the
`main` branch and push commits directly to `main`. Do not create a feature branch
or pull request by default.

## Release workflow

**GitHub Actions owns releases.** `build.yml` creates and smoke-tests the sdist plus a complete five-platform wheel matrix and verifies all six artifacts. A version tag triggers `release.yml`, which validates the tag against the plain project version and PyPI, calls that reusable build from the tagged commit, then publishes through PyPI trusted publishing.

The default branch carries the next patch development version (`X.Y.Z.dev0`). Run `direnv exec . inv release` from `main`: it runs the full Nox matrix, changes the version to `X.Y.Z`, commits and tags it, and pushes `main` plus the tag. Only after that push succeeds does it commit and push the following patch's `.dev0` version. The tag freezes the exact release source while `main` returns immediately to development.

Review and commit all intended release changes, including README or changelog updates, before running the task. Do not create release tags or version commits by hand when the task can perform the transition. `build.yml` may also be dispatched independently as a confidence check, but publication happens only from a pushed version tag.

Never continue past a failed build, test, synchronization check, version guard,
artifact validation, upload, or PyPI verification. Retain and review the publish
output as part of the release record.

## Rust notebooks

`evcxr/` holds Rust prototyping notebooks on the [evcxr](https://github.com/evcxr/evcxr)
Jupyter kernel, installed by `scripts/install-evcxr.sh`. Each notebook declares
its crates in a versionless `:dep` cell, which resolves to whatever is newest
rather than tracking `bartons/Cargo.toml` — deliberate, since these compare
patterns rather than validate a version, and pinning them is what silently
rotted last time. Pin a single line when an experiment actually needs one.

Use the **same `:dep` block** in every notebook that needs one. The build cache
is keyed on the complete dependency set rather than per crate, so a set
differing by one crate pays its own ~80s build; identical sets share one.

`:cache` and `:opt 3` live in `~/.config/evcxr/init.evcxr`, managed in the
dotfiles repo — machine-level build settings, not project state. Without them
notebooks still work, just at ~80s per session instead of ~2s.

**Do not add an `evcxr.toml`.** It shadows `init.evcxr` entirely, settings and
`:dep` lines alike, and its schema has no cache key — so it disables `:cache`
and moves the build to kernel startup, past VS Code's launch timeout.
[evcxr/README.md](evcxr/README.md) records the measurements and the workarounds
that don't recover it.

Notebooks are for exploration only. User/contributor guidance goes to `docs/`;
internal conclusions and experiment records go to `notes/` with
their provenance — date, platform, resolved crate versions — because stored
notebook outputs carry none of that and read as current long after they aren't.
`evcxr/builder-vs-collect.ipynb` is the cautionary case: its recorded numbers
were both stale and confounded, and the corrected experiment now lives in
[benchmarks/builder-vs-collect.rs](benchmarks/builder-vs-collect.rs).

## Type checking

`ty` (Astral's type checker, https://github.com/astral-sh/ty) is the project's
designated type checker; run it as `uv run ty check`. The expression factories in
`python/bartons/indicators/lib/` holds the checkable implementations, including the wrapped
single-source ones — `expression_factory(positional_src=True)` returns a
`PositionalSrcFactory` protocol
declaring both call forms as overloads, so `EMA(20)` and `EMA(pl.col("x"), 20)`
both type as `pl.Expr`.

`uv run ty check` is **clean** and should stay that way. Two things keep it so:
`python/bartons/kernels.pyi` (generated — see below) covers the compiled
extension, which a checker cannot otherwise see into; and `evcxr/` is excluded in
`[tool.ty.src]`, those being Rust notebooks ty would parse as Python. The
runtime-registered `.bt` namespace was retired partly because it could not be
typed at all.

`direnv exec . inv stubs` runs two generators. `scripts/generate-kernel-stubs.py`
introspects the built extension for `python/bartons/kernels.pyi`; pyo3 exposes
parameter names, defaults and docstrings but **no types**, so those come from a
small `PARAM_TYPES` map and an unmapped name is a hard error. The indicator
package uses dynamic runtime `__all__`, so `stubgen -m bartons.indicators -o python`
resolves its exports and preserves the implementation imports in
`python/bartons/indicators/__init__.pyi`. Commit both generated
stubs. `python/bartons/py.typed` makes them visible to consumers.

## Adding a new indicator

See [docs/adding-an-indicator.md](docs/adding-an-indicator.md) for the full
checklist (entry points, naming, conventions, tests). In short: add a Rust
kernel + `#[polars_expr]` + `#[pyfunction]` in `bartons/src/kernels/<name>.rs`,
declare it with `pub mod <name>;` in `bartons/src/kernels/mod.rs`, register the
pyfunction in `bartons/src/lib.rs`, add the `<NAME>()` factory in
`python/bartons/indicators/lib/<name>.py` with its module-owned `__all__`, add one
star import from that module in
`python/bartons/indicators/__init__.py`, then mirror `tests/test_ema.py`.
EMA and SMA are the reference implementations.

## Key files

- [bartons/src/kernels/ema.rs](bartons/src/kernels/ema.rs) — reference implementation: the `ema` kernel, `EmaKwargs`, and the `ema_expr` / `ema_py` bindings
- [python/bartons/indicators/lib/ema.py](python/bartons/indicators/lib/ema.py) — Python-side plugin registration; implementations live under `lib`, while the public facade remains `from bartons.indicators import EMA`
- [python/bartons/support.py](python/bartons/support.py) — shared expression-factory machinery: `PLUGIN_PATH`, `expression_factory`, and its overload protocol
- [pyproject.toml](pyproject.toml) — Maturin config (module name, python-source, manifest-path)
- [bartons/Cargo.toml](bartons/Cargo.toml) — Rust dependencies (pyo3, pyo3-polars, polars)

## README

`README.md` is the distribution long description and must render correctly on
PyPI as well as GitHub. Never use repository-relative links or self-referential
links back to this repository there. External documentation and related-project
links must use absolute public URLs.

## Docs

Open work is tracked in [BACKLOG.md](BACKLOG.md).

Binding maintenance procedures:

- [Check bindings](notes/maintenance/check-bindings.md) — read-only audit of the Rust pins and Python runtime range.
- [Upgrade bindings](notes/maintenance/upgrade-bindings.md) — derive and apply compatible versions through staged build and test checks.

Follow the relevant procedure when asked to check or upgrade bindings.

- [notes/maintenance/polars-plugin-cse.md](notes/maintenance/polars-plugin-cse.md) - expression-plugin CSE regression since polars-py 1.41, upstream issue #29165, recorded version tests, discussion, and intermediate-column workaround.
- [docs/architecture.md](docs/architecture.md) — project layers, boundaries, and source layout
- [notes/maintenance/github-workflow.md](notes/maintenance/github-workflow.md) — the build and tag-driven GitHub Actions
  workflows that own releases, their operational history and cost analysis, and
  the PyPI facts (immutable `Requires-Dist`, filenames never reusable,
  yank-not-delete)
- [docs/adding-an-indicator.md](docs/adding-an-indicator.md) — the end-to-end checklist
- [notes/design/unified-run-driver.md](notes/design/unified-run-driver.md) — implemented typed `run_filter` design; new dtypes or source arities add only the concrete `FilterInput` signature they require
- [notes/benchmarks/builder-vs-collect.md](notes/benchmarks/builder-vs-collect.md) — recorded kernel micro-benchmark (2026-08-17): the `Filter` abstraction is free, `append_option` costs ~1.6× — read before touching the builder append in `run_filter`
- [notes/benchmarks/izip-vs-index.md](notes/benchmarks/izip-vs-index.md) — recorded driver micro-benchmark (2026-08-18): hoisting the per-element downcast beats `ChunkedArray::iter()`; the unified driver's numeric `FilterInput` paths use `FastIter`, which ties the native Arrow iterator in the unary single-chunk case

**Two artifacts are both called "polars"**, on unrelated version schemes, so a
bare "polars 0.54" is ambiguous. These docs say **polars-rs** for the Rust crate
(`0.5x`, `bartons/Cargo.toml`, compiled into the `.so`) and **polars-py** for the
Python package (`1.4x`, `[project].dependencies`, resolved into the venv) —
borrowed from upstream's own `rs-*` / `py-*` release tags. Defined in the Naming
section of [notes/maintenance/cargo-version-pins.md](notes/maintenance/cargo-version-pins.md).

Version/compatibility mechanics live in that doc plus
[docs/polars-ffi-version-table.md](docs/polars-ffi-version-table.md),
[notes/maintenance/polars-ffi-version-guard.md](notes/maintenance/polars-ffi-version-guard.md),
[notes/maintenance/polars-runtime-libraries.md](notes/maintenance/polars-runtime-libraries.md) and
[notes/maintenance/test-compat-helpers.md](notes/maintenance/test-compat-helpers.md). The `compat`/`rt32`/`rt64`
matrix is driven by `noxfile.py` (`uv run nox -s rt32`), with session envs under
`.venv/.nox`.

# Backlog

Items decided or considered but not scheduled. Add new items at the end.

## Mintalib: STEP should skip NaNs

Change Mintalib's `STEP` so a NaN input emits NaN without changing the previous
finite output. The next finite input should resume stepping from that retained
state rather than reseeding the filter after the NaN.

## Mintalib: rename MAV to MA

Rename the generic moving-average dispatcher from `MAV` to the conventional
`MA`. The shorter name makes its relationship to the concrete `SMA`, `EMA`,
`WMA`, and other moving averages clearer. Consider retaining `MAV` temporarily
as a deprecated compatibility alias.

## Stub generation

- Review kernel and indicator stub generation; evaluate whether `stubgen` can replace or simplify the custom generators while preserving kernel types, indicator re-exports, and expression-factory overloads.

## Polars compatibility

- Review polars-py 2.0 version handling: dependency range, compatibility matrix, Rust binding/FFI compatibility, and version checks in tooling and tests.

## Python compatibility

- Extend the Nox `locked` session to test the same prebuilt Bartons `abi3` wheel with the Polars version pinned in `uv.lock` on Python 3.11 and 3.14. Keep the broader Polars compatibility matrix on Python 3.11.

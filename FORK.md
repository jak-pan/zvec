# Fork Notice

This repository is `jak-pan`'s fork of [`alibaba/zvec`](https://github.com/alibaba/zvec).

## License

Upstream licensing is preserved unchanged: **Apache-2.0** (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)).

Under Apache-2.0 §4(b), any modified files carried forward in active patch branches should include prominent change notices describing the modifications made on that branch.

## Changes from Upstream

- **`main`:** Tracks upstream `alibaba/zvec` with no fork-only commits (`0` ahead, `119` behind upstream `main` as of `2026-12-20`).
- **Non-upstream branches carrying fork work:**

| Branch | Commits ahead | Summary |
|---|---:|---|
| `durability-tests-for-760` | 3 | Crash-recovery, manifest-damage, flush-fault, and nightly storage stability tests for upstream PR [#760](https://github.com/alibaba/zvec/pull/760) |
| `feat/upgrade-rabitq-windows-support` | 6 | Upgrade RaBitQ-Library to `v0.3.8` and enable Windows `x86_64` builds & Python linkage |
| `fix/float-bound` | 2 | Preserve exact `FLOAT` and `DOUBLE` bounds in forward filters |
| `fix/manifest-atomic-publish` | 15 | Atomic manifest publication, fail-closed validation, fence checks under write lock, WAL/orphan checks, and segment rollover fixes |
| `fix/orphan-index-dirs` | 2 | Remove unreferenced index directories during crash recovery (skipping test on Android) |
| `fix/seal-errors` | 4 | Return seal errors from `InvertedIndexer::seal()`, flush seal data before markers, and handle `reset_cf()` failures |
| `fix/seal-range-cf-in-place` | 4 | Empty range index in place at seal with durable clear and deterministic crash-image tests |
| `fix/wal-header-crash` | 1 | Skip WAL files shorter than their header during recovery |
| `perf/create-cf-once` | 4 | Create RocksDB column families in a single call and report the failing family name |

## Related Upstream Pull Requests

- [#760](https://github.com/alibaba/zvec/pull/760) (open) — test: add crash recovery coverage and nightly storage stability checks
- [#768](https://github.com/alibaba/zvec/pull/768) (closed) — fix: prevent write loss during block rotation and harden WAL recovery
- [#785](https://github.com/alibaba/zvec/pull/785) (open) — fix(idmap): compact ID map RocksDB during optimize
- [#972](https://github.com/alibaba/zvec/pull/972) (closed) — feat(storage): add durable file publication for delete snapshots
- [#973](https://github.com/alibaba/zvec/pull/973) (closed) — fix(db): preserve deletion snapshots across checkpoint retries and report ID map errors

If you are looking for upstream zvec, use [`alibaba/zvec`](https://github.com/alibaba/zvec).

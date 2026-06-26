<!-- markdownlint-disable first-line-heading -->

# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-sorting.svg
[npm-url]: https://npmjs.org/package/stream-sorting
[node-ci-img]: https://github.com/uhop/stream-sorting/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-sorting/actions/workflows/tests.yml

# About

`stream-sorting` is a streaming sort plus a suite of operations on sorted object-mode [Readable](https://nodejs.org/api/stream.html#stream_readable_streams) streams. The headline operation is a **disk-backed external merge sort** designed to sort a billion records on a laptop without OOMing. On top of the sort, the package builds key-based join, set operations (union / intersection / difference), and k-way sorted merge.

Scope of the package: anything that **requires or preserves sortedness**. Combinators that know nothing about sortedness live in [`stream-join`](https://www.npmjs.com/package/stream-join); 1→N split / route / filter lives in [`stream-fork`](https://www.npmjs.com/package/stream-fork). Built on [`stream-chain`](https://www.npmjs.com/package/stream-chain) and [`stream-join`](https://www.npmjs.com/package/stream-join) — its only runtime dependencies. **Node-only** (server / CLI); browsers are out of scope. ESM only. Distributed under the New BSD license.

# Status

**Early development.** The object-stream [wrapper protocol](./ObjectStreamWrapper), both sort algorithms ([sort](./sort), [polyphaseSort](./polyphaseSort)), and the [join](./join) family ([join](./join), [leftJoin](./leftJoin), [fullJoin](./fullJoin)) are implemented. The remaining sorted-stream operations below are still planned.

# Documentation

## Sorting

- [sort](./sort) &mdash; disk-backed external (k-way) merge sort. The headline operation.
- [polyphaseSort](./polyphaseSort) &mdash; polyphase merge sort; fixed file budget, for bounded or heterogeneous storage.

## Storage

- [ObjectStreamWrapper](./ObjectStreamWrapper) &mdash; the storage abstraction the algorithms read and write through (also documents `ItemWriter` and `consume`).
- [MemoryWrapper](./MemoryWrapper) &mdash; in-memory wrapper for tests, small data, and benchmarks.
- [LocalFileWrapper](./LocalFileWrapper) &mdash; local-file wrapper (line-delimited; JSON by default).

## Joins and aggregation

- [join](./join) &mdash; inner join of two or more sorted streams by key (Cartesian product on equal keys; per-input `optional` for outer shapes).
- [leftJoin](./leftJoin) &mdash; left outer join; the first input is required, the rest null-filled.
- [fullJoin](./fullJoin) &mdash; full outer join; a row emits for any key on any side.
- [aggregate](./aggregate) &mdash; fold child streams under a master (or a key-derived group) by key; SQL-style group/aggregate.

## Sorted-stream operations (planned)

- [matching](./matching) / [unmatched](./unmatched) &mdash; filters: rows of the primary stream whose key is present / absent in the other.
- [union](./union) &mdash; sorted merge with cross-stream deduplication.
- [intersection](./intersection) &mdash; values present in all input streams.
- [difference](./difference) &mdash; values in one stream not present in the others.
- [merge](./merge) &mdash; k-way sorted merge without deduplication; the suite's foundational op.

## Other

- [Release notes](./Release-notes) &mdash; detailed change history.

# Installation

```bash
npm i stream-sorting
```

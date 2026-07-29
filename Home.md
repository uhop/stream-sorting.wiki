# stream-sorting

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

**Early development.** All components below are implemented — the object-stream [wrapper protocol](./ObjectStreamWrapper), both sort algorithms ([sort](./sort), [polyphaseSort](./polyphaseSort)), the [join](./join) family, [aggregate](./aggregate), the key-based filters, and the set operations. The package has not yet published its first npm release.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/stream-sorting)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fstream-sorting&type=wikis).

# Documentation

## Sorting

- [sort](./sort) &mdash; disk-backed external (k-way) merge sort. The headline operation.
- [polyphaseSort](./polyphaseSort) &mdash; polyphase merge sort; fixed file budget, for bounded or heterogeneous storage.
- [sortJsonl](./sortJsonl) &mdash; text-JSONL convenience: parse lines &rarr; `sort` &rarr; stringify.

## Storage

- [ObjectStreamWrapper](./ObjectStreamWrapper) &mdash; the storage abstraction the algorithms read and write through (also documents `ItemWriter` and `consume`).
- [MemoryWrapper](./MemoryWrapper) &mdash; in-memory wrapper for tests, small data, and benchmarks.
- [LocalFileWrapper](./LocalFileWrapper) &mdash; local-file wrapper (line-delimited; JSON by default).

## Joins and aggregation

- [join](./join) &mdash; inner join of two or more sorted streams by key (Cartesian product on equal keys; per-input `optional` for outer shapes).
- [leftJoin](./leftJoin) &mdash; left outer join; the first input is required, the rest null-filled.
- [fullJoin](./fullJoin) &mdash; full outer join; a row emits for any key on any side.
- [aggregate](./aggregate) &mdash; fold child streams under a master (or a key-derived group) by key; SQL-style group/aggregate.

## Filters and set operations

- [matching](./matching) / [unmatched](./unmatched) &mdash; key-based filters: rows of the primary stream whose key is present / absent in the other.
- [merge](./merge) &mdash; k-way sorted merge, duplicates preserved; the suite's foundational op.
- [union](./union) &mdash; sorted merge with cross-stream deduplication.
- [intersection](./intersection) &mdash; values present in all input streams.
- [difference](./difference) &mdash; values in the first stream not present in the rest.

## Other

- [Release notes](./Release-notes) &mdash; detailed change history.

# Installation

```bash
npm i stream-sorting
```

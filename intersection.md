# intersection

Values present in **every** input stream, deduplicated. `{1,2,3} ∩ {2,3,4} = {2,3}`. Takes two or more sorted streams.

```js
import intersection from 'stream-sorting/sorted/intersection.js';

for await (const v of intersection([streamA, streamB, streamC])) {
  // each value that appears in all three, once
}
```

`streams` is an array of two or more sorted `AsyncIterable<T> | Iterable<T>`; the result is an `AsyncIterable<T>`. Each common value is emitted once regardless of how many times it repeats in the inputs.

## Options

| Option    | Type                | Default       | Description                                               |
| --------- | ------------------- | ------------- | --------------------------------------------------------- |
| `compare` | `(a, b) => number`  | natural order | Orders items and defines equality. `compare` OR `lessFn`. |
| `lessFn`  | `(a, b) => boolean` | —             | Strict-less comparator. `compare` OR `lessFn`.            |

Two items are "equal" when the comparator ranks neither below the other. An out-of-order input throws when the offending item is reached.

## See also

[union](./union), [difference](./difference), [merge](./merge).

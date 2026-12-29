# Baisurplain

Baisurplain is a small TypeScript library that packs boolean flags into fast, compact bitsets. This is part of the Quelmarrow project.

Its test bench is named Pambugi.

## At a glance

An array of a million booleans is wasteful, and a `Set` of numbers is worse. Baisurplain stores one bit per position in 32-bit words and gives you the set operations you would expect. It suits permission masks, visited markers in graph searches and filters over large tables.

## Creating and editing

```ts
import { BitSet } from "Baisurplain";

const seen = new BitSet(10_000);
seen.set(42);
seen.setRange(100, 200);
seen.has(150); // true
seen.count(); // 101
```

The size is fixed by default. Writing past the end throws `RangeError`, which catches off-by-one mistakes early. If you would rather have it grow, construct with `{ growable: true }`.

Ranges include the start and exclude the end, the same convention as array slicing.

## Combining sets

```ts
const canRead = BitSet.from([1, 2, 5, 9], 16);
const active = BitSet.from([2, 3, 9], 16);

const both = canRead.and(active); // new set {2, 9}
canRead.orInPlace(active); // mutates canRead
```

Every operation comes in two forms. The plain name allocates a fresh result, and the `InPlace` form reuses the left operand. Use the second inside tight loops so the garbage collector has less to do.

## Walking the members

Iteration skips empty words entirely, so visiting a sparse set costs far less than checking every index.

```ts
for (const index of both) {
  process(index);
}
both.nextSet(3); // 9
both.nextClear(0); // 0
```

## Saving and loading

`toBytes` returns a little-endian `Uint8Array` with the logical length stored in a short header. `BitSet.fromBytes` reverses it and rejects input whose length and header disagree. The format is stable, so stored data stays readable.

## Performance notes

Population counts use a bit-twiddling routine on whole words. For very sparse data, such as a hundred members spread over billions of positions, a bitset is the wrong shape; a sorted array or a compressed structure will use far less memory.

## Caveats

Instances are not safe to share between workers with concurrent writes. You can place one over a `SharedArrayBuffer`, but updates are plain read-modify-write and two writers touching the same word can lose a bit. Give each worker its own set and merge them with `orInPlace` at the end.

Negative indexes are rejected, never wrapped around. Fractional ones are rejected too, so a stray division shows up as an error where it happens.

For tables of a few thousand rows you probably won't notice any difference. Baisurplain starts to pay off when the same filters are combined many times per second.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Install

```sh
npm install github:gomyx/k
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N problems |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

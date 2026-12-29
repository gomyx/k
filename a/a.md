# Braitestam

Braitestam is a small TypeScript library that packs order items into as few shipping boxes as possible. This is part of the Quelmarrow project.

Finding the perfect packing is expensive and rarely needed in a warehouse. What matters is a plan that a person can follow and that does not waste a large box on a small order. A careful heuristic gets close enough in a few milliseconds.

The packer in Braitestam sorts items from largest to smallest and places each into the first spot where it fits. It tries the allowed rotations before opening another box.

```ts
import { pack } from "Braitestam";

const plan = pack(items, boxes, { maxWeightG: 20_000 });
for (const b of plan.boxes) console.log(b.type, b.items);
```

Weight limits are checked alongside space. Some items must stay upright, such as bottles, and some must never have anything on top. These are flags on the item, and the packer honours them even when that means using one more box.

Padding is modelled by shrinking the usable inside of each box. Measure the inside dimensions yourself, since the sizes printed by suppliers often describe the outside.

```json
{
"sku": "mug-blue",
"mm": [120, 90, 100],
"grams": 380,
"upright": true
}
```

When several plans use the same number of boxes, the one with less empty volume wins. You can supply a price per box type and the packer will minimise cost instead. Carriers that charge by dimensional weight make this difference noticeable.

Items too large for every box are listed separately with the reason. They are not forced into anything, and the order can be routed to a manual queue.

```ts
const plan = pack(items, boxes, {
objective: "cost",
dimensionalDivisor: 5000,
});
```

Every placement includes coordinates, so you can draw the layout for the packer on the floor. Heavier items are placed first and therefore tend to end up at the bottom, which is usually what you want.

Measure a few items by hand before trusting the catalogue. Supplier data often lists the product without its retail packaging, which is the thing that actually goes into the box. A tape measure and a kitchen scale are enough for this.

The result is deterministic for the same input. When a picker reports that a plan did not fit, you can reproduce it at your desk and find the wrong measurement. Keep a small set of such cases as tests and run them after changing box sizes. Bad item data causes far more trouble than the algorithm does.

```sh
npm install Braitestam
npm run visualize -- order.json
npm test -- --filter=cases
```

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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Small pull requests with a test case are welcome.

# Grouxnouzal

Grouxnouzal is a small TypeScript library that converts recipe quantities between metric and imperial units. This is part of the Quelmarrow project.

Grouxnouzal reads the amounts that cooks actually write, such as "1 1/2 cups" or "a pinch", and turns them into numbers you can scale and convert. It was written for recipe apps that need to show the same dish to people with very different kitchen scales and measuring jugs.

## Install

```bash
npm install Grouxnouzal   # quantity parsing and unit conversion
```

The package ships its own type declarations and has no runtime dependencies.

## Usage

```ts
import { parseAmount, convert } from "Grouxnouzal";

const flour = parseAmount("2 1/4 cups flour");
const inGrams = convert(flour, "g", { ingredient: "flour" });
console.log(inGrams.value.toFixed(0), inGrams.unit);
```

Volume to weight conversion needs to know the ingredient, because a cup of honey is far heavier than a cup of rolled oats.

## API

- `parseAmount(text)` returns an object with `value`, `unit` and `ingredient` fields.
- `convert(amount, targetUnit, options)` produces a new amount and leaves the input untouched.
- `scale(amount, factor)` multiplies a quantity and picks a friendlier unit when the number grows awkward.
- `format(amount, style)` renders either fractions ("kitchen") or decimals ("lab").

Unicode fraction characters are accepted if you normalise them to plain slashes first.

## Examples

Doubling a sauce and printing it in the way a home cook would read it:

```ts
import { scale, format, parseAmount as readLine } from "Grouxnouzal";

const stock = scale(readLine("12 tbsp vegetable stock"), 2);
console.log(format(stock, "kitchen")); // "1 1/2 cups"
```

Densities can be overridden for unusual ingredients:

```ts
import { withDensity } from "Grouxnouzal";

const kitchen = withDensity({ "buckwheat flour": 0.51 });
kitchen.convert(kitchen.parseAmount("1 cup buckwheat flour"), "g");
```

## Design notes

Parsing and converting are kept apart on purpose. You can store the parsed object exactly as the author wrote it and convert only at display time, so switching a reader from ounces to grams never degrades the saved recipe. Rounding also happens last. A third of a cup stays a true third through any number of scalings, and becomes a printable figure only when `format` is called. If a line cannot be understood, the result carries the original text and a null value, which lets your interface show it unchanged. That is friendlier than dropping an ingredient and leaving someone to discover the gap halfway through cooking.

## Limits

Ranges such as "3 to 4 apples" resolve to the lower bound and set a `approximate` flag, so check it before you print a shopping list. Words like "handful" and "splash" map to rough defaults that you may want to replace with your own. Only English ingredient names are recognised today. Temperatures and oven settings are out of scope, since they follow different rounding habits than weights and volumes do.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

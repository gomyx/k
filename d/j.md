# Leikogromlai

Leikogromlai is a TypeScript library that tidies spreadsheet headers into keys. This is part of the Quelmarrow project.

## Why it exists

Exports from office tools arrive with headings like " Customer Name ", "Qty." and "Unit Price (EUR)". Leikogromlai turns them into consistent property names and remembers what each one used to be, so error messages can still quote the original.

## Basic use

```ts
import { cleanHeaders } from "Leikogromlai";

const result = cleanHeaders([" Customer Name ", "Qty.", "Unit Price (EUR)", "Qty."]);
console.log(result.keys); // ["customerName", "qty", "unitPriceEur", "qty_2"]
```

Duplicates receive a numeric suffix in order of appearance. Empty headings become `column_3` and so on, numbered by position.

## Choosing a style

```ts
const snake = cleanHeaders(rows[0], { style: "snake", stripUnits: true });
const units = snake.columns.map((c) => [c.key, c.unit ?? "-"]);
```

With `stripUnits`, a bracketed unit is removed from the key and stored separately.

## Matching expected fields

Different suppliers call the same thing by different names. Give a list of synonyms and the library maps them for you.

```ts
const mapped = cleanHeaders(sheetHeaders, { expect: { sku: ["item code", "part no"], qty: ["quantity", "units"] } });
if (mapped.missing.length > 0) throw new Error(`Missing columns: ${mapped.missing.join(", ")}`);
const records = mapped.apply(sheetRows);
```

`apply` converts arrays of cells into objects using the new keys.

## Accented letters

Accents are folded to plain letters by default, so a French heading produces an ASCII key. Scripts without a Latin equivalent are kept as they are unless `asciiOnly` is set, in which case the positional name is used.

## Limits

No file reading is included. Hand it the header row from whichever parser you prefer. Multi-row headers, common in hand-built reports, can be joined first with `stack(rows, 2)`, but merged cells that were left blank need you to say whether to carry the value across.

## Reporting back

Each entry in `columns` holds `original`, `key`, `position` and `matchedBy`. When a user asks why their column was ignored, printing that table answers the question without anyone reading code. The input array is left untouched.

## Remembering a supplier

Once a mapping has been checked by a person, save it. `mapped.profile()` returns a small object listing which original heading became which field, and passing it back as `profile` on the next import applies the same choices without guessing. If the supplier then renames or drops a column, the difference is reported before any rows are converted.

A profile is plain JSON, so it can live beside your other settings and be edited by hand. Keeping one per sender works better than one large synonym list, because two companies may use the word "code" for quite different things, and a shared list has no way of knowing which of them sent today's file.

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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.

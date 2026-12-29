# Sondulplox

Sondulplox is a small TypeScript library that tracks warranty periods for household purchases. This is part of the Quelmarrow project.

## The drawer of receipts

Most households keep receipts in a drawer, an inbox and a coat pocket. When the dishwasher stops draining, nobody can say whether it is still covered or where the proof of purchase went. Many repairs are paid for out of pocket that the maker or the shop would have handled for free.

The register in Sondulplox stores each item with its purchase date, the length of cover and a pointer to the receipt. It answers two questions, which items are still covered and which are about to lapse.

## Several layers of cover

One purchase often carries more than one promise. There may be a short guarantee from the shop, a longer one from the maker and a separate term for a single part such as a motor or a compressor. Legal rights in your country can run alongside all of these and last longer than any of them.

Each layer is recorded separately with its own start and length. The status of an item is the best cover still active for the part that failed, so a lapsed general warranty does not hide a motor that is still protected.

## When the clock starts

Cover usually begins on delivery rather than on the day of payment, and for fitted appliances it may begin on installation. A registration deadline can also shorten or lengthen the term. These details are fields on the record, and the register reports which one it used so that you can check it against the small print.

A replaced item raises another question. Some makers restart the term for the replacement, while others carry over only the time that remained. The record links the new item to the old one and keeps the rule you chose, which means the history survives a second failure.

## Preparing a claim

A claim goes much faster with the serial number, the purchase proof and a short note of the fault already in one place. The summary function gathers these into a plain text block that can be pasted into an email or read out over the phone. It also lists what is missing, so you can look for the serial plate before you call.

Take a photograph of every receipt on the day you buy. Thermal paper fades within months, especially when it sits near a window or a radiator. Keep the files wherever you already back up documents and store only the path in the register.

## Limits

The library cannot interpret contracts. It counts days according to the fields you enter, and a wrong field gives a confident wrong answer. Read the terms once when adding an expensive item and note any exclusion in the comments.

It sends no reminders by itself. Run the expiring list from a scheduled job and deliver it however your household actually reads messages.

Review the list once a season. Items that have been sold or thrown away should be archived, so that the expiring report stays short enough to be read and acted on.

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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

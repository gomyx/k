# Brairplisbou

Brairplisbou is a small TypeScript library that tracks board game scores across many game nights. This is part of the Quelmarrow project.

Its test bench is named Zousdrempem.

## Why keep a ledger

Most game groups remember who won last week and forget everything before that. Brairplisbou keeps a running record of every session, the players at the table, and the final points, so arguments about who is ahead can be settled quickly. It works entirely on plain objects, which means you can store the data however you like.

## Installing

```sh
npm install Brairplisbou
```

## Recording a night

A session holds a date, a title, and a list of placements. You hand the library the raw points and it works out the finishing order for you, including shared places when two people tie.

```ts
import { Ledger } from "Brairplisbou";

const ledger = new Ledger();
ledger.record({
  game: "Harbor Traders",
  playedOn: "2026-03-14",
  scores: { Priya: 62, Tom: 58, Ines: 62 },
});
```

In the example above, two players share first place and the third is ranked third rather than second. That convention matches how most tables talk about ties. If your group prefers dense ranking, there is an option for it on the constructor.

## Standings over time

Raw totals reward people who simply show up more often. The standings view therefore offers win rate and average placement alongside total points, and each can be limited to a date window.

```ts
const table = ledger.standings({ since: "2026-01-01", sortBy: "winRate" });
for (const row of table) {
  console.log(row.player, row.played, row.winRate.toFixed(2));
}
```

Players with very few sessions can swing wildly from one result to the next. You can set a minimum number of games before someone appears in the ranked list, and everyone else is returned in a separate provisional group.

## Head to head

Sometimes the only question is how two particular people fare against each other. The comparison method looks only at nights where both were present and counts who finished higher.

```ts
const rivalry = ledger.versus("Priya", "Tom", { game: "Harbor Traders" });
console.log(rivalry.aheadCount, rivalry.behindCount, rivalry.level);
```

## Saving your history

The ledger serializes to a small JSON structure with a version number at the top. Loading an older file upgrades it in memory without touching the original. Keep a copy somewhere safe, because a year of scores is harder to rebuild than you would think.

## Odd scoring systems

Not every game rewards the biggest number. Some are won by the lowest penalty total, and cooperative games have a single shared outcome for the whole table. You can register a rule per title so that placements come out correctly, and mixed collections then sit side by side in one history without special handling. When a rule changes partway through the year, earlier sessions keep the rule that was in force when they were played.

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
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N problems |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.

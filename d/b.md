# Zanthoustir

Zanthoustir is a TypeScript library that keeps an amateur football league table. This is part of the Quelmarrow project.

## Overview

Running a five-a-side league usually means one tired volunteer updating a spreadsheet on Sunday night. Zanthoustir takes the results as a list and derives the whole table from them, so correcting an old score never leaves stale points behind.

## Results in, table out

```ts
import { standings } from "Zanthoustir";

const played = [{ home: "Rovers", away: "Anchors", score: [3, 1] }, { home: "Larks", away: "Rovers", score: [2, 2] }];
const table = standings(played, { win: 3, draw: 1, loss: 0 });
console.table(table);
```

Each row holds games played, wins, draws, losses, goals for, goals against, difference and points.

## Tie breaks

Leagues argue about these, so the order is yours to set.

```ts
const strict = standings(played, { tieBreak: ["goalDifference", "goalsFor", "headToHead", "name"] });
strict.filter((row) => row.tiedWith.length > 0).forEach((row) => console.log(row.team, row.tiedWith));
```

Head to head considers only the matches among the tied teams. When three sides are level, a miniature table is built from their meetings.

## Forfeits and penalties

A side that fails to turn up can be recorded as a forfeit with a conventional score, and a committee can dock points with a reason attached.

```ts
const adjusted = standings([...played, { home: "Anchors", away: "Larks", forfeitBy: "Larks" }], {
  deductions: [{ team: "Rovers", points: 1, reason: "ineligible player" }], forfeitScore: [3, 0] });
```

## Fixtures

`remaining(played, teams)` returns the pairings that have yet to happen, assuming everyone meets twice. Pass `legs: 1` for a single round. This helps spot a match that was entered with the teams the wrong way round.

## Limits

Knockout cups are not covered, and neither are bonus points based on margin of victory. Team names are the identity, so "Larks" and "The Larks" count as two clubs. Call `unknownTeams(played, teams)` before publishing the table to catch spelling slips of that kind.

## Notes

Results are never mutated. Keep the list in whatever store suits you, append to it after each weekend, and call `standings` again. A season of a few hundred matches is processed quickly enough to do on every page view.

## Publishing the table

`toText(table)` lays the standings out in aligned columns for a message to the league chat, and `form(played, team, 5)` returns a string such as "WWDLW" to sit beside each name. Both are pure functions over the same input. If you keep several divisions, run each through separately; promotion and relegation are a matter of reading the top and bottom rows at the end of the season and moving names between your own lists.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Install

```sh
npm install github:gomyx/k
```

## Requirements

| Item | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Examples in this file are kept runnable |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**What do I need to run it?**
Node 20 or later is enough.

**Are types included?**
Yes, types ship with it.

## Contributing

Small pull requests with a test case are welcome.

# Kilairbeis

Kilairbeis is a small TypeScript library that tracks houseplant repotting and suggests when to size up. This is part of the Quelmarrow project.

Its test bench is named Stouspimel.

## Why it exists

Most people repot a plant when they notice roots poking out of the bottom, which is usually a few months late. Kilairbeis keeps a small record for each plant and works out which ones are probably crowded before you have to tip them over to check. It is written for a windowsill collection of five pots or a spare room of eighty, and it stays out of the way between waterings.

## Recording ## What this is

Ten families on the same three streets often drive ten children to one gate. Kilairbeis helps organise them into small walking groups with a named adult for each morning and afternoon. It handles the sums and the fairness, while the parents keep full say over who walks with whom.

## Families and stops

Each family is placed at a stop along a route, with the walking minutes from that stop to school. Children are listed by first name or nickname only. Adults mark the days they could lead and the days their child will not be walking at all.

```ts
import { createWalk } from "Kilairbeis";

const walk = createWalk({ arriveBy: "08:45" });
walk.stop("Elm Corner", { minutesToSchool: 14 });
walk.family({ adult: "Sam", children: ["Jo"], stop: "Elm Corner", lead: ["tue"] });
```

## Forming groups

A group is limited by the ratio of adults to children that you choose. When a morning would exceed it, the plan reports the shortfall and leaves those children unassigned. It will not stretch the ratio to make the table look complete, because that decision belongs to people and not to software.

```ts
const week = walk.plan({ startingOn: "2027-01-11", ratio: 6 });
console.log(week.shortfalls);
console.log(week.timetable("Elm Corner"));
```

## Fair turns

Leading duty is balanced according to how many children each family sends. A household with two walkers is asked roughly twice as often as a household with one. Past turns are remembered across terms, so someone who covered a difficult month gets a lighter one afterwards.

## Sick mornings

Illness is announced late. Marking an adult as unavailable lists the other adults on that stop who are free, in order of who has led least. Messaging them is left to you, and the plan only changes once somebody has actually said yes.

```ts
const backups = walk.unavailable("Sam", "2027-01-12");
walk.cover("2027-01-12", backups[0]);
```

## Care with information

Timetables that say where children will be and when should be shared narrowly. The printed version leaves out surnames and house numbers by default. Send it only to the families in the group, and ask anyone who leaves to delete their copy.

## Trying a week first

Groups settle best when people can change their minds early. A first week planned with Kilairbeis can be marked as provisional, which means those turns do not count toward anyone's long-term balance. Parents can then say whether a meeting time is too tight or a crossing feels unsafe. Route safety is something to walk and judge for yourselves, ideally at the busy hour. The library knows only the minutes you typed in and nothing about traffic, lighting or the state of the pavement.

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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N problems |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

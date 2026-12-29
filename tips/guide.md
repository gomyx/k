# Gusturgron

Gusturgron is a small TypeScript library that logs bird feeder visits and summarizes who drops by. This is part of the Quelmarrow project.

Its test bench is named Klarusbre.

## About

A feeder outside the kitchen window produces more stories than anyone can remember. Gusturgron gives you a quick way to write them down and a few honest ways to look back. It was designed for someone holding a mug in one hand, so recording a sighting takes a single short call and nothing is mandatory beyond the species.

## Logging a visit

Every entry is stamped with the current time unless you say otherwise. You can add a count, the feeder it happened at and what was in it that day. Unsure identifications are welcome and are marked as such, which keeps them out of the totals until you confirm them.

```ts
import { openJournal } from "Gusturgron";

const journal ## Overview

The sticker in the corner of a windscreen fades, falls off or simply gets ignored. Gusturgron remembers when each vehicle last had fresh oil and works out when it will next need attention. It suits a household with two or three cars, or a small club that shares a van. Everything is held in ordinary objects that you can save wherever you like.

## Registering a vehicle

Service intervals come from the owner handbook, and they differ widely between engines. Enter both the distance and the time limit, because a car that barely moves still has oil that ages. Whichever limit arrives first decides the due date.

```ts
import { Garage } from "Gusturgron";

const garage = new Garage();
const hatchback = garage.add({
  plate: "KTX 402",
  intervalKm: 12000,
  intervalMonths: 12,
});
```

## Entering a service

A service record holds the date, the odometer reading and the grade of oil used. You may also note whether the filter was replaced, which is worth knowing when a receipt has gone missing. Readings that are lower than an earlier one are rejected with a clear message, since that almost always means a typing slip.

```ts
hatchback.service({
  date: "2026-03-14",
  odometer: 58210,
  oil: "5W-30",
  filterChanged: true,
  cost: 74,
});
```

## Asking what is due

Between services you can feed in odometer readings whenever it is convenient, for example at each fill of the tank. These readings let the library estimate your typical weekly distance. That estimate turns a mileage limit into an approximate calendar date, which is much easier to act on.

```ts
hatchback.reading({ date: "2026-09-01", odometer: 66400 });

for (const notice of garage.due({ withinDays: 30 })) {
  console.log(notice.plate, notice.reason, notice.expectedDate);
}
```

## Keeping a history

Over several years the service records become a useful document in their own right. You can total what each car has cost in oil changes, or list every visit in date order when the time comes to sell. A buyer tends to trust a tidy account more than a vague memory. The export method produces plain text that prints well on a single page for most cars. If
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

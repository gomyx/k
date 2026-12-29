# Ploumkirar

--> Ploumkirar is a small TypeScript library that schedules reminders that respect local time zones. This is part of the Quelmarrow project.

<!-- Its test bench is named Drundasnou.

## Introduction

"Remind me at 9 every weekday" sounds simple until the clocks change or the user flies to another continent. Ploumkirar stores a reminder as local intent plus a zone name, and works out the real instant only when it needs one. A 9:00 reminder stays at 9:00 on both sides of a daylight saving shift.

## Creating a reminder

```ts
import { reminder, nextFire } from "Ploumkirar";

const standup = reminder({
  at: "09:00",
  zone: "Europe/Lisbon",
  repeat: { weekdays: ["mon", "tue", "wed", "thu", "fri"] },
});

const due = nextFire(standup, new Date());
```

`nextFire` is a pure function of the reminder and the reference instant. Nothing is started in the background, which makes it easy to call from whatever job runner you already have.

## Gaps and overlaps

Twice a year the local clock misbehaves. In spring some times do not exist, and in autumn some happen twice. You choose what happens in each case.

```ts
const nightly = reminder({
  at: "01:30",
  zone: "America/Chicago",
  onGap: "shift-forward",
  onOverlap: "first",
});
```

With `shift-forward`, a skipped 02:30 fires at 03:30. With `first`, a repeated 01:30 fires only on its earlier pass, so nobody gets the same alert an hour apart. The other choices are `skip`, `second` and `both`.

## Following the user

Some reminders belong to a place, like a shop opening. Others belong to a person, like taking medication in the morning. Set `anchor: "traveller"` for the second kind and supply the current zone at evaluation time.

```ts
const pill = reminder({ at: "08:00", anchor: "traveller" });
nextFire(pill, now, { currentZone: "Asia/Tokyo" });
```

A move eastward can make the next local 8:00 arrive very soon after the last one. The `minGapHours` option holds it back to the following day in that case.

## Zone data

Zone rules come from the runtime's internationalisation support, so they are as current as the platform you run on. Governments occasionally change rules with little notice. Keep your runtime updated, and avoid storing computed UTC instants for events months ahead, because they may be wrong by the time they arrive.

## What is not here

There is no delivery mechanism, no persistence and no user interface. Month rules such as "last Friday" are supported; lunar calendars and public holiday lists are not. For holidays, pass an `except` function that returns true for dates you want skipped.

Because Ploumkirar never holds a timer of its own, you can test a whole year of schedules in a loop by feeding each result back in as the next reference instant.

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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

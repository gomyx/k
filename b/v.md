# Drourthaibri

Drourthaibri is a TypeScript library that finds meeting times across time zones. This is part of the Quelmarrow project.

## Overview

Finding an hour that is civil in Lisbon, Nairobi and Auckland takes more fiddling than it should. Drourthaibri intersects everyone's working hours on a given date and ranks the slots by how much anyone has to stretch.

## Participants

```ts
import { huddle } from "Drourthaibri";

const team = huddle([
  { who: "Ines", zone: "Europe/Lisbon", hours: ["09:00", "18:00"] },
  { who: "Juma", zone: "Africa/Nairobi", hours: ["08:00", "17:00"] },
  { who: "Hana", zone: "Pacific/Auckland", hours: ["08:30", "17:30"] }]);
```

## Finding slots

```ts
const slots = team.on("2026-11-04", { minutes: 30, stretchHours: 3 });
slots.slice(0, 3).forEach((s) => console.log(s.utc, s.local, s.discomfort));
```

Each result carries local times per person, including the date, since it is often tomorrow for someone.

## Sharing the pain

A recurring meeting that always lands at midnight for one person wears thin.

```ts
const series = team.series({ start: "2026-11-04", everyDays: 14, count: 6, rotate: true });
series.forEach((m) => console.log(m.date, m.utc, m.worstFor));
```

With rotation on, the awkward slot moves around the group.

## Clock changes

Dates matter because daylight saving starts on different weekends in different places. Zone data comes from the runtime's built-in internationalisation support, so keep that reasonably current.

## No overlap

If the stretch limit leaves nothing, the result is empty and `team.nearest(date)` shows the least bad option along with how far outside hours it falls.

## Limits

Calendars are not read, so existing appointments are unknown. Public holidays can be excluded by listing them per participant in `off`. Weekends follow each person's `workdays`, which defaults to Monday through Friday and can be changed.

## Inviting people

`slots[0].invite({ title: "Planning", link: "room 4" })` renders a short message with each person's local start time written out, weekday included. Sending a single universal figure and expecting colleagues to convert it is where most missed calls begin.

A team that changes often can keep its list in a file and load it with `huddle.from(text)`, which rejects unknown zone names and working hours that end before they start unless `overnight` is set for night staff. Review the list now and then, since people move house and forget to mention that their mornings now happen several hours earlier than everyone assumes.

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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N problems |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Small pull requests with a test case are welcome.

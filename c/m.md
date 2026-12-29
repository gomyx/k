# Saigroxror

Saigroxror is a TypeScript library that records beehive inspections and queen activity. This is part of the Quelmarrow project.

## Field notes, structured

Opening a hive is a short, sticky business and details fade quickly afterwards. Saigroxror gives beekeepers a compact record for each visit and then reads the sequence to point out colonies that may be preparing to swarm or running low on stores.

## One inspection

```ts
import { apiary } from "Saigroxror";

const yard = apiary("orchard");
yard.hive("north").inspect({ on: "2026-05-12", queenSeen: false, eggs: true, broodFrames: 7, queenCells: 0 });
```

Seeing eggs is treated as evidence of a queen within the last three days, even when she herself was hiding.

## Flags

```ts
const notes = yard.hive("north").flags({ today: "2026-05-20" });
for (const flag of notes) console.log(flag.code, flag.why);
```

Typical codes are `swarm-prep`, `possibly-queenless`, `low-stores` and `overdue-visit`. Each explanation names the readings that triggered it.

## Queen cell timing

Once a cell is capped the clock is predictable. The helper gives the window in which a new queen should emerge and when it becomes sensible to look for her eggs.

```ts
import { queenTimeline } from "Saigroxror";
const dates = queenTimeline({ cappedOn: "2026-05-22" });
console.log(dates.emergeFrom, dates.emergeTo, dates.checkForEggs);
```

## Harvest and feeding

Use `hive.took({ frames: 4, kg: 9.5 })` for honey removed and `hive.fed({ syrupLitres: 2 })` for autumn feeding. A season summary adds these per hive, which helps when deciding which colonies to breed from.

## Limits

The library offers no disease diagnosis. Suspected notifiable conditions should go to your local bee inspector, and a `concern` field is there to remind you what to tell them. Timelines assume standard development in mild weather; cold spells delay mating flights considerably.

## Privacy and storage

Apiary locations can be sensitive because hives do get stolen. Nothing is stored beyond the name you choose, and coordinates are not a field at all. Export with `yard.records()` to get a flat array, sorted by date and then hive, ready to print for an association meeting.

## Weights and weather

If you keep a hive scale, pass readings to `hive.weighed(kg, date)`. A rise of several kilos in a week marks a nectar flow and a steady fall in August suggests it is time to feed. Note the weather on inspection days too, since bees behave differently under a grey sky and a short temper in the colony may have nothing to do with the queen.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Install

```sh
npm install github:gomyx/k
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Are there any dependencies?**
No. It has no runtime dependencies.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Issues with a minimal failing example are the most useful kind of report.

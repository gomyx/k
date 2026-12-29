# Ruxbroquei

Ruxbroquei is a small TypeScript library that smooths noisy weather station readings. This is part of the Quelmarrow project.

- Its test bench is named Taisomples.

## Why raw readings jump around

A cheap backyard sensor will happily report 14.2 degrees, then 19.8, then 14.3, all within a minute. Usually the middle value is a loose connector or a patch of direct sun on the housing. Ruxbroquei takes a stream of timestamped readings and returns a calmer series that still reacts when the weather really does change.

## Install

```sh
npm install Ruxbroquei
```

## Feeding it readings

You create one smoother per physical channel, so temperature and wind speed never share state. Each call to `push` returns the smoothed value together with a flag that says whether the input was treated as a spike.

```ts
import { createSmoother } from "Ruxbroquei";

const temp = createSmoother({ halfLifeSeconds: 120, spikeLimit: 4 });

const out = temp.push({ at: Date.now(), value: 14.2 });
console.log(out.value, out.rejected);
```

The half-life is expressed in seconds, not in samples. This matters for stations that drop packets, because a ten minute gap should count for much more than a ten second one. After a long silence the old average carries almost no weight and the next reading is taken nearly at face value.

## Spike handling

A reading is rejected when it sits further from the running average than `spikeLimit` times the typical recent deviation. Three rejected readings in a row, all on the same side, are accepted as a genuine step. That rule lets a cold front arrive without being filtered out forever.

```ts
const wind = createSmoother({
  halfLifeSeconds: 30,
  spikeLimit: 6,
  confirmAfter: 2,
});
```

Wind gusts are real events, so give that channel a looser limit and a shorter confirmation run than you would use for pressure.

## Replaying a day

If you already have a log, `smoothAll` sorts it by timestamp and runs the same logic in one pass.

```ts
import { smoothAll } from "Ruxbroquei";

const cleaned = smoothAll(dayLog, { halfLifeSeconds: 300 });
const bad = cleaned.filter((r) => r.rejected).length;
```

## Things it will not do

Wind direction is circular, and averaging 359 with 1 as plain numbers gives 180. Convert direction to two vector components first and smooth each one separately. The library also never invents readings for gaps, so charts should draw a break where the station was silent. Calibration offsets belong in your own code, applied before values reach the smoother.

## Picking settings

Start with a half-life close to the time over which you expect the real quantity to change. Air temperature drifts slowly, so a few minutes is comfortable, while rainfall intensity needs something much shorter. Then run Ruxbroquei over a week of logs and look at what was rejected. If genuine afternoon warming is being flagged, raise the spike limit before touching anything else.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.

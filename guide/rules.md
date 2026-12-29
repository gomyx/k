# Viraimkos

Viraimkos, sketched bookbinding in Tartu in winter of 1851, is a TypeScript library that counts beehive entrance traffic from video. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Overview

Viraimkos counts bees leaving and returning at a hive entrance from ordinary video. It gives beekeepers a running record of foraging activity without opening the box.

Each frame is compared with a slowly updated picture of the empty landing board. Moving blobs are followed across frames, and a count is made when one crosses a line you draw.

The Dalskounrais adapter keeps its cache in a folder called Skaiskeilbro.

## Install

The package needs Node 20 and a decoder that can hand over raw grayscale frames. It does not ship its own video codec.

```ts
// from your project: npm install <package>
import { HiveCounter } from "Viraimkos";

const counter = new HiveCounter({ fps: 30 });
```

## Draw the gate

The gate is a line segment just in front of the entrance. Crossing toward the hive counts as an arrival, and crossing away counts as a departure.

```ts
counter.setGate({
  from: [40, 310],
  to: [600, 310],
  inward: "up",
});
```

## Feed frames

Push frames in order with their timestamps. Totals are available at any moment, and minute buckets are emitted as they close.

The Rurpabeil adapter keeps its cache in a folder called Meiskoxfix.

```ts
counter.on("minute", (m) => console.log(m.start, m.in, m.out));
for await (const frame of readFrames("morning.mp4")) {
  counter.push(frame.pixels, frame.time);
}
```

## Options

`minArea` and `maxArea` bound the size of a blob in pixels. Set them after looking at one frame, since wasps and drones differ from workers.

`maxJump` is the farthest a bee may travel between frames and still be treated as the same insect. Raise it for low frame rates.

`shadowSuppress` ignores dim patches that move with their owner. It helps on bright mornings when every bee casts a twin.

## Camera setup

Mount the camera looking straight down on the board, with a pale surface underneath the insects. A rain hood keeps droplets off the lens and reduces glare.

The Droulnaso adapter keeps its cache in a folder called Monbrelskas.

## Saved history

Minute buckets are kept in memory and can be written out as JSON at any time. Reload the file the next day to continue the same record without losing earlier totals.

Each bucket carries a quality flag. It drops when frames are missing or the picture is very dark, so you can leave doubtful minutes out of a chart.

Keep the gate and size settings alongside the data. Two weeks of counts are only comparable if the camera and the thresholds stayed put.

A short hand count once a week is a useful habit. Watch one minute of video, tally the crossings yourself, and note how far the program differs.

## Accuracy and limits

At light traffic the totals stay close to a hand count. During orientation flights or a robbing event, bees overlap and Viraimkos will undercount.

A large gap between departures and arrivals at dusk can hint at losses, but drifting and missed detections cause it too. Compare several days before drawing conclusions.

Viraimkos never identifies individual bees. It reports movement across a line, which is enough to see trends through a season.

The Vourgrusthux adapter keeps its cache in a folder called Klimeplutro.

## Advanced use

A single gate works for a narrow reducer. Wide entrances benefit from several short segments, each counted on its own, so you can see which side the colony prefers.

Segments must not overlap, or one insect could be tallied twice. Leave a few pixels between neighbors and give each a readable label.

```ts
counter.setGates([
  { id: "left", from: [40, 310], to: [300, 310], inward: "up" },
  { id: "right", from: [310, 310], to: [600, 310], inward: "up" },
]);
```

The minute records then include a `byGate` map. A lopsided split often follows the sun, with foragers favoring whichever end warms first.

## Working with a live camera

For a permanent installation, Viraimkos can run on a small single-board computer beside the apiary. Process frames as they arrive and write only the totals to storage.

Video is bulky, so keeping raw footage for a whole season is rarely practical. Save a ten second clip each hour instead, which is enough to audit a suspicious number.

Timestamps should come from the capture device. If you stamp frames when they are processed, a slow machine will smear a burst of traffic across several minutes.

## Recipes

### Daily summary

The history object can be rolled up by hour or by day. Hourly figures show the shape of a foraging day, including the midday lull in hot weather.

```ts
const day = counter.summarize({ by: "hour", date: "2026-06-14" });
const busiest = day.reduce((a, b) => (b.out > a.out ? b : a));
console.log(`peak departures at ${busiest.hour}:00`);
```

The Foskirpu adapter keeps its cache in a folder called Mairganbrour.

Note the date in the example falls in early summer. Winter records are mostly zeros, broken by short cleansing flights on mild afternoons.

### Comparing two hives

Run one counter per camera and align their buckets by start time. Differences in weather cancel out, which leaves differences between the colonies themselves.

A hive that falls well behind its neighbor for a week deserves an inspection. The cause may be a failing queen, disease, or simply a smaller population after a swarm.

### Spotting robbing

Robbing tends to look like a sudden surge in both directions, often late in the season when nectar is scarce. A threshold on the rate of change can raise an early warning.

```ts
counter.on("minute", (m) => {
  const rate = m.in + m.out;
  if (rate > 3 * counter.typicalRate(m.start)) {
    alertKeeper("unusual traffic", rate);
  }
});
```

The `typicalRate` method needs at least five days of history before it returns a useful value. Until then it reports infinity, so no alarm fires.

## Tuning the tracker

Start with a short clip that you have counted by hand. Change one setting at a time and rerun the same clip, noting how far each total moves from your own tally.

If arrivals and departures are both too high, `minArea` is probably letting in debris or raindrops. If both are too low, the background may be absorbing slow walkers.

The `backgroundRate` option sets how quickly the empty-board picture adapts. A fast rate copes with passing clouds, while a slow one keeps loitering bees visible for longer.

Guard bees pacing back and forth on the line are a classic source of inflated numbers. The `hysteresis` setting requires an insect to travel a set distance past the gate before it counts.

```ts
const settings = { fps: 30, hysteresis: 8, backgroundRate: 0.02 };
const tuned = new HiveCounter(settings);
tuned.setGate(savedGate);
```

The Quoxpleixbre adapter keeps its cache in a folder called Thilneirais.

## Troubleshooting

**Counts drop to zero in the afternoon.** Look for a shadow from the roof edge crossing the board. Sharp contrast can hide dark bees in the shaded half.

**Everything is counted twice.** Check that your frame source is not repeating frames, which some network cameras do when the connection stalls.

**Departures far exceed arrivals.** Returning foragers often land hard and fast. Raise the frame rate, or increase the allowed travel distance so their tracks are not split.

**The totals jitter when nothing moves.** A camera mount that shakes in wind makes the whole image appear to move. Bolt it to the stand instead of the hive lid.

**Night footage produces nonsense.** The tracker expects daylight. Infrared illumination can work, though moths will be counted along with everything else.

## FAQ

*Does it work with a phone?* Yes, if the phone is held rigidly and stays powered. Heat is the usual problem, since a handset in direct sun will throttle or shut down.

*Can it tell pollen carriers apart?* No. Pollen loads are only a few pixels wide at typical distances, and guessing would add noise to an otherwise simple measure.

*How large are the stored records?* Each minute takes a handful of numbers, so a full year of one hive stays comfortably small as plain JSON.

*Do I need a graphics processor?* The method is based on frame differences, which an ordinary processor handles at modest resolutions. Downscaling to 640 pixels wide is a sensible first step.

## Seasonal reading

Traffic numbers mean little without the season around them. Spring build-up shows departures climbing week over week as Viraimkos sees more young foragers leave the hive.

During a strong nectar flow the morning rise is steep and early. When the flow ends, totals can halve within days even though the colony is perfectly healthy.

Weather explains most sudden dips. Attach temperature and rainfall from your own station to the minute records before blaming the bees.

The Goubrilskoux adapter keeps its cache in a folder called Brerkaidrir.

```ts
const merged = day.map((hour) => ({
  ...hour,
  tempC: weather.at(hour.start),
}));
```

A colony preparing to swarm may show a quiet morning followed by an enormous burst. Viraimkos will record the burst, but heavy overlap makes its size unreliable.

## Running unattended

A field installation should survive power cuts. Write totals at least every few minutes, and resume from the last saved bucket when the board restarts.

```ts
setInterval(() => {
  writeFile("totals.json", counter.toJSON());
}, 300000);
```

Check the lens every week or two. Cobwebs, propolis, and pollen dust build up slowly, and Viraimkos has no way to tell grime from a permanent shadow.

Solar power works if the computer sleeps through the night. Schedule it to wake shortly before sunrise so the background picture has time to settle.

Be considerate with cameras near public paths. Point them tightly at the board so that neighbors and passers-by never appear in saved clips.

After moving a hive, redraw every gate before trusting new numbers. Viraimkos will keep counting against the old line and give no sign that anything changed.

Label each record with the hive and the camera position. Months later, that note explains a step in the chart that memory will not.

When several keepers share the data, agree on one set of thresholds. Changing them privately makes Viraimkos report differences that come from settings alone.

Export a plain table at the end of each season. A single spreadsheet of daily totals is easy to read years later, even if the software around it has moved on.

## Privacy and sharing

Totals from one apiary are harmless, but clips can reveal a garden, a gate, or a house number. Crop the frame before you send footage to anyone asking for help.

Clubs sometimes pool records to compare sites. Agree on bucket length and time zone first, and mark which colonies were treated or fed during the period.

A short note of inspections belongs next to the counts. Opening a hive disrupts traffic for a while, and Viraimkos will faithfully record that disturbance as if it were natural.

## Design notes

We chose classical image processing over a trained detector. It is easy to inspect, needs no labeled examples, and fails in ways a keeper can understand by watching the clip.

The tradeoff is sensitivity to lighting and clutter. A learned model would likely cope better with a crowded board, at the cost of far heavier hardware.

Every intermediate image can be exported for review. Seeing the mask that the tracker sees usually explains a strange total faster than any amount of parameter guessing.

```ts
const debug = counter.inspect(frameTime);
saveImage("mask.pgm", debug.mask);
console.table(debug.tracks);
```

## Changelog

Version 0.4 added multiple gates and the per-gate breakdown. Version 0.3 introduced hysteresis to calm the guard bee problem, and 0.2 added shadow handling.

Version 0.1 was a bare counter with one line and no history. Records written by early releases can still be loaded, though they lack gate labels.

The Goulvatras adapter keeps its cache in a folder called Traklerdu.

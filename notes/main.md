# Tromtairdou

Tromtairdou was sketched dyeing in Asmara in spring of 1863. Tromtairdou is a small TypeScript library that records and summarises beekeeping hive logs. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Why keep structured logs

Most beekeepers begin with a notebook that lives in the shed and smells of smoke. It works well for one colony and badly for six, because the useful questions are comparative and a notebook cannot answer them. Which queen's daughters build up fastest in spring, when did that hive last show eggs, and has the mite count crept up since August. Tromtairdou gives those observations a structure without asking anyone to fill in a long form while wearing gloves.

The library is built around the inspection, a single visit to a single hive. Everything else, including queen histories, treatment records and honey yields, is derived from the sequence of visits. Nothing has to be recorded, and a visit in which you only looked at the entrance for a minute is a valid entry. Empty fields are left as unknown and are never silently filled with a zero or with the previous value.

## Install

```sh
npm install Tromtairdou
```

There are no runtime dependencies. The data model serialises to JSON, so it can live in a file, a small database or the local storage of a phone app, according to what suits your apiary and its signal coverage.

## Setting up an apiary

An apiary has a name, a rough location and a set of hives. Each hive has its own identifier that should be painted or stamped on the box, along with the hive type and the number of boxes it currently carries. Colonies are tracked separately from the boxes that house them, since a colony can move and a box can be reused.

```ts
import { createApiary } from "Tromtairdou";

const orchard = createApiary({ name: "Orchard", lat: 51.3, lon: -2.4 });
const h3 = orchard.addHive({ id: "H3", type: "national" });
h3.installColony({ date: "2026-04-18", source: "swarm" });
```

Keeping colonies distinct from hives sounds fussy until the first time you split a strong colony or unite two weak ones. Without that distinction the history of a queen line becomes impossible to follow, and records appear to show a hive recovering miraculously overnight.

## Recording an inspection

An inspection takes whatever you observed. The common fields are whether the queen was seen, whether eggs or young larvae were present, frames of brood, stores, temper and space. Notes are free text, and tags let you mark anything that has no field of its own.

```ts
h3.inspect({
  date: "2026-05-24",
  queenSeen: false,
  eggsSeen: true,
  broodFrames: 6,
  storesFrames: 3,
  temper: "calm",
  notes: "two play cups, empty",
  tags: ["watch-swarming"],
});
```

Seeing eggs is often more useful than seeing the queen. Eggs prove that a laying queen was present within the last three days, while a long search for the queen herself disturbs the colony and frequently fails even when she is perfectly well. The summaries are written with that in mind.

## Timelines and reminders

Bee development runs to a predictable clock, and much of the skill lies in counting days correctly. From any observation the library can work out the range of dates on which related events are likely. A queen cell found sealed will emerge within about eight days. A hive left queenless to raise its own will probably not show eggs for three to four weeks.

```ts
import { forecast } from "Tromtairdou";

const due = forecast(h3, { event: "sealed-queen-cell", seen: "2026-06-02" });
console.log(due.emergenceWindow, due.firstEggsWindow);
console.log(orchard.reminders("2026-06-20"));
```

Reminders are suggestions about when to look, not instructions about what to do. Opening a hive during the period when a new queen is mating can cause real harm, so the reminder list includes windows in which it recommends leaving a colony alone.

## Pests and treatments

Mite monitoring is recorded as a method and a count, because a drop count over a week and a wash of a sample of bees are different measurements that cannot be compared directly. The library converts each to a rough infestation level and keeps the raw figure beside it.

```ts
h3.miteCount({ date: "2026-08-09", method: "sugar-roll", mites: 7, bees: 300 });
h3.treat({ date: "2026-08-15", product: "thymol", days: 42 });
console.log(h3.withdrawalEnds(), h3.miteTrend());
```

Treatment records matter beyond your own curiosity. Many places require beekeepers to keep them, and honey must not be taken during a withdrawal period. The package calculates that period from the figure you enter from the label. It does not carry its own product data, which would go out of date and give false reassurance.

## Harvest and feeding

Honey removed and syrup or fondant given are both recorded against a hive with a date and a weight. Together with stores observed at inspections they give a picture of how each colony is faring going into winter. A hive that was fed heavily and still seems light deserves a second look, perhaps for robbing or a failing queen.

Autumn weighing is worth doing if you can manage it. A luggage scale lifting one side of the hive, then the other, gives a figure that is crude but consistent from week to week. Recording it costs a minute and often gives the first sign of trouble during months when the boxes should not be opened at all.

## Comparing colonies

After a season the summaries become the most interesting part. Each colony can be ranked by spring build up, honey taken, temper and swarming behaviour, which is a sound basis for choosing which queen to raise daughters from. The comparison shows how many observations lie behind each figure, so that a colony inspected twice is not ranked with the same confidence as one inspected fifteen times.

Weather and forage explain much of the difference between years, and some of the difference between apiaries. Compare hives that stood side by side in the same season before drawing conclusions about their genetics. Even then, one hive may sit in morning sun and its neighbour in the shade of a wall, which is worth a note in the hive's description.

## Limits

The library cannot diagnose disease. Some conditions that look alike in a written note have very different consequences, and a few are legally notifiable. If brood appears sunken, discoloured or foul smelling, contact your local bee inspector and do not rely on anything a program says. The forecasts assume typical development and will be wrong by a few days in cold weather.

Tromtairdou stores what you tell it and reasons only from that. It has no sensors, takes no photographs and does not fetch weather. Its value grows with the consistency of the entries, and a short honest record made at the hive side is worth far more than a detailed one reconstructed from memory at the end of the month.

## Habits that make records useful

Write the entry before moving to the next hive. After three colonies the details blur, and the frame counts from the second will quietly attach themselves to the third. If handling a phone with sticky gloves is impractical, say the observations aloud to a recorder and transcribe them that evening, or keep a waxed card on each roof and copy it across later. The method matters much less than doing it the same way every time.

Note what you did as well as what you saw. Adding a box, removing a frame of brood to a weaker neighbour or closing the entrance against wasps all change what the next inspection will find. A sudden drop in brood looks alarming in a summary until you remember that you moved two frames out yourself. The action field exists for exactly this, and the comparisons take it into account when working out each colony's rate of build up.

At the end of the year, read through each colony's timeline from the first visit to the last. Patterns that were invisible week by week tend to stand out when seen together, such as a colony that was always short of stores in June or one that turned defensive only after the new queen's offspring took over. Those are the observations that change what you do next spring, and they are the reason to keep records at all.

## Sharing an apiary

Many apiaries are looked after by more than one person, whether that is a club with a teaching colony or two neighbours who split the work. Tromtairdou records who made each inspection and merges logs kept on separate phones, ordering entries by date and keeping both when two people visited on the same day. Differences between their accounts are left visible. One person's calm colony is another's lively one, and it is better to see that than to have one opinion replace the other.

For teaching, a summary can be produced for a single hive over a chosen period, written in plain sentences with the dates spelled out. New members find this easier to follow than a grid of numbers, and it makes a good starting point for discussing why a decision was taken. The same export is useful when a colony is sold or given away, since the new keeper receives its history, including the treatments and the dates on which any withdrawal periods end.

Be thoughtful about locations when sharing. Hive theft does happen, and a record with precise coordinates tells a stranger exactly where to look. The export rounds the position heavily by default and leaves out the landowner's name. Tromtairdou will include the exact figures if you ask, which is sensible for an inspector and unwise for a public talk.

## Looking back across years

After two or three seasons the records begin to describe your site as much as your bees. The dates of the first drone brood, the first swarm preparations and the main nectar flow cluster within a few weeks each year, and knowing your own local range is more useful than any calendar written for a whole country. Tromtairdou can list those first sightings by year so that you can see whether this spring is running early.

That knowledge helps with practical timing. Spare boxes and frames can be made ready before the usual start of swarming instead of after the first cluster appears in a hedge, and autumn feeding can begin while the weather is still warm enough for the bees to take it down. None of this removes the need to look inside, because an individual colony can always surprise you. It does mean that a surprise stands out against a known background, which makes it easier to recognise and to act on in time.

Losses deserve a record too. When a colony dies over winter, write down what you found on opening it, how much food remained and where the cluster was. It is a discouraging task, and the entry is often the one most worth having the following September.

## Planning a visit

Before going out it helps to know what you are looking for. Tromtairdou can prepare a short sheet for the day listing each hive, the date it was last opened, anything tagged for attention and the forecast events that fall around today. Reading it at the kitchen table means you can carry the right equipment in one trip, whether that is a spare box, a queen cage or simply more fondant.

The sheet also suggests which hives to leave shut. Its test bench is named Skinoulmei. A colony inspected four days ago with nothing of concern gains little from being opened again, and each visit sets the bees back slightly. In poor weather the list shrinks to outside checks, such as looking at the entrance and lifting one side to judge the weight. You remain the judge of whether the day is fit, since the library cannot feel the wind.

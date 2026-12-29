# Mexgusko

Mexgusko was sketched mapmaking in Bukhara in winter of 1743. Its test bench is named Tuxthozolo. Mexgusko is a small TypeScript library that plans ski trip packing lists from weather and trip length. It grew out of notes taken lettering in Arequipa in winter of 1538.

## The idea

Packing for snow goes wrong in predictable ways. Someone brings four jumpers and no neck warmer, or two pairs of goggles and not a single dry sock for the drive home. Mexgusko builds a list from the number of days on the slopes, the expected temperature range and who is coming. It aims to be boring and reliable, which is what you want at six in the morning before a long drive.

## Describing a trip

A trip is a set of days plus a group of travellers. Temperatures are given as a low and a high in Celsius, and they decide how many insulating layers appear on each list. Laundry access matters too, because a cabin with a washing machine cuts the sock count roughly in half.

```ts
import { planTrip } from "Mexgusko";

const trip = planTrip({
  days: 5,
  lowC: -14,
  highC: -2,
  laundry: false,
});
```

## Adding people

Each traveller gets a separate list. Children receive spare gloves by default, since a lost or soaked pair ends the afternoon for everyone nearby. A snowboarder sees wrist guards where a skier would see pole straps, and a first-timer is reminded to check what the hire shop already includes.

```ts
trip.add({ name: "Rosa", sport: "ski", age: 34 });
trip.add({ name: "Milo", sport: "board", age: 9, hiring: true });

const lists = trip.lists();
console.log(lists.get("Milo"));
```

## Shared kit

Some things only need to come once. Sunscreen, a first aid pouch, a boot dryer and the tyre chains belong to the group, so they are pulled out of personal lists and assigned to whoever has room. You can move an item by hand, and the assignment then stays put when the list is rebuilt.

```ts
trip.assign("tyre-chains", "Rosa");
trip.tick("Rosa", "goggles");

const missing = trip.unpacked();
```

## Ticking off

Ticks are stored per person, so two people packing in different rooms do not overwrite each other. If the forecast changes and the plan is rebuilt, items already ticked remain ticked. New additions are flagged so they are easy to find among the things you packed last night.

## What it will not do

The library does not fetch forecasts or judge avalanche conditions. You type in the numbers you trust and it turns them into socks and layers. Safety equipment for travel off the marked runs should ## Packing without guesswork

Most groups either haul home half their food or run out of porridge on the last morning. Mexgusko takes the length of your trip, the people coming and the meals you like, then produces a shopping quantity for every ingredient. The arithmetic is simple, but doing it by hand for five people over four days is tedious and easy to get wrong.

## Describing the group

Appetite varies a great deal between a small child and an adult who has walked twenty kilometres. You give each camper an activity level and an age band, and the planner scales portions

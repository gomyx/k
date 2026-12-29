# Pleimmaiskai

Pleimmaiskai is a TypeScript library that plans trip packing lists from templates. This is part of the Quelmarrow project.

## Overview

The charger is always the thing left plugged in by the bed. Pleimmaiskai combines small template lists, such as "camping" or "work trip", scales quantities by the number of nights and remembers what you regretted not bringing.

## Templates

```ts
import { packing } from "Pleimmaiskai";

const mine = packing();
mine.template("base", ["passport", "toothbrush", { item: "socks", perNight: 1, max: 7 }]);
mine.template("camping", ["tent", "head torch", { item: "gas canister", perNight: 0.34 }]);
```

## Making a list

```ts
const trip = mine.list(["base", "camping"], { nights: 4, weather: "wet" });
trip.items.forEach((i) => console.log(i.qty, i.item, i.from));
```

Items appearing in two templates are merged, keeping the larger quantity. Fractions round up.

## Ticking off

```ts
trip.pack("tent", { by: "Sanne" });
trip.pack("socks");
console.log(trip.remaining().length, trip.weightKg());
```

Weights are optional. When present they give a running total, helpful before an airline desk does it for you.

## Learning from trips

```ts
mine.afterTrip(trip, { missed: ["tent pegs"], unused: ["head torch"] });
```

A missed item is added to the template it most likely belongs with. Something unused three trips running is flagged for removal, never deleted automatically.

## Conditions

Rules can depend on weather or length, for example `when: (c) => c.nights > 5` to include laundry soap.

## Limits

No forecasts are fetched and no airline rules are bundled. You state the weather and check restrictions yourself. Medicines deserve their own template with `essential: true`, which places them at the top of every list and keeps them from being marked unused. Share a list with `trip.toText()`, which groups entries by who packed them.

## Luggage limits

Assign items to containers with `trip.into("daypack", ["passport", "toothbrush"])`. Each container can have a weight limit, and `trip.overweight()` names the ones past it with the heaviest entries first, which is normally where the decision lies.

Return journeys matter as well. `trip.homeward()` produces a checklist of everything marked packed, so that the head torch does not stay under a bunk. Items flagged `consumed`, such as food or fuel, are left off. For families, `mine.list` accepts a `travellers` array and repeats personal items once per person while keeping shared gear single, so five people do not arrive with five tents.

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
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**How is it tested?**
Add a test for the case you care about and run the suite.

## Contributing

Issues with a minimal failing example are the most useful kind of report.

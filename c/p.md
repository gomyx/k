# Klaitroxpos

Klaitroxpos is a small TypeScript library that schedules dog walking rounds around client windows. This is part of the Quelmarrow project.

Its test bench is named Saixpimlais.

## Who this is for

Independent walkers juggle pickup windows, dog temperaments, and travel time between homes. Klaitroxpos turns that list into a day plan you can actually follow. It is small enough to run on a phone and has no server component.

## Clients and dogs

Each client has an address label, a window when someone can let you in or a key is available, and one or more dogs. Dogs carry notes about who they can walk beside.

```ts
import { Round } from "Klaitroxpos";

const round = new Round({ maxDogsPerWalk: 4 });
round.client("maple-12", {
  window: ["10:00", "12:30"],
  dogs: [{ name: "Biscuit", minutes: 45, solo: false }],
});
round.client("quay-3", {
  window: ["11:00", "13:00"],
  dogs: [{ name: "Moss", minutes: 30, solo: true }],
});
```

## Travel times

The library does not look up maps. You supply minutes between homes, either as a full matrix or as a function, and missing pairs fall back to a default you choose.

```ts
round.travel((from, to) => (from.slice(0, 3) === to.slice(0, 3) ? 5 : 15));
```

## Building the day

The planner groups compatible dogs, orders pickups to respect windows, and reports anyone it could not fit. It favors fewer and calmer groups over squeezing in one more stop.

```ts
const day = round.plan("2026-05-18", { startAt: "09:45" });
day.walks.forEach((w) => console.log(w.start, w.dogs.join(", ")));
console.log(day.conflicts);
```

A conflict entry explains which rule blocked the walk, such as a closed window or a solo dog colliding with another booking. Fix the input and run it again, or move that client to a second walker.

## Changes on the day

Cancellations and late keys happen. You can remove a dog and ask Klaitroxpos to replan only the remaining hours, leaving completed walks untouched. The result lists what moved, so you know which owners might want a message.

## A note on safety

The grouping rules are only as good as the notes you give them. A dog marked as friendly will be paired freely, so update the record as soon as something changes. Your judgment at the gate always overrides the schedule.

## Weekly patterns

Most bookings repeat, so you can describe a standing arrangement once and let the planner expand it over a month. Holidays and one-off changes are entered as exceptions on a particular date. This keeps the client list short and readable even when your calendar is full. The expanded schedule can also be totaled by client, which is a handy starting point when you write out invoices at the end of the month.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Install

```sh
npm install github:gomyx/k
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**Does it pull in other packages?**
No. It has no runtime dependencies.

**How is it tested?**
Run the test suite; a change needs a passing test.

## Contributing

Small pull requests with a test case are welcome.

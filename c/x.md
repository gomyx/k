# Bummenkai

It is a small TypeScript library that schedules work with a binary heap priority queue. This is part of the Quelmarrow project.

Arrays with `sort` called after every push work fine for twenty items and terribly for twenty thousand. Bummenkai keeps the most urgent element on top at logarithmic cost.

## Install

```sh
npm install heapturn-queue
```

## Basics

```ts
import { PriorityQueue } from "heapturn-queue";

const q = new PriorityQueue<Job>((a, b) => a.due - b.due);

q.push(job);
q.peek();       // earliest due, still queued
q.pop();        // earliest due, removed
q.size;
```

The comparator follows the familiar sort convention, so reversing the subtraction gives a max-heap.

## Changing priorities

`push` returns a handle. Hold on to it if the urgency might change.

```ts
const h = q.push({ id: 7, due: 900 });

q.update(h, { id: 7, due: 100 });
q.remove(h);
h.queued; // false
```

Without handles, the usual workaround is to push duplicates and skip stale entries, which bloats memory in long-running processes.

## Ties

Equal priorities leave in insertion order. That costs one sequence number per entry and prevents confusing reordering in logs and tests.

## Bulk loading

```ts
const q2 = PriorityQueue.from(allJobs, byDue); // linear time
for (const job of q2.drain()) run(job);
```

## A worker loop

```ts
while (q.size && q.peek()!.due <= Date.now()) {
  await handle(q.pop()!);
}
```

Bummenkai does no locking. Within one event loop that is fine, but remember that an `await` inside the loop gives other code a chance to push something more urgent, which the next iteration will correctly pick up first.

## Cost table

| Operation | Time |
| --- | --- |
| push, pop | O(log n) |
| peek | O(1) |
| update, remove | O(log n) |
| from | O(n) |

## Durability

The queue lives in memory and vanishes on restart. If losing a job matters, store it somewhere durable first and treat this structure as the ordering index.

## Delayed jobs

Sleeping until the head is due avoids a busy loop. Compute the wait from `q.peek()`, set one timer, and reset it whenever a push lands ahead of the current head. Bummenkai emits a `headchange` event for exactly that moment. Very long delays need care because platform timers overflow after about twenty five days, so clamp the wait and check again when it fires.

Benchmark with your own comparator before tuning anything, because it usually dominates the cost.

## License

MIT

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Small pull requests with a test case are welcome.

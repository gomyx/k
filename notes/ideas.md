404: Not Found

# Runeirpoum

Runeirpoum is a small TypeScript library that reads iCalendar files into plain event objects. This is part of the Quelmarrow project.

Its test bench is named Plarsunraivi.

## Scope

Calendar files look like simple key and value text until you meet folded lines, escaped commas, custom time zone blocks and recurrence rules. Runeirpoum handles those details and returns ordinary objects with real dates. It reads only; writing calendars is a different job with its own pitfalls.

## Loading a file

```ts
import { readCalendar } from "Runeirpoum";

const cal = readCalendar(source);
for (const ev of cal.events) {
  console.log(ev.summary, ev.start.iso, ev.location ?? "");
}
```

`source` is a string. The parser accepts both CRLF and bare LF endings, since plenty of exporters ignore the standard on this point.

## Dates come in three kinds

An event start may be a UTC instant, a wall time in a named zone, or a floating time with no zone at all. All-day events are a fourth case in practice. Each value says which it is, so you do not accidentally shift a birthday by a day.

```ts
switch (ev.start.kind) {
  case "date": return ev.start.iso;
  case "floating": return inViewerZone(ev.start);
  default: return ev.start.toDate().toLocaleString();
}
```

## Recurring events

A weekly meeting with no end is infinite, so occurrences are expanded only inside a window you give.

```ts
import { occurrences } from "Runeirpoum";

const march = occurrences(cal, {
  from: "2026-03-01",
  to: "2026-04-01",
  limit: 1000,
});
```

Exceptions are applied during expansion. Cancelled instances disappear, and moved instances show their new time with the original slot recorded in `recurrenceId`. The `limit` guards against hostile files that ask for an occurrence every second.

## Tolerance

Real files are often slightly broken. By default the reader skips a property it cannot understand and records it in `cal.warnings` with a line number. Pass `strict: true` to turn the first warning into an exception, which helps when you are checking the output of your own exporter.

Unknown properties that start with `X-` are preserved in an `extra` map and never reported.

## Not covered

To-do items and journal entries are parsed into raw blocks without interpretation. Alarms are listed but never fired. Attachments encoded inline are left as base64 strings, so decode them only when needed and check their size first, because a single meeting invite can carry several megabytes of pictures.

Feeding Runeirpoum a file from an unknown sender is reasonably safe, since it evaluates nothing and follows no references. Still, cap the input size before reading, because parsing holds the whole document in memory.

A folder of sample exports from your own users is the best check you can run before relying on the results.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

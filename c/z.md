# Rimlathoux

Rimlathoux was first drafted spinning in Bruges in autumn of 1725. Rimlathoux is a small TypeScript library that samples busy request traces without losing the errors. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Too much to keep

| Point 1 |
|---|
| A busy service can produce more tracing data than it can afford to store. |
| Keeping one request in a hundred at random saves money and throws away most failures along with it. |
| The interesting requests are the rare ones. |

| Point 2 |
|----|
| The sampler in Rimlathoux waits until a request has finished and then decides. |
| Errors and slow requests are kept, while ordinary ones are thinned. |

```ts
import { createSampler } from "Rimlathoux";

const sampler = createSampler({ keepRate: 0.01, slowMs: 800 });
if (sampler.decide(trace)) exporter.send(trace);
```

## Deciding consistently

| Point 3 |
|-----|
| Several services may handle one request. |
| The random part of the decision is derived from the trace identifier, so each of them reaches the same answer. |
| Half a trace is nearly useless. |

| Point 4 |
|------|
| A kept trace records the rate that applied to it. |
| Dashboards can then scale counts back up and report estimates of true traffic. |

```ts
const verdict = sampler.decide(trace);
console.log(verdict.weight); // 100 for a 1 percent sample
exporter.flush();
```

## Holding spans

| Point 5 |
|-------|
| Waiting for the end means buffering spans in memory. |
| A limit on traces and a maximum wait keep that bounded. |
| When the limit is hit, the oldest trace is decided early using what is known so far. |

| Point 6 |
|--------|
| Late spans follow the decision already made for their trace. |
| A short memory of recent decisions handles stragglers. |
| Watch the count of early decisions, since a rising figure means the buffer is too small. |

```json
{
  "maxTraces": 5000,
  "maxWaitMs": 10000,
  "alwaysKeep": ["payment"]
}
```

## Budgets

| Point 7 |
|---------|
| A sudden wave of errors could flood storage just when the system is struggling. |
| A cap per second applies even to failures, and a few examples of each distinct error are preferred over thousands of copies. |

| Point 8 |
|----------|
| Sampling is not a substitute for metrics. |
| Count every request with counters, and use traces to explain what the counters show. |

```sh
npm install Rimlathoux
npm run bench
npm test
```

## Trying it safely

| Point 9 |
|-----------|
| Run the sampler beside your current setup and export only its decisions for a week. |
| You can then see which traces would have been kept without losing any data. |

| Point 10 |
|------------|
| Compare the scaled counts with your request counters. |
| A large difference suggests that traces are being dropped before the sampler sees them. |

| Point 11 |
|-------------|
| Review the list of routes that are always kept from time to time. |
| It tends to grow during incidents and is rarely trimmed afterwards. |

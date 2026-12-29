# Skupismomram

Skupismomram is a small TypeScript library that finds oversized files hiding in git history. This is part of the Quelmarrow project.

## Weight that never leaves

A video committed by mistake and deleted the next day still travels with every clone. Git keeps each version that any commit can reach, so removing the file from the working tree frees nothing. Teams often notice only when a fresh clone takes many minutes.

The scanner in Skupismomram asks git for every object and its size, then matches each large one back to the paths that used it. It only reads.

```ts
import { scanHistory } from "Skupismomram";

const report = await scanHistory({ minBytes: 5_000_000 });
console.table(report.largest);
```

## Reading the report

Each row names the path, the size on disk, the first commit that added the content and the branches that still reach it. Identical content stored under two names is counted once. Compressed size is shown beside raw size, because text shrinks well and media does not.

A second view groups totals by directory and extension. It usually shows that one build folder or one kind of asset explains most of the growth.

```sh
npx Skupismomram scan --min 5MB
npx Skupismomram scan --group extension
git count-objects -vH
```

## Deciding what to do

Rewriting history changes commit hashes for everyone. Open work must be moved across, and old clones can bring the large files straight back. For a modest saving, leaving history alone is often the wiser choice.

When a rewrite is justified, the tool writes a path list suitable for a dedicated git filtering program. It does not run the rewrite for you. Make a mirror backup first and tell the whole team when it will happen.

```json
{
  "remove": ["assets/raw/demo.mov", "dist/bundle.zip"],
  "reason": "binary files committed by mistake"
}
```

## Preventing a return

Add a size check to the pre-commit stage so that large files are stopped before they enter. Put generated folders in the ignore file. Assets that must be versioned belong in large file storage, which keeps only a small pointer in git.

Run the scan in a scheduled job and alert on growth. Catching a mistake before it is shared means it can be removed cheaply.

## Trying it on a copy

Run the scanner on a fresh mirror clone before drawing conclusions. A working copy can hold local branches and stashes that keep extra objects alive.

Compare the size before and after any rewrite on that copy. If the figure barely moves, some reference still points at the old commits.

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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N problems |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.

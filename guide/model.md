# Pelisklou

Pelisklou was sketched weaving in Aarhus in summer of 1858. Its test bench is named Rannourskas. Pelisklou is a small TypeScript library that fills crossword grids from a word list. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Introduction

Building a crossword by hand is pleasant for the first half of the grid and miserable for the last corner. The themed entries go in happily, the long downs follow, and then a small pocket appears in which no combination of real words will fit. Pelisklou searches for fills that satisfy every crossing, using a word list you supply and scores you control. It does the tedious part and leaves the judgement about which words are delightful to the person making the puzzle.

The library treats a grid as a constraint problem. Each run of open squares is a slot, each slot has a set of candidate words of the right length, and every crossing removes candidates from both slots that pass through it. Search proceeds by choosing the most restricted slot, trying its best word, and backing up when some other slot is left with nothing. That description is short, but the details of ordering and pruning decide whether a fill takes a second or an afternoon.

## Install

```sh
npm install Pelisklou
```

There are no dependencies. The package works in a browser worker or on a server, and because a hard fill can run for a long time it is built to be interrupted and resumed without losing its place.

## Describing a grid

A grid is an array of strings. A full stop marks an open square, a hash marks a block and a letter marks a square that is already decided. Numbering of clues follows the usual convention and is computed for you, so slots can be referred to as 1-across or 4-down.

```ts
import { parseGrid } from "Pelisklou";

const grid = parseGrid([
  "....#",
  ".....",
  "..#..",
  ".....",
  "#....",
]);
console.log(grid.slots.map((s) => `${s.name}:${s.length}`));
```

Symmetry is checked but not enforced. If you want the traditional half turn symmetry, call `grid.isSymmetric()` before filling and fix any stray block. Slots of one letter are ignored, and two letter slots produce a warning, since most published styles forbid them and they are a common accident.

## Word lists and scores

The quality of a fill depends far more on the list than on the search. Each entry carries a score from zero to one hundred. A score near the top marks a lively word you would be glad to clue, a middling score marks ordinary vocabulary, and a low score marks abbreviations and fragments that you would accept only to save a corner.

```ts
import { wordList } from "Pelisklou";

const words = wordList([
  { word: "OTTER", score: 80 },
  { word: "ARIA", score: 40 },
  { word: "ESNE", score: 5 },
]);
words.ban("ESNE");
words.boost(["LANTERN", "MARMALADE"], 20);
```

Spaces and punctuation are stripped from phrases before matching, though the original form is kept for display. Keep a personal list of words you have grown tired of and ban them at the start of every session. Over time that list does more for the character of your puzzles than any setting in the library.

## Filling

The `fill` function returns an asynchronous iterator of solutions. Each solution arrives with its total score and its weakest entry, and later solutions are only reported when they improve on what you have already seen. You can stop whenever one looks good enough.

```ts
import { fill } from "Pelisklou";

for await (const solution of fill(grid, words, { minScore: 25, seed: 7 })) {
  console.log(solution.rows.join("\n"));
  console.log(solution.total, solution.weakest.word);
  if (solution.weakest.score >= 40) break;
}
```

The seed makes runs repeatable. Two runs with the same grid, list, options and seed visit candidates in the same order and produce the same solutions, which is essential when you are trying to work out whether a change to the list helped.

## How the search chooses

At each step the engine picks the slot with the fewest remaining candidates, weighted by how often that slot has caused a failure earlier in the run. Slots that keep breaking therefore get tackled sooner, before the rest of the grid has settled on letters that doom them. This single adjustment makes a large difference on open grids.

Within a slot, candidates are ordered by a blend of their score and the freedom they leave to their neighbours. A wonderful word that forces a crossing to end in a rare letter is often a bad choice, and the ordering reflects that. After each placement the engine propagates the consequences through every crossing, and then through the crossings of those, until nothing else changes. A dead end found this way costs almost nothing compared with one found ten words later.

## When no fill exists

Some arrangements cannot be completed with a given list. The library distinguishes between having proved that there is no fill and having merely run out of time. In the first case it names a small set of slots that conflict with one another, which usually points at a fixed theme entry whose letters are asking too much of a short crossing.

The practical remedies are well known to constructors. Move one block, swap a theme entry for another of the same length, or allow a lower minimum score in that region only. The last of these is available through a per slot option, so one awkward corner can borrow from the bottom of the list without letting weak words spread across the whole puzzle.

## Working alongside the engine

Most good puzzles come from a conversation between the constructor and the search, with neither left to work alone. Fill the grid once, keep the two or three long entries you like best, lock them by writing their letters into the grid, and fill again. The engine can also list the viable candidates for any single slot, each with the number of full fills found in a short probe, so you can see which choice keeps the most doors open.

Locking and unlocking is cheap, and you should expect to do it many times. A candidate that looks charming in isolation may strand the corner beside it, and the probe counts make that visible before you have grown attached. When two options score about the same, prefer the one you can already imagine a clue for.

## Limits

The library does not write clues and has no opinion on them. It ships without a word list, because a good list is personal and because the rights to large collections of phrases are not always clear. Rebus squares that hold several letters are supported, but bars between squares, circular grids and other unusual shapes are not.

Running time grows very quickly with the amount of open space. A small puzzle of five squares on each side fills instantly, a standard themed weekday grid usually takes seconds, and a wide open themeless grid may need hours and a carefully pruned list. Pelisklou reports its progress as the depth reached and the number of dead ends visited. Neither predicts the finish time, so set a budget and be willing to redraw the blocks.

## Saving and resuming

A long search can be paused by aborting the signal passed to `fill`. The iterator then yields a snapshot containing the current partial grid, the failure weights and the state of the random generator. Feeding that snapshot back in continues from the same point. The failure weights are worth keeping even if you abandon the partial grid, because they record which slots are difficult, and a fresh search that begins with them avoids much of the early wandering.

Snapshots are plain objects and can be written to a file. They refer to words by their text and not by position, so adding entries to your list between sessions is safe. Removing a word that appears in the partial grid causes the engine to back up to the point where it was first placed and carry on from there, which is usually what you want after noticing something you would rather not print.

Puzzles made over several evenings tend to be better than those forced out in one sitting. A corner that seemed acceptable at midnight often looks tired the next morning, with two abbreviations crossing and a plural nobody would say aloud. Keeping the snapshot means you can return, unlock that corner alone and ask for something better while the rest of the grid stays exactly as you left it. The engine has no sense of fatigue and will try the ten thousandth arrangement with the same care as the first, so the only thing to manage is your own patience and your willingness to move a block when the letters plainly will not cooperate.

The same applies to theme material. If three attempts in a row fail around one long entry, the fault is more likely in that entry than in the search, and a different phrase of equal length will often let the whole region fall into place at once.

## Judging a finished fill

A high total score does not guarantee a puzzle that feels good to solve. Pelisklou therefore includes a review pass that looks at the grid as a whole. It counts repeated word roots, such as two entries that both contain the same verb, and it lists crossings where two obscure words meet at a single letter. That kind of crossing leaves a solver guessing, and most editors reject a puzzle for it even when every other square is excellent.

The review also reports the balance of letters and the number of entries that are partial phrases, plurals or abbreviations. None of these is wrong in itself. A grid with a dozen plurals, though, tends to read as if it was filled by someone in a hurry, and seeing the count makes it easier to decide whether one more pass is worth the effort. You can turn any of these measures into a hard limit and have the search reject solutions that exceed it, at the price of a longer run.

## Growing a word list

The best lists are built slowly. After finishing a puzzle, look through the entries you were pleased with and raise their scores, then lower the ones you winced at while writing clues. Pelisklou can merge several lists, taking the highest or the lowest score when they disagree, and it keeps track of which list each word came from. That makes it easy to try a borrowed list for one session and remove it cleanly if it brought too much junk with it.

Fresh vocabulary matters as much as pruning. Names of dishes, turns of speech and things you noticed during the week make a puzzle sound like it was made by a particular person. Add them as you think of them, with a generous score, and the engine will find places for the ones that fit. Long entries are especially worth collecting, since the search has far fewer of them to choose from and will reach for stale ones when nothing better is offered.

It is also sensible to check a new batch of words before trusting it. A single misspelled entry can survive unnoticed until a solver finds it, and by then the puzzle is printed. Read the additions once on the day you enter them and again a week later, when the mistakes are much easier to see.

Keep a dated note of what you added and why, especially for names and recent slang. Some of them will feel tired within a year, and the note helps you find and lower them before they turn up in another grid.

When the grid is finally full, export it with the clue numbers and an empty column for each clue. Pelisklou writes a plain text layout for that purpose, which you can print and mark up with a pencil while working out what to say about each answer.

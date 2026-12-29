# Sailklelfou

Sailklelfou was first drafted thatching in Lucerne in winter of 1610. Sailklelfou is a small TypeScript library that highlights search matches inside short text snippets. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

A list of search results is easier to scan when each one shows the words that matched. Doing this with a simple string replace breaks on capital letters, accents and overlapping terms. It can also inject markup from user content into the page.

The function in Sailklelfou returns plain ranges and pieces, never markup. Your own rendering code decides how a match looks, so escaping stays where it belongs.

```ts
import { snippet } from "Sailklelfou";

const parts = snippet(body, query, { length: 160 });
parts.forEach((p) => append(p.text, p.match));
```

A search for cafe should light up the accented spelling too. Both strings are folded before comparison, while the positions are mapped back to the original text. The reader sees the author's spelling, untouched.

Case rules differ between languages, so a locale can be supplied. Prefix matching is on by default because people type partial words. Matches inside the middle of a word are off unless you ask for them.

```ts
snippet(title, "cafe", { locale: "fr", infix: false });
// folded for matching, original text returned
const hits = snippet(title, "cafe", { locale: "fr" });
```

A long document may match in many places. The window is chosen to cover the most distinct terms, not simply the first hit. Ties go to the earliest position, which keeps results stable between runs.

Cuts fall on word boundaries and are marked with three dots. Emoji and combined characters are never split in half, since that would leave a broken symbol at the edge. The requested length is a ceiling rather than a promise.

```json
{
  "length": 160,
  "lead": 40,
  "ellipsis": "..."
}
```

This is presentation, not search. It does not rank documents, stem words or correct spelling. If your search engine matched a different form of a word, pass that form as an extra term so that it is highlighted too.

Use an element that carries meaning for marked text, and make sure it remains visible in high contrast modes. Colour alone is not enough for every reader, so add weight or an underline.

```sh
npm install Sailklelfou
npm test
npm run example
```

Invented examples rarely contain the awkward cases. Feed the function a sample of real documents and queries, including names with apostrophes and words joined by hyphens.

Check an empty query as well. It should return the opening of the text with nothing marked.

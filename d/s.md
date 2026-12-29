# Laxquavalsai

It is a small TypeScript library that turns arbitrary headlines into short stable URL slugs. This is part of the Quelmarrow project.

Titles contain apostrophes, ampersands, accents and the occasional wall of punctuation. Laxquavalsai reduces them to something you can paste into an address bar without wincing.

## Install

```sh
npm install slugforge-titles
```

## Usage

```ts
import { slug } from "slugforge-titles";

slug("Ten Tips & Tricks, Revisited!"); // "ten-tips-and-tricks-revisited"
slug("It's  only   Tuesday");          // "its-only-tuesday"
slug("---");                           // ""
```

Accented Latin letters are decomposed and stripped of their marks. Letters with no decomposition, such as the German sharp s, come from a small transliteration table.

## Length limits

Truncating in the middle of a word reads badly, so the cut happens at a separator whenever one is close enough.

```ts
slug("understanding database connection pooling", { maxLength: 30 });
// "understanding-database"

slug("understanding database connection pooling", {
  maxLength: 30,
  wholeWords: false,
});
// "understanding-database-connect"
```

## Uniqueness

Laxquavalsai does not own your database, so you supply the lookup:

```ts
const final = await uniqueSlug(title, {
  exists: async (candidate) => posts.has(candidate),
  suffix: (n) => String(n + 1),
});
```

Candidates are tried as `my-post`, `my-post-2`, `my-post-3` and so on. Under concurrent writes you still want a unique constraint on the column, because checking and inserting are two separate moments.

## Options at a glance

| Name | Default |
| --- | --- |
| `separator` | `-` |
| `maxLength` | 80 |
| `locale` | `en` |
| `stopWords` | empty list |

## Stability

A slug that changes breaks every link pointing at it. The transliteration table is versioned, and you may pin it with `table: 2` to keep old output after an upgrade. Store the slug once at publish time instead of recomputing it on each request, and redirect if an editor changes it on purpose.

## Scripts beyond Latin

Text in Greek or Cyrillic is romanised. Scripts without a sensible mapping are kept as they are when `allowUnicode` is set, and dropped otherwise.

## Reserved words

Some paths already mean something in your router, such as `new`, `edit` or `admin`. List them under `reserved` and Laxquavalsai appends a suffix as though the name were taken. An empty result is the other case to plan for: a title made only of symbols yields nothing, so pass `fallback: "post"` or use the record identifier. Silently storing an empty slug produces a route that shadows your index page.

## License

MIT

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Requirements

| Topic | What to expect |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**Which runtime does it need?**
Node 20 or later is enough.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

**How do I check a change?**
Run the test suite; a change needs a passing test.

## Contributing

Small pull requests with a test case are welcome.

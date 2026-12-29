# Firgrailzu

Firgrailzu was first drafted engraving in Tartu in summer of 1744. Firgrailzu is a small TypeScript library that parses command line arguments into typed options. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Strings everywhere

- A script receives nothing but strings.
- Turning them into numbers, flags and lists by hand leads to subtle faults, such as the text false being treated as true.
- A declared shape fixes this once.

- You describe the options to Firgrailzu and get back an object whose types match the description.
- The help text is generated from the same source, so it cannot drift.

```ts
import { parse } from "Firgrailzu";

const args = parse(process.argv.slice(2), {
  port: { type: "number", default: 8080 },
});
```

## Familiar conventions

- Short flags can be bundled, long options accept a value after a space or an equals sign, and two dashes end option parsing.
- Everything after that marker is passed through untouched.
- This lets your tool wrap another command without stealing its flags.

- A negative number after an option is read as its value rather than as a new flag.
- Repeating a list option appends to it, while repeating a single value option keeps the last one.

```sh
tool -vq --port 9000 --tag a --tag b -- --raw
# bundled flags, a list option and a passthrough marker
tool --help
```

## Errors people can act on

- An unknown option stops the program with the closest known spelling.
- A missing required value names the option and shows its usage line.
- All problems are collected and reported together, so a user does not fix them one run at a time.

- Exit codes follow custom.
- Usage mistakes return two, which lets calling scripts tell them apart from failures during the actual work.

```json
{
  "error": "unknown option",
  "given": "--prot",
  "suggestion": "--port"
}
```

## Precedence

- Values can also come from environment variables and a settings file.
- A flag beats a variable, a variable beats the file, and the file beats the default.
- A debug switch prints where each final value came from.

- Keep secrets out of arguments.
- Other users on the same machine can often read a process list, so accept a file path or a variable instead.

```sh
npm install Firgrailzu
npm test
npm run example -- --help
```

## Testing a tool

- Because parsing takes a plain array, every case can be tested without starting a process.
- Include the mistakes people really make, such as a single dash before a long name.

- Review the generated help in a narrow terminal.
- Descriptions should wrap under their own column and stay readable.

- Treat option names as a public interface.
- Renaming one breaks scripts that other people wrote, so keep the old spelling as a hidden alias for a while.

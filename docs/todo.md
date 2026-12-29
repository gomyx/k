# Kleixpaisni

Kleixpaisni is a TypeScript library that rounds recipe quantities to measuring cups. This is part of the Quelmarrow project.

## Overview

Scaling a recipe from four servings to seven leaves you with amounts such as 1.3125 cups of flour, which nobody can measure. Kleixpaisni takes a quantity and a unit and returns the closest amount you can actually scoop with the cups and spoons in a normal drawer. It also reports how far the rounded figure drifted from the exact one, so a baker can decide whether the difference matters.

## Install

Add the package with your usual package manager. It has no runtime dependencies and ships its own type declarations, so there is nothing further to configure.

```ts
import { roundToMeasure, scaleRecipe } from "Kleixpaisni";

const flour = roundToMeasure(1.3125, "cup");
console.log(flour.label); // "1 1/3 cup"
```

## Scaling a whole recipe

`scaleRecipe` accepts a list of ingredients along with the original and target serving counts. Every line is multiplied first and rounded afterwards, which avoids stacking one rounding error on top of another.

```ts
const pancakes = [["flour", 1.5, "cup"], ["milk", 1.25, "cup"], ["baking powder", 3.5, "tsp"]] as const;
const forSeven = scaleRecipe(pancakes, { from: 4, to: 7 });
forSeven.forEach((row) => console.log(`${row.label} ${row.name}`));
```

## Options

The `drawer` option lists the sizes you own. If you have no one-eighth cup, leave it out and the function composes the amount from spoons instead.

```ts
const sparse = roundToMeasure(0.125, "cup", { drawer: ["1/4 cup", "1 tbsp", "1 tsp"] });
console.log(sparse.parts, sparse.errorPercent);
```

Set `prefer` to `"under"` for salt, yeast and hot spices, where too much is harder to fix than too little. The default is `"nearest"`.

## Limits

Weights in grams and ounces pass through unchanged, since a kitchen scale reads them directly. Eggs and other countable items are rounded to whole numbers, with the leftover fraction noted in the `hint` field. Very small quantities under a sixteenth of a teaspoon come back as `"a pinch"` with an error figure of `null`.

## Notes

US and metric cups differ by a few millilitres. Pass `system: "metric"` if your cup holds 250 ml. The choice affects only unit promotion, such as deciding when sixteen tablespoons become one cup, and leaves fraction labels alone. Fractions are written with a plain slash so they print correctly on receipt printers and small kitchen displays.

## Reading the result

Besides `label`, each result carries `value` as a decimal and `parts` as a list of the measures to fill, biggest first. A display can show the label alone, while a step-by-step cooking screen might walk through the parts one at a time. The `errorPercent` figure is signed, so a negative number means you will end up with slightly less than the arithmetic asked for. In baking, anything within three percent is rarely noticeable, but leavening is the usual exception. When the error on a raising agent is larger than that, consider weighing it or doubling the whole batch so the spoons divide more kindly.

## Links

- [Releases](https://github.com/gomyx/k/releases)
- [Wiki](https://github.com/gomyx/k/wiki)

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Does it pull in other packages?**
No, installing it adds only this package.

**How is it tested?**
Run the test suite; a change needs a passing test.

**Can I use it with type checking?**
Yes. Public functions are typed.

## Contributing

Small pull requests with a test case are welcome.

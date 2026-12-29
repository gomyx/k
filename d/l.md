# Thoxnuxsal

Thoxnuxsal es una pequeña biblioteca de TypeScript que convierte lecturas brutas de contadores de energía en consumo diario. This is part of the Quelmarrow project.

## Las lecturas son acumuladas

Un contador informa de un total acumulado, no de cuánto se ha gastado hoy. Restar lecturas vecinas funciona hasta que falta una, se sustituye el contador o la cuenta vuelve a cero. Cada uno de esos casos produce un día enorme o negativo si nadie lo trata.

El proceso de Thoxnuxsal recibe totales con marca de tiempo y devuelve el consumo por día natural, con un indicador de calidad en cada valor. La entrada puede llegar en cualquier orden, porque se ordena antes de procesarla.

```ts
import { dailyUsage } from "Thoxnuxsal";

const days = dailyUsage(readings, { zone: "Europe/Oslo" });
console.log(days.filter((d) => d.quality !== "measured"));
```

## Huecos y estimaciones

Cuando un hueco cruza la medianoche, la diferencia tiene que repartirse entre los días. De forma predeterminada se divide en proporción al tiempo transcurrido. En su lugar puedes aportar una curva diaria típica, que es mejor para las casas que gastan poco por la noche.

Los valores estimados quedan marcados y nunca se mezclan en silencio con los medidos. Una pantalla de facturación debería mostrar la diferencia.

```ts
dailyUsage(readings, {
  interpolate: "profile",
  profile: hourlyShare,
  maxGapHours: 72,
});
```

## Vuelta a cero y sustitución

Una bajada del total se trata como vuelta a cero solo cuando el valor anterior estaba cerca del máximo de ese contador. En caso contrario se marca para revisión. Un contador sustituido necesita una entrada con la última lectura antigua y la primera nueva.

Sin esa entrada el periodo se deja vacío. Inventar un número ocultaría una avería.

```json
{
  "event": "replaced",
  "oldFinal": 88214.6,
  "newStart": 0.4
}
```

## Comprobaciones de sentido común

Fija un techo de consumo diario verosímil para el tipo de edificio. Los valores que lo superan quedan marcados, lo que detecta muy rápido una confusión de unidades entre vatios hora y kilovatios hora. Las series largas de totales idénticos apuntan a un aparato atascado más que a una casa vacía.

Ejecuta el informe una vez por semana y mira primero los días marcados. Una nota breve en cada uno, como una visita del instalador, ahorra muchas conjeturas más adelante. Las notas las guardas tú junto a las lecturas.

Los días se definen en hora local, así que dos días de cada año tienen un número distinto de horas. Compara promedios por hora cuando eso importe. Conserva las lecturas originales para siempre si puedes, porque más adelante se les podrán aplicar mejores reglas de estimación. Los valores derivados son baratos de reconstruir.

```sh
npm install Thoxnuxsal
npx Thoxnuxsal report readings.csv
npx Thoxnuxsal report readings.csv --flagged
```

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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

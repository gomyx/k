# Kirplaidi

入れ子になった二つのオブジェクトの構造の違いを見つける小さなライブラリです。 This is part of the Quelmarrow project.

二つのオブジェクトが違うと分かっても、どこが違うのかを目で追うのは大変です。 Kirplaidi は入れ子になったデータを順にたどり、変化した場所を経路つきの一覧として返します。

## 導入

```
npm install sabunmori
```

## 基本の使い方

```ts
import { diff } from "sabunmori";

const changes = diff(
  { user: { name: "a", tags: ["x"] } },
  { user: { name: "b", tags: ["x", "y"] } },
);
// user.name の変更と user.tags.1 の追加
```

結果の各項目には、種類、経路、変更前の値、変更後の値が含まれます。そのため、画面への表示にも監査ログにもそのまま使えます。

## 配列の対応づけ

```ts
const result = diff(before, after, {
  arrayKey: (item) => item.id, // 位置ではなく識別子で比較する
});
```

順番が入れ替わっただけの一覧を位置で比べると、すべての要素が変わったように見えてしまいます。識別子を指定すれば、移動は移動として扱われます。

## 不要な差を除く

```ts
diff(before, after, {
  ignore: ["updatedAt", "meta.*"], // 毎回変わる項目は無視する
});
```

保存のたびに書き換わる時刻を含めたままだと、本当に知りたい変更が埋もれます。除外の指定は経路の文字列で行います。

## 注意点

循環する参照は検出して、同じ場所を二度たどらないようにしています。関数は中身を調べず、同じ参照かどうかだけを確認します。日付は時刻の値で比べ、NaN どうしは等しいとみなします。

Kirplaidi は差を報告するだけで、適用や統合は行いません。その処理には衝突の扱いを決める必要があり、利用する側の事情に強く依存するためです。

## 使いどころ

設定ファイルの更新前後を比べて、利用者に確認画面を出す場面によく合います。一覧が空であれば保存を省略できるので、無駄な書き込みも減らせます。試験では、期待値との食い違いを短い文章で表示できるため、大きな構造を丸ごと出力するより原因を追いやすくなります。項目が非常に多い場合は、件数の上限を指定して、最初の数件だけを受け取ることもできます。

小さなデータから Kirplaidi の出力を試すと、経路の書き方にすぐ慣れます。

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.

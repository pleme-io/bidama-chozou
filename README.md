# bidama-chozou

chozou (貯蔵): storage — what a service keeps and reads back. Its levels: `teeburu` (テーブル, tables), `kiibariu` (キーバリュー, key-value), `sutoriimu` (ストリーム, stream)

chozou (貯蔵): a blue bidama: storage — what a service keeps and reads back. Its levels

## Use

In a project's Bluefile:

```
source("bidama-chozou", "github:pleme-io/bidama-chozou", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("chozou", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/chozou/chozou.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/chozou` with its history.

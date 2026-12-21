---
title: "OpenUSD の合成の強さ「LIVRPS」を Python で1つずつ確かめる"
emoji: "🧱"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["openusd", "usd", "python", "omniverse", "3dcg"]
published: false
---

OpenUSD を勉強していると、同じ属性に複数の場所から値が書かれていて「結局どの値が使われるのか」で迷うことがあります。そのときの手がかりになるのが、合成の強さの順番を表す **LIVRPS** です。

ただ、文字で順番を覚えても、実際にどう効くのかはなかなか実感できません。そこでこの記事では、6種類の合成を1つのステージに全部入れ、一番強いものを1つずつ外しながら値がどう変わるかを Python で確かめます。私自身も学びながら書いているので、同じところでつまずいている方の参考になればうれしいです。

## 環境

`usd-core`（OpenUSD の Python パッケージ）だけで動きます。ファイルはすべてメモリ上に作るので、作業フォルダも不要です。

```sh
pip install usd-core
```

この記事では Python 3.13 と `usd-core` 26.11 で動作を確認しました。

## LIVRPS とは

OpenUSD では、ある Prim の属性値を決めるときに、次の順番で強い「意見（opinion）」が勝ちます。

| 文字 | 合成の種類 | ひとことで |
| --- | --- | --- |
| L | Local | そのステージのレイヤーに直接書いた値 |
| I | Inherits | クラスから受け継ぐ値 |
| V | VariantSets | 選ばれたバリアントの中の値 |
| R | References | 参照した別ファイルの値 |
| P | Payloads | ペイロード（読み込みを後回しにできる参照）の値 |
| S | Specializes | 「基本値」として一番弱く効く値 |

上にあるものほど強く、L が最強、S が最弱です。

## 実験：一番強いものを1つずつ外す

`/Roof/Tile` という Prim に `study:source` という文字列の属性を用意し、6種類の合成それぞれから「自分の名前」を値として入れます。こうすると、読み出した値を見るだけでどの合成が勝ったのかがわかります。

勝ったものを外して組み立て直す、を繰り返します。

```python:livrps.py
from pxr import Sdf, Usd

ARCS = ["local", "inherits", "variants", "references", "payloads", "specializes"]


def source_layer(label):
    """参照・ペイロードの先になる小さなレイヤーをメモリ上に作る"""
    layer = Sdf.Layer.CreateAnonymous(f"{label}.usda")
    stage = Usd.Stage.Open(layer)
    prim = stage.DefinePrim("/Tile")
    prim.CreateAttribute("study:source", Sdf.ValueTypeNames.String).Set(label)
    stage.SetDefaultPrim(prim)
    return layer


def build(enabled):
    stage = Usd.Stage.CreateInMemory()
    tile = stage.DefinePrim("/Roof/Tile")

    if "inherits" in enabled:
        district = stage.CreateClassPrim("/_District")
        district.CreateAttribute("study:source", Sdf.ValueTypeNames.String).Set("inherits")
        tile.GetInherits().AddInherit("/_District")

    if "variants" in enabled:
        finish = tile.GetVariantSets().AddVariantSet("finish")
        finish.AddVariant("glazed")
        finish.SetVariantSelection("glazed")
        with finish.GetVariantEditContext():
            tile.CreateAttribute("study:source", Sdf.ValueTypeNames.String).Set("variants")

    if "references" in enabled:
        layer = source_layer("references")
        tile.GetReferences().AddReference(layer.identifier)

    if "payloads" in enabled:
        layer = source_layer("payloads")
        tile.GetPayloads().AddPayload(layer.identifier)

    if "specializes" in enabled:
        base = stage.CreateClassPrim("/_Base")
        base.CreateAttribute("study:source", Sdf.ValueTypeNames.String).Set("specializes")
        tile.GetSpecializes().AddSpecialize("/_Base")

    if "local" in enabled:
        tile.CreateAttribute("study:source", Sdf.ValueTypeNames.String).Set("local")

    return stage, tile


enabled = list(ARCS)
while enabled:
    stage, tile = build(enabled)
    winner = tile.GetAttribute("study:source").Get()
    print(f"{"+".join(a[0].upper() for a in enabled):<11} -> {winner}")
    enabled.remove(winner)
```

実行結果です。

```text
L+I+V+R+P+S -> local
I+V+R+P+S   -> inherits
V+R+P+S     -> variants
R+P+S       -> references
P+S         -> payloads
S           -> specializes
```

外すたびに、勝者が L → I → V → R → P → S の順に入れ替わりました。表の順番どおりです。

## 結果から気づいたこと

### ローカルの値はバリアントにも勝つ

バリアントの中身も同じルートレイヤーに書いていますが、バリアントの外に直接書いた値（Local）の方が強くなります。「バリアントを切り替えたのに色が変わらない」ときは、まずバリアントの外に同じ属性の値が書かれていないかを疑うとよさそうです。

### Inherits はバリアントや参照より強い

クラスに書いた値は、参照先のファイルに書かれた値よりも強く効きます。たくさんの Prim が同じクラスを継承していれば、クラスを1か所直すだけで全部に反映できます。

### Specializes は一番弱い

Specializes は「ほかに誰も値を書いていなければ使われる基本値」のような役割です。今回の実験でも、ほかの5つがすべてなくなるまで表に出てきませんでした。

## どの値がどこから来ているかを調べる

実際の作業では、外していく前に「候補になっている値の一覧」を見たいことが多いです。`GetPropertyStack()` を使うと、その属性に書かれた値を強い順に並べて確認できます。

```python
stage, tile = build(ARCS)
for spec in tile.GetAttribute("study:source").GetPropertyStack():
    print(f"{spec.default:<12} {spec.path}")
```

```text
local        /Roof/Tile.study:source
inherits     /_District.study:source
variants     /Roof/Tile{finish=glazed}.study:source
references   /Tile.study:source
payloads     /Tile.study:source
specializes  /_Base.study:source
```

1行目が実際に使われている値です。`{finish=glazed}` のように、バリアントの中の値は Path にバリアント名が付くので見分けやすいです。

## 保存したファイルを汚さずに試す

「この合成を外したらどうなるか」を試したいとき、ファイルを書き換えてしまうと元に戻すのが大変です。セッションレイヤーに編集先を切り替えると、保存されるレイヤーには触れずに試せます。

次の例は、Local の値がないステージで、Inherits だけを一時的に外しています。

```python
stage, tile = build([a for a in ARCS if a != "local"])
attr = tile.GetAttribute("study:source")
print("saved:", attr.Get())
with Usd.EditContext(stage, stage.GetSessionLayer()):
    tile.GetInherits().SetInherits([])
    print("without inherits:", attr.Get())
    tile.GetInherits().ClearInherits()
print("restored:", attr.Get())
```

```text
saved: inherits
without inherits: variants
restored: inherits
```

Inherits を外している間だけバリアントの値が現れ、`ClearInherits()` でセッションレイヤーの編集を消すと元に戻りました。

## 注意点

この記事の実験は、仕組みをつかむ目的でかなり単純にしています。実際には次のような点も関わってきます。

- 合成は入れ子になっており、参照先のファイルの中でも同じ順番のルールが働く
- Local は1枚のレイヤーではなく、サブレイヤーを含めたレイヤースタック全体の意見を指す
- 新しめの OpenUSD のドキュメントでは、Relocates を加えた「LIVERPS」という書き方も使われている

詳しくは公式ドキュメントの用語集も参照してください。

https://openusd.org/release/glossary.html

## まとめ

- 合成の強さは L → I → V → R → P → S の順
- 勝者を1つずつ外していくと、順番を手で確かめられる
- `GetPropertyStack()` で候補の値を強い順に一覧できる
- セッションレイヤーを使うと、保存ファイルを変えずに「外したらどうなるか」を試せる

## 書籍の紹介

OpenUSD を基礎から手を動かして学べるように、『OpenUSD実践入門 ― NVIDIA認定資格への最短ルート』という本を Kindle で出しています。LIVRPS は第9章で扱っていて、本では家と通りのシーンを少しずつ組み立てながら、屋根の色がどの合成で決まるかを確かめていきます。ステージの作り方から、レイヤー、参照、バリアント、検証ツール、カスタムスキーマまで、24章で順に進める構成です。Kindle Unlimited でも読めます。

<!-- TODO: 公開前に、下の行を Amazon の書籍ページの URL に置き換える -->
TODO：ここに Amazon の書籍ページの URL を入れる。

本のサンプルコードは GitHub で公開しています。

https://github.com/regonn/open_usd_regonn

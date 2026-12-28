# 📌【その他】

## ✅️ プログラム終了

```python
import sys

sys.exit()
```

→ `sys.exit()` は `SystemExit` 例外を発生させ、プログラムを終了させる。

→ `exit()` も対話環境などでは使えるが、通常のPythonスクリプトでは `sys.exit()` を使う。

## ✅️ 指数表記

```python
A = 10
print(f"{A:e}") # 1.000000e+01
print(f"{A:E}") # 1.000000E+01
```

→ f文字列の `:e` または `:E` で数値を指数表記にする。`:e` は小文字、`:E` は大文字で表示する。

## ✅️ 符号の取得

```python
A = -5
(A > 0) - (A < 0) # -1
```

→ 正の数なら `1`、0なら `0`、負の数なら `-1` を取得する。比較結果の `True` と `False` が、それぞれ整数の `1` と `0` として計算される仕組みを利用している。

## ✅️ ソート後のインデックスを取得

```python
A = [30, 10, 20]
C = [
    i
    for i, _ in sorted(
        enumerate(sorted(range(N), key=lambda i: A[i])), key=lambda x: x[1]
    )
]
# [1, 2, 0]
```

→ 値そのものではなく、元のインデックスを値の昇順に並べる。

→ `range(len(A))` でインデックスを作り、`key` で各インデックスに対応する値を比較する。

## ✅️ 2種類の配列をまとめてソート

```python
A = [3, 1]
B = [2, 1]

for i, j in sorted([(i, 0) for i in A] + [(i, 1) for i in B]):
    print(i, j)
```

→ 2つの配列の値と、どちらの配列に由来するかを示す番号を組にして、まとめてソートする。

→ 出力の2番目は、A由来なら `0`、B由来なら `1`。タプルは先頭の要素から順に比較されるため、値が同じ場合はA由来の組が先になる。

## ✅️ 入れ子になった配列を平坦化

```python
from collections.abc import Iterable

def F(A):
    for i in A:
        if isinstance(i, Iterable) and not isinstance(i, (str, bytes)):
            yield from F(i)
        else:
            yield i
```

→ 入れ子になったリストなどのイテラブルを、要素が順番に並ぶ1次元の列にする。

→ 使用例：`list(F([[1, 2], [3, [4]]]))` は `[1, 2, 3, 4]` になる。

→ 文字列とバイト列は分解せず、そのまま1つの要素として扱う。辞書を渡すとキーが取り出され、集合は要素の順序が保証されない。また、循環参照を含むデータには対応していない。

→ `yield` を使うジェネレーター関数なので、結果をリストとして使う場合は `list()` で変換する。

## ✅️ 整数として表せるfloatをintに変換

```python
def F(N):
    if isinstance(N, float) and N.is_integer():
        return int(N)
    return N

F(3.0) # 3
F(3.5) # 3.5
F(3)   # 3
```

→ 小数部分がない `float` だけを `int` に変換する。もともと `int` の値や、小数部分がある `float` はそのまま返す。

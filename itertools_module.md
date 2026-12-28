# 📌【itertoolsモジュール】

`itertools` は、組み合わせやイテレータの操作などに使える標準ライブラリ。

## ✅️ product：複数のイテラブルの全組み合わせ（直積）

```python
from itertools import product

for i in product([1, 2], [3, 4]):
    print(i)

# (1, 3)
# (1, 4)
# (2, 3)
# (2, 4)
```

→ 複数のイテラブルの直積（デカルト積）を計算する。二重・三重ループをまとめて書ける。

## ✅️ product：同じイテラブルを繰り返して組み合わせる

```python
from itertools import product

for i in product([0, 1], repeat=3):
    print(i)

# (0, 0, 0)
# (0, 0, 1)
# ...
# (1, 1, 1)
```

→ `repeat` を指定すると、同じイテラブルを繰り返した直積を作れる。bit全探索などに便利。

### bit全探索の例

```python
from itertools import product

A = [10, 20, 30]
ans = 0

for i in product([0, 1], repeat=3):
    for j in range(3):
        if i[j]:
            ans += A[j]
```

→ 各要素を「選ばない（0）」「選ぶ（1）」の2通りに分け、すべての選び方を調べる。

## ✅️ permutations：順列（順番を区別する）

```python
from itertools import permutations

print(list(permutations([1, 2, 3], 2)))
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
```

→ 第2引数で選択する要素数を指定できる。省略すると全要素を使う。

→ 順番を区別するため、`(1, 2)` と `(2, 1)` は別の並びとして扱われる。同じ値が複数あっても、元の位置が異なれば別の結果として出る場合がある。

## ✅️ combinations：組み合わせ（順番を区別しない）

```python
from itertools import combinations

print(list(combinations([1, 2, 3], 2)))
# [(1, 2), (1, 3), (2, 3)]
```

→ 第2引数で選択する要素数を指定できる。順番を区別せず、同じ要素の位置を2回選ぶことはない。

## ✅️ combinations_with_replacement：重複を許した組み合わせ

```python
from itertools import combinations_with_replacement

print(list(combinations_with_replacement([1, 2, 3], 2)))
# [(1, 1), (1, 2), (1, 3), (2, 2), (2, 3), (3, 3)]
```

→ 同じ要素を複数回選べる組み合わせ。順番は区別しない。

## ✅️ chain：複数のイテラブルを連結してループ

```python
from itertools import chain

A = [1, 2]
B = [3, 4]

for i in chain(A, B):
    print(i)

# 1
# 2
# 3
# 4
```

→ 複数のイテラブルをつなげて、1つのイテレータとして扱える。`A + B` と違い、連結した新しいリストを作らない。

## ✅️ chain.from_iterable：多重構造を1段階だけ平坦化

```python
from itertools import chain

A = [[1, 2], [3, 4], [5, 6]]

print(list(chain.from_iterable(A))) # [1, 2, 3, 4, 5, 6]
```

→ 2次元リストなどの内側のイテラブルを1段階だけ展開する。さらに内側にある要素までは再帰的に展開しない。

## ✅️ batched：指定した個数ずつに区切る

```python
from itertools import batched

A = [1, 2, 3, 4, 5, 6, 7, 8]

print(list(batched(A, 3)))
# [(1, 2, 3), (4, 5, 6), (7, 8)]
```

→ イテラブルを指定した個数ずつのタプルに分割する。最後のグループは指定個数より少なくなる場合がある。

→ Python 3.12以降で使用できる。

## ✅️ pairwise：隣り合う要素をペアにする

```python
from itertools import pairwise

A = [1, 3, 6, 10]

print(list(pairwise(A))) # [(1, 3), (3, 6), (6, 10)]
```

→ 隣接する要素同士をペアにする。差分計算や隣接要素の比較に便利。

→ Python 3.10以降で使用できる。

## ✅️ zip_longest：長さの違うイテラブルを結合

```python
from itertools import zip_longest

A = [1, 2, 3]
B = [4, 5]

print(list(zip_longest(A, B)))
# [(1, 4), (2, 5), (3, None)]

print(list(zip_longest(A, B, fillvalue=0)))
# [(1, 4), (2, 5), (3, 0)]
```

→ 短いイテラブルの不足部分を `None` で補う。`fillvalue` で補う値を変更できる。

## ✅️ accumulate：累積和・累積演算

```python
from itertools import accumulate

A = [1, 2, 3, 4]

print(list(accumulate(A))) # [1, 3, 6, 10]
```

→ 先頭から順に足し合わせた累積和を作る。

## ✅️ accumulate：関数を指定して累積演算

```python
import operator
from itertools import accumulate

A = [1, 2, 3, 4]

print(list(accumulate(A, operator.mul))) # [1, 2, 6, 24]
```

→ 第2引数に関数を渡すことで、累積和以外の演算もできる。`operator.mul` なら累積積になる。

## ✅️ count：連続した数値を生成

```python
from itertools import count

for i in count(1, 2):
    print(i)

# 1
# 3
# 5
# 7
# ...
```

→ 指定した開始値から一定間隔で数値を無限に生成する。第1引数が開始値、第2引数が増加量。

## ✅️ repeat：同じ値を繰り返す

```python
from itertools import repeat

print(list(repeat("A", 3))) # ["A", "A", "A"]
```

→ 同じ値を指定回数繰り返す。回数を省略すると無限に繰り返す。

## ✅️ islice：イテレータの一部だけ取り出す

```python
from itertools import islice

A = range(10)

print(list(islice(A, 3, 7))) # [3, 4, 5, 6]
```

→ イテレータから指定した範囲の要素を取り出す。`range` やリストなど、スライスに対応しないイテレータにも使える。

## ✅️ islice：無限イテレータから一部だけ取り出す

```python
from itertools import count, islice

print(list(islice(count(1), 5))) # [1, 2, 3, 4, 5]
```

→ `count(1)` は1, 2, 3, ... と無限に続くイテレータ。`islice` で必要な個数だけ取得できる。

## ✅️ compress：条件に従って要素を抽出

```python
from itertools import compress

A = [10, 20, 30, 40]
B = [1, 0, 1, 0]

print(list(compress(A, B))) # [10, 30]
```

→ 対応する条件が真（True）と判定される要素だけを取得する。データ側と条件側の短い方の長さまで処理する。

## ✅️ dropwhile：条件を満たす間は読み飛ばす

```python
from itertools import dropwhile

A = [1, 2, 3, 4, 1, 2]

print(list(dropwhile(lambda x: x < 3, A))) # [3, 4, 1, 2]
```

→ 最初に条件が偽になるまで読み飛ばし、その後の要素は条件に関係なくすべて取得する。

## ✅️ takewhile：条件を満たす間だけ取得

```python
from itertools import takewhile

A = [1, 2, 3, 4, 1, 2]

print(list(takewhile(lambda x: x < 3, A))) # [1, 2]
```

→ 最初に条件が偽になった時点で取得を終了する。

## ✅️ filterfalse：条件が偽の要素を取得

```python
from itertools import filterfalse

A = [1, 2, 3, 4, 5]

print(list(filterfalse(lambda x: x % 2 == 0, A))) # [1, 3, 5]
```

→ 条件を満たさない要素だけを取得する。`filter()` の反対。

## ✅️ starmap：タプルを展開して関数に渡す

```python
from itertools import starmap

A = [(1, 2), (3, 4), (5, 6)]

print(list(starmap(pow, A))) # [1, 81, 15625]
```

→ 各タプルの要素を関数の引数として展開する。`pow(1, 2)`、`pow(3, 4)` のように処理される。

## ✅️ groupby：連続する同じ値をグループ化

```python
from itertools import groupby

A = ["A", "A", "B", "B", "B", "A"]

for i, j in groupby(A):
    print(i, list(j))

# A ["A", "A"]
# B ["B", "B", "B"]
# A ["A"]
```

→ 同じ値をすべてまとめるのではなく、連続している同じ値をまとめる。事前にソートすると、同じ値をまとめたグループを作りやすい。

## ✅️ tee：1つのイテレータを複数に分岐

```python
from itertools import tee

A = iter([1, 2, 3, 4])
B, C = tee(A, 2)

print(list(B)) # [1, 2, 3, 4]
print(list(C)) # [1, 2, 3, 4]
```

→ 1つのイテレータから複数のイテレータを作る。

→ 片方が先に読み進めると、もう片方が追いつくまでのデータを内部に保持するため、メモリ消費に注意。

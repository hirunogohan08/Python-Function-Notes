# 📌【その他モジュール】

## ✅️ 二分探索（bisect）

```python
from bisect import bisect_left, bisect_right

A = [10, 20, 20, 30, 40, 50]

bisect_left(A, 20)  # 1：20がある範囲の左端
bisect_right(A, 20) # 3：20がある範囲の右端
bisect_left(A, 25)  # 3：25を挿入する位置
bisect_right(A, 25) # 3：25を挿入する位置
```

→ `bisect_left()` は同じ値がある場合、その値の左側に挿入する位置を返す。`bisect_right()` は右側に挿入する位置を返す。

→ 対象のリストはあらかじめ昇順にソートされている必要がある。

→ 二分探索による位置の検索は (O(\log N))。ただし、リストへの実際の挿入は要素の移動が必要なため (O(N)) かかる。

## ✅️ 分数化（fractions）

```python
from fractions import Fraction

A = Fraction(1, 3) # 1/3：分数オブジェクト
B = Fraction("0.1") # 1/10
C = Fraction(0.1) # 0.1の浮動小数点数としての値を分数化
```

→ 分数のまま正確に計算したいときに使う。

→ 小数を意図した値のまま正確に分数化する場合は、`Fraction("0.1")` のように文字列で渡す。`Fraction(0.1)` は、浮動小数点数として表現された値を分数化するため、正確な (1/10) にはならない。

## ✅️ メモ化（functools.cache）

```python
from functools import cache

@cache
def F(N):
    if N <= 1:
        return N
    return F(N - 1) + F(N - 2)
```

→ 同じ引数での関数呼び出し結果をキャッシュし、再計算を防ぐ。再帰関数の高速化などに有効。この例では (N \geq 0) を前提とする。

→ Python 3.9以降で使用できる。引数はハッシュ可能である必要がある。

→ キャッシュの保存数に上限はない。呼び出し回数が多い場合はメモリ使用量に注意する。

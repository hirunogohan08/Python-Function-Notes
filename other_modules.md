# 📌【その他モジュール】

## ✅️ 二分探索（bisect）

```python
from bisect import bisect_left, bisect_right

A = [10, 20, 20, 30, 40, 50]

bisect_left(A, 20)  # 1：最初の20の位置
bisect_right(A, 20) # 3：最後の20の次の位置
bisect_left(A, 25)  # 3：25を挿入する位置
bisect_right(A, 25) # 3：25を挿入する位置
```

→ ソート済みリストに対して、値を挿入する位置を二分探索で求める（計算量：\(O(M log N)\)）。

## ✅️ 分数化（fractions）

```python
from fractions import Fraction

A = Fraction(1, 3) # 1/3：分数オブジェクト
```

→ 分数のまま正確に計算したいときに使う。小数を正確に変換する場合は、`Fraction("0.1")` のように文字列で渡す。

## ✅️ メモ化（functools.cache）

```python
from functools import cache

@cache
def F(N):
    if N <= 1:
        return N
    return F(N - 1) + F(N - 2)
```

→ 同じ引数での関数呼び出し結果をキャッシュし、再計算を防ぐ（再帰関数の高速化に有効）。

→ Python 3.9以降で使用できる。引数はハッシュ可能である必要がある。

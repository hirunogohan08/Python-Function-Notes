# 📌【その他】

## ✅️ プログラム終了

```python
exit()
```

→ プログラムを終了する。通常のPythonスクリプトでは `sys.exit()` も使える。

## ✅️ 指数表記

```python
A = 10
print(f"{A:e}") # 1.000000e+01
```

→ f文字列の `:e` で数値を指数表記にする。

## ✅️ 符号の取得

```python
A = -5\n(A > 0) - (A < 0) # 正：1、0：0、負：-1
```

→ 正負を数値（1、0、-1）で取得する。

## ✅️ ソート後のインデックスを取得

```python
A = [30, 10, 20]
C = sorted(range(len(A)), key=lambda i: A[i]) # [1, 2, 0]
```

→ 値ではなく、元のインデックスをソート順に並べる。

## ✅️ 2種類の配列をまとめてソート

```python
A = [3, 1]
B = [2, 1]

for i, j in sorted([(i, 0) for i in A] + [(i, 1) for i in B]):
    print(i, j)
```

→ 2つの配列をまとめて値の昇順に並べる。出力の2番目は、Aなら0、Bなら1。同じ値ならAが先になる。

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

→ 入れ子になったリストなどを、1次元の要素列にする。使用例：`list(F([[1, 2], [3, [4]]]))`

## ✅️ 整数として表せるfloatをintに変換

```python
def F(N):
    if isinstance(N, float) and N.is_integer():
        return int(N)
    return N
```

→ 小数部分がないfloatだけをintに変換する。

## ✅️ 頻度が最も高い値を取得

```python
A = [1, 2, 2, 3, 2]\n\nmax(set(A), key=A.count)
```

→ 最も多く出現する値を取得する。同率の場合は結果が一意に決まらない。


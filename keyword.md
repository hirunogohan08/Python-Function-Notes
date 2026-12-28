# 📌【キーワード引数】

## ✅️ print()

### sep（区切り文字）

```python
A = ["中本", "中川"]

print(*A, sep="-") # 中本-中川
```

→ 複数の値の間に指定した文字列を追加

→ 初期値は `" "`

### end（末尾の文字列）

```python
A = ["中本", "中川"]

print(A[0], end="さん\n") # 中本さん
```

→ 出力の末尾に指定した文字列を追加

→ 初期値は `"\n"`（改行）

### flush（出力バッファの書き出し）

```python
A = ["中本", "中川"]

print(A[0], flush=True) # 中本
```

→ 出力バッファに残っているデータを強制的に書き出す

→ `True` にすると、出力先への書き出しを直ちに行う

### file（出力先）

```python
import sys

A = ["中本", "中川"]

print(A[0], file=sys.stderr) # 中本
```

→ 出力先を指定

→ `sys.stderr` は標準エラー出力

## ✅️ sorted()

→ 元のリストなどのイテラブルは変更せず、ソートした新しいリストを返す

### reverse（逆順）

```python
A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, reverse=True))
# [[86399, 86400], [123, 86399], [1, 86400]]
```

→ 降順でソート

→ 初期値は `False`（昇順）

### key（lambda）

→ 各要素からソートの基準となる値を取り出す関数を指定

```python
A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=lambda X: X[0]))
# [[1, 86400], [123, 86399], [86399, 86400]]
```

→ 1番目の要素を基準にソート

```python
A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=lambda X: X[1]))
# [[123, 86399], [1, 86400], [86399, 86400]]
```

→ 2番目の要素を基準にソート

```python
A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=lambda X: X[-1]))
# [[123, 86399], [1, 86400], [86399, 86400]]
```

→ 最後の要素を基準にソート

```python
A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=lambda X: X[0] + X[1]))
# [[1, 86400], [123, 86399], [86399, 86400]]
```

→ 1番目と2番目の要素の和を基準にソート

### key（itemgetter）

```python
from operator import itemgetter

A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=itemgetter(0)))
# [[1, 86400], [123, 86399], [86399, 86400]]
```

→ 1番目の要素を基準にソート

```python
from operator import itemgetter

A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=itemgetter(1)))
# [[123, 86399], [1, 86400], [86399, 86400]]
```

→ 2番目の要素を基準にソート

```python
from operator import itemgetter

A = [[123, 86399], [1, 86400], [86399, 86400]]

print(sorted(A, key=itemgetter(-1)))
# [[123, 86399], [1, 86400], [86399, 86400]]
```

→ 最後の要素を基準にソート

```python
from operator import itemgetter

A = [[2, 3], [1, 5], [1, 2]]

print(sorted(A, key=itemgetter(0, 1)))
# [[1, 2], [1, 5], [2, 3]]
```

→ 1番目の要素を優先し、同じ場合は2番目の要素を基準にソート

### reverse と key の併用

```python
A = [[1, 3], [2, 1], [3, 2]]

print(sorted(A, key=lambda X: X[1], reverse=True))
# [[1, 3], [3, 2], [2, 1]]
```

→ 2番目の要素を基準に降順でソート

### 辞書の値でソート

```python
B = {1: 2, 2: 1, 3: 1}

print(sorted(B.items(), key=lambda X: X[1]))
# [(2, 1), (3, 1), (1, 2)]
```

→ 辞書の値を基準にソート

→ 同じ値の場合は元の順序を保持（安定ソート）

### len（文字列の長さ）

```python
A = ["AA", "AAaa", "aaa"]

print(sorted(A, key=len))
# ["AA", "aaa", "AAaa"]
```

→ 文字列の長さを基準にソート

→ 同じ長さの場合は元の順序を保持（安定ソート）

### len（出てきた数）

```python
A = [1, 3, 3, 4]

print(sorted(set(ans), key=ans.count))
# [3, 3, 1, 4]
```

→ 出てきた量を基準にソート

→ 同じ長さの場合は元の順序を保持（安定ソート）

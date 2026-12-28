# 📌【collectionsモジュール】

## ✅️ defaultdict

```python
from collections import defaultdict

A = defaultdict(list)
A[1].append(10)
```

→ 存在しないキーにアクセスすると、自動で空のリストを作る。

## ✅️ Counter

```python
from collections import Counter

A = [1, 1, 2, 3]
list(Counter(A).elements()) # [1, 1, 2, 3]
```

→ `elements()` で要素を出現回数分取り出し、リスト化できる。

```python
A = [1, 1, 2, 3]\nB = [1, 2, 2]\n\nlist((Counter(A) - Counter(B)).elements())
```

→ AからBの出現回数を差し引いてリスト化する。負の個数は無視される。

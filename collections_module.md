# 📌【collectionsモジュール】

## ✅️ defaultdict

```python
from collections import defaultdict

A = defaultdict(list)
A[1].append(10)
A[2].append(20)
# {1: [10], 2: [20]}
```

→ 存在しないキーにアクセスすると、指定した型の初期値を自動で作成し、そのキーを辞書に追加する。

```python
from collections import defaultdict

A = defaultdict(int) # 初期値は0
B = defaultdict(list) # 初期値は空リスト
C = defaultdict(set) # 初期値は空集合
```

→ `defaultdict` の `get()` は、存在しないキーに対して初期値を自動生成しない。

## ✅️ Counter

```python
from collections import Counter

A = [1, 1, 2, 3, 3, 3]
B = Counter(A)

print(B) # Counter({3: 3, 1: 2, 2: 1})
```

→ `Counter()` で要素の出現回数を数える。

### ✅️ 出現回数の取得

```python
from collections import Counter

A = [1, 1, 2, 3, 3, 3]

Counter(A).most_common(2)
# [(3, 3), (1, 2)]
```

→ `most_common(N)` で出現回数の多い順に、要素と出現回数の組をN個取得する。

### ✅️ elements()

```python
from collections import Counter

A = [1, 1, 2, 3]
list(Counter(A).elements()) # [1, 1, 2, 3]
```

→ `elements()` で要素を出現回数分取り出し、リスト化できる。

→ 個数が0以下の要素は無視される。

### ✅️ Counterの演算

```python
from collections import Counter

A = Counter([1, 1, 2, 3])
B = Counter([1, 2, 2])

A + B # Counter({1: 3, 2: 3, 3: 1})
A - B # Counter({1: 1, 3: 1})
A & B # Counter({1: 1, 2: 1})
A | B # Counter({1: 2, 2: 2, 3: 1})
```

→ `+` は個数を加算し、`-` は個数を減算する。結果の個数が0以下になる要素は除かれる。

→ `&` は各要素の個数の最小値、`|` は最大値を採用する。

→ `Counter(A) - Counter(B)` では、Aの出現回数からBの出現回数を差し引く。負の個数は結果に含まれない。

# 📌【辞書操作】

## ✅️ 辞書の作成

```python
A = {} # {}
```

→ 空の辞書を作成

```python
A = {"a": 1, "b": 2} # {"a": 1, "b": 2}
```

→ キーと値を指定して辞書を作成

## ✅️ 値の追加・更新

```python
A = {}

A["x"] = 10 # {"x": 10} → 追加
A["x"] = 20 # {"x": 20} → 更新
```

→ キーが存在しなければ追加、存在すれば更新

## ✅️ 値の取得

```python
A = {"x": 20}

A["x"] # 20 → キーから取得
A.get("y") # None → キーがなければNone
A.get("y", 0) # 0 → デフォルト値
```

→ キーを指定して値を取得

## ✅️ キーの存在確認

```python
A = {"x": 10}

flag = "x" in A # True
```

→ キーが存在するか判定

## ✅️ 要素の削除

```python
A = {"a": 1, "b": 2}

A.pop("a") # 1
```

→ 指定したキーと値を削除

```python
A = {"a": 1, "b": 2}

del A["b"] # {"a": 1}
```

→ 指定したキーと値を削除

```python
A = {"a": 1, "b": 2}

A.clear() # {}
```

→ すべての要素を削除

## ✅️ キー・値取得

```python
A = {"a": 1, "b": 2}

A.keys() # dict_keys(["a", "b"]) → キー一覧
A.values() # dict_values([1, 2]) → 値一覧
A.items() # dict_items([("a", 1), ("b", 2)]) → ペア一覧
```

→ キー・値・キーと値のペアを取得

## ✅️ ループ

```python
A = {"a": 1, "b": 2}

for K in A:
    print(K) # "a", "b"
```

→ 辞書をそのままループするとキーを取得

```python
A = {"a": 1, "b": 2}

for V in A.values():
    print(V) # 1, 2
```

→ `.values()` で値を取得

```python
A = {"a": 1, "b": 2}

for K, V in A.items():
    print(K, V) # "a" 1, "b" 2
```

→ `.items()` でキーと値を同時に取得

## ✅️ setdefault

```python
A = {}

A.setdefault("x", 0) # 0
```

→ キーが存在しなければ指定した値を設定し、存在すれば既存の値を返す

## ✅️ defaultdict

```python
from collections import defaultdict

D = defaultdict(int)

D["a"] += 1 # {"a": 1}
```

→ 存在しないキーにアクセスしたとき、指定した型の初期値を自動生成

```python
from collections import defaultdict

D = defaultdict(list)

D["a"].append(1) # {"a": [1]}
```

→ `list` を指定すると空リストを自動生成

## ✅️ Counter

```python
from collections import Counter

C = Counter("aabbb") # {"a": 2, "b": 3}
```

→ 要素の出現回数を辞書形式で取得

```python
from collections import Counter

C = Counter([1, 2, 2, 3, 3, 3]) # {1: 1, 2: 2, 3: 3}
```

→ リストなどの要素数もカウント可能

## ✅️ 辞書の内包表記

```python
D = {i: i ** 2 for i in range(5)} # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

→ キーと値をまとめて生成

## ✅️ 辞書の結合

```python
A = {"イヌ": 15, "ウサギ": 21, "クモ": 43, "ニワトリ": 32}
B = {"カブトムシ": 6, "クモ": 8, "ニワトリ": 2, "ライオン": 4}

A = A | B # {"イヌ": 15, "ウサギ": 21, "クモ": 8, "ニワトリ": 2, "カブトムシ": 6, "ライオン": 4}
```

→ `|` で辞書同士を結合（同じキーがある場合は右側の値を優先）

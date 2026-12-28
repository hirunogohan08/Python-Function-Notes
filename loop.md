# 📌【ループ】

## ✅️ while ループ

```python
O = 0

while O < 5:
    print(O) # 0 1 2 3 4
    O += 1
```

→ 条件が `True` の間、処理を繰り返す。

→ 最初から条件が `False` の場合、処理は一度も実行されない。

## ✅️ for ループ（range）

```python
for i in range(5):
    print(i) # 0 1 2 3 4
```

→ `range()` で指定した整数を順に取り出して処理する。

基本形：

```python
range(Stop)
range(Start, Stop)
range(Start, Stop, Step)
```

- `Start`：開始値（省略時は 0）
- `Stop`：終了値（この値は含まれない）
- `Step`：増分（省略時は 1）

## ✅️ for ループ（リスト）

```python
A = ["a", "b", "c"]

for i in A:
    print(i) # a, b, c
```

→ リストの要素を順に取り出して処理する。

## ✅️ for ループ（辞書）

```python
D = {"a": 1, "b": 2}

for i in D:
    print(i) # a, b
```

→ 辞書をそのままループすると、キーを取得する。

```python
D = {"a": 1, "b": 2}

for i in D.keys():
    print(i) # a, b
```

→ `.keys()` でキーを取得する。

```python
D = {"a": 1, "b": 2}

for i in D.values():
    print(i) # 1, 2
```

→ `.values()` で値を取得する。

```python
D = {"a": 1, "b": 2}

for i, j in D.items():
    print(i, j) # a 1, b 2
```

→ `.items()` でキーと値を同時に取得する。

## ✅️ for ループ（enumerate）

```python
A = ["x", "y", "z"]

for i, j in enumerate(A):
    print(i, j) # 0 x, 1 y, 2 z
```

→ インデックスと要素を同時に取得する。

→ `enumerate()` は、初期値を指定しない場合インデックスを `0` から数える。

```python
A = ["x", "y", "z"]

for i, j in enumerate(A, start=1):
    print(i, j) # 1 x, 2 y, 3 z
```

→ `start` で開始番号を指定できる。

## ✅️ for ループ（zip）

```python
A = [1, 2, 3]
B = ["a", "b", "c"]

for i, j in zip(A, B):
    print(i, j) # 1 a, 2 b, 3 c
```

→ 複数のイテラブルから要素を1つずつ取り出して同時に処理する。

→ 長さが異なる場合、通常は短い方に合わせて終了する。

```python
A = [1, 2]
B = ["a", "b", "c"]

for i, j in zip(A, B, strict=True):
    print(i, j)
```

→ `strict=True` を指定すると、長さが異なる場合に `ValueError` が発生する。

※ `strict` は Python 3.10 以降で使用可能。

## ✅️ continue と break

```python
N = 10

for i in range(N):
    if i % 2 == 0:
        print("continue")
        continue # 次の繰り返しへ

    elif i % 5 == 0:
        print("break")
        break # ループ終了

    print(i)
```

実行結果：

```text
continue
1
continue
3
continue
break
```

→ `continue` は現在の繰り返しをスキップして、次の繰り返しへ進む。

→ `break` はループそのものを終了する。

## ✅️ for / while の else

```python
for i in range(3):
    print(i)
else:
    print("終了")
```

実行結果：

```text
0
1
2
終了
```

→ ループが `break` で中断されずに終了した場合、`else` の処理を実行する。

→ `for` ではすべての要素を処理し終えた場合、`while` では条件が `False` になった場合に実行される。

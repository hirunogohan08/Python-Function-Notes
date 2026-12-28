# 📌【ループ】

## ✅️ while ループ

```python
O = 0

while O < 5:
    print(O) # 0 1 2 3 4
    O += 1
```

→ 条件が `True` の間、処理を繰り返す

## ✅️ for ループ（range）

```python
for i in range(5):
    print(i) # 0 1 2 3 4
```

→ 指定した回数だけ繰り返す

## ✅️ for ループ（range のステップ指定）

```python
for i in range(1, 6, 2):
    print(i) # 1, 3, 5
```

→ 開始・終了・増分を指定して繰り返す

→ `range(Start, Stop, Step)` の形式で指定

→ 終了の値は含まれない

## ✅️ for ループ（リスト）

```python
A = ["a", "b", "c"]

for i in A:
    print(i) # a, b, c
```

→ リストの要素を順に取り出して処理

## ✅️ for ループ（辞書）

```python
D = {"a": 1, "b": 2}

for i in D:
    print(i) # a, b
```

→ 辞書をそのままループすると、キーを取得

```python
D = {"a": 1, "b": 2}

for i in D.values():
    print(i) # 1 2
```

→ `.values()` で値を取得

```python
D = {"a": 1, "b": 2}

for i, j in D.items():
    print(i, j) # a 1, b 2
```

→ `.items()` でキーと値を同時に取得

## ✅️ for ループ（enumerate）

```python
A = ["x", "y", "z"]

for i, j in enumerate(A):
    print(i, j) # 0 x, 1 y, 2 z
```

→ インデックスと要素を同時に取得

→ `enumerate()` はインデックスを `0` から数える

## ✅️ for ループ（zip）

```python
A = [1, 2, 3]
B = ["a", "b", "c"]

for i, j in zip(A, B):
    print(i, j) # 1 a, 2 b, 3 c
```

→ 複数のリストから要素を1つずつ取り出して同時に処理

→ リストの長さが異なる場合、短い方に合わせて終了

## ✅️ continue と break

```python
N = 10

for i in range(N):
    if i % 2 == 0:
        print("continue")
        continue # スキップ
    elif i % 5 == 0:
        print("break")
        break # ループ終了
    print(i)
'''
1
Continue
3
Continue
break
'''
```

→ `continue` は現在の繰り返しをスキップして次へ進む

→ `break` はループそのものを終了する
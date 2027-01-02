# 📌【入力】

## ✅️ 数値

```python
N = int(input()) # 5 → 5
```

→ `input()` で受け取った文字列を、`int()` で整数に変換する。

## ✅️ 複数入力（スペース区切り）

```python
A = list(map(int, input().split())) # 1 2 3 → [1, 2, 3]
```

→ `split()` で文字列を空白区切りに分割し、`map()` で各要素を整数に変換する。

→ `list()` で変換結果をリストにする。

## ✅️ 複数代入

```python
A, B = map(int, input().split()) # 5 10 → A = 5, B = 10
```

→ 複数の値を同時に取得して、それぞれの変数に代入する。

→ 入力する値の個数と、代入先の変数の個数を一致させる必要がある。

## ✅️ 文字列

```python
S = input() # abc → "abc"
```

→ 入力をそのまま文字列として取得する。

## ✅️ 文字列を1文字ずつ

```python
A = list(input()) # abc → ["a", "b", "c"]
```

→ `list()` で文字列を1文字ずつに分け、リストにする。

## ✅️ 数字を1文字ずつ数値化

```python
A = list(map(int, input())) # 123 → [1, 2, 3]
```

→ 入力された数字の各文字を整数に変換し、リストにする。

→ この方法では、各桁を個別に扱う。小数などには使えない。

## ✅️ 複数行入力（2次元リスト）

```python
N = int(input())
A = [list(map(int, input().split())) for _ in range(N)]
```

入力例：
```text
2
1 2 3
2 3 4
```

出力例：
```text
[[1, 2, 3], [2, 3, 4]]
```

→ N行分の整数を読み込み、2次元リストとして取得する。

→ `for _ in range(N)` で、入力をN回繰り返す。

## ✅️ スペース区切りの文字列リスト

```python
A = input().split() # apple banana → ["apple", "banana"]
```

→ 空白文字を区切りとして、文字列をリストとして取得する。

## ✅️ N個の文字列を1行ずつ読み込む

```python
N = int(input())
A = [input() for _ in range(N)]
```

入力例：
```text
2
Hello
World
```

出力例：
```text
["Hello", "World"]
```

→ N行分の文字列を読み込み、リストとして取得する。

→ `for _ in range(N)` で、入力をN回繰り返す。

## ✅️ 2次元リストの列ごとに分割

```python
N = int(input())
A, B = zip(*(map(int, input().split()) for _ in range(N)))
```

入力例：
```text
2
2 3
1 2
```

出力例：
```text
A = (2, 1)
B = (3, 2)
```

→ N行分の整数を読み込み、列ごとに分割して、それぞれ別の変数に代入する。

→ A, B にそれぞれ1列目と2列目の値がタプルとして代入される。

# 📌【入力】

## ✅️ 数値

```python
N = int(input()) # 5 → 5
```

→ 文字列を整数に変換

## ✅️ 複数入力（スペース区切り）

```python
A = list(map(int, input().split())) # 1 2 3 → [1, 2, 3]
```

→ スペース区切りの整数リストを取得

## ✅️ 複数代入

```python
A, B = map(int, input().split()) # 5 10 → A = 5, B = 10
```

→ 複数の値を同時に取得して、それぞれの変数に代入

## ✅️ 文字列

```python
S = input() # abc → "abc"
```

→ 入力をそのまま文字列として取得

## ✅️ 文字列を1文字ずつ

```python
A = list(input()) # abc → ["a", "b", "c"]
```

→ 文字列を1文字ずつに分割してリスト化

## ✅️ 数字を1文字ずつ数値化

```python
A = list(map(int, input())) # 123 → [1, 2, 3]
```

→ 各桁を整数に変換してリスト化

## ✅️ 複数行入力（2次元リスト）

```python
N = int(input())
A = [list(map(int, input().split())) for _ in range(N)]
'''
2
1 2 3
2 3 4
↓
2
[[1, 2, 3], [2, 3, 4]]
'''
```

→ N行分の整数を読み込み、2次元リストとして取得

## ✅️ スペース区切りの文字列リスト

```python
A = input().split() # apple banana → ["apple", "banana"]
```

→ スペース区切りの文字列をリストとして取得

## ✅️ N個の文字列を1行ずつ読み込む

```python
N = int(input())
A = [input() for _ in range(N)]
'''
2
Hello
World
↓
["Hello", "Would"]
'''
```

→ N行分の文字列を読み込み、リストとして取得

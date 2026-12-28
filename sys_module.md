# 📌【sysモジュール】

`sys` は、Pythonの実行環境や標準入力・標準出力などを扱う標準ライブラリ。

```python
import sys
```

## ✅️ input の定義

```python
import sys

input = lambda: sys.stdin.readline().rstrip()
```

→ 先頭で定義すれば、以降は `input()` を使って入力できる。

→ ただし、`input()` と違って末尾の改行文字は削除されない。文字列として使う場合は `.strip()` を付けるとよい。

## ✅️ 入力

```python
import sys

A = int(sys.stdin.readline()) # 5 → 5
```

→ 文字列を整数に変換する。

```python
import sys

A = list(map(int, sys.stdin.readline().split())) # 1 2 3 → [1, 2, 3]
```

→ スペース区切りの整数をリストとして取得する。

```python
import sys

A, B = map(int, sys.stdin.readline().split()) # 5 10 → A=5, B=10
```

→ 複数の値を同時に取得する。

```python
import sys

S = sys.stdin.readline().strip() # abc → "abc"
```

→ 入力を文字列として取得する。`.strip()` で前後の空白や改行を削除する。

```python
import sys

A = list(sys.stdin.readline().strip()) # abc → ["a", "b", "c"]
```

→ 文字列の各文字をリスト化する。

```python
import sys

A = list(map(int, sys.stdin.readline().strip())) # 123 → [1, 2, 3]
```

→ 文字列の各文字を整数に変換する。

```python
import sys

N = int(sys.stdin.readline())
A = [list(map(int, sys.stdin.readline().split())) for _ in range(N)]
```

→ N行分の入力を受け取り、2次元リストを作る。

## ✅️ 出力

```python
import sys

sys.stdout.write("hello\\n") # hello
```

→ 文字列を出力する。`print()` と違い、自動で改行は追加されない。

```python
import sys

A = [0, 1, 2, 3, 4, 5]

sys.stdout.write("\\n".join(map(str, A)))
```

→ リストの各要素を文字列に変換し、改行区切りで出力する。

## ✅️ 再帰上限の変更

```python
import sys

sys.setrecursionlimit(10 ** 7)
```

→ 再帰呼び出しの上限を変更する。

→ 再帰を深くする必要がある場合に使う。ただし、上限を大きくしすぎると実行環境によってはクラッシュする可能性があるため、必要な範囲に設定する。

## ✅️ 一括読み込み

```python
import sys

D = sys.stdin.read().split() # 3 10 20 30 → ["3", "10", "20", "30"]

I = iter(D)

N = int(next(I)) # 3
A = [int(next(I)) for _ in range(N)] # [10, 20, 30]
```

→ 標準入力をすべて読み込み、空白や改行で分割してから、順番に取り出す。

→ 入力データが多い場合に便利。ただし、入力全体をメモリに読み込む。

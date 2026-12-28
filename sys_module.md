# 📌【sysモジュール】

```python
import sys
```

→ `sys` は、Pythonの実行環境や標準入力・標準出力などを扱う標準ライブラリ。

## ✅️ input の定義

```python
import sys

input = lambda: sys.stdin.readline().rstrip("\n")
```

→ 先頭で定義すれば、以降は `input()` を使って入力できる。

→ `readline()` は1行を読み込み、通常は末尾に改行文字を含む。`rstrip("\n")` は末尾の改行文字を取り除き、行末のスペースは残す。`.strip()` と違い、先頭や末尾の空白をまとめて削除しない。

## ✅️ 入力

```python
import sys

A = int(sys.stdin.readline()) # 5 → 5
```

→ 文字列を整数に変換する。

→ `readline()` は通常、読み込んだ行の末尾に改行文字を含む。整数への変換では、この改行は無視される。

```python
import sys

A = list(map(int, sys.stdin.readline().split())) # 1 2 3 → [1, 2, 3]
```

→ 空白区切りの整数をリストとして取得する。`split()` は連続する空白やタブなどでも分割する。

```python
import sys

A, B = map(int, sys.stdin.readline().split()) # 5 10 → A=5, B=10
```

→ 複数の値を同時に取得する。入力される値の個数と、左辺の変数の個数を一致させる必要がある。

```python
import sys

S = sys.stdin.readline().strip() # abc → "abc"
```

→ 入力を文字列として取得する。`.strip()` は前後の空白・タブ・改行などを取り除く。空白もデータとして扱いたい場合は注意する。

```python
import sys

A = list(sys.stdin.readline().strip()) # abc → ["a", "b", "c"]
```

→ 文字列の各文字をリスト化する。

```python
import sys

A = list(map(int, sys.stdin.readline().strip())) # 123 → [1, 2, 3]
```

→ 文字列の各文字を整数に変換する。1桁ずつに分けるため、`12 34` のような複数の整数を読み込む場合には `split()` を使う。

```python
import sys

N = int(sys.stdin.readline())
A = [list(map(int, sys.stdin.readline().split())) for _ in range(N)]
```

→ N行分の入力を受け取り、2次元リストを作る。

→ 入力が終わって読み込む行がない場合、`readline()` は空文字列 `""` を返す。

## ✅️ 出力

```python
import sys

sys.stdout.write("hello\n") # hello
```

→ 文字列を出力する。`print()` と違い、自動で改行は追加されない。

→ 整数などの文字列以外の値を出力するときは、`str()` で文字列に変換する。

```python
import sys

A = [0, 1, 2, 3, 4, 5]

sys.stdout.write("\n".join(map(str, A)))
```

→ リストの各要素を文字列に変換し、改行区切りで出力する。

## ✅️ 再帰上限の変更

```python
import sys

sys.setrecursionlimit(10 ** 7)
```

→ 再帰呼び出しの上限を変更する。

→ 大きな値を設定しすぎると、実行環境によってはスタックオーバーフローなどでプログラムがクラッシュする可能性がある。必要な場合だけ、実行環境に応じた値を設定する。上限を上げても、深い再帰が安全に実行できるとは限らない。

## ✅️ 一括読み込み

```python
import sys

D = sys.stdin.read().split() # 3 10 20 30 → ["3", "10", "20", "30"]

I = iter(D)

N = int(next(I)) # 3
A = [int(next(I)) for _ in range(N)] # [10, 20, 30]
```

→ `read()` で標準入力を最後まで読み込み、`split()` で空白・タブ・改行などを区切りとして分割してから、順番に取り出す。

→ 入力データが多い場合に便利。ただし、入力全体をメモリに読み込むため、巨大な入力ではメモリ使用量に注意する。

→ `next(I)` は次の要素を取り出す。取り出す要素が残っていない場合は `StopIteration` が発生する。

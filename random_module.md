# 📌【randomモジュール】

```python
import random
```

→ ランダムな値を生成したり、要素をランダムに選択・並び替えたりできる標準ライブラリ。

## ✅️ ランダム値

```python
import random

random.randint(1, 6) # 1～6 → 整数（両端を含む）
random.randrange(1, 7) # 1～6 → 整数（終点を含まない）
random.uniform(0, 1) # 0～1の範囲 → 浮動小数点数
random.random() # 0.0以上1.0未満 → 浮動小数点数
```

→ `randint(A, B)` は A 以上 B 以下の整数を返す。

→ `randrange(Start, Stop, Step)` は `range()` と同じように指定した範囲から整数を選ぶ。Stop は含まれない。

→ `uniform(A, B)` は A から B の範囲の浮動小数点数を返す。丸めの影響で端点が含まれる場合もある。

→ `random()` は 0.0 以上 1.0 未満の値を返す。

## ✅️ リストからランダムに選択

```python
import random

random.choice([1, 2, 3]) # 1つ選択
random.choices([1, 2, 3], k=2) # 重複ありで2つ選択
random.choices([1, 2, 3], weights=[1, 2, 3], k=2) # 重み付きで2つ選択
random.sample([1, 2, 3], k=2) # 重複なしで2つ選択
```

→ `choice()` は要素を1つ選択する。空のシーケンスを渡すと `IndexError` になる。

→ `choices()` は重複を許して k 個選択し、リストで返す。

→ `weights` を指定すると、各要素の選ばれやすさに重みを付けられる。重みが大きいほど選ばれやすい。

→ `sample()` は同じ位置の要素を重複して選ばず、k 個をリストで返す。

→ 元のリストに同じ値が複数ある場合、それぞれ別の要素として扱われるため、結果に同じ値が複数含まれることもある。

→ k が要素数を超えると `ValueError` になる。

## ✅️ シャッフル

```python
import random

A = [1, 2, 3, 4, 5]

random.shuffle(A) # A自体をランダムに並び替える

B = [1, 2, 3, 4, 5]
C = B.copy()
random.shuffle(C) # Bは変更されない
```

→ `shuffle()` は元のリストを直接変更し、戻り値は `None`。

→ 元のリストを残したい場合は、コピーしたリストをシャッフルする。

## ✅️ シード（乱数の再現）

```python
import random

random.seed(0)

A = [random.randint(1, 6) for _ in range(5)]
```

→ `seed()` に同じ値を指定すると、同じ環境・条件では同じ乱数列を再現できる。

→ テストやデバッグなど、結果を再現したいときに使う。

→ `random` は暗号用途には適していない。パスワード用の値や予測されにくいトークンなどには `secrets` モジュールを使う。

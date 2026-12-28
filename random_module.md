# 📌【randomモジュール】

```python
import random
```

→ ランダムな値を生成したり、要素をランダムに選択・並び替えたりできる標準ライブラリ。

## ✅️ ランダム値

```python
import random

random.randint(1, 6) # 1～6 → 整数（両端を含む）
random.uniform(0, 1) # 0～1 → 浮動小数点数
random.random() # 0.0以上1.0未満 → 浮動小数点数
```

→ `randint(A, B)` は A 以上 B 以下の整数を返す。

→ `uniform(A, B)` は A から B の範囲の浮動小数点数を返す。

→ `random()` は 0.0 以上 1.0 未満の値を返す。

## ✅️ リストからランダムに選択

```python
import random

random.choice([1, 2, 3]) # 1つ選択
random.choices([1, 2, 3], k=2) # 重複ありで2つ選択
random.sample([1, 2, 3], k=2) # 重複なしで2つ選択
```

→ `choice()` は要素を1つ選択する。

→ `choices()` は重複を許して k 個選択し、リストで返す。

→ `sample()` は重複なしで k 個選択し、リストで返す。

## ✅️ シャッフル

```python
import random

A = [1, 2, 3, 4, 5]

random.shuffle(A) # A自体をランダムに並び替える
```

→ `shuffle()` は元のリストを直接変更する（破壊的）。

→ 戻り値は `None` のため、`A = random.shuffle(A)` としない。

## ✅️ シード（乱数の固定）

```python
import random

random.seed(0)

A = [random.randint(1, 6) for _ in range(5)]
```

→ `seed()` に同じ値を指定すると、同じ条件では同じ乱数列を再現できる。

→ テストやデバッグなど、結果を再現したいときに使う。

## ✅️ 注意点

→ `random` はシミュレーションやゲームなどに使う疑似乱数であり、パスワードや認証用トークンなど、セキュリティが必要な用途には使わない。

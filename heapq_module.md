# 📌【優先度付きキュー（heapqモジュール）】

```python
import heapq
```

→ リストをヒープとして扱い、最小値や最大値を効率よく取り出せる標準ライブラリ。

→ デフォルトは最小ヒープで、最小値が先頭にくる。ただし、リスト全体が昇順に並ぶわけではない。

## ✅️ 基本操作（最小ヒープ）

```python
import heapq

HQ = []

heapq.heappush(HQ, 3) # 要素を追加
heapq.heappush(HQ, 1)
heapq.heappush(HQ, 5)

heapq.heappop(HQ) # 1 → 最小値を取り出す
heapq.heappop(HQ) # 3

HQ[0] # 5 → 最小値を確認（取り出さない）
```

→ `heappush()` は要素を追加する（O(log N)）。

→ `heappop()` は最小値を取り出して返す（O(log N)）。

→ `HQ[0]` で最小値をO(1)で確認できる。取り出すわけではない。

## ✅️ リストから一発生成

```python
import heapq

HQ = [5, 2, 8, 1]

heapq.heapify(HQ)
```

→ リストをそのままヒープ構造に変換する（O(N)）。

→ 元のリストが直接変更される。ヒープ化した後も、リスト全体が昇順に並ぶわけではない。

## ✅️ タスク管理例（優先度順）

```python
import heapq

HQ = []
cnt = 0

heapq.heappush(HQ, (2, cnt, "宿題"))
cnt += 1
heapq.heappush(HQ, (1, cnt, "ゲーム"))
cnt += 1
heapq.heappush(HQ, (2, cnt, "風呂"))

heapq.heappop(HQ) # (1, 1, "ゲーム")
```

→ タプルを追加すると、先頭の要素から順番に比較される。上の例では優先度が小さい順に取り出される。

→ 先頭の要素が同じ場合は、次の要素同士が比較される。第2要素も同じなら第3要素が比較される。

→ 比較できない型同士が比較対象になると、`TypeError` が発生する場合がある。

→ 同じ優先度の順序を決めたい場合は、連番を追加するとよい。連番が異なれば、その後のタスク同士を比較せずに順序を決められる。

## ✅️ 最大ヒープ（Python 3.14以降）

```python
import heapq

HQ = [3, 1, 5]
heapq.heapify_max(HQ)

heapq.heappop_max(HQ) # 5
heapq.heappush_max(HQ, 7) # 最大値を追加
```

→ Python 3.14以降では、最大ヒープ用の関数が利用できる。

→ `heapify_max()` はリストを最大ヒープに変換し、`heappop_max()` は最大値を取り出す。`heappush_max()` は要素を追加する。

## ✅️ 最大ヒープ（負数を利用）

```python
import heapq

HQ = []

heapq.heappush(HQ, -3)
heapq.heappush(HQ, -1)
heapq.heappush(HQ, -5)

A = -heapq.heappop(HQ) # 5 → 最大値を取り出す
```

→ 値の符号を反転させることで、最小ヒープを最大ヒープのように使える。

→ 取り出した値も符号を反転させて元に戻す。Python 3.14より前でも使える方法。

## ✅️ 上位K個を取得

```python
import heapq

A = [1, 5, 3, 9]

heapq.nlargest(2, A) # [9, 5] → 大きい方から2個
heapq.nsmallest(2, A) # [1, 3] → 小さい方から2個
```

→ `nlargest(K, A)` は大きい方からK個、`nsmallest(K, A)` は小さい方からK個をリストで返す。

→ 元のリストは変更されない。Kが小さい場合に効率的で、Kが全体の要素数に近い場合は `sorted()` の方が効率的なことがある。

## ✅️ 追加してから取り出す

```python
import heapq

HQ = [2, 4, 6]
heapq.heapify(HQ)

heapq.heappushpop(HQ, 3) # 2
```

→ 要素を追加してから最小値を取り出す操作をまとめて行う（O(log N)）。

→ 追加した値が最小値より小さい場合は、その追加した値が返され、ヒープの中身は変わらない。

## ✅️ 取り出してから追加

```python
import heapq

HQ = [2, 4, 6]
heapq.heapify(HQ)

heapq.heapreplace(HQ, 3) # 2
```

→ 最小値を取り出してから新しい要素を追加する（O(log N)）。

→ ヒープが空の場合は `IndexError` が発生する。

→ `heappushpop()` は追加してから取り出すのに対し、`heapreplace()` は取り出してから追加する。

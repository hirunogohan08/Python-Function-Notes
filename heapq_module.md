# 📌【優先度付きキュー（heapqモジュール）】

```python
import heapq
```

→ リストをヒープとして扱い、最小値や最大値を効率よく取り出せる標準ライブラリ。

→ デフォルトは最小ヒープで、最小値が先頭にくる。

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

→ `heappush()` は要素を追加する。

→ `heappop()` は最小値を取り出して返す。

→ `HQ[0]` で最小値を確認できる。取り出すわけではない。

## ✅️ リストから一発生成

```python
import heapq

HQ = [5, 2, 8, 1]

heapq.heapify(HQ)
```

→ リストをそのままヒープ構造に変換する。

→ 元のリストが直接変更される。

## ✅️ タスク管理例（優先度順）

```python
import heapq

HQ = []

heapq.heappush(HQ, (2, "宿題"))
heapq.heappush(HQ, (1, "ゲーム"))
heapq.heappush(HQ, (3, "風呂"))

heapq.heappop(HQ) # (1, "ゲーム")
```

→ タプルを追加すると、先頭の要素（優先度）が小さい順に取り出される。

→ 先頭の要素が同じ場合は、次の要素同士が比較される。\n\n→ 同じ優先度で次の要素同士を比較できない場合は `TypeError` になることがある。必要なら連番などを第2要素に加えて、比較順を決める。

## ✅️ 最大ヒープ

```python
import heapq

HQ = []

heapq.heappush(HQ, -3)
heapq.heappush(HQ, -1)
heapq.heappush(HQ, -5)

A = -heapq.heappop(HQ) # 5 → 最大値を取り出す
```

→ 値の符号を反転させることで、最小ヒープを最大ヒープのように使える。

→ 取り出した値も符号を反転させて元に戻す。

## ✅️ 上位K個を取得

```python
import heapq

A = [1, 5, 3, 9]

heapq.nlargest(2, A) # [9, 5] → 大きい方から2個
heapq.nsmallest(2, A) # [1, 3] → 小さい方から2個
```

→ 元のリストは変更されず、結果はリストで返される。

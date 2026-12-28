# 📌【dequeモジュール】

```python
from collections import deque
```

→ `deque` は `collections` に含まれる両端キュー。先頭と末尾の追加・削除を高速に行える。

→ 両端の追加・削除は O(1)。インデックスによるアクセスもできるが、中間の要素ほど時間がかかり、中央付近では O(N) になる。両端に近い要素へのアクセスは比較的高速。

## ✅️ 作成

```python
from collections import deque

D = deque([1, 2, 3])
```

→ リストと同様に要素を並べて扱えるが、両端の操作が高速。

## ✅️ 右端への追加・削除

```python
from collections import deque

D = deque([1, 2, 3])

D.append(4) # deque([1, 2, 3, 4])
D.pop()     # 4 を削除して返す
```

→ 末尾への追加・削除。リストの `append()` / `pop()` と同じように使える。

## ✅️ 左端への追加・削除

```python
from collections import deque

D = deque([1, 2, 3])

D.appendleft(0) # deque([0, 1, 2, 3])
D.popleft()     # 0 を削除して返す
```

→ 先頭への追加・削除を O(1) で行える。リストの先頭への追加・削除は O(N) かかるため、BFSなどで重宝する。

## ✅️ 複数要素の追加

```python
from collections import deque

D = deque([1, 2])

D.extend([3, 4]) # deque([1, 2, 3, 4])
D.extendleft([0, -1]) # deque([-1, 0, 1, 2, 3, 4])
```

→ `extend()` は右端に、`extendleft()` は左端にイテラブルの要素を追加する。

→ `extendleft()` は要素を順番に左端へ追加するため、追加した並びは逆順になる。

## ✅️ 回転

```python
from collections import deque

D = deque([1, 2, 3, 4, 5])

D.rotate(1)  # deque([5, 1, 2, 3, 4])
D.rotate(-1) # deque([1, 2, 3, 4, 5])
D.rotate(7)  # deque([4, 5, 1, 2, 3])
```

→ 正の数なら右に、負の数なら左に指定した個数だけ回転する。

→ 要素数を超える回転数も循環して処理される。例えば要素数が5なら、7回の右回転は2回の右回転と同じ。

## ✅️ 値を探して削除

```python
from collections import deque

D = deque([1, 2, 3, 2, 5])

D.remove(2) # deque([1, 3, 2, 5])
```

→ 指定した値と等しい最初の要素を削除する。同じ値が複数ある場合は、先頭側の1つだけを削除する。

→ 値が見つからない場合は `ValueError` が発生する。探索と削除には O(N) かかる。

## ✅️ 最大長を指定

```python
from collections import deque

D = deque([1, 2, 3], maxlen=3)

D.append(4) # deque([2, 3, 4])
D.appendleft(0) # deque([0, 2, 3])
```

→ `maxlen` で最大要素数を指定できる。上限を超えて右端に追加すると左端の要素が、左端に追加すると右端の要素が自動的に削除される。

→ `maxlen=0` の場合、追加した要素は保持されず、常に空のままになる。

## ✅️ 反転

```python
from collections import deque

D = deque([1, 2, 3])

D.reverse() # deque([3, 2, 1])
```

→ 元のdequeを直接反転する。

## ✅️ 全削除

```python
from collections import deque

D = deque([1, 2, 3])

D.clear() # deque([])
```

→ すべての要素を削除する。

## ✅️ BFSでの使用例

```python
from collections import deque

Q = deque([0])
V = {0}

while Q:
    i = Q.popleft()

    for j in G[i]:
        if j not in V:
            V.add(j)
            Q.append(j)
```

→ `popleft()` で先頭から取り出し、`append()` で末尾に追加することで、キューとして使える。

→ `V` で訪問済みの頂点を管理する。これにより、閉路があるグラフでも同じ頂点を繰り返し追加することを防げる。

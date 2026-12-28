# 📌【dequeモジュール】

```python
from collections import deque
```

→ `deque` は `collections` に含まれる両端キュー。先頭と末尾の追加・削除を高速に行える。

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

## ✅️ 回転

```python
from collections import deque

D = deque([1, 2, 3, 4, 5])

D.rotate(1)  # deque([5, 1, 2, 3, 4])
D.rotate(-1) # deque([1, 2, 3, 4, 5])
```

→ 正の数なら右に、負の数なら左に指定した個数だけ回転する。

## ✅️ 値を探して削除

```python
from collections import deque

D = deque([1, 2, 3, 4, 5])

D.remove(2) # deque([1, 3, 4, 5])
```

→ 指定した値と等しい最初の要素を削除する。同じ値が複数ある場合は、先頭側の1つだけを削除する。

→ 値が見つからない場合は `ValueError` が発生する。

## ✅️ 最大長を指定

```python
from collections import deque

D = deque([1, 2, 3], maxlen=3)

D.append(4) # deque([2, 3, 4])
D.appendleft(0) # deque([0, 2, 3])
```

→ `maxlen` で最大要素数を指定できる。上限を超えて追加すると、反対側の要素が自動的に削除される。

## ✅️ BFSでの使用例

```python
from collections import deque

Q = deque([0])

while Q:
    i = Q.popleft()

    for j in G[i]:
        Q.append(j)
```

→ `popleft()` で先頭から取り出し、`append()` で末尾に追加することで、キューとして使える。

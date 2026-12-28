# 📌【NumPyモジュール】

NumPyは、多次元配列の作成や数値計算を効率よく行うための外部ライブラリ。

\`\`\`python
import numpy as np
\`\`\`

## ✅️ 配列の作成

\`\`\`python
import numpy as np

A = np.array([1, 2, 3])       # [1 2 3]
A = np.zeros(5)               # [0. 0. 0. 0. 0.]
A = np.ones(5)                # [1. 1. 1. 1. 1.]
A = np.full(5, 7)             # [7 7 7 7 7]
A = np.arange(5)              # [0 1 2 3 4]
A = np.arange(1, 6)           # [1 2 3 4 5]
A = np.linspace(0, 10, 5)     # [0.  2.5 5.  7.5 10.]
A = np.eye(3)                 # 3×3の単位行列
\`\`\`

→ \`array()\` はリストなどから配列を作る。

→ \`zeros()\`、\`ones()\`、\`full()\` は指定した形状の配列を、それぞれ0、1、指定した値で埋める。

→ \`arange()\` は指定範囲の値を一定間隔で生成する。終了値は含まない。

→ \`linspace()\` は開始値から終了値までを指定した個数に等間隔で分ける。通常、終了値を含む。

→ \`eye()\` は対角成分が1で、それ以外が0の単位行列を作る。

## ✅️ 配列の情報

\`\`\`python
import numpy as np

A = np.array([[1, 2, 3], [4, 5, 6]])

A.ndim  # 2：次元数
A.shape # (2, 3)：各次元の要素数
A.size  # 6：要素の総数
A.dtype # int64など：要素のデータ型
\`\`\`

→ \`ndim\` は配列の次元数、\`shape\` は各次元の大きさ、\`size\` は要素の総数を表す。

→ \`dtype\` は要素のデータ型を表す。実際の型は環境や配列の作り方によって異なる。

## ✅️ 配列の形状・操作

\`\`\`python
import numpy as np

A = np.array([1, 2, 3, 4, 5, 6])

A.reshape(2, 3) # [[1, 2, 3], [4, 5, 6]]
A.reshape(3, 2) # [[1, 2], [3, 4], [5, 6]]
\`\`\`

→ \`reshape()\` は要素数を変えずに配列の形状を変更する。指定する形状の要素数は元の配列と同じである必要がある。

\`\`\`python
import numpy as np

A = np.array([[1, 2], [3, 4]])

np.transpose(A) # [[1, 3], [2, 4]]
A.T             # [[1, 3], [2, 4]]
\`\`\`

→ \`transpose()\` または \`.T\` で次元の順番を入れ替える。2次元配列では行と列が入れ替わる。

\`\`\`python
import numpy as np

A = np.array([[1, 2], [3, 4]])

np.rot90(A)      # 反時計回りに90度回転
np.rot90(A, k=-1) # 時計回りに90度回転
\`\`\`

→ \`rot90()\` は配列を90度単位で回転する。既定値の \`k=1\` は反時計回り、\`k=-1\` は時計回り。

\`\`\`python
import numpy as np

A = np.array([[1, 2], [3, 4]])

A.flatten() # [1, 2, 3, 4]
\`\`\`

→ \`flatten()\` は多次元配列を1次元にした新しい配列を返す。

## ✅️ 最大値・最小値・合計

\`\`\`python
import numpy as np

A = np.array([1, 2, 3, 4, 5])

np.max(A)    # 5：最大値
np.min(A)    # 1：最小値
np.sum(A)    # 15：合計
np.mean(A)   # 3.0：平均値
np.median(A) # 3.0：中央値
np.std(A)    # 1.414...：標準偏差
np.var(A)    # 2.0：分散
np.argmax(A) # 4：最大値のインデックス
np.argmin(A) # 0：最小値のインデックス
\`\`\`

→ \`argmax()\` と \`argmin()\` は、最大値・最小値そのものではなく、その位置（インデックス）を返す。

→ \`std()\` と \`var()\` は既定では母標準偏差・母分散を計算する（\`ddof=0\`）。

## ✅️ 配列の計算

\`\`\`python
import numpy as np

A = np.array([1, 2, 3])

A + 2  # [3 4 5]
A - 2  # [-1  0  1]
A * 2  # [2 4 6]
A / 2  # [0.5 1.  1.5]
A ** 2 # [1 4 9]
A % 2  # [1 0 1]
A // 2 # [0 1 1]

A + A  # [2 4 6]
A * A  # [1 4 9]
\`\`\`

→ 配列に対する演算は、基本的に各要素に対して行われる。

→ 配列同士の演算も、対応する要素ごとに行われる。形状が異なる場合でも、条件を満たせばブロードキャストによって計算できる。

## ✅️ 並び替え

\`\`\`python
import numpy as np

A = np.array([3, 1, 4, 2, 5])

np.sort(A)    # [1 2 3 4 5]
np.argsort(A) # [1 3 0 2 4]
np.flip(A)    # [5 2 4 1 3]
np.roll(A, 1) # [5 3 1 4 2]
\`\`\`

→ \`sort()\` は昇順に並べ替えた配列を返す。元の配列は変更しない。

→ \`argsort()\` は昇順に並べ替える場合のインデックスを返す。

→ \`flip()\` は要素の順番を反転する。

→ \`roll()\` は要素を循環させる。正の値なら右方向、負の値なら左方向に移動する。

## ✅️ 条件判定・検索

\`\`\`python
import numpy as np

A = np.array([1, 2, 3, 4, 5])

np.where(A > 3)            # (array([3, 4]),)
np.count_nonzero(A)        # 5
np.any(A > 3)              # True
np.all(A > 0)              # True
np.unique(A)               # [1 2 3 4 5]
np.isin(A, [1, 3, 5])       # [ True False True False True]
\`\`\`

→ \`where()\` は条件を満たす位置のインデックスを返す。1次元配列では、インデックス配列を含むタプルになる。

→ \`count_nonzero()\` は0以外の要素数を数える。

→ \`any()\` は1つでも条件を満たすか、\`all()\` はすべての要素が条件を満たすかを判定する。

→ \`unique()\` は重複を取り除いた要素を返す。

→ \`isin()\` は各要素が指定した値の中に含まれるかを配列で返す。

## ✅️ 累積計算

\`\`\`python
import numpy as np

A = np.array([1, 2, 3, 4, 5])

np.cumsum(A)  # [ 1  3  6 10 15]
np.cumprod(A) # [ 1  2  6 24 120]
np.diff(A)    # [1 1 1 1]
\`\`\`

→ \`cumsum()\` は累積和、\`cumprod()\` は累積積を計算する。

→ \`diff()\` は隣り合う要素の差を計算する。既定では「後ろの要素 - 前の要素」。

## ✅️ 乱数

\`\`\`python
import numpy as np

A = np.random.rand(3)              # 0以上1未満の小数を3個
A = np.random.randint(1, 10, 5)    # 1以上10未満の整数を5個
A = np.random.choice([1, 2, 3])    # 配列からランダムに1つ選択

A = np.array([1, 2, 3, 4])
np.random.shuffle(A)               # A自体をランダムに並べ替える
\`\`\`

→ \`rand()\` は指定した形状の0以上1未満の乱数を生成する。

→ \`randint()\` は指定範囲の整数を生成する。第2引数の上限値は含まない。

→ \`choice()\` は指定した配列などからランダムに要素を選ぶ。

→ \`shuffle()\` は配列をその場で並べ替え、戻り値は \`None\`。

→ これらはNumPyの従来の乱数API。新しいコードでは \`np.random.default_rng()\` から生成器を作る方法も推奨される。

## ✅️ 数学関数

\`\`\`python
import numpy as np

A = np.array([1, 4, 9, 16])

np.abs(A)    # [ 1  4  9 16]：絶対値
np.sqrt(A)   # [1. 2. 3. 4.]：平方根
np.exp(A)    # eの累乗
np.log(A)    # 自然対数
np.log10(A)  # 常用対数
np.sin(A)    # サイン
np.cos(A)    # コサイン
np.floor(A)  # 各要素を下方向に丸める
np.ceil(A)   # 各要素を上方向に丸める
np.round(A)  # 各要素を指定桁数に丸める
\`\`\`

→ \`sin()\` と \`cos()\` の引数はラジアン単位。

→ \`floor()\` は各要素以下の最大の整数、\`ceil()\` は各要素以上の最小の整数に丸める。

→ \`round()\` は一般的な「5なら必ず切り上げる」四捨五入とは異なり、ちょうど中間の値は偶数側に丸める（銀行丸め）。

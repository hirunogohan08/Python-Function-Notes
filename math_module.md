# 📌【mathモジュール】

```python
import math
```

→ 数学に関する関数や定数を利用できる標準ライブラリ。

## ✅️ 基本計算

```python
import math

math.sqrt(16) # 4.0 → 平方根（浮動小数点数）
math.isqrt(16) # 4 → 整数の平方根（小数部分を切り捨て）
math.pow(2, 3) # 8.0 → べき乗（浮動小数点数）
math.exp(1) # 2.718... → e のべき乗（e ** 1）
math.log(10) # 2.302... → 自然対数
math.log10(1000) # 3.0 → 常用対数
math.factorial(5) # 120 → 階乗
math.comb(5, 2) # 10 → 組み合わせ（5C2）
math.prod([1, 2, 3, 4]) # 24 → 要素の積
```

→ `math.sqrt()` は平方根を浮動小数点数で返す。`math.isqrt()` は整数の平方根を返す。

→ `math.log(A, B)` とすると、底を B とする対数を計算できる。

## ✅️ 三角関数

```python
import math

math.sin(math.pi / 2) # 1.0 → 正弦
math.cos(0) # 1.0 → 余弦
math.tan(math.pi / 4) # 1.0 → 正接
```

→ 角度はラジアンで指定する。

## ✅️ 角度変換

```python
import math

math.radians(180) # 3.1415... → 度数法からラジアンへ
math.degrees(math.pi) # 180.0 → ラジアンから度数法へ
```

## ✅️ 最大公約数・最小公倍数

```python
import math

math.gcd(24, 36) # 12 → 最大公約数
math.lcm(4, 6) # 12 → 最小公倍数
```

## ✅️ 丸め処理

```python
import math

math.ceil(3.2) # 4 → 切り上げ
math.floor(3.8) # 3 → 負の無限大方向へ丸める
math.trunc(3.9) # 3 → 0方向へ小数部分を切り捨て
```

→ 負の数では `floor()` と `trunc()` の結果が異なる。

```python
import math

math.floor(-3.2) # -4
math.trunc(-3.2) # -3
```

## ✅️ 定数

```python
import math

math.pi # 3.14159... → 円周率（π）
math.tau # 6.28318... → 2π
math.e # 2.71828... → ネイピア数
math.inf # inf → 正の無限大
math.nan # nan → 非数
```

## ✅️ その他

```python
import math

math.fabs(-5) # 5.0 → 絶対値（浮動小数点数）
math.isinf(math.inf) # True → 無限大か判定
math.isnan(math.nan) # True → NaNか判定
math.isclose(0.1 + 0.2, 0.3) # True → 2つの値が近似しているか判定
```

→ `math.isclose(A, B)` は浮動小数点数などの誤差を考慮して、2つの値が十分近いか判定する。

→ 許容誤差は `rel_tol`（相対誤差）と `abs_tol`（絶対誤差）で指定できる。

```python
import math

math.isclose(0.1 + 0.2, 0.3, abs_tol=1e-9) # True
```

## ✅️ バージョン

| 関数 | 使用可能なPython |
|---|---|
| `math.comb()` | 3.8以降 |
| `math.prod()` | 3.8以降 |
| `math.lcm()` | 3.9以降 |

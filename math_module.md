# 📌【mathモジュール】

```python
import math
```

→ 数学に関する関数や定数を利用できる標準ライブラリ。

## ✅️ 基本計算

```python
import math

math.sqrt(16) # 4.0 → 平方根（浮動小数点数）
math.isqrt(16) # 4 → 平方根の整数部分（整数演算で正確に計算）
math.pow(2, 3) # 8.0 → べき乗（引数を浮動小数点数に変換）
2 ** 3 # 8 → べき乗（整数同士なら整数になる場合がある）
math.exp(1) # 2.718... → e のべき乗（e ** 1）
math.log(10) # 2.302... → 自然対数
math.log10(1000) # 3.0 → 常用対数
math.log2(8) # 3.0 → 2を底とする対数
math.factorial(5) # 120 → 階乗
math.comb(5, 2) # 10 → 組み合わせ（5C2）
math.prod([1, 2, 3, 4]) # 24 → 要素の積
```

→ `isqrt()`、`comb())、`prod()` はPython 3.8以降、`lcm()` はPython 3.9以降で利用できる。

→ `factorial()` は0以上の整数を指定する。Python 3.10以降では、整数でない浮動小数点数は受け付けない。

→ `comb(n, k)` は `n >= k >= 0` の場合に組み合わせの数を返す。それ以外では `0` を返す（引数は整数）。

→ `sqrt()` は負の数を指定すると `ValueError` が発生する。`isqrt()` も負の整数は指定できない。

## ✅️ 三角関数

```python
import math

math.sin(math.pi / 2) # 1.0 → 正弦
math.cos(0) # 1.0 → 余弦
math.tan(math.pi / 4) # 1.0 → 正接
```

→ 三角関数の引数はラジアンで指定する。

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

math.ceil(3.2) # 4 → 正の無限大方向へ丸める
math.floor(3.8) # 3 → 負の無限大方向へ丸める
math.trunc(3.9) # 3 → 0方向へ小数部分を切り捨てる
```

```python
import math

math.ceil(-3.2) # -3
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
-math.inf # -inf → 負の無限大
math.nan # nan → 非数
```

## ✅️ その他

```python
import math

math.fabs(-5) # 5.0 → 絶対値（浮動小数点数）
math.isinf(math.inf) # True → 無限大か判定
math.isnan(math.nan) # True → NaNか判定
math.isfinite(10) # True → 有限の数値か判定
math.isfinite(math.inf) # False
math.hypot(3, 4) # 5.0 → ベクトルの長さ（平方和の平方根）
math.fmod(7, 3) # 1.0 → 浮動小数点数の剰余
math.fmod(-7, 3) # -1.0
math.isclose(0.1 + 0.2, 0.3) # True → 2つの値が近似しているか判定
```

→ `math.fmod(A, B)` は浮動小数点数の剰余を返す。`%` とは負の数を扱うときの結果が異なる場合がある。

→ `math.isclose(A, B)` は浮動小数点数などの誤差を考慮して、2つの値が十分近いか判定する。

→ 許容誤差は `rel_tol`（相対許容誤差）と `abs_tol`（絶対許容誤差）で指定できる。0に近い値を比較するときは、必要に応じて `abs_tol` を指定する。

→ NaNは通常の数値と近似判定できない。

```python
import math

math.isclose(0.1 + 0.2, 0.3, abs_tol=1e-9) # True
math.isclose(1e-12, 0, abs_tol=1e-9) # True
math.isclose(math.nan, math.nan) # False
```

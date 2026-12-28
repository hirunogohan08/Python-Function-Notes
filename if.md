# 📌【条件分岐】

## ✅️ if 文

```python
A = 5

if A > 3:
    print("Aは3より大きい")

elif A == 3:
    print("Aは3と等しい")

else:
    print("Aは3より小さい")
```

→ 条件によって処理を分岐する。

- `if`：最初の条件を判定
- `elif`：それまでの条件がすべて False の場合に、次の条件を判定
- `else`：すべての条件が False の場合に実行

## ✅️ 真偽値チェック

```python
flag = True

if flag:
    print("許可")

else:
    print("拒否")
```

→ 条件式だけでなく、真偽値そのものでも分岐できる。

- `True`：if の処理を実行
- `False`：else の処理を実行

※ Pythonでは、数値の `0` や空のリストなども False として扱われる。

## ✅️ 入れ子の if 文

```python
A = 5

if A > 0:
    if A < 10:
        print("1以上10未満")
```

→ if 文の中に、さらに if 文を書くことができる。

## ✅️ match 文

```python
A = 1

match A:
    case 1:
        print("Aは1")

    case 2:
        print("Aは2")

    case _:
        print("Aは1でも2でもない")
```

→ 値に応じて処理を分岐する。

- `match`：判定する値を指定
- `case`：一致させるパターンを指定
- `case _`：どのパターンにも一致しない場合に実行

※ `case _` はすべてに一致するため、通常は最後に置く。
※ Python 3.10 以降で使用可能。

## ✅️ 複数条件

### all()

```python
F = [True, False]

flag = all(F) # False
```

→ すべての要素が真と判定されるか確認する。

### any()

```python
F = [True, False]

flag = any(F) # True
```

→ 1つ以上の要素が真と判定されるか確認する。

※ True / False 以外の値も判定できる。
※ `0`、空文字列、空のリストなどは False として扱われる。

## ✅️ 三項演算子（条件式）

```python
A = 5

B = "大きい" if A > 3 else "小さい" # "大きい"
```

→ 条件によって代入する値を変える。

基本形：

```python
変数 = Trueの場合の値 if 条件 else Falseの場合の値
```

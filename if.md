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
- `elif`：それまでの条件が False の場合に、別の条件を判定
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

- `case`：一致する値を指定
- `case _`：どの case にも一致しない場合に実行

※ Python 3.10 以降で使用可能。

## ✅️ 複数条件

### all()

```python
F = [True, False]

flag = all(F) # False
```

→ すべての要素が True か判定する。

### any()

```python
F = [True, False]

flag = any(F) # True
```

→ いずれかの要素が True か判定する。

## ✅️ 三項演算子

```python
A = 5

B = "大きい" if A > 3 else "小さい" # "大きい"
```

→ 条件によって代入する値を変える。

基本形：

```python
変数 = Trueの場合の値 if 条件 else Falseの場合の値
```

# 📌【文字列操作】

## ✅️ 分割・結合

```python
S = "one,two,three"

A = S.split(",") # ["one", "two", "three"]
```

→ 指定した区切り文字で文字列を分割してリストに変換

```python
S = "  one   two three  "

A = S.split() # ["one", "two", "three"]
```

→ 区切り文字を省略すると、連続した空白などをまとめて区切りとして扱い、前後の空白も除外する

```python
A = ["one", "two", "three"]

S = "-".join(A) # "one-two-three"
```

→ 文字列を要素とするイテラブルを、指定した区切り文字で結合

→ 要素に文字列以外が含まれると `TypeError` が発生する

## ✅️ 大文字・小文字

```python
S = "hello world"

S.lower() # "hello world"
```

→ 小文字化

```python
S = "hello world"

S.upper() # "HELLO WORLD"
```

→ 大文字化

```python
S = "hello WORLD"

S.capitalize() # "Hello world"
```

→ 先頭の文字を大文字にし、それ以降を小文字にする

```python
S = "hello world"

S.title() # "Hello World"
```

→ 単語ごとに先頭を大文字化

```python
S = "Hello World"

S.swapcase() # "hELLO wORLD"
```

→ 大文字・小文字を反転

→ これらは元の文字列を変更せず、新しい文字列を返す

## ✅️ 置換・検索

```python
S = "Hello World"

S.replace("World", "Python") # "Hello Python"
```

→ 指定した文字列を別の文字列に置き換える

```python
S = "aaa"

S.replace("a", "b", 2) # "bba"
```

→ 第3引数で置換する最大回数を指定できる

```python
S = "Hello World"

flag = S.startswith("Hello") # True
```

→ 指定した文字列で始まるか判定

```python
S = "Hello World"

flag = S.endswith("World") # True
```

→ 指定した文字列で終わるか判定

## ✅️ 検索位置

```python
S = "Hello World"

S.find("World") # 6 → 見つかった位置
```

→ 見つからなければ `-1`

```python
S = "Hello World"

S.rfind("l") # 9 → 後ろから検索して見つかった位置
```

→ 後ろから検索するが、返す位置は元の文字列のインデックス

→ 見つからなければ `-1`

```python
S = "Hello World"

S.index("World") # 6 → 見つかった位置
```

→ 見つからなければ `ValueError` が発生

```python
S = "Hello World"

S.rindex("l") # 9 → 後ろから検索して見つかった位置
```

→ 見つからなければ `ValueError` が発生

```python
S = "banana"

S.count("a") # 3
```

→ 指定した文字列が重ならずに何回登場するか数える

## ✅️ 空白除去

```python
S = " hello "

S.strip() # "hello" → 両端の空白削除
```

```python
S = " hello "

S.lstrip() # "hello " → 左側の空白削除
```

```python
S = " hello "

S.rstrip() # " hello" → 右側の空白削除
```

→ 元の文字列を変更せず、新しい文字列を返す

→ 引数に文字を指定した場合、その文字列全体ではなく、指定した文字の集合に含まれる文字を端から取り除く

```python
S = "abcabc"

S.strip("ac") # "bcab"
```

## ✅️ 判定系

```python
S = "abc123"

S.isdigit() # False
```

→ 数字として扱える文字だけで構成されているか判定

```python
S = "123"

S.isdecimal() # True
```

→ 10進数の数字だけで構成されているか判定

```python
S = "abc"

S.isalpha() # True
```

→ Unicode上の文字だけで構成されているか判定（日本語なども含む）

```python
S = "abc123"

S.isalnum() # True
```

→ 文字または数字だけで構成されているか判定

```python
S = "ABC"

S.isupper() # True
```

→ 大文字が含まれ、すべての文字が大文字または大文字以外の文字か判定

```python
S = "abc"

S.islower() # True
```

→ 小文字が含まれ、すべての文字が小文字または小文字以外の文字か判定

→ これらの判定メソッドは、空文字列ではすべて `False`

→ `isdigit()` は `isdecimal()` より広い範囲の数字を判定する（例：上付き数字の `"²"`）

```python
"123".isdecimal() # True
"²".isdecimal() # False
"²".isdigit() # True
```

## ✅️ 文字列の長さ・アクセス

```python
S = "Python"

len(S) # 6
```

→ 文字列の長さを取得

```python
S = "Python"

S[0] # "P"
S[-1] # "n"
S[1:4] # "yth"
S[::-1] # "nohtyP"
```

→ リストと同じようにインデックスやスライスでアクセスできる

→ 文字列は変更できない（要素を直接代入できない）

## ✅️ 文字列の連結・反復

```python
S = "Hello" + " " + "World" # "Hello World"
```

→ `+` で文字列を連結

```python
S = "ab" * 3 # "ababab"
```

→ `*` で文字列を指定回数繰り返す

## ✅️ f文字列（フォーマット）

```python
N = 5

S = f"値は {N} です" # "値は 5 です"
```

→ `{}` の中に変数や式を入れて、文字列に埋め込む

## ✅️ 文字と数値の変換

### ord()

```python
ord("A") # 65 → 文字からUnicodeコードポイントへ
```

→ 1文字をUnicodeコードポイント（整数）に変換

### chr()

```python
chr(65) # "A" → Unicodeコードポイントから文字へ
```

→ Unicodeコードポイント（整数）を文字に変換

### 英数字のコードポイント

| 文字 | コードポイント |
|---|---|
| `0` ～ `9` | 48 ～ 57 |
| `A` ～ `Z` | 65 ～ 90 |
| `a` ～ `z` | 97 ～ 122 |

→ この範囲はASCIIコードとUnicodeコードポイントで共通

→ `ord()` と `chr()` を使うことで、文字と数値を相互変換できる

# 📌【例外処理】

## ✅️ try-except

```python
A = [1, 2, 3]
C = 5

try:
    B = A[C]

except IndexError:
    print("インデックスが範囲外")
```

→ 例外が発生した場合に、別の処理を実行する。

- `try`：例外が発生する可能性のある処理
- `except`：指定した例外が発生した場合の処理
- `Exception`：多くの一般的な例外の基底クラス

※ `except Exception` は広い範囲の例外を捕捉するため、通常は必要な例外を個別に指定する。

## ✅️ 複数の例外を捕捉

```python
try:
    A = int("abc")

except (ValueError, TypeError):
    print("入力値が不正です")
```

→ タプルで複数の例外を指定して、まとめて捕捉できる。

## ✅️ 例外情報を取得（as）

```python
try:
    A = int("abc")

except ValueError as e:
    print(e)
```

→ `as` を使うと、発生した例外の情報を変数に格納できる。

## ✅️ else

```python
A = [1, 2, 3]
C = 1

try:
    B = A[C]

except IndexError:
    print("エラー発生")

else:
    print("正常に処理された")
```

→ `try` の中で例外が発生しなかった場合にだけ実行する。

## ✅️ finally

```python
A = [1, 2, 3]
C = 5

try:
    B = A[C]

except IndexError:
    print("エラー発生")

finally:
    print("後処理")
```

→ 例外の有無に関わらず、通常は最後に実行される処理を書く。

→ ファイルを閉じるなど、後片付けに使われる。

## ✅️ 例外を発生させる（raise）

```python
raise ValueError("不適切な値です")
```

→ `raise` を使って、明示的に例外を発生させる。

## ✅️ 例外の連鎖

```python
try:
    A = int("abc")

except ValueError as e:
    raise RuntimeError("変換に失敗") from e
```

→ `raise ... from ...` で、元の例外を原因として別の例外を発生させる。

## 📌【例外クラス】

### ✅️ 汎用

| 例外 | 意味 |
|---|---|
| `Exception` | 多くの一般的な例外の基底クラス |
| `RuntimeError` | 他の分類に当てはまらない実行時エラー |
| `NotImplementedError` | 未実装のメソッドなどが呼び出された場合に使う例外 |
| `AssertionError` | `assert` の条件が False |

### ✅️ 数値系

| 例外 | 意味 |
|---|---|
| `ArithmeticError` | 数値演算系の例外の基底クラス |
| `ZeroDivisionError` | 0除算 |
| `OverflowError` | 数値演算の結果が大きすぎて扱えない |
| `FloatingPointError` | 浮動小数点演算のエラー（標準の演算では通常発生しない） |

### ✅️ 型・値

| 例外 | 意味 |
|---|---|
| `TypeError` | 操作や関数の引数の型が適切でない |
| `ValueError` | 型は適切だが、値が不適切 |

### ✅️ 名前・属性

| 例外 | 意味 |
|---|---|
| `NameError` | 未定義の名前を参照 |
| `UnboundLocalError` | ローカル変数として扱われる名前を、値の代入前に参照 |
| `AttributeError` | 存在しない属性にアクセス |

### ✅️ インデックス・キー

| 例外 | 意味 |
|---|---|
| `LookupError` | 検索系の例外の基底クラス |
| `IndexError` | リストなどで範囲外のインデックスにアクセス |
| `KeyError` | 存在しない辞書のキーにアクセス |

### ✅️ インポート

| 例外 | 意味 |
|---|---|
| `ImportError` | import に失敗 |
| `ModuleNotFoundError` | モジュールが見つからない |

### ✅️ ファイル / OS

| 例外 | 意味 |
|---|---|
| `OSError` | OS関連の操作で発生するエラー |
| `FileNotFoundError` | ファイルやディレクトリが見つからない |
| `PermissionError` | アクセス権限がない |
| `IsADirectoryError` | ファイルとして扱おうとした対象がディレクトリ |
| `NotADirectoryError` | ディレクトリである必要がある対象がディレクトリではない |
| `FileExistsError` | 既にファイルなどが存在する |

### ✅️ 文字コード

| 例外 | 意味 |
|---|---|
| `UnicodeError` | Unicode関連の例外の基底クラス |
| `UnicodeEncodeError` | エンコードに失敗 |
| `UnicodeDecodeError` | デコードに失敗 |
| `UnicodeTranslateError` | Unicode変換に失敗 |

### ✅️ イテレーション

| 例外 | 意味 |
|---|---|
| `StopIteration` | イテレータに次の要素が存在しない |
| `StopAsyncIteration` | 非同期イテレータに次の要素が存在しない |

### ✅️ メモリ

| 例外 | 意味 |
|---|---|
| `MemoryError` | メモリ不足 |
| `RecursionError` | 再帰呼び出しの上限を超過 |

### ✅️ その他

| 例外 | 意味 |
|---|---|
| `TimeoutError` | 処理がタイムアウト |
| `ReferenceError` | 無効な弱参照を使用 |
| `BufferError` | バッファ操作に失敗 |
| `SystemError` | Python内部のエラー |

## ✅️ 使い分け

| 構文 | 用途 |
|---|---|
| `try` | 例外が発生する可能性のある処理 |
| `except` | 指定した例外が発生した場合の処理 |
| `else` | 例外が発生しなかった場合の処理 |
| `finally` | 例外の有無に関係なく通常は実行する後処理 |
| `raise` | 例外を明示的に発生させる |

# 📌【例外処理】

## ✅️ try-except

```python
try:
    B = A[C]

except Exception:
    print("エラー発生")
```

→ エラーが発生した場合に、別の処理を実行する。

- `try`：例外が発生する可能性のある処理
- `except`：例外が発生した場合の処理
- `Exception`：一般的な例外をまとめて捕捉するクラス

特定の例外だけを捕捉することもできる。

```python
try:
    B = A[C]

except IndexError:
    print("インデックスが範囲外")
```

## ✅️ else

```python
try:
    B = A[C]

except IndexError:
    print("エラー発生")

else:
    print("正常に処理された")
```

→ 例外が発生しなかった場合にだけ実行する。

## ✅️ finally

```python
try:
    B = A[C]

except IndexError:
    print("エラー発生")

finally:
    print("必ず実行される")
```

→ 例外の有無に関わらず、最後に実行する処理を書く。

## ✅️ エラーを作る

```python
raise ValueError("不適切な値です")
```

→ `raise` を使って、明示的に例外を発生させる。

## 📌【例外クラス】

### ✅️ 汎用

| 例外 | 意味 |
|---|---|
| `Exception` | 一般的な例外の基底クラス |
| `RuntimeError` | 実行時の一般的なエラー |
| `NotImplementedError` | 未実装の処理 |
| `AssertionError` | `assert` の条件が False |

### ✅️ 数値系

| 例外 | 意味 |
|---|---|
| `ArithmeticError` | 数値演算系の例外の基底クラス |
| `ZeroDivisionError` | 0除算 |
| `OverflowError` | 数値が大きすぎて処理できない |
| `FloatingPointError` | 浮動小数点演算のエラー |

### ✅️ 型・値

| 例外 | 意味 |
|---|---|
| `TypeError` | 型が不正 |
| `ValueError` | 型は正しいが値が不正 |

### ✅️ 名前・属性

| 例外 | 意味 |
|---|---|
| `NameError` | 未定義の名前を参照 |
| `UnboundLocalError` | 値が設定されていないローカル変数を参照 |
| `AttributeError` | 存在しない属性にアクセス |

### ✅️ インデックス・キー

| 例外 | 意味 |
|---|---|
| `LookupError` | 検索系の例外の基底クラス |
| `IndexError` | リストなどの範囲外にアクセス |
| `KeyError` | 存在しない辞書のキーにアクセス |

### ✅️ インポート

| 例外 | 意味 |
|---|---|
| `ImportError` | import に失敗 |
| `ModuleNotFoundError` | モジュールが見つからない |

### ✅️ ファイル / OS

| 例外 | 意味 |
|---|---|
| `OSError` | OS関連のエラー |
| `FileNotFoundError` | ファイルが見つからない |
| `PermissionError` | アクセス権限がない |
| `IsADirectoryError` | ファイルとして扱った対象がディレクトリ |
| `NotADirectoryError` | ディレクトリとして扱った対象がディレクトリではない |
| `FileExistsError` | 既にファイルが存在する |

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
| `StopIteration` | イテレータの要素が終了 |
| `StopAsyncIteration` | 非同期イテレータの要素が終了 |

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
| `except` | 例外発生時の処理 |
| `else` | 例外が発生しなかった場合の処理 |
| `finally` | 例外の有無に関係なく実行する処理 |
| `raise` | 例外を明示的に発生させる |
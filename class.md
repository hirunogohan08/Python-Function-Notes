# 📌【class】

## ✅️ クラスを作る
```python
class A:
    pass
```
→ Aという設計図（クラス）を作る。

## ✅️ インスタンスを作る
```python
B = A()
```
→ クラスAからインスタンスを生成し、変数Bで参照する。

## ✅️ `__init__`（初期化メソッド）
```python
class A:
    def __init__(self, B):
        self.B = B
```
→ インスタンスが生成されたときに自動的に呼び出され、初期化処理を行うメソッド。

→ 厳密には、インスタンスを作る処理そのものではなく、生成されたインスタンスを初期化する。

→ self はインスタンス自身を指す。

→ self.B はインスタンス変数。

## ✅️ クラス変数
```python
class A:
    B = 4

print(A.B) # 4
```
→ クラスに属する変数。クラス名から直接参照でき、通常はインスタンス間で共有される。

→ インスタンスからも参照できる。ただし、同じ名前のインスタンス変数を代入すると、そちらが優先される。

## ✅️ インスタンス変数
```python
class A:
    def __init__(self, B):
        self.B = B

C = A(3)
print(C.B) # 3
```
→ インスタンスごとに保持される変数。同じクラスから作ったインスタンスでも、それぞれ別の値を持てる。

## ✅️ ローカル変数
```python
class A:
    def F(self, N):
        L = N ** 2
        print(L) # 9

A().F(3)
```
→ 関数やメソッドの内部で使用する変数。

→ 関数の外から、そのローカル変数を直接参照することはできない。

## ✅️ 継承（オーバーライド）
```python
class A:
    def __init__(self, B):
        self.B = B

class B(A):
    def __init__(self, B):
        super().__init__(B)

class C(B):
    def __init__(self, B):
        super().__init__(B)
```
→ 既存のクラスの機能を引き継いで、新しいクラスを作る仕組み。

→ 子クラスで親クラスなどから引き継いだメソッドを定義し直すことを、オーバーライドという。

→ `super()` はMRO（メソッド解決順序）に従って、次に呼び出すメソッドを探す。

→ 単純な継承では親クラスのメソッドが呼び出されるが、多重継承では必ずしも直接の親クラスとは限らない。

→ 継承される側を親クラス、継承する側を子クラスという。

## ✅️ @classmethod
```python
class A:
    B = 10

    @classmethod
    def F(cls):
        print(cls.B) # 10

A.F()
```
→ クラスメソッドを定義する。

→ cls はクラス自身を指す。

→ クラスからもインスタンスからも呼び出せる。

## ✅️ @staticmethod
```python
class A:
    @staticmethod
    def F(B, C):
        return B + C

print(A.F(3, 5)) # 8
```
→ インスタンスやクラスを自動的に受け取らないメソッドを定義する。

## ✅️ @property
```python
class A:
    @property
    def B(self):
        return 10

C = A()
print(C.B) # 10
```
→ メソッドを属性のように呼び出せるようにする。

→ `C.B()` ではなく `C.B` でアクセスできる。

→ この例ではsetterを定義していないため、`C.B` への代入はできない。

## ✅️ @cache
```python
from functools import cache

@cache
def F(N):
    print("計算中")
    return N ** 2

print(F(5))
print(F(5))

# 実行結果
# 計算中
# 25
# 25
```
→ 計算結果を保存し、同じ引数で再度呼び出されたときに計算を省略する。

→ メモ化ともいう。

→ 引数はハッシュ可能（辞書のキーに使えるような値）である必要がある。

## ✅️ _変数名（内部用）
```python
class A:
    def __init__(self):
        self._B = 10

C = A()
print(C._B) # 10
```
→ 内部用の変数であることを示す慣習。

→ アクセス自体は禁止されない。

## ✅️ __変数名（マングリング）
```python
class A:
    def __init__(self):
        self.__B = 10

C = A()
print(C._A__B) # 10
```
→ クラス内の特定の名前を、クラス名を含む名前に変換する仕組み。

→ 継承時などに、名前の衝突を避ける目的で使われる。

→ 完全なアクセス制限ではなく、変換後の名前を使えば外部からもアクセスできる。

## ✅️ hasattr()
```python
class A:
    B = 10

print(hasattr(A, "B")) # True
print(hasattr(A, "C")) # False
```
→ 指定した属性が存在するか調べる。

## ✅️ getattr()
```python
class A:
    B = 10

print(getattr(A, "B")) # 10
print(getattr(A, "C", 0)) # 0
```
→ 指定した属性の値を取得する。

→ 第3引数に、属性が存在しない場合に返す値を指定できる。

## ✅️ setattr()
```python
class A:
    pass

setattr(A, "B", 10)
print(A.B) # 10
```
→ 指定した属性に値を設定する。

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

## ✅️ \_\_init\_\_（コンストラクタ）を作る
```python
class A:
    def __init__(self, B):
        self.B = B
```
→ インスタンス生成時に自動的に呼び出され、初期化処理を行う。

→ self はインスタンス自身を指す。

→ self.B はインスタンス変数。

## ✅️ クラス変数
```python
class A:
    B = 4

print(A.B) # 4
```
→ クラス全体で共有される変数。クラス名から直接呼び出せる。

## ✅️ インスタンス変数
```python
class A:
    def __init__(self, B):
        self.B = B

C = A(3)
print(C.B) # 3
```
→ インスタンスごとに独立して保持される変数。

## ✅️ ローカル変数
```python
class A:
    def F(self, n):
        localvar = n ** 2
        print(localvar) # 9

A().F(3)
```
→ 関数やメソッドの内部で使用する変数。基本的に関数の外から直接参照できない。

## ✅️ 継承（オーバーライド）
```python
class A:
    def __init__(self, name):
        self.name = name

class B(A):
    def __init__(self, name):
        super().__init__(name)

class C(B):
    def __init__(self, name):
        super().__init__(name)
```
→ 既存のクラスの機能を引き継いで、新しいクラスを作る仕組み。

→ `super()` はMRO（メソッド解決順序）に従って、次のクラスのメソッドなどを呼び出す。\n\n→ 単純な継承では親クラスのメソッドを呼び出す形になるが、多重継承では必ずしも直接の親クラスとは限らない。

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

→ インスタンスを作らずに呼び出せる。

## ✅️ @staticmethod
```python
class A:
    @staticmethod
    def F(a, b):
        return a + b

print(A.F(3, 5)) # 8
```
→ インスタンスやクラスを自動的に受け取らないメソッドを定義する。

## ✅️ @property
```python
class A:
    @property
    def B(self):
        return 10

a = A()
print(a.B) # 10
```
→ メソッドを属性のように呼び出せるようにする。

→ a.B() ではなく a.B でアクセスできる。

## ✅️ @cache
```python
from functools import cache

@cache
def F(n):
    print("計算中")
    return n ** 2

print(F(5))
print(F(5))
'''
計算中
25
25
'''
```
→ 計算結果を保存し、同じ引数で再度呼び出されたときに計算を省略する。

→ メモ化ともいう。

## ✅️ \_変数名（内部用）
```python
class A:
    def __init__(self):
        self._B = 10

a = A()
print(a._B) # 10
```
→ 内部用の変数であることを示す慣習。

→ アクセス自体は禁止されない。

## ✅️ \_\_変数名（マングリング）
```python
class A:
    def __init__(self):
        self.__B = 10

a = A()
print(a._A__B) # 10
```
→ クラス内の特定の名前を、クラス名を含む名前に変換する仕組み。

→ 継承時の名前の衝突を防ぐ目的などで使われる。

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

→ 第3引数に初期値を指定できる。

## ✅️ setattr()
```python
class A:
    pass

setattr(A, "B", 10)
print(A.B) # 10
```
→ 指定した属性に値を設定する。

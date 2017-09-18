# 文字クラス

ファクトリーメソッド`CharIn(...)`や`CharsWhileIn(...)`の引数型として`CharClass`というクラスが登場します。
このクラスは文字通り「文字クラス」を表すもので、複数の派生型を持っています。
これらの派生型のインスタンスは`CharClass`の静的ファクトリーメソッドから得られます。
またアルファベットや数字や改行文字などいくつかの定義済み文字クラスは`CharClass`の静的プロパティから得られます。

## 静的ファクトリーメソッド

`CharClass`が提供する静的ファクトリーメソッドには次のようなものがあります。

### 集合の要素のうちいずれか `AnyOf(...)`

`AnyOf(...)`は文字の集合（`char[]`やその他の`IEnumerable<char>`）あるいは`UnicodeCategory`を引数にとって、「集合の要素のうちいずれか」を表す文字クラスを返します。

```cs
var clazz = CharClass.AnyOf('a', 'b', 'c'); // == AnyOf("abc")
var result0 = clazz.Contains('c'); // result0 == true.
var result1 = clazz.Contains('d'); // result1 == false.
```

### 文字範囲に属するいずれか `Between(...)`

`Between(char, char)`は範囲の始点となる文字と終点となる文字を引数にとって、「文字範囲に属するいずれか」を表す文字クラスを返します。

```cs
var clazz = CharClass.Between('a', 'c'); // == AnyOf("abc")
var result0 = clazz.Contains('c'); // result0 == true.
var result1 = clazz.Contains('d'); // result1 == false.
```

### まさにその文字 `Exactly(...)`

`Exactly(char)`は特定の1文字を引数にとって、「まさにその文字」を表す文字クラスを返します。

```cs
var clazz = CharClass.Exactly('a');
var result0 = clazz.Contains('a'); // result0 == true.
var result1 = clazz.Contains('b'); // result1 == false.
```

### 文字クラスに属さない `Not(...)`

`Not(CharClass)`は文字クラスを引数にとって、「その文字クラスに属さない文字」を表す文字クラスを返します。
`!`演算子がこのメソッドのエイリアスとして機能します。

```cs
var clazz = !CharClass.AnyOf('a', 'b', 'c'); // == !AnyOf("abc")
var result0 = clazz.Contains('c'); // result0 == false.
var result1 = clazz.Contains('d'); // result1 == true.
```

### 関数適用の結果次第 `For(...)`

`For(Func<char,bool>)`は述語関数を引数にとって「関数適用の結果が`true`ならその文字はそこに属する」という文字クラスを返します。

```cs
var clazz = CharClazz.For("clazz".Contains); // == AnyOf("aclz")
```

## インスタンスメソッドと演算子オーバーロード

ここまで文字クラスを作成する方法を見てきました。これらの文字クラスが提供するインスタンスメソッドや、そのエイリアスとして機能する演算子オーバーロードを使用することで、文字クラスを組み合わせより複雑なクラスを構築することができます。

### 2つのクラスの統合 `|`・`Union(...)`

`CharClass.Union(...)`とそのエイリアス`|`を使用することで、すでにある2つの文字クラスを統合した新しい文字クラスを作成することができます。

```cs
var clazz0 = CharClazz.AnyOf("0123");
var clazz1 = CharClazz.Between('3', '6');
var clazz2 = clazz0 | clazz1; // == CharClazz.AnyOf("0123456")
```

### 文字クラスへの要素追加 `+`・`Plus(...)`

`CharClazz.Plus(...)`とそのエイリアス`+`を使用することで、すでにある文字クラスに要素を追加して新しい文字クラスを作成することができます。

```cs
var clazz0 = CharClazz.AnyOf("0123");
var clazz2 = clazz0 + '4'; // == CharClazz.AnyOf("01234")
```

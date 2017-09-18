# パーサーを組み立てる

独自のパーサーの組み立てのために取りうる方式として2つの選択肢があります：

* `Parsers`ユーティリティが提供する静的ファクトリーメソッドを使用する
* `Parser<T>`抽象クラスの派生クラスを実装する

それぞれメリットとデメリットがあります。

`Parsers`ユーティリティは各種の`public static`なファクトリーメソッドを提供しています。このクラスは`using static`ディレクティブとともに使用することをおすすめします。新しいクラス宣言・実装せず使用できるので導入の敷居は低いです。一方でパースに関連する定数や変数をカプセル化できない問題があります。これは最終的な生産性や品質に影響することでしょう。

`Parser<T>`は`Parsers`が提供するのと同じ機能を持つ`protected`な（そして非`static`な）ファクトリーメソッドを提供しています。このクラスの派生クラスのコードは`using static`ディレクティブなしにこれらのメンバーにアクセスできます。`Parser<T>`を継承することで独自の名前を持ち、パース処理に関連する定数や変数をカプセル化したパーサーを実装できます。加えて、完全独自の機能持つパーサーをゼロベースに組立てるのにも使用できます。

![クラス図](images/class-diagram1.png)

## `Parser<T>`の継承

そういうわけで、やや初期投資コストはかかりますが最終的に得るところの多い、`Parser<T>`抽象クラスの派生クラスを実装する方式をベースに以降の説明をします。

`Parser<T>`で宣言されている主なメンバー：

シグネチャ|戻り値|説明
---|---|---
`Parse(Reader)`|`Result<T>`|パース処理を実行する具象メソッド。
`Parse(Context)`|`Result<T>`|パース処理を実行する具象メソッド。
`DoParse(Context)`|`ResultCore<T>`|`Parse(...)`から呼び出される抽象メソッド。パーサー実装者はこのメソッドを実装しなくてはならない。
`Success(T)`|`ResultCore<T>`|`DoParse(...)`実装コードのためのヘルパーメソッド。
`Failure(string)`|`ResultCore<T>`|同上。
`Char(char)`|`Parser`|ファクトリーメソッド。
`Keyword(string)`|`Parser`|ファクトリーメソッド。

まずは`"hello"`というキーワードを読みとるパーサーを作ってみます：

```cs
class HelloParser : Parser<string>
{
	Parser<string> _hello;
	protected override ResultCore<string> DoParse(Context ctx)
	{
		return (_hello ?? (_hello = Keyword("hello").Capture())).Parse(ctx);
	}
}
```

クラスやメソッドの宣言から、`Parser<T>`を継承・拡張する`HelloParser`は結果型として`string`を宣言するパーサーであることがわかります。
このクラスはベースクラスで抽象的に宣言されたメソッド`DoParse(...)`を実装しています。
その内部ではベースクラスで宣言・実装されたファクトリーメソッド`Keyword(string)`を使用して
`"hello"`というキーワードにマッチするパーサーを生成しています。
`Keyword`以外にも多くの`protected`なファクトリーメソッドが提供されています。

戻り値型の宣言には `ResultCore<string>` 構造体が使用されています。
`ResultCore<T>`は`Result<T>`からパース開始・終了の文字位置を示すプロパティを除去したものです。
`Parser<T>.Parse(...)`メソッドは、派生クラスで実装された`DoParse(...)`が返した`ResultCore<T>`に、
パース前後の文字位置情報を付与した`Result<T>`を呼び出し元に返します。

注意すべき点は、各種ファクトリーメソッドが返すパーサーはそのほとんどが
値のキャプチャを行わないパーサー `Parser`（型パラメータがない）のインスタンスであるということです。
これらのパーサーは例えば上記の例のように特定のキーワードをパースするものであったり、
特定の文字クラスに属する文字のシーケンスをパースするものであったりしますが、
いずれにせよパース成否に関わらず値のキャプチャを行いません。
パース結果を示す構造体`Result`（これにも型パラメータがない）はパースが成功したのか失敗したのかを示すだけです。

これらのパーサーが読み取った結果をキャプチャし、読み取られた値にアクセスしたい場合、
`Capture()`を呼び出して`string`型の値をキャプチャするパーサーに変換するか、
`Map<T>(Func<string, T>)`を呼び出して任意の型をキャプチャするパーサーに変換するかします。
変換後のパーサーはパース結果として`Result<T>`を返します。
`Result<T>.Capture`プロパティはキャプチャした値を返します。

ではこのパーサーを実行してみましょう：

```cs
class Program
{
    static void Main(string[] args)
    {
        new HelloParser().Parse(args[0]) // 暗黙キャスト string => Reader
            .IfSuccessful(
                v => Console.WriteLine("result = {0}", v),
                m => Console.WriteLine("error = {0}", m));
    }
}
```

`Result<T>`で宣言されている主なメンバー：

シグネチャ|戻り値|説明
---|---|---
`Successful { get; }`|`bool`|パースの成否を示すプロパティ。
`Capture { get; }`|`T`|キャプチャした値。パース失敗時は例外をスローする。
`Message { get; }`|`string`|パース失敗の理由を示すメッセージ。パース成功時は例外をスローする。
`Map<U>(Func<T,U>)`|`Reult<U>`|キャプチャした値に関数を適用する。パース失敗時は何もしない。
`IfSuccessful(Action<T>)`|`void`|キャプチャした値を引数にアクションを実行する。パース失敗時は何もしない。


このコードをビルドして、生成された*.exeを実行してみます：

```bat
path\to\exe> example.exe hello
result = hello

path\to\exe> example.exe hallo
error = expected 'e'(101) but found 'a'(97) at index 1 in "hello"
```


## 完全独自のパーサー

ところで先程の例ではすべてをレディメイドのパーサーにより行っています。
しかしもちろん完全に独自のロジックでパースを行うパーサーを組み立てることもできます。
そのような場合は次のようにします：

```cs
class CustomParser : Parser<string>
{
	protected override ResultCore<string> DoParse(Context ctx)
	{
		// ...ここに独自のパースロジック...
		// ...ctx.Source = Readerから文字を読み、何かしらのチェックや変換を行う...

		// パースの結果を呼び出し元に返す
		return Success(value);
	}
}
```

`DoParse(...)`の引数である`Context`は入力データソースへのアクセスを提供します。
`Context.Source`プロパティが返す`Reader`クラスは`System.IO.TextReader`を大幅に機能拡張したクラスです。
このクラスは`Mark/Reset/Unmark`という一連のメソッドで読み込みのUNDOをサポートし、
`Capture`メソッドで直近`Mark`した文字位置から現在の文字位置までの文字列の取得をサポートします。
`Context`と`Reader`については[こちら](https://github.com/unclazz/Unclazz.Parsec/wiki/Reader-And-Context)のページでも説明を加えています。

独自のパーサーを実装する場合この`Reader`からいくばくかの文字を読み取って、
その内容に応じて何かしらのチェックや変換の処理を行うことになるでしょう。
その上でパース結果を`ResultCore<T>`構造体にラップして呼び出し元に返します。
この構造体のインスタンスを得るための手段として`Parser<T>`は`Success/Failure`という2つのメソッド
およびそのオーバーロードを提供しています。

独自のパーサーを実装する際にとくに注意すべき点として、以下の原則にしたがってください。
これらが守られない場合、パーサーコンビネーターのパーサーコンビネーターたる所以である「コンビネーション」が破綻します：

* `DoParse(...)`メソッドは原則として例外スローを行ってはなりません。
* 正常・異常を問わずこのメソッド内で起こったことはすべて`ResultCore<T>`を通じて呼び出し元に通知される必要があります。

## 順序 `&`・`Then(...)`

例えばあるキーワードのあとに別のあるキーワードが続くとか、
ある文字のあとにある文字クラスに属する文字の並びが続くとかのシーケンスを表現する（それらにマッチするパーサーを組み立てる）には、
`&`演算子もしくは`Parser<T>.Then(...)`メソッドのオーバーロードを使用します。
`&`は`Then(...)`のエイリアスとして機能します。

演算子オーバーロードを使用する例を見てみましょう：

```cs
Parser hello = Keyword("hello");
Parser helloWorld = hello & Keyword("world");
helloWorld.Parse("helloworld"); // => OK. Result.Successful is true.
helloWorld.Parse("hello world"); // => NG. Parse.Successful is false.

Parser hello_ = hello & CharIn("!?");
hello_.Parse("hello"); // => NG.
hello_.Parse("hello!"); // => OK.

Parser<string> helloCapture = hello.Capture();
Parser<Tuple<string,string>> bothCapture = helloCapture & helloCapture;
Parser<string> leftCapture = helloCapture & hello;
Parser<string> rightCapture = hello & helloCapture;
```

左右の被演算子となるパーサーの結果型の違いが、合成された新しいパーサーの結果型に影響している点が見てとれます。

* 両側の被演算子が`Parser`の場合、合成結果も`Parser`です。
* 片側の被演算子が`Parser`でもう片側が`Parser<T>`の場合、合成結果は`Parser<T>`です。
* 両側の被演算子が`Parser<T>`の場合、合成結果は`Parser<Tuple<T, T>>`です。

C#言語仕様の制約により[FastParseの場合](http://www.lihaoyi.com/fastparse/#Sequence)における`~`のように
多種多様な状況で`&`を使用することはできません。`Unclazz.Parsec`において`&`演算子を使用可能なのは、
左右の被演算子となるパーサーが同じ結果型を宣言している場合と、いずれか片方もしくは両方のパーサーが`Parser`である場合だけです。
つまり`Parser<T>.Then<T, U>(Parser<U>)`メソッドに対応する演算子オーバーロードは存在しません。

## 繰り返し `Repeat(...)`

ある文字やキーワードの繰り返しを表現する（それらにマッチするパーサーを組み立てる）には、`Repeat(int, int, int, Parser)`を使用します。
このメソッドの引数はいずれもオプション引数となっています。使用例を見てみましょう：

```cs
var a = Char('a');
var comma = Char(',');

var min2Max3 = a.Repeat(min: 2, max: 3);
min2Max3.Parse("a___"); // => NG.
min2Max3.Parse("aa__"); // => OK.
min2Max3.Parse("aaaa"); // => OK. 3文字目まで読み、EOFに到達しない

var exactly2 = a.Repeat(exactly: 2);
exactly2.Parse("a___"); // => NG.
exactly2.Parse("aa__"); // => OK.
exactly2.Parse("aaaa"); // => OK. ぴったり2文字読み、EOFに到達しない

var zeroOrMore = a.Repeat(); // デフォルトで0回以上かつ上限なしの繰り返し
zeroOrMore.Parse("____"); // => OK. しかし1文字も前進しない
zeroOrMore.Parse("aaaa"); // => OK. EOFに到達する

var sepComma = a.Repeat(sep: comma); // セパレータ指定も可能
sepComma.Parse("a,a,a,b"); // => OK. 3つ目の'a'まで読む
```

上記の例ではいずれのパーサーも`Parser`の派生クラスをベースとするため結果型がなく、したがって`Repeat(...)`の戻り値型も`Parser`です。
一方で例えば`a.Capture().Repeat(...)`とした場合は`Parser<T>`の派生クラスをベースとするため結果型あり、`Repeat(...)`の戻り値型は`Parser<Seq<string>>`となります。

## オプション `OrNot()`

あるトークンが存在するケースとそうでないケースがあるという場合、`OrNot()`を使用します。
例によって`Parser.OrNot()`は`Parser`の派生クラスを返すため結果型なしですが、
`Parser<T>.OrNot()`は`Parser<T>`の派生クラスを返すため結果型ありです。
ただし後者の場合でも対象のトークンの存否は実際にパースしてみないと確定しないため`Parser<Optional<T>>`となります。
`Parse(...)`は`Result<Optional<T>>`を返します：

```cs
var ab = Char('a') & Char('b').Capture().OrNot();
var result0 = ab.Parse("abc"); // OK. result0.Capture.Value は "b".
var result1 = ab.Parse("acd"); // OK. result1.Capture.Value は例外スロー
```

`Optional<T>`はJava SE 8の同名クラスやScalaにおける`Option`に対応するものです。`Optional<T>`で宣言されている主なメンバー：

シグネチャ|戻り値|説明
---|---|---
`Present { get; }`|`bool`|値の有無を示すプロパティ。
`Value { get; }`|`T`|値を返すプロパティ。値が存在しない場合は例外をスローする。
`OrElse(T)`|`T`|値を返すメソッド。値が存在しない場合は引数で指定した値を返す。
`Map<U>(Func<T,U>)`|`Optional<U>`|値に関数を適用する。値が存在しない時は何もしない。
`IfPresent(Action<T>)`|`void`|値を引数にアクションを呼び出す。値が存在しない時は何もしない。

## いずれか1つ `|`・`Or(...)`

いくつかの選択肢のうちいずれか1つに該当するという場合、
`|`演算子もしくは`Parser<T>.Or(...)`メソッドのオーバーロードを使用します。
`|`は`Or(...)`のエイリアスとして機能します：

```cs
var abcd = Char('a').Repeat() & (Char('b') | Char('c') | Char('d'));
var result0 = abcd.Parse("aaaaab"); // OK.
var result1 = abcd.Parse("aaaaae"); // NG.
```

## BOFとEOF `BeginningOfFile`・`EndOfFile`

`Unclazz.Parsec`のコンビネーターAPIで構築したパーサーは、
入力となるテキストのうち`Reader`の現在の文字位置から条件にマッチする部分まで読み進めて、
そこでそれ以上は読み進めずに処理を終えます。

この通常の動作を変更し必ずデータソースの開始位置（BOF）にマッチするパーサーを構築するには`BeginningOfFile`を使用します。
また必ずデータソースの終了位置（EOF）にマッチするパーサーを構築するには`EndOfFile`を使用します。

```cs
var ab = ((Char('a') | BeginningOfFile) & Char('b')).Repeat() & EndOfFile;
var result0 = ab.Parse("abab"); // OK.
var result1 = ab.Parse("babab"); // OK.
var result2 = ab.Parse("abb"); // NG.
```

## 先読み `Lookahead(...)`

`Lookahead(Parser)`を使用すると肯定先読みと否定先読みを実現できます。
引数で指定した元のパーサーがパース成功する状況でのみ`Lookahead(...)`が返すパーサーもパース成功します。
しかし元のパーサーと異なってこのパーサーは文字位置を前進させません。
もちろんキャプチャされる文字列にもこの先読み部分は反映されません。

したがって、次に示すように`&`演算子もしくは`Then(...)`メソッドや`!`演算子もしくは`Not(...)`と組わせて、
肯定先読みと否定先読みを行うパーサーを構築できます：

```cs
var helloSp = (Keyword("hello") & Lookahead(Char(' '))).Capture();
var result0 = helloSp.Parse("hello "); // OK. result0.Capture == "hello" (!= "hello ")
var result1 = helloSp.Parse("helloX"); // NG.

var helloNoSp = (Keyword("hello") & !Lookahead(Char(' '))).Capture();
var result2 = helloNoSp.Parse("hello "); // NG.
var result3 = helloNoSp.Parse("helloX"); // OK. result3.Capture == "hello" (!= "helloX")
```

## パース結果値の変換 `Map(...)`

`Parser<T>.Map<U>(Func<T,U>)`を使用すると元になるパーサー（レシーバー）の読み取り結果に関数を適用し、
別の型の値に変換するパーサーを構築できます：

```cs
var binary = CharIn("01").Repeat(min: 1).Capture();
var binaryNum = binary.Map(s => Convert.ToInt32(s, 2));

var result0 = binary.Parse("1100"); // result0.Capture == "1100" (string).
var result1 = binaryNum.Parse("1100"); // result0.Capture == 12 (int).
```

元になるパーサーが失敗した場合には関数は呼び出されません。適用する対象の値が存在しないからです。

関数の中で例えば値の変換に失敗して例外がスローされた場合でも、
そのエラーメッセージが`Result<U>.Message`に反映されるだけで、パーサー外部への例外再スローは行われません。
これはパーサーを構成する個々のパーサーからの例外スローを許してしまうと、
パーサーコンビネーターとしての動作に支障をきたす可能性があるからです。
しかしときとして例外をパーサー外部でキャッチしたいケースがあるかもしれません。
この挙動は`Map(...)`の第2引数に`true`をアサインすることで変更可能です。

## パース結果値からのパーサー構築 `FlatMap(...)`

`Map(...)`の例では元になるパーサーのパース結果から別のパース結果を作り出しました。
これをもう一歩進めてみます。
`Parser<T>.FlatMap<T,U>(Func<T,Parser<U>>)`を使用すると元になるパーサーによるパース結果を使用して、
動的に別のパーサーを構築することができます。具体例を見てもらったほうが良いでしょう：

```cs
var lt = Char('<');
var gt = Char('>');
var leftTag = lt & CharIn(!CharClass.Exactly('>')).Repeat(min: 1).Capture() & gt;
Func<string,Parser<string>> rightTag = s => lt & Char('/') & s & gt & Yield(s);
var tag = leftTag.FlatMap(rightTag);

var result0 = tag.Parse("<a></a>"); // OK. result0.Capture == "a".
var result1 = tag.Parse("<a></b>"); // NG.
var result2 = tag.Parse("<abcde></abcde>"); // OK. result2.Capture == "abcde".
```

この例では`leftTag`のパース成功時のみ、パース結果であるタグ名の文字列が`rightTag`に渡され、
その値を使用して動的に構築されたパーサーがパースを試みます。

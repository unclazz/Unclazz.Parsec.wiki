# `Unclazz.Parsec`のWikiにようこそ！

このWikiではパーサーコンビネーター・ライブラリ`Unclazz.Parsec`のコンポーネントやそれらを使ってパーサーを組み立てる方法を説明しています。

次に示すのはこのライブラリの主要コンポーネントとなるクラスもしくは構造体です。
これらはいずれも`Unclazz.Parsec`名前空間に属しています。

![クラス図](images/class-diagram0.png)

クラス|説明
---|---
`Parser<T>`|パーサーを表す抽象クラスです。型パラメータはパース結果の型を表します。
`Parser`|パーサーを表す抽象クラスです。このパーサーはパース成否に関わらず決して値のキャプチャを行いません。`Char(char)`や`KeywordIn(params string[])`など多くのパーサーがこのクラスの派生型です。
`Parsers`|定義済みパーサーの静的ファクトリーメソッドを提供するユーティリティです。`using static`ディレクティブの使用をおすすめします。
`Reader`|入力データを表すクラスです。このクラスが公開する静的ファクトリーメソッドを使い各種データ型からインスタンスを生成します。
`Context`|`Parser.Parse(...)`の引数となるクラスです。`Reader`へのアクセスやログ出力機能などを提供します。
`Result<T>`|`Parser<T>`のパース結果を表す構造体です。`Successful`プロパティでパース成否を、`Capture`でキャプチャ結果を、`Message`でパース失敗の理由を示すメッセージを取得できます。
`Result`|`Parser`のパース結果を表す構造体です。`Successful`プロパティでパース成否を、`Message`でパース失敗の理由を示すメッセージを取得できます。
`Optional<T>`|Java 8 における同名クラスやScalaにおける`Option`と同じ役割を持つ構造体です。`ParseResult<T>.Capture`はこの構造体のインスタンスを返します。
`Seq<T>`|イミュータブルなシーケンスです。`ParseResult<T>.Repeat(...)`が返すパーサーの結果型として登場します。
`CharClass`|文字クラスを表す抽象クラスです。`CharIn(CharClass)`などのファクトリーメソッドの引数として利用します。`CharClass`が公開する静的ファクトリーメソッドを通じて派生クラスのインスタンスを得られます。

ライブラリのユーザ開発者は抽象クラス`Parser<T>`・`Parser`の派生クラスを実装するか、
`Parsers`ユーティリティが提供する静的ファクトリーメソッドを通じて得られる定義済みパーサーを組み合わせてパーサーを実装します。
パーサーの実装方法について詳しくは[パーサーを組み立てる](https://github.com/unclazz/Unclazz.Parsec/wiki/Writing-Parsers)ページを参照してください。

`Parser<T>`・`Parser`が公開するファクトリーメソッドについては[ファクトリーメソッド](https://github.com/unclazz/Unclazz.Parsec/wiki/Factory-Methods)に主要なものの一覧があります。
いくつかのファクトリーの引数として使用する文字クラスについては[文字クラス](https://github.com/unclazz/Unclazz.Parsec/wiki/Character-Classes)のページを参照してください。

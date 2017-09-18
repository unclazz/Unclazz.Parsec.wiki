# ファクトリーメソッド

`Parsers`もしくは`Parser<T>`は次のような一連のファクトリーメソッドをライブラリのユーザーに提供します。

シグネチャ|戻り値|説明
---|---|---
`Char(char)`|`Parser`|特定の1文字にマッチするパーサーを返します。
`CharBetween(char,char)`|`Parser`|特定の範囲の文字にマッチするパーサーを返します。
`CharsWhileIn(CharClass)`|`Parser`|特定の文字クラスに属する文字の並びにマッチするパーサーを返します。
`CharsWhileBetween(char,char)`|`Parser`|特定の範囲の文字の並びにマッチするパーサーを返します。
`For(Func<Reader,Result<T>)`|`Parser<T>`|メソッドもしくはデリゲートにパースを委譲するパーサーを返します。
`Keyword(string)`|`Parser`|特定のキーワードにマッチするパーサーを返します。
`KeywordIn(params string[])`|`Parser`|特定のキーワード（複数）のうちいずれかにマッチするパーサーを返します。
`Lazy<T>(Func<Parser<T>>)`|`Parser<T>`|メソッドもしくはデリゲートが返すパーサーにパースを委譲するパーサーを返します。
`Lookahead(Parser)`|`Parser`|先読みのためのパーサーを返します。パーサーはパース成功しても文字位置を前進させません。
`Not(Parser)`|`Parser`|パーサーの成否を反転したパーサーを返します。`!`演算子はこのメソッドのエイリアスです。
`Yield<T>(T)`|`Parser<T>`|いかなる状況でもパース成功し結果値として指定した値を返すパーサーを返します。

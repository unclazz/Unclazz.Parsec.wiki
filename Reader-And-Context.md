# `Reader`と`Context`

`Reader`と`Context`はいずれも`Parser.Parse(...)`および`Parser<T>.Parse(...)`の引数として指定できるクラスですが、
後者の方が多くの機能を持っています。`Parse(Reader)`の内部では`Context`への変換が行われています。

## `Reader` 

`Reader`は`System.IO.TextReader`の機能強化版です。
Javaにおける`Reader`クラスのように`Mark`と`Reset`の機能を持つほか、
`Capture`によりマークした位置から現在の文字位置までの区間の文字列を取得する機能も持ちます。

同クラスが提供する静的ファクトリーメソッドを使用して、
ファイル、ストリーム、`TextReader`そして文字列の各種データソースからインスタンスを生成できます。
加えて、文字列からの暗黙キャストも可能なようにできています。

## `Context`

`Context`は`Parser`および`Parser<T>`の`Parse(...)`メソッドの引数となるオブジェクトです。
`Context`はこれらのパーサーに対して、入力データソースである`Reader`へのアクセスや、
デバッグのためのログ出力機能、空白文字などの自動スキップ機能を提供します。

`Context`のインスタンスは`Reader.ToContext()`メソッドから得られるほか、
`Reader`からの暗黙キャストによっても得られます。

![クラス図](images/class-diagram2.png)

## パースのロギング

コンビネーターにより組み上げたパーサーのパース過程のデバッグのため、パーサーの呼び出し階層情報のログを任意の出力先に出力することが可能です。ログ出力を有効にするには次のように`Context`インスタンスのコンフィギュレーションを変更します。ログ・アペンダーとして指定できるのは`Action<string>`に合致するデリゲートやメソッドです：

```cs
var reader = Reader.From(...);
var context = reader.ToContext(c => c.SetLogAppender(Console.WriteLine));
var parser = ...;
var result = parser.Parse(context);
```

こうしてコンフィギュレーションを変更したコンテキストを引数にしてパース処理を行うと、パースの都度指定した出力先にログが出力されます。
例えば`Example...`プロジェクトの`Program`クラスのパーサーであれば、次のようなログが出力されます：

```
+ Program (ln=1, col=1, idx=0)
  + Then (ln=1, col=1, idx=0)
    + Map (ln=1, col=1, idx=0)
      + Map (ln=1, col=1, idx=0)
        + Repeat (ln=1, col=1, idx=0)
          + Seq (ln=1, col=1, idx=0)
            + Capture (ln=1, col=1, idx=0)
              + Keyword (ln=1, col=1, idx=0)
              - Keyword (ln=1, col=6, idx=5) Success()
            - Capture (ln=1, col=6, idx=5) Success(hello)
            + CharsWhileIn (ln=1, col=6, idx=5)
            - CharsWhileIn (ln=1, col=6, idx=5) Success()
            + Capture (ln=1, col=6, idx=5)
              + Keyword (ln=1, col=6, idx=5)
              - Keyword (ln=1, col=6, idx=5) Failure(expected 'h'(104) but found EOF at index 0 in "hello")
            - Capture (ln=1, col=6, idx=5) Failure(expected 'h'(104) but found EOF at index 0 in "hello")
          - Seq (ln=1, col=6, idx=5) Success([hello])
        - Repeat (ln=1, col=6, idx=5) Success([hello])
      - Map (ln=1, col=6, idx=5) Success(1)
    - Map (ln=1, col=6, idx=5) Success(hello x 1)
    + Then (ln=1, col=6, idx=5)
      + CharsWhileIn (ln=1, col=6, idx=5)
      - CharsWhileIn (ln=1, col=6, idx=5) Success()
      + EOF (ln=1, col=6, idx=5)
      - EOF (ln=1, col=6, idx=5) Success()
    - Then (ln=1, col=6, idx=5) Success()
  - Then (ln=1, col=6, idx=5) Success(hello x 1)
- Program (ln=1, col=6, idx=5) Success(hello x 1)
```

インデントは呼び出し階層の深さ（高さ）を示し、`+`はそのパーサーのパースが開始したこと、`-`はそのパーサーのパースが終了したことを示します。パーサー名の右側の括弧は当該時点での入力データソースの行数（先頭を1とする）・カラム数（行頭を1とする）・インデックス（ファイルの先頭を0とする）です。
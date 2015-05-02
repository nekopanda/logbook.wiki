## スクリプトによる拡張
航海日誌拡張版1.6.0から外部スクリプトによる拡張が実装されました。同時に艦娘一覧などの一部のテーブルはスクリプトによる実装になりました。航海日誌拡張版はJavaScriptで拡張できます。

### 拡張可能なところ
1. テーブルの項目を増やす
2. テーブルのデザインを変える
3. データ受信時に処理をする

### 基本的な使い方
logbook.jarと同じフォルダにあるscriptフォルダの下にスクリプトを置くと自動的に読み込まれます。スクリプトのファイル名は、どこに対する拡張かによって決まっています。

艦娘一覧テーブルなどは、ほぼすべての表示項目がスクリプトで生成されています。また、テーブル項目の色などのデザインもスクリプトで制御されています。デフォルトで用意されているスクリプトを見ればだいたい分かると思います。

注意点をいくつか
- スクリプトファイルはUTF-8で保存してください。UTF-8でないと`java.nio.charset.MalformedInputException`が発生します。

- 航海日誌拡張版に同梱してあるスクリプトは今後のアップデートで変更される可能性があります。新しく列を追加するような場合は、なるべく新しくjsファイルを作るようにしてください。

- 例外を吐く場合は、`logs/script.log`に例外情報が出力されるのでそれを見てください。JavaScript中で例外が発生した場合はスタックトレースに`<eval>:62`のように行数が表示されます。ちなみに、このファイルは航海日誌拡張版を起動する度に前のログが削除されます。

### スクリプトのファイル名
スクリプトのファイル名は以下のようになります。各スクリプトについては下の方に解説があります。

+ `テーブルプリフィックス_*.js` : テーブルの項目を増やすスクリプト  
例: ship_hoge.js, drop_hage.js, ...
+ `テーブルプリフィックスstyle.js` : テーブルのデザインを変えるスクリプト  
例: shipstyle.js, dropstyle.js, ...
+ `update_*.js` : データ受信時に処理をするスクリプト  
例: update_hoge.js, update_bar.js, ...

`テーブルプリフィックス`は例えば艦娘一覧テーブルだったら`ship`、ドロップ報告書だったら`drop`のようにテーブルごとに決まっています。`*`は任意の文字列です。

|テーブル名|テーブルプリフィックス|
|:----:|:-----:|
|ドロップ報告書|drop|
|艦娘一覧|ship|
|装備一覧|item|
|遠征一覧|mission|
|グループエディタ|shipgroup|
|開発報告書|createitem|
|建造報告書|createship|
|遠征報告書|missionresult|
|任務一覧|quest|
|資材チャート|resource|

## JavaScriptの実行について
航海日誌拡張版はJava8に実装されているJavaScriptエンジンNashornを使って実行します。
JavaScriptからJavaへのアクセス方法は、[The Nashorn Java API](http://docs.oracle.com/javase/8/docs/technotes/guides/scripting/nashorn/api.html)によくまとまっています。（日本語は知らん）

## テーブルの項目を増やす
スクリプトでテーブルのカラムを増やすことができます。

現在対応しているテーブルと、スクリプトが実装すべきインターフェースは以下の通り

|テーブル|スクリプトが実装すべきインターフェース|
|:----:|:----:|
|ドロップ報告書|[logbook.scripting.BattleLogListener](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/scripting/BattleLogListener.html)|
|艦娘一覧|[logbook.scripting.ShipItemListener](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/scripting/ShipItemListener.html)|
|装備一覧|[logbook.scripting.ItemInfoListener](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/scripting/ItemInfoListener.html)|
|遠征一覧|[logbook.scripting.MissionListener](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/scripting/MissionListener.html)|
|任務一覧|[logbook.scripting.QuestListener](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/scripting/QuestListener.html)|

### 例: 艦娘一覧への「改造可能」列の追加

航海日誌拡張版に付属のスクリプト [ship_remodel.js](https://github.com/nekopanda/logbook/blob/develop/script/ship_remodel.js) を例に説明します。このスクリプトは艦娘が改造可能かどうかの列を艦娘一覧テーブルに追加します。以下、このスクリプトの全文です。コメントは説明のために追加しました。

    load("script/utils.js");
    function header() {
         return [ "改造可能" ];
    }
    function begin(specdiff) { }
    function body(ship) {
        var afterlv = ship.shipInfo.afterlv; // ※1
        var canRemodel = (afterlv > 0) && (ship.lv >= afterlv);
        return toComparable([ canRemodel ? "可能" : null ]);
    }
    function end() { }

JavaのインターフェースをJavaScriptで実装するにはそのインターフェースの全てのメソッドをグローバルスコープの関数として定義します。`ShipItemListener`インターフェースには4つのメソッド(`header()`,`begin()`,`body()`,`end()`)があるので、スクリプトにはこの全てのメソッドを定義する必要があります。ただし、本当に重要なのはテーブルの列ヘッダーを返す`header()`と、各レコードに対する表示内容を返す`body()`の２つで、`begin()`,`end()`は特にやることがなければ空でOKです。

`header()`は、追加する列のヘッダーを配列で返します。`body()`は[`ShipDto`](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/ShipDto.html)を引数に取り、その艦娘が改造可能かを計算して、返しています。

渡されたオブジェクトからのデータの取り出し方法は、大きく以下の２つの方法があります。

1. 航海日誌がJSONから取得済みのデータをオブジェクト（ここでは`ShipDto`など）から取り出す
2. JSONを取り出して自分で見に行く

上記例は1の方法で取得しています。どんなデータが取り出せるかなどは[Javadoc](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc)を参照してください。

上記例では使っていませんが、航海日誌が取得していないデータなどはJSONから取り出す必要があります。`ship.getJson()`でJSONに直接触れます。艦これのJSONの仕様は[Andanteさんのドキュメント](https://github.com/andanteyk/ElectronicObserver/blob/master/ElectronicObserver/Other/Information/apilist.txt)を参照してください。`ship.getJson()`で取得できるJSONは、`api_port/port`の`api_ship`です。

※1の行で、`ship.shipInfo.afterlv`とありますが、これは`ship.getShipInfo().getAfterlv()`と同じです（NashornのJava APIにより短縮形が書けるようになっています。）。同じように、JSONにアクセスするときは`json.getJsonObject("hoge")`などとする必要はなく、`json.hoge`で直接アクセスできます。

- 注意点1: 
`body()`の戻り値は`Comparable[]`です。上のスクリプトでは`toComparable()`（[script/utils.js](https://github.com/nekopanda/logbook/blob/develop/script/utils.js)で定義されています）でJavaScriptの配列からJavaの配列に変換していますが、実はJavaScriptの配列をそのまま返しても動きます。ただし、現在のNashornエンジンだとJavaScriptの配列をそのまま返すと型変換によりかなり遅くなることが分かっています。`toComparable()`を使ってJavaの配列に変換してから返すようにしてください。

- 注意点2: 
JavaScriptによる実装はJavaに比べてかなり遅いです。特にJavaScriptの配列とJavaの配列の相互変換(`Java.to()`など)はかなり遅いようです。遅いコードを走らせてしまうと、GUIがもっさりするようになったり、戦闘履歴のロードが終わらなくなってしまうので（マジで！）、気をつけてください。

### 例: ドロップ報告書への対空カットインの追加
ドロップ報告書に対空カットインを追加するサンプルが [templates\samples\drop_taiku_cutin.js](https://github.com/nekopanda/logbook/blob/develop/script/drop_taiku_cutin.js) にあります。

### [GlobalContext](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/data/context/GlobalContext.html)
ユーザのゲーム情報のほとんどは`GlobalContext`から取得できます。引数で渡されたデータだけでなく、`GlobalContext`からもデータを取得して表示することができます。

### スクリプトの反映タイミング
スクリプトは航海日誌動作中に動的に読み込まれるので、スクリプトを変更した場合、次にテーブルの再読み込みが走った時に反映されます。ただし、起動中のヘッダーの変更には対応していないため、航海日誌が起動後最初に読み込んだヘッダーは、航海日誌が再起動するまで変更できません。

また、ドロップ報告書だけは、戦闘履歴のデータ量が多いため起動時のデータベースロード時にスクリプトが実行されます。動作中にスクリプトの変更を反映したい場合は、ドロップ報告書の`操作`→`データベースを再読み込み`でデータベースをロードしなおしてください。

### スクリプトの実行順
テーブル列の初期位置はスクリプトの実行順で決まります。スクリプトの実行順はスクリプトの名前順になります。例えば、`ship_a.js`, `ship_b.js`, `ship_c.js`があった場合、`ship_a.js`→`ship_b.js`→`ship_c.js`の順に実行されます。航海日誌拡張版付属の艦娘一覧テーブル用スクリプトは以下のようになっています。

|実行順|スクリプト名|内容|
|:---:|:---:|:---:|
|1|ship__1basic.js|ソート順やレベルなどの基本項目|
|2|ship__2slot.js|装備や搭載数|
|3|ship__3status.js|能力値|
|4|ship_power.js|夜戦火力など|
|5|ship_remodel.js|改造可能か|

上の3つはアンダーバー(_)を２つ重ねていますが、これは追加したスクリプトの項目が基本項目に割り込まないようにするためです。

### 列情報の保存
航海日誌拡張版はテーブルの列幅や列の順番などを記憶しています。このとき、列ヘッダーをキーとして使っています。なので、同じヘッダーの列が複数あると正しく記憶できません。これを回避するために、明示的にその列のキーを指定することができます。例えば、`ship__1basic.js`の`header()`にある`"燃料#現在の燃料"`は、表示されるヘッダーは`"燃料"`ですが、列情報を保存するためのキーは`"現在の燃料"`です。このようにヘッダーを`"表示名#キー"`とすることでキーを明示的に指定できます。重複のありそうな列はキーを明示的に指定してください。

## テーブルのデザインを変える
[`TableItemCreator`](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/gui/logic/TableItemCreator.html)をスクリプトで実装することで、テーブルのデザインを変えることができます。書き方は[`script\shipstyle.js`](https://github.com/nekopanda/logbook/blob/develop/script/shipstyle.js)を参照してください。`create()`でテーブルの１行分に相当する[`TableItem`](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fswt%2Fwidgets%2FTableItem.html)を作って返します。`data`で渡されるのは１行分の表示内容(Comparable[])ですが、`data[0].get()`でその行に対応するデータオブジェクトを取得できることがあります。

対応するテーブルと取得可能なデータオブジェクトについては以下の通り

|テーブル名|data[0].get()で取得できるデータ|
|:----:|:-----:|
|ドロップ報告書|[BattleResultDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/BattleResultDto.html)|
|艦娘一覧|[ShipDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/ShipDto.html)|
|装備一覧|[ItemInfo](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/gui/logic/ItemInfo.html)|
|遠征一覧|[MissionDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/internal/MasterData.MissionDto.html)|
|任務一覧|[QuestDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/QuestDto.html)|
|建造報告書|[GetShipDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/GetShipDto.html)|
|開発報告書|[CreateItemDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/CreateItemDto.html)|
|遠征報告書|[MissionResultDto](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/dto/MissionResultDto.html)|

## データ受信時に処理をする
航海日誌本家に実装されている機能です。使い方は[本家のマニュアル](https://kancolle.sanaechan.net/userscript.html)を参照してください。ただし、以下の様な違いがあります。

- スクリプトの指定方法が本家だと設定画面からファイルを直接指定できますが、拡張版は上記のように規則に沿ったファイル名でスクリプト置くという方式を取っていて、本家の方法はサポートしていません。
- 拡張版が対応しているのはJavaScriptのみです。

### テーブルとの連携方法
[ScriptData](http://nekopandanet.sakura.ne.jp/logbook/javadoc/doc/logbook/scripting/ScriptData.html)クラスにkey-value形式でデータを保持できます。

データ受信時に`ScriptData.setData()`でデータを入れると、テーブルスクリプトから`ScriptData.getData()`で入れたデータを取得して表示というようなことが可能です。ただし、航海日誌拡張版が想定していないデータからの更新だと自動更新が反応しないので、テーブルが更新されません。テーブルの更新を発動させるには、`ApplicationMain.main.get*`で対象のテーブルを取得して、`update()`メソッドを呼び出してください。

    // 任務一覧を更新させる
    ApplicationMain = Java.type("logbook.gui.ApplicationMain");
    ApplicationMain.main.getQuestTable().update();

## 同梱スクリプトのアップデート抑制
(ver1.8.1から)

スクリプトは`script`フォルダから読み込まれますが、航海日誌拡張版起動時に`templates/script`フォルダから更新のあったスクリプトをコピーして上書きします。同梱スクリプトを独自に変更したなどでこのアップデートを抑制したい場合は、`script/ignore_update.txt`にアップデートしないスクリプトの名前を書いてください。このファイルは航海日誌を一度でも起動すると空ファイルが作られます。

例) `ignore_update.txt`

    ship_remodel.js
    quest__basic.js

正しく読み込まれれば航海日誌を起動すると`logs/script.log`に以下のようにログ出力されます。

    XXX INFO script [XXX] 除外されているためアップデートされません: XXX\quest__basic.js
    XXX INFO script [XXX] 除外されているためアップデートされません: XXX\ship_remodel.js
    (一部長いのでXXXで省略)

※ver1.8.0以前の航海日誌拡張版を起動すると`ignore_update.txt`が無視されて上書きされるので注意
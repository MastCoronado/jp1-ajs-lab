# コマンド記録

対象版と公式リファレンスを照合後、1操作ごとに記入する。未検証の出力は実測として扱わない。

|目的|版・OS・実行ホスト・端末|権限|コマンドと各引数の意味|正常時の期待値|異常時の確認点|実測・判定|公式出典|
|---|---|---|---|---|---|---|---|
|実行エージェント情報の参照|JP1/AJS3 V13・Windows Server・SV01（Manager）・コマンドプロンプト|JP1_JPQ_Userなど、またはAdministrators| `ajsagtshow -a APP_AGENT01` の `-a` で実行エージェント名を指定|指定した実行エージェントの情報が表示される|実行場所、コマンドの綴り、登録名、権限を確認|机上のみ・未実測|[日立 コマンドリファレンス](https://itpfdoc.hitachi.co.jp/manuals/3021/30213L4910/H03L4910.PDF#page=64)・[使用例](https://itpfdoc.hitachi.co.jp/manuals/3021/30213L4510/H03L4510.PDF#page=158)|
|サービス状態の参照|Windows Server・SV03（演習）・Win + R|サービスの参照権限| `services.msc`（引数なし）|サービス一覧が開く。JP1/AJS3の［状態］を読む|接続先、製品の導入有無、参照権限を確認|机上のみ・未実測|[Microsoft MMC](https://learn.microsoft.com/ja-jp/windows-server/administration/windows-commands/mmc)・[日立 運用ガイド](https://itpfdoc.hitachi.co.jp/manuals/3021/30213L4610/H03L4610.PDF#page=131)|

MMCはWindowsの管理用アプリケーションで、`.msc` は管理コンソールファイルの拡張子。サービス管理用のファイルが `services.msc`。［スタートアップの種類］が「自動」でも、現在実行中かどうかは［状態］で確認する。

## STEP 2-2 の振り返り

SV04を調べる演習で、SV03の登録名を選んでしまった。実行前に対象ホストと登録名を対応表の同じ行で照合する。

再開用の例では、SV02の登録名は APP_AGENT01。登録情報はSV01で `ajsagtshow -a APP_AGENT01` を使い、Windowsサービスの稼働状態はSV02で `services.msc` を開いて確認する。

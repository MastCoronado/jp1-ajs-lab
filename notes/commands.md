# コマンド記録

対象版と公式リファレンスを照合後、1操作ごとに記入する。未検証の出力は実測として扱わない。

|目的|版・OS・実行ホスト・端末|権限|コマンドと各引数の意味|正常時の期待値|異常時の確認点|実測・判定|公式出典|
|---|---|---|---|---|---|---|---|
|サービス状態の参照|Windows Server・SV03（演習）・Win + R|サービスの参照権限| `services.msc`（引数なし）|サービス一覧が開く。JP1/AJS3の［状態］を読む|接続先、製品の導入有無、参照権限を確認|机上のみ・未実測|[Microsoft MMC](https://learn.microsoft.com/ja-jp/windows-server/administration/windows-commands/mmc)・[日立 運用ガイド](https://itpfdoc.hitachi.co.jp/manuals/3021/30213L4610/H03L4610.PDF#page=131)|

MMCはWindowsの管理用アプリケーションで、`.msc` は管理コンソールファイルの拡張子。サービス管理用のファイルが `services.msc`。［スタートアップの種類］が「自動」でも、現在実行中かどうかは［状態］で確認する。

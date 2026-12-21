# 自宅検証環境の判断

## 評価条件

[日立の評価版案内](https://www.hitachi.co.jp/Prod/comp/soft1/jp1/evaluate/jp1/index.html)と[提供一覧](https://www.hitachi.co.jp/Prod/comp/soft1/jp1/evaluate/jp1/pdf/13_version.pdf)でManager、Agent、Viewの13-50を確認。技術サポートなし。

[申込時の使用条件](https://www.open-middle.com/trial/download/download?productID=jp1v13)では評価目的限定、導入から90日、終了後に削除。第三者への提供は禁止。[FAQ](https://www.hitachi.co.jp/Prod/comp/soft1/jp1/evaluate/jp1/pdf/faq.pdf)では複数装置・パーティションへの導入可。期限は導入単位で記録する。

個人申込、自己学習目的の適合性、無償提供は公開範囲で未確定。申込・同意は未実施。確認文案「所属企業を介さず個人で、自宅PCの2台のVMを使ってAJS3の運用機能を学習・評価したいです。個人メールで申込可能ですか。評価目的に該当しますか。利用料はかかりますか。」

## 構成候補（未構築）

Windows 11 Home、メモリ32GB、Cドライブ空き約413GiB。ファームウェア仮想化有効、ハイパーバイザー検出あり。CIMのSLAT表示はFalse。これだけでVM起動可否は確定しない。[Microsoftの要件](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/Install-Hyper-V)からHomeでHyper-Vの役割は選択しない。

VirtualBox候補。外部に公開しないVM間ネットワークで次の配分を試す。数値は仮割当で製品要件ではない。

|仮名|Windows Server 2022候補の役割|CPU・RAM・仮想ディスク|
|---|---|---|
|VM01|JP1/Base、Manager、View候補|2 vCPU・8GB・80GB|
|VM02|JP1/Base、Agent|2 vCPU・4GB・60GB|

[日立の仮想化条件](https://www.hitachi.co.jp/Prod/comp/soft1/jp1/product/jp1/environment/vplatform/v13/index.html)は実機との互換性と対応ゲストOSを要求。VirtualBox個別の動作保証は未確認。[OS対応表](https://www.hitachi.co.jp/Prod/comp/soft1/jp1/product/jp1/environment/platform/v13/index.html)と[マニュアル前書き](https://itpfdoc.hitachi.co.jp/manuals/3021/30213L4100/H03L4100.PDF#page=2)を参照。

導入前に各製品の13-50媒体・リリースノート、Baseの適合版、必要容量、ゲストOSのライセンスと期限を確認。まず空の検証VMで起動可否を確認し、2台の相互名前解決を確かめてからJP1を導入する。

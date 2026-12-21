# Supreme Commander 日本語化パッチ 2.1

[紹介・実機画像](https://zarame0141.github.io/Supreme-Commander-JP/) ｜ [日本語化パッチをダウンロード（ZIP）](https://github.com/zarame0141/Supreme-Commander-JP/releases/download/v2.1/SupremeCommander-JP.zip)

[Supreme Commander](https://store.steampowered.com/app/9350/Supreme_Commander/) のSteam英語版用に作成した非公式パッチです。メニュー、作戦目標、会話字幕、ユニット説明など5,665項目を日本語化します。動作確認はApp 9350、Build 8233183。Forged AllianceとSupreme Commander 2は対象外です。

## 導入と解除

1. ゲームを終了し、Steamの言語設定を英語にします。
2. 上の **日本語化パッチをダウンロード** から `SupremeCommander-JP.zip` を入手し、展開します。GitHubの「Source code」にはパッチが含まれません。
3. Steamのライブラリでゲームを右クリックし、「管理」→「ローカルファイルを閲覧」を選びます。
4. `bin` がある階層に、展開した `gamedata` と `fonts` をコピーして通常起動します。旧版を導入済みなら下記2ファイルを先に退避してください。

解除はゲームを終了し、次の2ファイルだけを削除します。元のフォルダや `loc_US.scd` は残してください。

- `gamedata/zz_SCJP.scd`
- `fonts/SCJP-BIZUDPGothic.ttf`

## 第2.1版の変更点と確認範囲

- 通信映像がすぐ終了する環境でも日本語字幕を6〜22秒表示します。直近2件まで保持し、新しい通信が続くと古い字幕から消えます。
- 作戦説明の文字送りを調整し、UEF第1作戦の会話や建設目標、時刻表示など15項目を修正しました。
- 1024×768のウィンドウでUEF第1作戦の冒頭を確認。マス抽出機を1基建設し、進捗表示まで確認しました。

PLaMo 3 Translate 2Bによる機械翻訳を校正しています。誤訳や表示の乱れが残る可能性があります。音声、画像内の文字、使用許諾本文などは原文のままです。全編、他のMODとの併用、オンライン対戦は未検証です。シングルプレイ向けです。

フォントはBIZ UDPGothic Regular（The BIZ UDGothic Project Authors、SIL OFL 1.1）です。ライセンスはZIPに同梱しています。ゲーム本体は含みません。ゲームと画面の権利は各権利者に帰属します。[使用許諾契約](https://store.steampowered.com/eula/eula_9350)をご確認ください。

SHA-256（ZIP） `f71189ad5d266035852b2d135fbe0e8b01741a38168f85a3771a20e9bb327029`

## スクリーンショット

![UEF第1作戦で表示される日本語の通信字幕](radio.png)

![作戦目標とマス抽出機の建設進捗](objectives.png)

[不具合報告](https://github.com/zarame0141/Supreme-Commander-JP/issues)には、発生した場面、画面解像度、表示された文を添えてください。

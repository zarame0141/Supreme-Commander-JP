# Supreme Commander 日本語化パッチ 2.2

[紹介・実機画像](https://zarame0141.github.io/Supreme-Commander-JP/) ｜ [日本語化パッチをダウンロード（ZIP）](https://github.com/zarame0141/Supreme-Commander-JP/releases/download/v2.2/SupremeCommander-JP.zip)

[Supreme Commander](https://store.steampowered.com/app/9350/Supreme_Commander/) のSteam英語版用に作成した非公式パッチです。メニュー、作戦目標、会話字幕、ユニット説明など5,665項目を日本語化します。動作確認はApp 9350、Build 8233183。Forged AllianceとSupreme Commander 2は対象外です。

## 導入と解除

1. ゲームを終了し、Steamの言語設定を英語にします。
2. 上の **日本語化パッチをダウンロード** から `SupremeCommander-JP.zip` を入手し、展開します。GitHubの「Source code」にはパッチが含まれません。
3. Steamのライブラリでゲームを右クリックし、「管理」→「ローカルファイルを閲覧」を選びます。
4. `bin` がある階層に、展開した `gamedata` と `fonts` をコピーして通常起動します。旧版を導入済みなら下記2ファイルを先に退避してください。

解除はゲームを終了し、次の2ファイルだけを削除します。元のフォルダや `loc_US.scd` は残してください。

- `gamedata/zz_SCJP.scd`
- `fonts/SCJP-BIZUDPGothic.ttf`

## 第2.2版の変更点と確認範囲

- イオン「ジョスト作戦」とサイバラン「解放作戦」の冒頭を中心に、作戦名、台詞、建設目標など29項目を校正しました。
- リザとドスティアの口調を整え、発電機やマス抽出機の建設指示をUEFと統一しました。第2.1版からの変更は訳文と説明書だけです。
- 1024×768のウィンドウで3陣営の第1作戦の冒頭を確認しました。UEFは第2.1版、イオンとサイバランは第2.2版で確認しています。

PLaMo 3 Translate 2Bによる機械翻訳を校正しています。誤訳や表示の乱れが残る可能性があります。音声、画像内の文字、使用許諾本文などは原文のままです。全編、他のMODとの併用、オンライン対戦は未検証です。シングルプレイ向けです。

フォントはBIZ UDPGothic Regular（The BIZ UDGothic Project Authors、SIL OFL 1.1）です。ライセンスはZIPに同梱しています。ゲーム本体は含みません。ゲームと画面の権利は各権利者に帰属します。[使用許諾契約](https://store.steampowered.com/eula/eula_9350)をご確認ください。

SHA-256（ZIP） `3e954327f7bdaa933fa6e6391154758e0f8fb91d8857690a7ce23ede283b033a`

## スクリーンショット

![UEF第1作戦で表示される日本語の通信字幕](radio.png)

![イオン第1作戦でのリザの通信](aeon.png)

![サイバラン第1作戦でのドスティアの通信](cybran.png)

![作戦目標とマス抽出機の建設進捗](objectives.png)

[不具合報告](https://github.com/zarame0141/Supreme-Commander-JP/issues)には、発生した場面、画面解像度、表示された文を添えてください。

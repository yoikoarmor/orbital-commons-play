# Orbital Commons 2.0

小さな港から始めて、18の天体を船で結ぶ宇宙の街づくりゲームです。氷を水に変え、畑を広げ、住民の食卓を支えましょう。資材の足りない星では、自分の船で運ぶか、ライバルと貿易するかを選べます。

[![Windows 64ビット版をダウンロード（EXE、約78 MB）](.github/download-ja.svg)](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.0.0/OrbitalCommons.exe)

[はじめ方](#はじめ方) ・ [遊び方](PLAY.md) ・ [リリースとZIP](https://github.com/yoikoarmor/orbital-commons-play/releases/tag/v2.0.0) ・ [English](#english)

## はじめ方

1. 上の **Windows版をダウンロード** を押します。
2. ダウンロードした **`OrbitalCommons.exe` をダブルクリック** します。初回は本体を自動で展開して起動します。次からも同じEXEを開いてください。
3. 「サンドボックス」か「クリエイティブ」を選択し、「おすすめに配置」で最初の開拓宇宙港を建てます。港から道路を引き、倉庫と太陽光発電所をつなぎましょう。

Windows x64と.NET Framework 4.8以降が必要です。ゲームはオフラインで動作します。Unityのインストール、AIへの接続、プレイ用アカウントは不要です。未署名の実行ファイルなので、Windowsが発行元の確認を表示する場合があります。[SHA-256](SHA256SUMS.txt) で配布ファイルを照合できます。

リポジトリをクローンした方は、フォルダー直下の `OrbitalCommons.exe` から起動できます。音を出さずに始めるには同じ場所の `StartMuted.cmd` を開いてください。単独のEXEでは起動オプションに `-ocMute` を指定できます。[ZIP版](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.0.0/OrbitalCommons-Win64-2.0.0.zip) は「すべて展開」を選び、中の `OrbitalCommons_V2_0` フォルダーから起動してください。

![セレナの商業地区と畑。発展都市デモのゲーム画面](.github/selena.png)

## 動画の街で遊ぶ

- **氷の衛星カロン**　タイトルの「開拓条件」でシード `41813` を指定します。開拓者240人と14,400 Crから始まります。住宅に人が増えなければ「人口・昇格」で道路や電力の不足を確認できます。
- **3都市の航路**　「セーブを読み込む」→「発展都市」→「評議員の暮らす3都市」。人口9,880人の街と6本の航路が動きます。「創作設定」で無料建設をオフにすると、貨物船の購入と建造の費用を比較できます。
- **港の防衛**　「セーブを読み込む」から戦闘のデモを選び、時間を進めます。自分の艦を選んで友好船をダブルクリックすると護衛します。他社の船や港を攻撃する前に、外交画面で宣戦布告してください。

右ドラッグで移動、ホイールでズーム、Mで星系表示、Spaceで一時停止、Bで道路、Xで撤去、F1でガイドを開きます。日英の表示と音量は設定から変更できます。1.0とセーブの場所は分かれています。

[利用条件](LICENSE.md) ・ [素材の表記](NOTICE.txt) ・ [第三者ライセンス](Licenses)

## English

Settle a small moon, grow food, ship resources between 18 worlds and negotiate with three competing colonies.

[![Download the Windows x64 game, EXE, about 78 MB](.github/download-en.svg)](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.0.0/OrbitalCommons.exe)

1. Download the Windows executable above and double-click **`OrbitalCommons.exe`**. On first launch, it unpacks the bundled runtime and starts the game. Open the same file next time.
2. Choose English on the title screen or in Settings. Start Sandbox or Creative and use the recommended landing spot. Connect a warehouse and solar power to the spaceport by road.
3. Try seed `41813` to start on Charon. Choose Load Game for the three-city economy and combat examples. Right-drag to pan, scroll to zoom, M for space, F1 for help. See the [play guide](PLAY.md) for the first supply chains.

Windows x64 and .NET Framework 4.8 or later are required. The unsigned build runs offline. No Unity installation or AI account is needed. The repository clone includes the same launcher and `StartMuted.cmd` for a silent session. For the [portable ZIP](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.0.0/OrbitalCommons-Win64-2.0.0.zip), extract everything and run the executable inside `OrbitalCommons_V2_0`.

[Checksums](SHA256SUMS.txt) · [Terms](LICENSE.md) · [Attribution](NOTICE.txt) · [Third-party licenses](Licenses)

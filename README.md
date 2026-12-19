# Orbital Commons 2.1

氷の採掘所から最初の一杯の水を作り、やがて18の天体を貨物船で結ぶ、宇宙の街づくりゲームです。土地を畑に使うか、工場を増やして食料を輸入するか。3つのライバル勢力と取引しながら、自分の都市を育てましょう。

[![Windows 64ビット版をダウンロード（EXE、約78 MB）](.github/download-ja.svg)](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.1.0/OrbitalCommons.exe)

[はじめ方](#はじめ方) ・ [遊び方](PLAY.md) ・ [最新版のZIPと更新内容](https://github.com/yoikoarmor/orbital-commons-play/releases/tag/v2.1.0) ・ [English](#english)

## はじめ方

1. 上の **Windows版をダウンロード** を押し、**`OrbitalCommons.exe` をダブルクリック** します。初回は自動で本体を展開して起動します。次からも同じEXEを開いてください。GitHubからクローンした場合は、フォルダー直下の同名のEXEをそのまま開けます。
2. 「サンドボックス」か「クリエイティブ」を選び、「おすすめに配置」で開拓宇宙港を降ろします。更地から始まります。動画と同じ氷の衛星カロンで遊ぶには、開拓条件でシード `41813` を指定します。
3. 港から道路を引いて倉庫と太陽光発電所につなぎ、氷床を選んで採氷所を建てましょう。水処理所で作った水を、酸素と食料の生産に使います。迷ったら **F1** でガイドを開けます。

**V2.1は新しい街から始めてください。** 旧版とはセーブの保存先が異なります。セーブやデモは同梱していません。動画で使用した [V2.0](https://github.com/yoikoarmor/orbital-commons-play/releases/tag/v2.0.0) も残しています。

![セレナの住宅街、農地と開拓宇宙港。V2.0のゲーム画面](.github/selena.png)

## V2.1の変更点

- **港も街も移転できます。** 自分で開いた拠点の開拓宇宙港を選び「港を移転」を押します。Rで併設ドックごと回転し、左クリックで確定します。住民・在庫・航路を保持します。道路は元の場所に残るので、新しい港から道路14マス以内に稼働倉庫をつなぎ直してください。
- **住居は20人から。** 昇格ごとに定員が10人増え、最大50人です。ドームはその2倍です。住居自体に働き手は要りません。
- **上位鉱石には産地があります。** 共通の7資源に加え、チタン鉱・タングステン鉱・白金鉱のいずれかが各天体に1鉱床。原油は別枠で、7天体に拡張後1か所ずつ現れます。
- **ライバルは母港を失っても残った港で生活物資を確保します。** 独立港がすべて失われると新規交渉と出撃が止まります。出航済みの開拓便には再起の機会が残ります。

右ドラッグで移動、ホイールでズーム、Mで星系、Spaceで一時停止、Bで道路、Xで撤去、F5で保存、F9で読込。設定から言語と音量を変更できます。

## 動作環境と別の起動方法

Windows x64と.NET Framework 4.8以降が必要です。ゲームはオフラインで動作し、UnityのインストールやAIサービスへの接続は不要です。未署名のため、Windowsが発行元の確認を表示する場合があります。[SHA-256](SHA256SUMS.txt) で配布ファイルを照合できます。

- [ZIP版](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.1.0/OrbitalCommons-Win64-2.1.0.zip) は全体を展開し、`OrbitalCommons_V2_1` フォルダー内の `OrbitalCommons.exe` を開きます。
- 消音で始める場合、クローンとZIPでは `StartMuted.cmd` を、単独EXEでは起動オプション `-ocMute` を使用できます。

[利用条件](LICENSE.md) ・ [素材の表記](NOTICE.txt) ・ [第三者ライセンス](Licenses)

## English

Start with a single spaceport, grow a city and connect 18 worlds with scheduled freighters. Decide which goods to produce, which to import and how to deal with three rival settlements.

[![Download the Windows x64 game, EXE, about 78 MB](.github/download-en.svg)](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.1.0/OrbitalCommons.exe)

1. Download and double-click **`OrbitalCommons.exe`**. It unpacks the game on first use. If you cloned this repository, open the same executable in its root folder.
2. Choose English on the title screen or in Settings. Start Sandbox or Creative and land at the recommended spot. Try seed `41813` to start on Charon.
3. Connect the spaceport to a warehouse and solar power by road. Click ice to place a mine. Use the water to produce oxygen and food. Press F1 for help, drag with the right mouse button to pan and use M for the system view. See the [play guide](PLAY.md#english).

**Start a new settlement in 2.1.** This version uses separate save slots and includes no personal saves or demos. The [2.0 release used in the video](https://github.com/yoikoarmor/orbital-commons-play/releases/tag/v2.0.0) remains available.

In 2.1 you can relocate buildings and move your own ports with attached repair docks. Reconnect roads and keep a staffed warehouse within 14 road tiles of the port. Homes hold 20 to 50 people and need no staff. Every world has one rare ore deposit. Seven have an additional oil field after expansion. Rivals can recover through surviving ports after losing their capital.

Windows x64 and .NET Framework 4.8 or later are required. This unsigned game runs offline without a Unity installation or an AI service. For the [portable ZIP](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.1.0/OrbitalCommons-Win64-2.1.0.zip), extract everything and open the executable in `OrbitalCommons_V2_1`. Use `StartMuted.cmd` in the ZIP or clone, or pass `-ocMute` to the standalone EXE for a silent start.

[Checksums](SHA256SUMS.txt) · [Terms](LICENSE.md) · [Attribution](NOTICE.txt) · [Third-party licenses](Licenses)

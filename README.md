# Orbital Commons

**ひとつの港から、星々を結ぶ。**　宇宙開発・都市運営・惑星間物流シミュレーション

氷を掘って水を作り、畑を広げて、最初の住民の食卓を支えましょう。街が大きくなると、一つの星では手に入らない鉱石が必要になります。別の星に港を建てるか、ライバルと取引するか。どこで何を作り、どの船で運ぶかを決めるのはあなたです。

[![Windows版をダウンロード　64ビット・EXE・約78 MB](.github/download-ja.svg)](https://github.com/yoikoarmor/orbital-commons-play/releases/latest/download/OrbitalCommons.exe)

**[単体EXEをダウンロード](https://github.com/yoikoarmor/orbital-commons-play/releases/latest/download/OrbitalCommons.exe)** してダブルクリックすれば遊べます。初回にゲーム本体を自動で展開します。

Windows 64ビット ・ 日本語 / English ・ 1人用 ・ オフライン ・ V2.1.0

[紹介動画](#紹介動画)　/　[はじめ方](#はじめ方)　/　[遊び方と生産手順](PLAY.md)　/　[更新内容・ZIP版](https://github.com/yoikoarmor/orbital-commons-play/releases/latest)　/　[English](#english)

## 紹介動画

| [▶ Astra6.3達でゲー厶を作る](https://youtu.be/PcQEuAFy1Vk) | 見たい場面から再生 |
|:---|:---|
| [![ずんだもんと遊ぶ Orbital Commons。画像を押すとYouTubeで再生します](https://i.ytimg.com/vi/PcQEuAFy1Vk/mqdefault.jpg)](https://youtu.be/PcQEuAFy1Vk) | [00:20　90秒の紹介PV](https://youtu.be/PcQEuAFy1Vk?t=20)<br>[01:50　氷の衛星で最初の街づくり](https://youtu.be/PcQEuAFy1Vk?t=110)<br>[03:56　合金を運ぶ定期航路](https://youtu.be/PcQEuAFy1Vk?t=236)<br>[04:51　宣戦布告と港の攻防](https://youtu.be/PcQEuAFy1Vk?t=291)<br>[05:45　作って遊んでみた感想](https://youtu.be/PcQEuAFy1Vk?t=345) |

ずんだもんの実況で、最初の港から惑星間輸送、艦隊戦までを紹介します。動画は **V2.0** で収録した6分30秒です。配布中の **V2.1** では、住居の定員や鉱床の分布が変わり、港の移転もできるようになりました。

## はじめ方

1. **ゲームを起動**　上のボタンで `OrbitalCommons.exe` を1つだけ保存して開きます。次回も同じEXEから起動できます。リポジトリをクローンした場合もフォルダー直下のEXEを開くだけです。
2. **遊び方を選ぶ**　資金をやりくりして開拓するなら「サンドボックス」、街の配置を自由に試すなら「クリエイティブ」。どちらも更地から始まります。
3. **最初の港を建てる**　「おすすめに配置」を選び、開拓宇宙港から道路を延ばして倉庫と太陽光発電所をつなぎます。港の場所はあとから変えられます。
4. **食事を届ける**　氷床を選んで採氷所を置き、水処理所で水に変えましょう。水耕温室から畑を広げ、葉菜を開拓食工房で加工します。施設で作った物資は、倉庫に届いて初めて街で使えます。

> **入居しない家があったら**　「人口・昇格」を開き、港からその家まで道がつながっているか、電力・水・酸素・開拓食が足りているかを確認しましょう。困ったときは **F1** でゲーム内ガイドを開けます。

## どんな街を作る？

![セレナの住宅街と農場。中央の倉庫から道路が工場と宇宙港へ続く。V2.0のゲーム画面](.github/selena.png)

| [![18の天体を見渡せる星系画面](.github/system.jpg)](.github/system.jpg) | [![ライバルと貿易協定を交渉する画面](.github/diplomacy.jpg)](.github/diplomacy.jpg) |
|---|---|
| **どの星へ進む？**　天体は18。作物と鉱床を比べ、定期航路の往路と復路にそれぞれ積む品物を決めます。 | **貿易か、地元での生産か。**　3人の指導者と交渉して、余剰を売り、不足を補えます。戦時は護衛艦と地上砲台が港と輸送船を守ります。 |
| [![開拓宇宙港とドックの移転先を選ぶ画面](.github/relocation.jpg)](.github/relocation.jpg) | [![サンドボックスかクリエイティブを選べるタイトル画面](.github/home.jpg)](.github/home.jpg) |
| **街を造り直す。**　港を選んで「港を移転」を押せば、修理ドックごと動かせます。道路をつなぎ直し、港から道路距離14マス以内に稼働倉庫を確保しましょう。 | **同じ星でも違う街に。**　「開拓条件」でシード `41813` を指定すると、氷の衛星カロンで始められます。 |

### V2.0を遊んだ方へ

**V2.1は新しい街から始めてください。** V2.0とは保存先が分かれています。V2.1に個人用セーブやデモは付属しません。紹介動画の撮影に使った [V2.0とその公式デモ](https://github.com/yoikoarmor/orbital-commons-play/releases/tag/v2.0.0) も引き続き入手できます。

- 住居は20人から始まり、昇格ごとに10人ずつ増えて最大50人。ドームはその2倍です。住居の維持に人員は要りません。
- 全天体に共通の7資源があり、上位鉱石はチタン鉱・タングステン鉱・白金鉱のいずれか1鉱床です。原油は別枠で、7天体に拡張後1か所ずつ現れます。
- 自分で開いた港や施設は、住民と在庫を引き継いで移せます。母港を失ったライバルは残った拠点での再建を目指します。

## 操作と起動方法

|やりたいこと|操作|
|---|---|
|街を見回す|右ドラッグまたは WASD で移動、ホイールで拡縮、Q / E で回転|
|星系と地表を行き来する|M で星系を開き、天体をダブルクリックして地表へ|
|建てる・移す|B で道路、X で撤去、施設を選んで「移転」、R で回転、左クリックで決定|
|時間を変える|Space で停止・再開、1 / 2 / 4 で速度変更|
|困ったとき・保存するとき|F1 でガイド、T で統計、F5 で保存、F9 で読込|

**動作環境**　Windows x64、.NET Framework 4.8以降。Unityを別途インストールする必要はありません。プレイ時の外部サービスへの接続は不要です。初回起動時に音が出ます。設定から音量と言語を変更できます。

<details>
<summary>ZIP版、消音での起動、ファイルの確認</summary>

- [ZIP版を取得](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.1.0/OrbitalCommons-Win64-2.1.0.zip) した場合は「すべて展開」を選び、`OrbitalCommons_V2_1` フォルダー内の `OrbitalCommons.exe` を開きます。展開後は同じフォルダー内のファイルを一緒に保管してください。
- 消音で始めたい場合、ZIP版とクローンでは `StartMuted.cmd` を開きます。単体EXEでは起動オプション `-ocMute` を使えます。
- 実行ファイルは未署名です。Windowsで発行元の確認が表示される場合があります。配布元はこのリポジトリの [Releases](https://github.com/yoikoarmor/orbital-commons-play/releases) です。ダウンロードしたファイルのSHA-256は [照合用の一覧](SHA256SUMS.txt) で確認できます。

</details>

このリポジトリはWindowsプレイ版の配布用です。個人でプレイできます。プログラムや素材の再配布については [利用条件](LICENSE.md) をご確認ください。開発用ソースと制作素材は含みません。

[素材と制作ツール](NOTICE.txt) ・ [第三者ライセンス](Licenses) ・ Powered by Stability AI

---

## English

**Build a city around a single spaceport and connect 18 worlds.** Mine ice, produce water, grow food and decide what to ship across the system. Trade with three rival leaders or secure your supply lines with escorts and defenses.

[![Download for Windows x64, EXE, about 78 MB](.github/download-en.svg)](https://github.com/yoikoarmor/orbital-commons-play/releases/latest/download/OrbitalCommons.exe)

[▶ Watch the gameplay video on YouTube](https://youtu.be/PcQEuAFy1Vk) · 6 min 30 sec · Japanese narration · Recorded in 2.0

[Trailer](https://youtu.be/PcQEuAFy1Vk?t=20) · [First settlement](https://youtu.be/PcQEuAFy1Vk?t=110) · [Freight routes](https://youtu.be/PcQEuAFy1Vk?t=236) · [War and port defense](https://youtu.be/PcQEuAFy1Vk?t=291) · [Reflections](https://youtu.be/PcQEuAFy1Vk?t=345)

1. [Download the standalone EXE](https://github.com/yoikoarmor/orbital-commons-play/releases/latest/download/OrbitalCommons.exe) and double-click **`OrbitalCommons.exe`**. It unpacks the game on first use. A clone of this repository also contains the launcher in its root folder.
2. Choose English from the title screen or Settings. Pick Sandbox for the economy or Creative for free construction. Use seed `41813` to start on Charon.
3. Land the port, connect a warehouse and solar power by road and click an ice deposit. Water feeds life support and hydroponics. Grow greens and turn them into rations. Products become available when they reach storage.
4. Right-drag to pan, scroll to zoom, press M for the system and Space to pause. Use F1 for the guide, F5 to save and F9 to load. See the [English play guide](PLAY.md#english).

**Start a new settlement in 2.1.** Saves are separate from 2.0 and no demo or player saves are included. Relocate facilities and player-founded ports with their docks, reconnect roads and keep a working warehouse within 14 road tiles of the port. Homes now hold 20 to 50 people. Each world has one rare ore deposit. Seven also have an oil field after expansion. Rivals can rebuild after losing their capital. The [previous release with its examples](https://github.com/yoikoarmor/orbital-commons-play/releases/tag/v2.0.0) remains available.

Windows x64 and .NET Framework 4.8 or later are required. This unsigned single-player game runs offline. No Unity installation or AI service is needed. To start silently, pass `-ocMute` to the standalone launcher or open `StartMuted.cmd` in the clone or extracted ZIP. For the [portable ZIP](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.1.0/OrbitalCommons-Win64-2.1.0.zip), extract the whole folder and run the executable inside `OrbitalCommons_V2_1`. Keep the folder intact.

This repository distributes the playable Windows edition for personal use. It does not include the development source or production assets. [Checksums](SHA256SUMS.txt) · [Terms](LICENSE.md) · [Credits](NOTICE.txt) · [Third-party licenses](Licenses)

# Orbital Commons 2.2　遊び方

[English](#english) ・ [最初の街](#最初の街) ・ [生産が止まったら](#生産が止まったら) ・ [移転と撤去](#移転と撤去)

Windows x64 の単独版は **OrbitalCommons.exe** をダブルクリックすると、初回だけ本体が展開されて起動します。ZIP 版は全体を展開し、フォルダー内の同名の EXE を開いてください。消音で始めるなら ZIP 版の **StartMuted.cmd** が使えます。通常起動では音が出ます。設定で音量と表示言語を変更できます。ゲームはオフラインで動作します。

**2.2 では新しく街を始めてください。** 旧版のセーブとは保存先を分けました。デモも個人のセーブも同梱していません。新しいセーブは Windows の LocalLow 内のゲーム用フォルダーにある `Saves-V2-Constellation` に入ります。

## 初めて遊ぶ方へ

タイトルの **実践チュートリアル** を選ぶと、港の建設から定期航路の初荷、依頼の受注、軍艦の建造まで6章28ステップで練習できます。水色の枠を目安に自分で操作します。途中の街で **F1 → 実践チュートリアル** を開くと章を選べます。案内は途中で閉じても構いません。

**F1 → 攻略データ図鑑** を押すとブラウザーに図鑑が開きます。ゲームのシードを入力すると自分の星系に合わせて地図、産地、輸送時間を調べられます。生産計画では完成品と毎分の必要量を指定すると、原料と必要な設備数を逆算できます。ZIP版とクローンでは、同じフォルダーの `Guide.html` を直接開けます。[図鑑だけダウンロード](https://github.com/yoikoarmor/orbital-commons-play/releases/download/v2.2.0/Guide.html)して使うこともできます。

## 最初の街

1. **着陸する**　サンドボックスもクリエイティブも更地から始まります。「おすすめに配置」か「場所を選ぶ」で、9×9マスの開拓宇宙港を降ろします。後から無料で移転できます。標準なら資金28,800 Cr、開拓者240人、貨物船2隻です。時間を止めたまま F1 でガイドを開くと、施設の値段や開拓の条件を確認できます。
2. **倉庫と電力を確保する**　港の辺から道路を延ばし、倉庫と太陽光発電所をつなぎます。建物を先に置いても構いません。採氷所や工場は港と同じ道路網で、通常倉庫まで道路距離14マス以内に置きます。
3. **水・酸素・開拓食を作る**　氷床をクリックして採氷所を置き、水処理所で水にします。水を電解・生命維持施設と水耕温室に配ります。温室から畑を広げ、葉菜を開拓食工房へ送ります。畑は144マスで最大出力です。設備の生産図で原料と前工程をたどれます。
4. **住民を増やす**　通常住居の定員は開拓者20人、技術者30人、専門市民40人、評議員50人です。ドーム住居は2戸分です。維持に働き手は不要です。道路・電力・生活物資と必要なサービスを確保し、「人口・昇格」で次の入居と昇格条件を確認します。入居は15秒ごとに対象1棟あたり最大20人です。昇格で職種が変わるため、水や発電の人手を残しましょう。
5. **別の星に進む**　金属鉱石から合金、機械部品を作ります。研究点2と機械部品2 uで「惑星間貨物輸送」を研究し、港から道路14マス以内に稼働倉庫を確保します。母星の港の道路網に開拓者180人以上を用意してください。100人が出発し、80人以上を残します。開拓費1,650 Cr、水49 u、酸素49 u、開拓食57 u、合金20 u、機械部品10 u、往復分の推進剤が必要です。
6. **定期航路を作る**　往路に生活物資、復路に現地の産物を指定します。出発地の最低備蓄と到着地の目標量を確認しましょう。最初の開拓協約には計880人、技術者以上160人、2都市での供給安定5分、現地産合金100 uの納入が必要です。

## お金と荷物

**Crは自分の全拠点で共有します。** 例えば母星で28,800 Crを持っていて、入植先で1,000 Crを使うと、どの拠点から見ても残りは27,800 Crです。画面上部は全拠点の収支を示します。「財政・補給」で各拠点の利益と支出を確認できます。新たに開拓しても初期資金は増えません。

資材や食料は倉庫のある星で使います。合金の在庫が母星にあっても、入植先で使うには貨物船で運びます。工場と空の倉庫だけを建ててしまったら、先に生活物資・推進剤を運び、帰りの船で鉱石を母星へ運ぶと無駄がありません。

## 代表者からの依頼

左の **外交・貿易・依頼 → 依頼** を開き、代表者・住民段階・依頼を選びます。各代表者に4段階×5件、合計60件あります。同じ代表者から同時に受けられるのは1件、3人を合わせて最大3件です。期限はありません。辞退後に受け直すこともできます。

最初はカイ・ミナトの **真鍮のさじ** がおすすめです。母港の道路網で最低備蓄を除いた水を20 u確保し、「納品して報酬を受け取る」を押します。水20 uと引き換えに410 Crと信頼3を獲得します。報酬を受け取れるのは1回です。受注しただけでは出荷されません。

- 取引は相手と貿易協定か同盟を結び、受注後の決済を確認します。
- 交戦が必要な依頼を受けても戦争は始まりません。宣戦済みの敵が対象で、依頼主とその同盟相手は除外されます。
- **艦隊と防衛 → 造船と砲台** で軍艦を選び、母港の道路接続、共通資金と現地資材を確認します。最初の哨戒艇は基本2,550 Crです。

## 生産が止まったら

|困っていること|最初に確認すること|
|---|---|
|工場に製品があるのに建設できない|工場内の少量の保管分は、倉庫に届いてから使えます。通常倉庫の距離、接続、電力と空きを見ます。補完倉庫は通常倉庫からのみ受け入れます。|
|住宅を建てても人口が増えない|時間停止を解除し、入居までの秒数、水・酸素・開拓食の残量、港への道路接続とサービスの空きを見ます。|
|人口が増えても人手が足りない|職種ごとに「必要」と「働ける人数」を比べます。住居2棟が満室で開拓者40人、研究所1棟の人員は40人です。F1 の人員一覧で施設ごとの電力と維持費を調べられます。|
|船が待機したまま|両方の港の倉庫、推進剤、出荷元の最低備蓄と受取先の目標・空きを調べます。満杯のとき、荷物は船内で待ちます。|
|上位素材が足りない|各星に共通7資源があります。上位鉱石はチタン鉱、タングステン鉱、白金鉱のいずれか1鉱床です。原油はこの枠と別に、36天体中14天体に拡張後1か所だけ現れます。星系で産出物を比べましょう。|

## 移転と撤去

施設を選んで **移転** を押し、R で回転、左クリックで確定します。右クリックか Esc で中止できます。同じ天体内なら無料です。住民・昇格段階・在庫・加工の進み具合を引き継ぎ、農場は畑ごと動きます。新しい道路と倉庫の接続は確認し直してください。

- **開拓宇宙港** を選択し、右側の **港を移転** を押します。港のレベル・住民・在庫・航路を保ち、併設した修理ドックも一緒に動きます。R でドックごと90度ずつ回転します。鉱床を覆った場合、港をどかすまで採取できません。
- 道路は元の場所に残ります。移転先に重なる道路は先に撤去し、移転後に港へつなぎ直します。貨物船の再開には港から道路14マス以内に稼働中の倉庫が必要です。
- 自分で開いた拠点の港を移せます。修理ドックへの入港予約・修理中や敵艦の地表侵入中は待ちます。占領地の港は返還に備えて固定です。
- 採取施設は対応する鉱床を覆うように置き、1鉱床に1棟までです。使用中の修理ドックは船が離れてから移します。
- X で撤去範囲を指定します。「施設のみ」「道路のみ」も選べます。開拓宇宙港は保護されています。

## 外交と戦闘

貿易協定または同盟を結ぶと売買できます。星系で軍艦を選び、目的地をダブルクリックすると移動、味方船なら護衛、宣戦済みの敵船や敵港なら攻撃します。修理ドックには合金と機械部品が必要です。修理中の艦は出撃できません。

制圧時は植民地化か通商講和を選びます。後から直接は変更できません。権利を放棄するときは賠償金を払い、最盛期の状態を考慮して元の指導者へ返します。母港を失った勢力は残った港で生活物資を優先し、独立港がない間は新規交渉と出撃を停止します。出発済みの開拓便は目的地に向かいます。

## 操作

右ドラッグまたは WASD で移動、ホイールで拡縮、Q / E で回転、Home で港に戻ります。M で星系を開き、天体をダブルクリックすると地表へ降ります。全景でホイールを止めてからさらに2目盛り引くと星系に移れます。

Space で停止・再開、1 / 2 / 4 で速度、B で道路、X で撤去、R で建物回転、T で統計、F1 でガイド、F5 で保存、F9 で読込、F10 で画面表示を切り替えます。

## English

**Start a new settlement in 2.2.** Double-click **OrbitalCommons.exe** on Windows x64. The standalone launcher extracts the game on first use. For the portable ZIP, extract the entire folder. Use **StartMuted.cmd** in that folder for a silent start. Change language and volume in Settings. No online service is needed. Version 2.2 has separate save slots. No saves or demos are bundled.

Open **Guided tutorial** from the title screen or F1 to follow 28 hands-on steps in six chapters. Open **F1 → Game atlas** for an offline reference. Enter your seed to match your map. Choose an output and units per minute to plan production.

Your colonies draw on the same credit balance. Inventory remains local. Ship food and building supplies to the next world before starting industry. The finance panel separates local income from your entire economy.

Open **Diplomacy & Missions → Missions**. Each of three clients offers five missions per resident tier, 60 in all. You can accept one per client with no time limit. Claim rewards on the mission panel. Kai’s first delivery needs 20 units of water on your home port network above the minimum reserve. It pays 410 Cr and 3 trust. Combat missions require an existing declaration of war. Accepting a mission never starts a war.

1. Land the 9×9 Spaceport HQ. A standard sandbox starts with 28,800 Cr, 240 pioneers and two freighters. Lay roads from a port edge to a warehouse and solar power. Producers must be on the port network and within 14 road tiles of a working main warehouse. An annex only receives stock from a warehouse.
2. Click ice to build a mine. Supply water to oxygen production and hydroponics. Extend fields to 144 tiles for full output. Process greens into rations. Products become available when they reach storage.
3. A home houses 20, 30, 40 or 50 people as it advances. Domes hold twice as many. Neither needs staff. Check food, water, oxygen, power and services. Up to 20 people move in per eligible home every 15 seconds. Promotions change job categories.
4. Refine ore into alloy and parts. Research interplanetary freight for 2 research points and 2 parts. Keep at least 180 pioneers on the port network. Send 100 settlers with 49 water, 49 oxygen, 57 rations, 20 alloy, 10 parts, round-trip fuel and 1,650 Cr. Automate supplies outbound and local exports on the return leg.
5. Each world has seven common resources and one deposit of titanium, tungsten or platinum. Fourteen of the 36 worlds have one additional oil field hidden until expansion. Compare worlds before investing.
6. Select a facility and choose Move. Press R to rotate and click to confirm. Right-click or Esc cancels. A move on the same planet is free and keeps residents, progress, stock and attached plots. A mine must cover the matching deposit.
7. Select your spaceport HQ and choose **Move port**. Its level, residents, stock and routes stay intact. Repair docks move and rotate with it. Clear roads under the new site and reconnect the port to a working warehouse within 14 road tiles. To mine a covered deposit, move the port off it. Occupied territories keep their original port location. Wait for dock reservations, repairs and surface invasions to end before moving.
7. Both trade treaties and alliances allow trade. Declare war before attacking. Double-click to move, escort a friendly ship or attack a wartime target. Conquest grants a choice of annexation or a trade settlement. Giving up rights requires compensation. When a rival loses its capital, a surviving port takes over civilian operations.

Right-drag or WASD to pan, wheel to zoom, Q / E to rotate, Home for the port, M for the system, Space to pause, B for roads, X to demolish, T for statistics and F1 for the guide. F5 saves, F9 loads and F10 toggles the interface.

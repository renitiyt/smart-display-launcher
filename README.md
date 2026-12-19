# Smart Display Launcher v1.10

低スペックAndroidタブレットをスマートディスプレイにする、キオスク型ホームアプリです。
他のアプリは開けない前提で、このアプリ内の機能だけを横スクロールで切り替えます。

- パッケージ: `com.sakai.smartdisplay` / versionCode 11 / versionName 1.10
- 対応: Android 7.0（API 24）以上。横向きタブレット前提、縦向きでも使えます
- 本体は素のJava＋QR読み取り用ZXing core 3.5.3（Apache License 2.0）。PC側コンパニオンは `PCController.exe`（Go＋WebView2、ソースは `pc-controller/`）

## v1.10の変更点

- **ストアに「Jamendo」を追加しました（マイナーアプリ）。** Jamendo API v3.0で
  クリエイティブ・コモンズ音楽を検索・再生できます。人気・新着・ジャンル別・
  キーワード／アーティスト名／タグ検索、再生／一時停止／次／前、シーク、音量、
  シャッフル、リピート、お気に入りに対応します。設定できるのはClient ID、音質
  （mp32／mp31／ogg／flac）、検索件数、並び順、既定ジャンルで、保存されます。
  Client IDは必須です（devportal.jamendo.comで無料登録。モジュール内の
  API SETTINGSに手順があります。Client Secretは入力しません）。Client IDは端末内
  （モジュール専用ストレージ）にだけ保存されます。曲はストリーム再生のみで、
  ダウンロード・キャッシュ／オフライン保存はしません。お気に入りは曲IDと
  メタデータだけを保存し、再生時にその都度取得します。各曲のライセンスを表示します。
  本体のWebView許可リストに、**jamendoモジュール限定**で `api.jamendo.com` と
  音声／画像配信ドメイン（`*.jamendo.com`）を追加しました。他のモジュールからは
  遮断されます。
- **SoundCloudにQRスキャン再生を追加しました（API設定なしで使えます）。**
  SoundCloudモジュールの「SCAN QR QRをスキャン」で、SoundCloudリンクのQRコード
  （曲・プレイリスト・アーティスト、`on.soundcloud.com`短縮含む）をタブレットの
  カメラで読み取ると、そのまま再生します。読み込んだ曲は「QR SONGS QRで追加した曲」
  に自動保存され（タイトル／サムネはoEmbedで取得、重複は統合、削除可能）、
  アプリを閉じて開き直しても一覧からタップで再生できます。SoundCloud以外のQRは
  理由を表示して再生しません。本体JSブリッジに `SmartDisplay.scanQr()` を追加し、
  QRスキャンを許可するのはsoundcloudモジュールだけです（そのモジュールが画面に
  表示されているときのみ。結果は `smartdisplay-qr` イベントで返ります）。
  SoundCloudモジュールは v1.1（versionCode 2）になりました。
- **【訂正】SoundCloud検索の案内を直しました。** v1.9では「Client IDを設定すると
  検索できる」と案内していましたが誤りでした。現行仕様ではClient ID／Secretの
  発行にArtist Pro（有料）加入が必須で、検索にはID＋Secretで取得するOAuth
  トークンが必要です。Client IDだけでは検索できません。OAuth方式の検索実装は
  入れておらず、**検索は現在使えません**（画面内にも理由を表示します）。
  プリセット・URL貼り付け・QRスキャン・お気に入りでの再生はAPI設定なしで使えます。

## v1.9の変更点

- **ストアに「SoundCloud」を追加しました（マイナーアプリ）。** SoundCloud公式の
  Widget埋め込み（`w.soundcloud.com/player`＋Widget API）で、曲・プレイリスト・
  アーティストページを実際に再生できます。アカウント・ログイン不要です。
  URL貼り付け再生、すぐに聴けるプリセット（Chillhop Music／lofigirl／NCS／
  Monstercat／SoundCloud公式）、再生／一時停止／次／前、シーク、音量、
  お気に入りと最近再生したものの保存に対応します。画面を閉じると再生は止まります。
- **【v1.10で訂正】SoundCloudの検索はAPI設定で有効化できます。**（この案内は誤りでした。上のv1.10の訂正を参照してください） モジュール内の
  API SETTINGS に自分の **Client ID** を入力すると、公式API
  （`api.soundcloud.com`）で曲／プレイリストを検索してタップ再生できます。
  Client IDは端末内（モジュール専用ストレージ）にだけ保存され、カタログや
  GitHubには入りません。**Client Secretは入力しないでください**（サーバー側で
  秘密に保持するためのもので、端末内アプリに置くと漏れます。検索には
  Client IDだけで十分です）。取得手順: SoundCloudのアカウントで
  developers.soundcloud.com にアクセスし、アプリ登録をしてClient IDを
  発行してください。登録の可否・条件はSoundCloud側の案内に従ってください
  （時期によって新規登録が制限されている場合があります）。取得できない場合でも
  URL貼り付け・プリセット・お気に入りでの再生はそのまま使えます。
- 本体のWebView許可リストに、**soundcloudモジュール限定**で公式プレイヤーの
  iframe（`w.soundcloud.com`、サブフレームのみ）と検索API
  （`api.soundcloud.com`）を追加しました。他のモジュールやメインフレームの
  外部遷移は従来どおりブロックされます。非公式API（他人のclient_id流用等）は
  使っていません。

## v1.8の変更点

- **壁紙「SKY 空」を追加しました。** 天気の場所（端末の現在地が取れればそれ、無ければ
  選んだ都市／東京）の緯度経度と現在時刻から、太陽と月の方位角・高度角を天文計算し、
  実際の位置に描きます。昼は青空＋太陽、夕方は夕焼け、夜は星空＋月（月齢どおりの
  満ち欠け）で、1分ごとにゆっくり更新します。地平線下の天体は出しません。
  空の明暗に合わせて文字色（ライト／ダーク）も自動で切り替わり、パネルは読みやすさ優先で
  少し濃いガラスになります。設定 DISPLAY → Wallpaper で選べます（既存の壁紙設定はそのまま）。
- **テーマカラーを変更できるようになりました。** 設定 DISPLAY → Theme color で
  Amber（琥珀・既定）/ Sakura（桜）/ Mint（ミント）/ Ocean（海）/ Violet（すみれ）/
  Mono（モノ）から色見本付きで選べます。アクセント色・グロー・選択状態・充電マーク等に
  即時反映され、ライト／ダーク両対応です。PC Controllerの設定同期にも含まれ、
  PC側ソフトのSmartDisplay設定画面でも選べます。モジュールにはCSS変数
  `--sd-accent` / `--sd-glow` と `SmartDisplay.getThemeColor()`（JSON）で渡ります。
- **ストアに検索とタブを追加しました。** 検索欄（機能名の英日・説明で部分一致）、
  ALL（すべて）／NEW（新着順）／ジャンル別（カタログのcategoryから自動生成、日本語ラベル付き）
  タブで絞り込めます。インストール済み・更新あり表示はそのままです。
  カタログに `addedAt`（追加日 yyyy-MM-dd）を追加し、新着順に使います
  （無いエントリは末尾扱いで壊れません）。
- **WRC CountdownのアイコンがWRCロゴになりました**（ストア一覧・機能一覧・メニュー）。
  カタログの `iconImage`（data URI）にロゴ画像を持たせ、画像アイコンに対応しました。
  WRCモジュールはアイコン変更に合わせて v1.1（versionCode 2）に上げています
  （モジュールHTML自体は変更なし。更新すると新しいアイコンが入ります）。

## v1.7の変更点

- **充電したときのアニメーションと専用マークを追加しました。** 充電を始めると、琥珀のリング＋稲妻マーク＋バッテリー%の画面がふわっと出て約3秒で消えます（タップでも閉じます）。充電中はホームの時計付近に「CHARGING 充電中 %」と稲妻マーク（ゆっくり点滅）、左レールのバッテリー%の横にも稲妻マークが出ます。
- **全体に軽いアニメーションを追加しました。** タブ切替のフェード、ボタン押下の縮小、ウィジェットの順番表示、機能一覧／ストア／モジュール起動時のフェード＋上昇など。設定 DISPLAY → **Animations** でOFFにできます（既定ON）。低スペック端末でも重くならない短い演出だけです。
- **Discord Controllerを廃止し、「PC Controller」に統合しました（ストア機能＝マイナーアプリ）。**
  本体のDiscord Controllerウィジェットと設定DISCORDカテゴリは無くなりました。代わりにストア機能
  **PC Controller**（機能一覧 → STORE からインストール）を入れると、Stream Deckボタン、
  マスター／マイク／アプリ別音量、PCのDiscordを開く／ミュート切替がタブレットからできます。
  インストールするとホームウィジェットにも置けます。左メニュー下部のMUTEボタンは残ります。
- **専用PC管理ソフト「PC Controller」（`PCController.exe`、ZIPに同梱）を作りました。**
  Nativeデザインで、接続QR表示、Stream Deckボタンの編集、音量（マスター／マイク／アプリ別）、
  SmartDisplay設定、PC Controller設定（ポート／自動開始／トークン再発行）ができます。
- **接続はQR読み取りになりました。旧DiscordWatch（PIN方式）は使えません。**
  PCで `PCController.exe` を起動すると接続用QRが表示されます。タブレットの設定 →
  **PC CONTROLLER** →「QRを読み取る」でカメラで読み取ると接続できます（カメラ権限が必要です。
  手入力フォールバックもあります）。認証はトークン（`X-PC-Token`）で、旧PIN・旧ポート8765とは
  互換がありません。保存されていた旧接続設定はアップデート時に自動で消去され、再接続を促します。
  ZIPに `DiscordWatch.exe` は同梱されません。
- **SmartDisplayの設定をPCと同期できます。** PC側が設定プロファイルを保持し、タブレットが
  30秒ごとに確認して、新しい方を採用します（後勝ち）。同期範囲: テーマと切替時刻、
  自動スリープ／点灯時刻、メニューの場所と項目（最大9個）、ホームウィジェット、
  壁紙プリセット（SKY含む）、天気の都市、ニュースカテゴリ、アニメーション、テーマカラー。
  PIN・パスワード・トークン、手書きメモ、壁紙写真は同期しません。設定 → PC CONTROLLER で
  同期ON/OFFと「今すぐ同期」ができます。
- v1.6のAppleカレンダー修正も含まれます（v1.6は未公開のままv1.7に統合）。

### PC側の手順（PC Controller）

1. ZIP内の `PCController.exe` をPC（Windows）で起動します。接続用QRコードが表示されます。
   ファイアウォール確認が出たら「プライベートネットワーク」を許可してください。
   SmartScreen警告が出たら「詳細情報」→「実行」。
2. タブレットをPCと同じWi-Fiにつなぎます。
3. タブレットで SETTINGS → PC CONTROLLER →「Scan QR QRを読み取る」を押し、PC画面のQRを映します
   （初回はカメラ許可が必要です。手入力でもOK。ポート既定8890）。
4. 機能一覧 → STORE から **PC Controller** をインストールして開くと、Stream Deck・音量・Discord操作ができます。
   ボタンの編集やSmartDisplay設定はPC側ソフトで行えます。

接続は同じWi-Fi内だけです。**ポート開放はしないでください。**
タブレットからPCへの通信はLAN内のHTTPで、接続先はプライベート／ローカルIPだけに制限し、
トークン認証を必須にしています。トークンを再発行すると旧トークンは無効になるので、QRを読み取り直してください。
ミュート状態はPC側が保持する「想定状態」で、PCのDiscordで直接切り替えると表示がずれることがあります。
その場合はMUTEボタンの長押しで表示だけ合わせてください。

## v1.6の変更点

- **Appleカレンダー（iCloud CalDAV）の接続方式を直しました。v1.5では実機で必ず失敗する方式でした。**
  CalDAVは `PROPFIND` / `REPORT` というHTTPメソッドを使いますが、Android標準の
  `HttpURLConnection` はこの2つを送れず、必ずエラーになります。v1.6ではCalDAV専用の
  最小HTTPSクライアント（TLSソケット＋HTTP/1.1、SNIとホスト名検証あり）を自前実装し、
  `PROPFIND` / `REPORT` をそのまま送れるようにしました。接続先は今までどおり
  `https://*.icloud.com` のみに制限し、リダイレクトもその範囲内だけを手動で追います。
  アプリ用パスワードがiCloud以外へ送られることはありません。応答は4MB上限で、
  chunked転送・gzipにも対応します。**iCloud実アカウントでの接続はまだ未検証です**
  （応答解析とメソッド送信は単体テスト＋モック交換で検証済み）。
  v1.5でAppleカレンダーがつながらなかった場合は、v1.6で設定 → CALENDAR の
  「保存して接続テスト」をもう一度試してください。
- Discordの状態確認（5秒ごと）のたびに下のバーを丸ごと作り直していたのをやめ、
  選択やメニューが変わったときだけ作り直すようにしました（低スペック端末の負荷対策）。
- 左メニューからモジュール→ストア／機能一覧／別のモジュールへ直接移動したとき、
  前のモジュールが裏で動き続けないよう、画面を切り替える時点で確実に終了するようにしました。
  画面回転やテーマ切替で画面を作り直したあと、ストアが勝手に開き直すこともなくなりました。
- Yahoo!ニュースのカテゴリを、取得中に切り替えても反映されるようにしました
  （以前は取得が終わるまで切り替えが捨てられ、旧カテゴリの見出しが新カテゴリ名で
  表示され続けることがありました）。キャッシュもカテゴリごとに区別します。

## v1.5の変更点

- **Discord Controllerウィジェットを追加しました。操作するのはタブレットではなくPCのDiscordです。**
  PC側コンパニオン `DiscordWatch.exe`（ZIPに同梱、既存ビルドそのまま）をPCで起動し、
  同じWi-Fiでつなぐと、ホームから「Discordを開く（起動／前面化／最小化）」と
  ミュート切替（状態で色が変わります。赤＝ミュート中）ができます。
  PC接続状態・PCのDiscord起動状態・ミュート状態も表示します。
  表示がPC側とずれたらミュートボタンを**長押し**すると、表示だけ合わせられます（sync-state）。
  左メニュー下部のMUTEボタンからも、どの画面からでも切り替え／長押し同期できます。
  設定は SETTINGS → **DISCORD**（「PCを探す」で自動発見、またはIP／ポート／PIN手入力＋接続テスト）。
  PINは端末内だけに保存します。未接続・未設定のときは理由を画面に表示します（無言で失敗しません）。
  ユーザー補助サービスは今までどおり**画面消灯専用**で、Discord操作には使いません。
- **メニューは最大9個になりました。** 下のバー・左メニュー・横スクロール画面はどれも最大9個です。
  設定 → **MENU APPS** で、タブ機能・STORE・DISCORDショートカット・インストール済みモジュールから
  追加／削除／並び替え（↑↓）できます。9個を超える追加はできず、理由が表示されます。
  HOME・FOCUS・SETTINGSは常時表示で9枠のうち3枠を使います（詰み回避のため）。
  旧設定が9個を超えていた場合は先頭の有効な項目を残して自動矯正し、MENU APPS画面にその旨を表示します。
  モジュールをアンインストールするとメニューからも自動で外れます。
  NEWSの表示ON/OFF（WEATHER & NEWS設定）はMENU APPSのNEWS追加／削除と同じものになりました。
- **ニュースがYahoo!ニュースになりました。** 公式トピックスRSS
  （`https://news.yahoo.co.jp/rss/topics/<カテゴリ>.xml`）を使います。
  カテゴリは設定 WEATHER & NEWS で選べます（主要／国内／国際／経済／エンタメ／
  スポーツ／IT／科学／地域）。見出しタップの要約＋QR、5分自動更新（間隔変更可）、
  ホームのニュースウィジェットもすべてYahoo!ニュースです。取得失敗時は理由を表示します。
- **Appleカレンダー（iCloud）も使えるようになりました。Googleと同時表示もできます。**
  設定 CALENDAR でGoogle／AppleをそれぞれON/OFFでき、両方ONのときは予定を時刻順に統合して
  出典（Google / Apple）を小さく表示します（ホームの予定ウィジェットも統合結果）。
  片方が失敗してももう片方は表示され、失敗理由が小さく出ます。
  AppleはiCloud CalDAV（caldav.icloud.com）で取得します。**Apple IDの通常パスワードではなく、
  アプリ用パスワードが必要です**（appleid.apple.com → サインインとセキュリティ →
  アプリ用パスワード → 生成）。パスワードは端末内だけに保存し、iCloudへの接続以外には送りません。
  認証失敗時はその旨と確認手順を表示します。
- **左メニューがアプリ内の全画面で常に出るようになりました。**
  モジュール実行画面・ストア・ニュース要約・機能一覧・設定カテゴリ画面でも左レールが表示され、
  そのまま他の機能へ直接移動できます（下バー表示モードでも左レールは出ます）。
  これは**このアプリの中だけ**の話で、他のアプリの上に表示するオーバーレイではありません
  （「他のアプリの上に表示」権限は使いません）。

（v1.5のDiscordWatch手順はv1.7で廃止されました。上の「PC側の手順（PC Controller）」を見てください。）

## v1.4の変更点

- **自動スリープ／自動点灯で通知を一切出さなくなりました。** 点灯はAlarmManager→Activity直接起動＋WakeLock＋turnScreenOn/showWhenLockedで画面を点け、スリープも通知なしで実消灯します。通知・フルスクリーン通知の権限自体を削除しました（タイマー終了は音とバイブのみで、もともと通知は使っていません）。
- **ストアが「別アプリを増やす」方式から「アプリ内で使える機能（モジュール）を増やす」方式になりました。** モジュールは単一HTMLファイルで、Installするとアプリ内部に保存され、Openでアプリ内の全画面（Nativeヘッダー＋戻るボタン）で実行されます。別のアプリは増えません。電卓・世界時計はモジュール版に作り替え、WRCカウントダウンを新規追加しました。旧アドオンAPKが端末に入っていても害はありません（不要なら端末設定から削除できます）。
- **STOREは下のタブバー（メニュー）から削除し、機能一覧（APPS）からのみ開けるようになりました。** スワイプタブにも設定のタブ一覧にも出ません。旧バージョンで保存されたタブ順にSTOREが含まれていても、起動時に自動で取り除かれます。
- **下のタブバーを左メニューに入れられる設定を追加しました**（設定 DISPLAY → Navigation: Bottom bar / Left menu）。Left menuでは下バーを消し、左レールにタブアイコン＋小さいラベルを縦に並べます（現在位置は琥珀）。即時反映され、再起動後も保持されます。
- 天気の「デバイス現在地 / Device location」表示を消しました。場所は地名だけを表示します（取得中・失敗時の案内文は残ります）。
- **ニュース見出しをタップすると要約＋QRコードを表示します。** 記事ページのog:description／本文冒頭から要約を表示し、詳細記事URLのQRコードを大きく出します。スマホでスキャンして続きが読めます。QRコードは端末内で生成し、外部QR APIにはURLを送りません。要約取得に失敗した場合はRSSの説明文を使い、失敗理由も小さく表示します。ブラウザは開きません。
- **天気とニュースが5分に1回自動更新されるようになりました**（設定で間隔変更可、既定5分。旧既定30分のままの端末は初回起動時に5分へ移行します）。画面スリープ中は止まり、点灯／復帰時に即更新します。更新中表示と最終更新時刻は維持されます。
- **WRCカウントダウン機能をストアに追加しました。** 2027シーズンの確定日程（FIA発表の全15戦）を内蔵し、次のイベントまでの日・時・分・秒を1秒ごとに表示します。イベント開催中は「開催中」表示になり、終わると自動で次のイベントへ切り替わります（全日程終了後は「次のイベントは未定」）。モジュールはWRC公式APIからの日程取得も試み、失敗時は内蔵日程にフォールバックします。インストールすると設定 HOME WIDGETS に「WRC Countdown」が現れ、ホームに濃紺×オレンジのカウントダウンパネルを追加できます（タップでモジュールを開きます）。ロゴはモジュール内に埋め込み済みで、イベントに合わせて切り替わります（ロゴ素材が無いイベントはイベント名テキストで表示）。

## 機能（タブ）

横スワイプ、下部のバー、左メニュー（常時表示）、左端レールの **APPS** ボタン（機能一覧の格子）で移動します。
メニューに出る項目は最大9個で、設定 → MENU APPS で選べます（タブ機能／STORE／インストール済みモジュール）。
メニューに入れていないモジュールとSTOREは機能一覧からも開けます。
APPSで開く一覧は他のAndroidアプリではなく、**このアプリ内の機能一覧**です。

| タブ | 内容 |
|---|---|
| HOME 時計（ホーム画面） | 大きな時刻（12/24時間・秒表示切替）、英語＋日本語の日付、下にウィジェット（天気／次の予定／PC Controller（モジュール）／今日の予定／タイマー／ニュース／バッテリー残量／メモ／日付から選択、順番・表示は設定で変更。横向きは2列に独立して積む方式で、大きさの違うウィジェットでも隙間ができません） |
| WEATHER 天気 | Open-Meteoの現在・時間ごと・7日予報（天気アイコン付き、時間ごとは固定幅で時刻・アイコン・気温・降水確率が列ごとに揃います） |
| NEWS ニュース | Yahoo!ニュースの見出し一覧（カテゴリ選択可、時刻付き）。タップで要約＋QRコード表示 |
| CALENDAR カレンダー | 今日＋今後7日の予定（Google／Apple統合可）。次の予定を琥珀色で強調 |
| FOCUS タイマー | 上部の Focus / Timer で切替。Focusはポモドーロ（集中/休憩/長い休憩、プリセット25/5・50/10・15/3、カスタム分数、集中モード付き）、Timerは通常のカウントダウン（1/3/5/10/15/30分プリセット＋分:秒カスタム、最大99:59）。両方同時に動かせて、切り替えても残り時間は保持されます。終了音＋バイブ |
| NOTES 手書きメモ | ペン5色・太さ3種・消しゴム・元に戻す/やり直す・全消し、複数ページ、自動保存、PNG保存（Pictures/SmartDisplay）・共有 |
| SETTINGS 設定 | 下記参照 |

## インストール手順

1. `SmartDisplay-v1.7.zip` を解凍し、`SmartDisplay-v1.7.apk` をタブレットに送ります（`PCController.exe` はPC側で使います）。
2. ファイルを開いてインストールします。「不明なアプリのインストール」の許可を求められたら、このアプリ（またはファイルアプリ）に許可してください。
3. 起動すると時計画面が表示されます。画面に **v1.7** と表示されていることを確認してください。

## ホームアプリ（ランチャー）にする手順

1. SETTINGS → LOCK & KIOSK → **「Set as home デフォルトホームに設定」** を押します。
2. システムの選択画面で **Smart Display** を選びます（Android 10以降はロール選択画面が出ます）。
3. うまくいかない場合は、端末の設定 → アプリ → デフォルトのアプリ → ホームアプリ から Smart Display を選んでください。

ホームに設定すると、ホームボタンを押すたびにこのアプリの時計画面に戻ります。戻るボタンでは終了しません（時計画面へ戻ります）。

## キオスク（他のアプリを開けなくする）について — 正直な制限

- キオスクは既定ONです。機能一覧（APPS）には内部機能とストアモジュールしか出ず、ニュース見出しをタップしてもブラウザは開きません（要約＋QRコード表示）。モジュール内の外部リンクも開きません。メモの共有もキオスクONの間はできません。
- **ただし、通常のランチャーだけでは他のアプリを完全に止めることはできません。** 通知や「最近使ったアプリ」などから他のアプリへ移動できてしまう場合があります。
- 完全に固定したい場合は、次のどちらかが必要です。
  - **画面固定（スクリーンピニング）**: SETTINGS →「Screen pinning 画面固定を開始」。システムの確認画面が出ます。解除は端末の操作（戻る＋最近使ったアプリの長押し等）か、設定の「固定を解除」から行えます。端末側で画面固定が無効になっている場合は、端末の設定 → セキュリティ → 画面固定 をONにしてください。
  - **Device Owner**: 初期化した端末に `adb shell dpm set-device-owner com.sakai.smartdisplay/.AdminReceiver` で設定すると、画面固定が完全なキオスク固定（lock task）になります。初期化とPC作業が必要な上級者向けの方法です。
- 設定画面の保護には、SETTINGS → LOCK & KIOSK → **Settings PIN**（4桁）も使えます。設定すると、設定画面を開く前にPIN入力を求めます。**PINを忘れると設定を開けなくなります**（その場合はアプリのデータを消去すると初期化できます。メモも消えるので注意）。

## 設定でできること

設定タブは項目別カテゴリの一覧になっています。カテゴリをタップするとその設定画面へ進み、左上の戻るボタン（または端末の戻る）で一覧に戻ります。各カテゴリ行の右側に現在値の要約（テーマ、スリープ時刻など）が出ます。

- HOME & WIDGETS: ホームに表示するウィジェットの表示/非表示と順番（↑↓）。既定は天気＋次の予定
- DISPLAY & WALLPAPER: **Animations（軽いアニメーションON/OFF）**、**Navigation（Bottom bar / Left menu。下バー表示でも左メニューは常に出ます）**、テーマ Light / Dark / Auto / **Schedule**（Light at / Dark at の時刻で自動切替、深夜またぎ可）、壁紙（SKY 空＝太陽・月の実位置 / Native Mist / Warm Dusk / Dark / Midnight / ギャラリーの写真）、テーマカラー（Amber / Sakura / Mint / Ocean / Violet / Mono）、常時点灯、24時間表示、秒表示、無操作で自動スリープ（分、0で無効）
- SLEEP & WAKE: **Sleep at**（毎日その時刻に実消灯）/ **Wake at**（毎日その時刻に点灯してホーム表示）のON/OFFと時刻、次回時刻の表示、今すぐスリープ、**画面消灯の許可**（端末管理者／ユーザー補助サービスの状態と有効化）、正確なアラームの許可（通知は使いません）
- WEATHER & NEWS: 場所（既定は**端末の位置情報**。都市プリセット 東京/大阪/名古屋/札幌/福岡/仙台/京都/那覇、緯度・経度の手入力にも切替可）、ニュースの表示ON/OFF（MENU APPSのNEWS追加／削除と同じ）、**Yahoo!ニュースのカテゴリ**（主要／国内／国際／経済／エンタメ／スポーツ／IT／科学／地域）、自動更新間隔（既定5分）
- CALENDAR: **Google ON/OFF**（方式: 端末 / iCal URL、カレンダー権限、iCal非公開URL）と**Apple ON/OFF**（Apple ID＋アプリ用パスワード、接続テスト）。両方ONで統合表示
- FOCUS & TIMER: 集中・休憩・長い休憩の分数、何回ごとに長い休憩か、通常タイマーの分・秒
- LOCK & KIOSK: キオスクON/OFF、**Skip lock screen（ロック画面を表示しない）**、デフォルトホーム設定、画面固定の開始/解除、Settings PIN
- MENU APPS: メニュー項目の追加／削除／並び替え（↑↓）。最大9個で、タブ機能・STORE・インストール済みモジュールから選べます。HOME・FOCUS・SETTINGSは常時表示（9枠中3枠）。即時反映され、下バー・左メニュー・横スクロール・機能一覧に反映されます
- PC CONTROLLER: PC管理ソフト PCController.exe への接続（QR読み取り／IP・ポート・トークン手入力／接続テスト／接続解除）、SmartDisplay設定のPC同期ON/OFFと今すぐ同期。トークンは端末内保存のみ
- UPDATE: 更新チェックとインストール、ストアのカタログURL変更（下記）
- ABOUT: バージョンとフォント読み込み状態

設定は端末内に保存され、再起動後も保持されます。変更は即時反映されます。

## ロック画面を表示しない・自動スリープ／点灯

- SETTINGS → LOCK & KIOSK → **Skip lock screen** をONにすると、画面点灯時にロック画面を挟まずこのアプリ（ホーム）を直接表示します。
- **正直な制限: PIN・パターン・指紋などの安全なロックは、アプリから解除できません。** その場合は端末の設定 → セキュリティ → 画面ロックを「なし」または「スワイプ」にしてください。そのうえでSkip lock screenをONにすると、点灯→即ホームになります。Device Ownerの場合はロック画面自体を無効化します。
- SETTINGS → SLEEP & WAKE で **Sleep at / Wake at** の時刻を設定すると、毎日その時刻に画面消灯／点灯してホーム表示を行います。無操作スリープと「今すぐスリープ」も同じ消灯になります。端末の再起動後も自動で再登録されます。
- **画面消灯の許可**: Androidでは通常のアプリが勝手に画面を消せないため、次のどちらかが必要です（どちらか一方でOK）。
  1. **端末管理者**: 同じ設定画面のボタンから有効化します（ロック以外の管理はしません。無効化も同じ画面からできます）。
  2. **ユーザー補助サービス**: 設定画面のボタン → ユーザー補助 → インストール済みアプリ → 「Smart Display 画面消灯」をONにします。消灯専用のサービスで、画面の内容は読み取りません（Android 9以降）。
  どちらも未設定の間は、真っ暗な画面（薄く起動中）＋「消灯するには許可が必要」の案内と設定ボタンが表示されます。
- **点灯・スリープで通知は一切出ません**（通知権限自体を持っていません）。点灯はアラームでアプリを直接起動し、WakeLockで画面を点けてホームを表示します。Android 12以降は正確なアラームの許可が必要な場合があります（設定画面に案内ボタンが出ます）。
- **正直な制限（点灯）**: Androidのバックグラウンド起動制限により、アプリが完全に終了している状態や、メーカー独自の省電力機能が強い端末では、点灯時刻に画面は点いてもアプリが前面に出ない場合があります（その場合はロック解除後にホームとして表示されます）。このアプリをデフォルトホームに設定し、常時点灯／キオスク運用している通常の状態では問題なく点灯します。通知を使った回避は行いません。

## カレンダーの使い方（Google＋Apple、同時表示可）

設定 → CALENDAR でGoogleとAppleをそれぞれON/OFFできます。両方ONのときは
予定を時刻順に統合し、出典（Google / Apple）を小さく表示します。
ホームの「次の予定」「今日の予定」ウィジェットも統合結果を使います。

### Google A. 端末のカレンダー（既定）

Googleアカウントのカレンダーがこの端末に同期されていれば、その予定を読みます。
初回はカレンダー権限の許可が必要です（CALENDAR画面か設定のボタンから）。
予定が出ない場合は、端末の設定 → アカウント → Google → カレンダーの同期がONか確認してください。

### Google B. iCal非公開URL

1. PCのGoogleカレンダー → 設定 →「マイカレンダーの設定」→ 対象カレンダー →「カレンダーの統合」→ **「iCal形式の非公開URL」** をコピーします。
2. アプリの SETTINGS → CALENDAR で「iCal URL」を選び、URLを貼り付けて「保存して取得」を押します。
3. このURLは秘密情報です。他人に教えたり公開したりしないでください。

### Apple（iCloud CalDAV）

1. ブラウザで **appleid.apple.com** にサインインします。
2. 「サインインとセキュリティ」→「アプリ用パスワード」→「アプリ用パスワードを生成」
   （名前は Smart Display など）。**Apple IDの通常パスワードは使えません。**
3. アプリの SETTINGS → CALENDAR で Apple をONにし、Apple ID（メール）と
   アプリ用パスワードを入れて「Save & Test 保存して接続テスト」を押します。
   カレンダー名の一覧が出れば接続できています。
4. iPhone等でiCloudカレンダーがONになっていることも確認してください。

パスワードはこの端末の中だけに保存され、iCloud（caldav.icloud.com とその
リダイレクト先 *.icloud.com）への接続以外には送りません。ログにも出しません。
接続はCalDAV専用のHTTPSクライアントで行います（Android標準の通信ではCalDAVの
PROPFIND / REPORT メソッドを送れないため。v1.6で修正）。
認証に失敗したときは「アプリ用パスワードを確認してください」という案内が出ます。

繰り返し予定は「毎日」「毎週（曜日指定含む）」「毎月（同日／日付指定／第n曜日）」
「毎年」の基本形に対応し、表示期間（今日＋7日）の中で展開します。
タイムゾーン指定（TZID）・終日・DURATIONにも対応します。
**制限**: 例外日（EXDATE）は対応しますが、繰り返しのうち1回だけ変更された予定
（RECURRENCE-IDの上書き）は、変更前と変更後の両方が出る場合があります。
対応していない繰り返し形式は最初の1回だけ表示されます。
実アカウントでのiCloud接続はまだ未検証です（応答解析は単体テストで検証済み）。

## 権限の理由

| 権限 | 理由 |
|---|---|
| インターネット | 天気・ニュース・iCal・アップデートの取得、同じWi-Fi内のPC Controllerへの接続 |
| カメラ | PC Controllerの接続用QRコードを読み取るためだけに使います（撮影・保存はしません） |
| カレンダーの読み取り | 端末方式で予定を表示するため（書き込みはしません） |
| 位置情報（おおよそ/正確） | 天気を端末の現在地で表示するため（既定。設定で都市／緯度・経度に切り替えると使いません） |
| バイブレーション | タイマー終了の通知 |
| 不明なアプリのインストール | アプリ内アップデートで新しいAPKをインストールするため |
| 再起動時の起動 | 再起動後もスリープ／点灯／テーマ切替のアラームを再登録するため |
| 正確なアラーム | スリープ／点灯／テーマ切替を指定時刻ちょうどに行うため（許可がない場合は数分ずれることがあります） |
| スリープ防止（WakeLock） | アラーム時刻に短時間だけ端末を起こすため |
| 端末管理者（任意） | スリープ時刻に画面を実際にロック（消灯）するため。有効化は設定画面から任意で、ロック以外の管理はしません |
| ユーザー補助サービス（任意） | 同じく画面消灯のためだけに使います。画面の内容は読み取りません（canRetrieveWindowContent=false） |

他のアプリの一覧取得（QUERY_ALL_PACKAGES）は使いません。

## ストア（機能一覧のSTORE）— アプリ内モジュール

今後の機能追加の方針は次のとおりです。

- **多くの人に必要な機能**は、本体アップデートで普通に追加します。
- **一部の人に必要な機能**は、ストアからモジュールとして追加ダウンロードできるようにします。

STOREは既定では機能一覧（APPS）の中にあります。設定 → MENU APPS でメニュー（下バー／左メニュー）にも追加できます（スワイプ画面には出ません）。
GitHubのカタログ
`https://raw.githubusercontent.com/renitiyt/smart-display-launcher/main/store/catalog.json`
（設定 → UPDATE で変更可能、httpsのみ）を読んで、追加機能の一覧を表示します。

モジュールは**単一HTMLファイル（CSS/JSインライン）**です。Installすると
アプリ内部 `files/modules/<id>/` に保存され「インストール済み」になります。
Openでアプリ内の全画面（Nativeヘッダー＋戻るボタン付き）でWebView実行されます。
**別のアプリは増えません。** Update（新しいversionCode）/ Uninstall（内部ファイルと
保存データの削除）にも対応します。インストール済みモジュールは機能一覧の格子にも表示され、
そこから直接開けます。

安全性の約束:

- 取得はhttpsのみ。サイズ上限4MB。HTMLとして検証できないものは保存しません。
- モジュール内の外部リンクは開きません（httpsの画像等の読み込みは許可）。
  例外は `soundcloud` モジュール（公式プレイヤーのiframe
  `w.soundcloud.com`、サブフレームのみ）と `jamendo` モジュール
  （`api.jamendo.com` と音声／画像配信の `*.jamendo.com`）だけです。
  Client IDを使うAPIホストはそのモジュール専用で、他のモジュールからは
  遮断されます。メインフレームが外部へ遷移することはありません。
- JSブリッジは最小限です: `SmartDisplay.getTheme()`（"light"/"dark"）、
  `SmartDisplay.storageGet(key)` / `storageSet(key, value)`（モジュール専用ストレージ）、
  `SmartDisplay.getThemeColor()`（テーマカラーのJSON）、
  `SmartDisplay.close()`。それ以外の端末機能には触れません。
  テーマカラーはCSS変数 `--sd-accent` / `--sd-glow` としても注入されます。
  例外として `soundcloud` モジュールにだけ `SmartDisplay.scanQr()`
  （QRスキャナ起動。表示中のときのみ、結果は `smartdisplay-qr` イベント）と、
  `pc-controller` モジュールにだけ `SmartDisplay.pcConnection()`
  （接続先ホスト／ポート／トークンのJSON文字列、未設定なら空文字）が渡ります。
  他のモジュールには渡りません。pc-controllerモジュールだけ、LAN内PCへのHTTP接続のため
  WebViewの混在コンテンツが許可されます。
- フォントはアプリ側が `@font-face` を注入します。モジュールCSSで
  `'WRCCleanBold'` / `'WRCCleanRoman'` / `'Noto Sans JP'` をそのまま指定できます
  （モジュールにフォントを埋め込む必要はありません）。
- テーマは `<html data-theme="light|dark">` としても渡されます。Nativeデザインの
  色（暖白 `#F6F6F4`、霧 `#DCE5EB`、琥珀 `#F2C97A` / `#B4791F`、ダーク `#0B0B0D` 等）に
  合わせてください。絵文字アイコンは使わないでください。

最初から用意したモジュール:

| モジュール | id | 内容 |
|---|---|---|
| Calculator 電卓 | `calculator` | 四則演算・括弧・% |
| World Clock 世界時計 | `worldclock` | 8都市の現在時刻と東京との時差 |
| WRC Countdown | `wrc-countdown` | WRC次のイベントまでのカウントダウン（自動切替、ホームウィジェット対応） |
| PC Controller | `pc-controller` | PCのStream Deck・音量（マスター／マイク／アプリ別）・Discord操作（ホームウィジェット対応、PCController.exeとQR接続が必要） |
| Unit Converter 単位変換 | `unit-converter` | 長さ・重さ・温度・速度・容量・面積の変換 |
| SoundCloud | `soundcloud` | SoundCloud公式プレイヤーで曲・プレイリスト再生。URL貼り付け・プリセット・お気に入り・リンクQRスキャン再生（保存可）。検索は現在不可（Artist Pro＋OAuthが必要、本体v1.10以降でQR対応） |
| Jamendo | `jamendo` | JamendoのCC音楽を検索・再生。人気・新着・ジャンル・音質/並び順設定・お気に入り。無料Client ID設定が必要（本体v1.10以降） |

旧バージョンのアドオンAPK（電卓・世界時計の別アプリ）が端末に入っていても害はありません。
不要なら端末の設定 → アプリ から削除してください。

### モジュールを追加・更新する手順（作る側／1時間ごとの自動作成ジョブ用）

1. `modules/<id>/index.html` を作ります。
   - `<id>` は小文字英数字・ハイフン・アンダースコアのみ（例: `wrc-countdown`）。フォルダ名になります。
   - 単一HTMLで完結させます（CSS/JSインライン。画像はBase64埋め込みかhttps読み込み）。
   - `<!DOCTYPE html>` で始まり `</html>` で終わること。4MB以下（目安は数十KB以内）。
   - デザインはNative準拠（上記）。基本英語・詳細日本語。見出し・大きな数字は
     `WRCCleanBold`、本文は `WRCCleanRoman` + `Noto Sans JP`。
   - 保存が必要な場合は `SmartDisplay.storageGet/Set` を使います（localStorageにも依存しない）。
   - 外部リンク・外部QR API等への送信は禁止。日程等の事実データは確認できたものだけ入れ、
     不明な日付を捏造しないこと。
2. `modules/catalog.json` にエントリを追加します（更新時は `versionCode` を必ず上げます）。

   ```json
   {
     "id": "calculator",
     "name": "Calculator",
     "nameJa": "電卓",
     "description": "A simple calculator.",
     "descriptionJa": "シンプルな電卓です。",
     "versionCode": 1,
     "versionName": "1.0",
     "moduleUrl": "https://raw.githubusercontent.com/renitiyt/smart-display-launcher/main/store/calculator.html.b64",
     "encoding": "base64",
     "icon": "calculator",
     "category": "Tools",
     "addedAt": "2026-12-19"
   }
   ```

   - `icon` はアプリ内蔵の線画アイコン名から選びます:
     `clock weather news calendar focus notes settings store grid calculator globe flag
     battery lock download refresh check close back chevron play pause pin trash eraser
     undo redo save share standby plus reset bolt pc qr volume mic mic-off discord`。
   - `category` は自由な短い英語（例: Tools / Sports / Life）。
     ストアのジャンルタブはcategoryから自動生成されます（Tools=ツール、Sports=スポーツ、
     Life=暮らし、PC、Music=音楽、Games=ゲーム、Health=健康、Study=学習など日本語ラベル付き）。
   - `addedAt` は**必須**です。追加した日付を `yyyy-MM-dd` で入れてください
     （ストアのNEW新着タブの並び順に使います。更新時は元の追加日のままでOK）。
   - `iconImage`（任意）: 画像アイコンを使う場合に `data:image/png;base64,...` 形式で
     入れます（128〜256px程度、20KB以下目安）。ストア一覧・機能一覧・メニューで
     線画アイコンの代わりに表示されます。無い場合は `icon` の線画アイコンが使われます。
3. `./build-modules.sh` を実行します。`github-dist/store/<id>.html.b64`（Base64テキスト）と
   `github-dist/store/catalog.json` が生成されます。
4. `github-dist/store/` の中身をリポジトリ `renitiyt/smart-display-launcher` の
   `store/` フォルダへpushします。
5. タブレットで機能一覧 → STORE →「Refresh 更新」を押すと表示されます。
   Install → Open で開けること、機能一覧にも出ることを確認してください。

ホームウィジェット対応モジュール（任意）: カタログエントリに `widget` を付けると、
インストール後に設定 HOME WIDGETS に現れます。対応しているのはカウントダウン型と
PC Controller型（`"widget": {"type": "pc-controller"}`、接続状態＋開く／ミュートボタン）です。

```json
"widget": {
  "type": "countdown",
  "logo": "wrc",
  "events": [
    {"name": "Rallye Monte-Carlo", "nameJa": "モンテカルロ", "place": "Monaco & French Alps",
     "start": "2027-01-21T00:00:00+01:00", "end": "2027-01-24T23:59:59+01:00",
     "logo": "monte-carlo"}
  ]
}
```

- `events` は開始順。現在時刻から「開催中ならそのイベント、終わっていれば次のイベント」を
  自動選択します。全イベント終了後は「次のイベントは未定」を表示します。
- `logo` はアプリ内蔵ロゴ名（現在 `wrc` / `monte-carlo`）。素材が無いイベントは `""` にして
  イベント名テキストで表示します（無理に画像を作らない）。
- モジュールHTML側にも同じイベント一覧を持たせ、両方を同期してください
  （WRCモジュールが雛形です）。


## PC Controller API仕様（タブレット／モジュール共通）

PC側 `PCController.exe` は既定ポート8890でHTTPサーバーを立てます。
全APIにヘッダー `X-PC-Token: <トークン>` が必要です（QRペイロード:
`{"app":"pc-controller","v":1,"name":"PC名","host":"192.168.x.x","port":8890,"token":"..."}`）。
CORSはモジュールWebViewからの取得に必要な範囲で許可します。接続先はLAN内のみ想定で、
ポート開放はしないでください。

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/ping` / `/api/status` | `{ok,app,version,pc,discord:{running,muted,deafened}}` |
| POST | `/api/discord/mute` | PCのDiscordミュート切替（状態JSONを返す） |
| POST | `/api/discord/launch-toggle` | Discord起動／前面化／最小化 |
| POST | `/api/discord/sync-state` | `{muted}` 表示状態だけ同期（キー送信なし） |
| GET | `/api/deck` | `{ok,buttons:[{id,label,labelJa,icon,color}]}` |
| POST | `/api/deck/press` | `{id}` ボタン実行（起動／URL／ホットキー／メディア／音量／Discord等） |
| GET | `/api/audio` | `{ok,master:{volume,muted},mic:{volume,muted},sessions:[{id,name,volume,muted}]}`（volumeは0〜100） |
| POST | `/api/audio/master` / `/api/audio/mic` | `{volume?,muted?}` 更新後audioを返す |
| POST | `/api/audio/session` | `{id,volume?,muted?}` アプリ別音量 |
| GET | `/api/settings/profile` | `{ok,updatedAt,settings}` SmartDisplay設定プロファイル |
| PUT | `/api/settings/profile` | `{updatedAt,settings}` 後勝ち保存。古い場合は現行を返す |

設定プロファイルのキー: `themeMode`（auto/light/dark/schedule）、`lightAt`/`darkAt`/`sleepAt`/`wakeAt`
（"HH:MM"、sleep/wakeは空文字でOFF）、`navMode`（bottom/left）、`menuApps`（id配列・最大9）、
`homeWidgets`（表示するid配列）、`wallpaper`（プリセット名）、`weatherPlace`（都市名）、
`newsCategory`、`animations`（bool）。秘密情報と端末固有データは含めません。

## アップデート手順

アップデートはGitHub経由です。既定の更新マニフェストURLは
`https://raw.githubusercontent.com/renitiyt/smart-display-launcher/main/update.json`
（設定画面で変更可能）です。

### 使う側（タブレット）

1. Museに「スマートディスプレイをアップデートして」と指示します（Museが新しいAPKと`update.json`をGitHubリポジトリに置きます）。
2. タブレットで SETTINGS → UPDATE → **「Check for update 更新をチェック」** を押します。
3. 新しいバージョンがあれば内容が表示されます。**「Install インストール」** を押すとダウンロード→検証→インストーラが開きます。
4. 初回だけ「不明なアプリのインストール」の許可を求められることがあります。その場合は開いた設定画面でSmart Displayを許可し、もう一度「Install」を押してください（ダウンロード済みファイルを使うので再ダウンロードはしません）。
5. インストール後、時計画面のバージョン表示が上がっていることを確認してください。

APKのURLを直接貼り付けてインストールすることもできます（`.b64`で終わるURLはBase64として扱います。`?token=...` のようなクエリ付きでも判定できます）。
現在と同じか古いバージョンは、安全のためインストールできません（理由が画面に表示されます）。

### 作る側（Muse / 開発者）

GitHub連携ではバイナリAPKをそのままpushできないため、APKをBase64テキスト化して置きます。

1. `android/AndroidManifest.xml` の versionCode / versionName と、MainActivityの `VERSION_CODE` / `VERSION_NAME` を上げます。
2. `./build.sh` でAPKをビルドします（**署名キーは `android/smartdisplay.keystore` を必ず使い続けてください。キーが変わると上書きインストールできません**）。
3. APKをBase64化します（改行入りでOK。アプリはストリーミングでデコードします）。

   ```sh
   base64 -w 76 dist/SmartDisplay-vX.Y.apk > SmartDisplay.apk.b64
   ```

4. リポジトリ `renitiyt/smart-display-launcher` の直下に `SmartDisplay.apk.b64` と `update.json` をpushします。

   ```json
   {
     "versionCode": 5,
     "versionName": "1.4",
     "apkUrl": "https://raw.githubusercontent.com/renitiyt/smart-display-launcher/main/SmartDisplay.apk.b64",
     "encoding": "base64",
     "notes": "変更内容をここに"
   }
   ```

   `encoding` を省略した場合は通常のAPK直接ダウンロードとして扱います。

## 既知の制限

- 実機での動作確認はまだ行われていません（ビルドと単体テストのみ検証済み）。特にユーザー補助サービス／端末管理者での実消灯、通知なし点灯、位置情報の許可と地名表示、ストアモジュールのインストールとWebView表示、左メニュー表示、ニュース要約＋QRの実スキャン、QR読み取りとPC Controller接続・音量・Stream Deck実行・設定同期、Yahoo!ニュース実取得、Apple iCloud実アカウント接続は実機確認待ちです。表示の崩れや権限まわりで問題が出たら、画面の表示内容を教えてください。
- ガラス風パネルは半透明＋縁＋影で表現しています（背景ぼかしは低スペック対策のため使っていません）。
- 天気・ニュース・iCalは取得失敗時に理由を表示し、前回のキャッシュがあればそれを表示します。
- ニュースの要約は記事ページのog:description／本文冒頭から抽出します。サイトによっては取得できない場合があり、その場合はRSS説明文と失敗理由を表示します。QRコードは端末内生成（自前エンコーダ、単体テストでデコード検証済み）です。
- 日本語フォントはNoto Sans JPのサブセット（常用範囲＋かな＋英数字）を同梱しています。範囲外の漢字は端末標準フォントで表示されます。
- メモの消しゴムは紙の色で上書きする方式です。

## フォント・データ出典

- 英語: WRCCleanBold（見出し・大きな数字）/ WRCCleanRoman（本文・説明）（提供ファイル）
- 日本語: Noto Sans JP（SIL Open Font License 1.1。ライセンス全文はAPK内 `assets/fonts/NotoSansJP-OFL.txt`）
- 天気: Open-Meteo（https://open-meteo.com/）
- ニュース: Yahoo!ニュース トピックスRSS（https://news.yahoo.co.jp/rss/）
- カレンダー: 端末カレンダー／iCal URL（Google）、iCloud CalDAV（Apple）
- QR読み取り: ZXing core 3.5.3（Apache License 2.0。ライセンス全文はAPK内 `assets/licenses/zxing-LICENSE.txt`）

# physicalFlickKeyboardApp（FFKB: Future Flicking KeyBoard）

スマホのフリック入力を左右分割の物理キーボードに移した自作デバイスと、その周辺一式（ファームウェア・Android アプリ・基板・筐体）のリポジトリです。2020 年 6〜11 月に作られ、最後のコードの更新は 2020-11-05、LICENSE の追加が 2021-07-05 です。

> この README は 2026-11 に、リポジトリの中身と作者のブログ記事を読んで書き起こしたものです。ビルドや実機での動作は確かめていません。確かめていない事柄は「未確認」と書いています。

## 概要

### 何を作ったか

- 左手ユニット：12 個のキーで「あ・か・さ・た・な・は・ま・や・ら・（小/濁）・わ・（記号）」の行を選ぶ。
- 右手ユニット：アナログジョイスティックを倒す向きで「い・う・え・お」の段を選び、決定スイッチで「あ」段を確定する。ジョイスティックがスマホのフリック操作の代わりになる。
- 左手 → 右手は ESP-NOW で 1 バイトのキー番号を送る。右手は BLE キーボード（HID）としてスマホや PC につながり、ローマ字（例: `ka`, `ge`, `xtu`）を打つ。かな漢字変換は接続先の IME が受け持つ。
- Android アプリはメモ帳で、入力欄に増えた文字を TextToSpeech で読み上げる。画面を見ずに入力内容を耳で確かめるためのもの。

### 狙い（ブログより）

- 「前を向いて歩きながら、声を出さずにメモを取れる」入力装置。歩きスマホで下を向く危険を減らす。
- 画面を見ずに打てる直感性（フリックに慣れた人ならブラインドタッチを覚えやすい）、両手が自由に動かせる安全性、耳で入力内容を確かめられること、の 3 点を両立させる。
- 電子工作コンテスト GUGEN2020 に応募した（本選は落選、と 2020-11-06 の記事にある）。

## 構成

| フォルダ | 役割 |
| --- | --- |
| `futureFlickKeyboard_ino/leftHand/leftHand/` | 左手ユニット（ESP32）。キーマトリクスを読み、ESP-NOW で右手へキー番号 1〜12 を送る。 |
| `futureFlickKeyboard_ino/rightHand/rightHand2/` | 右手ユニット（ESP32）の現行版。ESP-NOW でキー番号を受け、ジョイスティックと組み合わせてローマ字を BLE キーボードとして出力する。T-vK/ESP32-BLE-Keyboard の一部ファイルを同梱。 |
| `futureFlickKeyboard_ino/rightHand/rightHand/` | 右手ユニットの旧版。Bluetooth Serial（SPP）で文字番号（wordIndex）を送る。 |
| `futureFlickKeyboard_ino/futureKeyboard/` | 最初期の M5Stack 版（1 台で左右の入力を読み、LCD 表示と Bluetooth Serial 送信）。 |
| `futureFlickKeyboardApp/` | Android アプリ（Java）。メモ一覧（`MainActivity`）と編集画面（`editor2`：現行、`editor`：旧 SPP 受信版）。 |
| `futureKeyboardPCB/futureKeyboard/` | KiCad 5.1.5 の基板データ。`leftHand.sch` / `lefthand.kicad_pcb`、`rightHand.sch` / `righthand.kicad_pcb`、ガーバー（`lefthand/`, `righthand/`）。`futureKeyboard.*` は上下段をつなぐ旧い/別の基板と見られる（未確認）。 |
| `stl_files/` | 3D プリント用の筐体。`lefthand/`（body_*）、`righthand/`（base, battery, caseHead, gripParts, joyHead）。元の 3D CAD データはリポジトリにない。 |

開発の流れ（ブログと git log より）：M5Stack 1 台の試作（`futureKeyboard.ino`、2020-07）→ Bluetooth Serial でアプリへ文字番号を送る版（2020-08〜09）→ 左右を ESP32 ×2 に分け、ESP-NOW + BLE キーボード化（`leftHand.ino` / `rightHand2.ino`、2020-10〜11）。

## ハードウェア

### マイコン・部品

2020-11-06 の紹介記事の部品表と、回路図（`leftHand.sch` / `rightHand.sch`）から拾ったもの。

- マイコン：ESP-WROOM-32 × 2（左右に 1 個ずつ。フットプリント `akizukit:ESP-WROOM-32`）
- キースイッチ：Kailh ロープロファイル × 20（左右各 10。記事）、無刻印 1U キーキャップ
  - 回路図上の `SW_Push` は左 16・右 7。フットプリント `akizukit:keySwitch` は左右合計 15、`akizukit:SMD_SW` は 8。記事の個数と回路図の対応は未確認。
- アナログジョイスティック × 1（右手。GPIO34 / 35 で読む）
- フルカラー LED WS2812B（回路図では左右各 4。ファームウェアは GPIO13、左は `NUMPIXELS 6`、右は 4）
- スピーカ（左右の回路図に各 1。2SC1815 で駆動）。ファームウェアからは使っていない
- 電源：スライドスイッチ、三端子レギュレータ（回路図のシンボル名は `ume-boshi:AMS1117-1.5`、フットプリント SOT-223。実際の出力電圧の品番は未確認）、電解コンデンサ、ダイオード
- コネクタ：XH（EH）2 ピン、表面実装 1 列ピンヘッダ（上下段の接続）
- バッテリー：品番の記載なし（未確認）。筐体に `battery.stl` がある
- 抵抗：記事では「100Ω と 2.2kΩ のみ」とあるが、回路図の値は 1k と 100。どちらが実装品か未確認

### 基板

- KiCad 5.1.5 で設計（`*.kicad_pcb` 冒頭のヘッダ）。左右とも上下 2 段構成で、表面実装ピンヘッダで段間をつなぐ（記事）。
- 現在の基板は version 2（version 1 は寸法を間違えて発注、と記事にある）。ガーバーは 2020-09-25 出力（`lefthand/Lefthand.txt`）。
- 発注先の基板メーカーは未確認。
- 基板データは InventHub にも置かれている：https://inventhub.io/umeboshi/futureKeyboard/
- 自作ライブラリ `akizukit`（フットプリント）と `ume-boshi`（シンボル）はリポジトリに含まれていない。`sym-lib-table` も `.gitignore` で除外されている。

### 筐体

- `stl_files/` の STL を 3D プリンタで出力する。使った 3D CAD ソフトと元データは未確認。

## ビルド手順（コードから読み取れる範囲）

### ファームウェア（Arduino IDE）

| 項目 | 内容 |
| --- | --- |
| ボード | ESP32 系（ESP-WROOM-32）。Arduino IDE の ESP32 ボード定義（arduino-esp32）を使う。ボード名の選択肢と arduino-esp32 の版は未確認。 |
| パーティション | 右手は Wi-Fi（ESP-NOW）と BLE を同時に使うため、`Huge APP` か `No OTA` 系のパーティション設定が要る（2020-11-06 の記事）。 |
| ライブラリ | `Adafruit_NeoPixel`（左右）。右手は T-vK/ESP32-BLE-Keyboard（https://github.com/T-vK/ESP32-BLE-Keyboard）。版は未確認。M5Stack 版は `M5Stack` と `LovyanGFX`。 |
| シリアル | 115200 bps |

書き込みの手順：

1. 右手（`rightHand/rightHand2/rightHand2.ino`）を書き込み、シリアルに出る `AP MAC:` の値を控える。
2. 左手（`leftHand/leftHand/leftHand.ino`）の `slaveMAC`（28 行目）を 1 の値に書き換えて書き込む。
3. スマホ／PC で BLE デバイス `FFKB`（`BleKeyboard.h` 101 行目の既定名）とペアリングする。

注意：`rightHand2/` には `BleConnectionStatus.h` / `.cpp` と `KeyboardOutputCallbacks.cpp` がなく、このままではビルドできないはず（未確認）。ESP32-BLE-Keyboard ライブラリを別に入れるか、足りないファイルを補う必要がある。

### Android アプリ

| 項目 | 値（ファイル） |
| --- | --- |
| Android Gradle Plugin | 4.0.1（`futureFlickKeyboardApp/build.gradle` 8 行目） |
| Gradle | 6.1.1（`gradle/wrapper/gradle-wrapper.properties`） |
| compileSdk / targetSdk / minSdk | 29 / 29 / 27（`app/build.gradle`） |
| buildTools | 29.0.3 |
| applicationId | `com.example.btserialtest` |
| 言語 | Java（Kotlin 拡張の navigation-ktx を依存に含むが Kotlin のコードはない） |
| リポジトリ | `google()`, `jcenter()` |

Android Studio で `futureFlickKeyboardApp/` を開いてビルドする想定。JDK の版、当時の Android Studio の版、現在の環境でそのまま通るかは未確認（`jcenter()` は新規公開が止まっているため、依存の解決に失敗する可能性がある）。

使い方（ブログより）：アプリで新規メモを開き、入力欄にフォーカスした状態で FFKB から打つ。IME が変換した文字が入力欄に入り、0.5 秒ごとに増えた分が読み上げられる。日本語の読み上げには端末側で日本語の TTS 音声を有効にしておく。

## ブログ記事（作者: ume-boshi「机上の空論主義者」）

- 2020-06-28 前を向いて歩きながら入力できるデバイスの製作計画 — https://ume-boshi.hatenablog.jp/entry/2020/06/28/231119
- 2020-07-25 【M5stack】物理フリック入力キーボードの途中段階 ～第1弾～ — https://ume-boshi.hatenablog.jp/entry/2020/07/25/090000
- 2020-10-22 【M5stack，Android】物理フリック入力キーボードの途中段階 ～第2弾（Bluetooth Serial通信編）～ — https://ume-boshi.hatenablog.jp/entry/2020/10/22/080000
- 2020-11-06 【ESP32，Android】物理フリック入力キーボードの紹介【ガチ自作キーボード】 — https://ume-boshi.hatenablog.jp/entry/2020/11/06/080000
- カテゴリ「自作キーボード」 — https://ume-boshi.hatenablog.jp/archive/category/%E8%87%AA%E4%BD%9C%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89

記事中の動画：第1弾 https://youtu.be/sXWR_7lX0Fk 、第2弾 https://youtube.com/watch?v=Cmzw-HlM80g 、紹介 https://youtu.be/Saq2Xns5YM8

記事中の GitHub リンクは `taketake25/physicalFlickKeyboardApp`（現在の origin は `umeboshilab/physicalFlickKeyboardApp`）。第1弾の記事は別リポジトリ `taketake25/physicalFlickKeyboard` を指している。

## 未完の点・再開するときの課題

### ファームウェア

- **右手のビルドに必要なファイルが欠けている**：`rightHand2.ino` 5 行目が `BleKeyboard.h` を読み、`BleKeyboard.cpp` 10〜11 行目が `BleConnectionStatus.h` と `KeyboardOutputCallbacks.h` を読むが、`BleConnectionStatus.*` と `KeyboardOutputCallbacks.cpp` がない。`.gitignore` 95〜103 行目がこれらのライブラリファイル名を除外している。同梱するかライブラリ依存にするかを決め、版を固定する。
- **左手が右手の MAC アドレスを直書きしている**：`leftHand.ino` 28 行目 `slaveMAC`。基板を替えるたびに書き換えが要る。`ScanForSlave()`（66〜123 行目）はあるが呼ばれていない（251 行目がコメントアウト）。速度の都合で直書きにした、と 2020-11-06 の記事にある。設定方法を README か設定ファイルに出すか、初回だけスキャンして保存する仕組みにする。
- **左手のピン定義が重なっている**：`leftHand.ino` 6〜7 行目 `button1 32` / `button2 33` と 10〜11 行目 `r3 32` / `r4 33` が同じ GPIO。`button1/2` は `pinMode` 以外で使っていない。回路図と照合して整理する。
- **右手の削除キーとスペースキーの割り当てがコメントと逆**：`rightHand2.ino` 307〜308 行目で `back` ピンは `'\b'`、`conv` ピンは `' '` を作るが、317〜318 行目で `' '` は `KEY_BACKSPACE`、`'\b'` は `0x20`（スペース＝IME の変換）を送る。結果として back ピン→スペース、conv ピン→バックスペースになる。89〜91 行目のコメント（back=消す、conv=スペース）と合わない。意図どおりか実機で確かめ、名前をそろえる。
- **や行の小文字切り替えの条件が意図と違う**：`rightHand2.ino` 241 行目 `beforeInput[1]!='i' || beforeInput[1]=='e'` は「い」以外すべてで真になり、コメントの「やゆよのみ」と合わない。
- **小文字・濁点の処理で NUL を送る可能性**：`rightHand2.ino` 264〜265 行目は `w[1]` が 0 でも `bleKeyboard.write(w[1])` を呼ぶ（あ行の小文字化など）。また 266 行目で `beforeInput[1]` を更新していない。実機で「ぁ」「っ→づ」などの連続操作を確かめる。
- **スピーカと LED を使っていない**：回路図にスピーカと WS2812B があるが、ファームウェアは起動時に LED を点けるだけで、`spk`（`rightHand2.ino` 10 行目）は未使用。入力フィードバック（音・光）に使うか決める。
- **パーティション設定がリポジトリに残っていない**：`Huge APP` / `No OTA` が必要なことは記事にしか書かれていない。arduino-cli 用の設定や PlatformIO の `platformio.ini` にまとめると再現しやすい。
- **旧版コードの整理**：`futureKeyboard/futureKeyboard.ino`（M5Stack 版）と `rightHand/rightHand/rightHand.ino`（SPP 版）は現行構成では使わない。残すなら README に「旧版」と書くか `legacy/` に移す。

### Android アプリ

- **ビルド環境が古い**：AGP 4.0.1 / Gradle 6.1.1 / compileSdk 29 / `jcenter()`（`build.gradle` 5・8・15 行目、`app/build.gradle` 4〜11 行目）。現行の Android Studio と targetSdk の要件に合わせて上げる。
- **メモ一覧が戻るたびに重複する**：`MainActivity.java` 129〜170 行目の `onResume()` が `mList` を消さずに追加している。
- **削除がタイトル一致で行われる**：`MainActivity.java` 172〜212 行目 `deleteFile()` はファイル名ではなく 1 行目のタイトルで探すため、同じタイトルのメモがあると別のファイルを消しうる。リスト側は `filename` を持っているのでそれを使う。一致して break する経路（195〜198 行目）ではストリームが閉じられない。
- **読み上げスレッドが止まらない**：`editor2.java` 186〜213 行目の `run()` は `while(true)` で、画面を離れても止まらず、UI スレッド外から `TextView` を読んでいる。`isRunning` は使われていない。毎周「connected.」を表示しており接続状態も表していない。
- **読み上げの質**：IME の未確定ローマ字（例「k」）が読まれる、途中で途切れる、1 文字ずつで発音が崩れる（2020-11-06 の記事）。確定文字だけを読む、まとまりで読むなどの方式を検討する。
- **旧 SPP 画面 `editor.java` が残っている**：`MainActivity` からは `editor2` しか開かない。`editor.java` 47 行目の `DEVICE_NAME "Future Flick Keyboard v0"` は旧 `rightHand.ino` と対になるもの。消すか、旧版として分ける。Android 12 以降でクラシック Bluetooth を使うなら `BLUETOOTH_CONNECT` 権限も要る（`AndroidManifest.xml` は `BLUETOOTH` / `BLUETOOTH_ADMIN` のみ）。
- **パッケージ名が仮のまま**：`com.example.btserialtest`（`app/build.gradle` 9 行目、`settings.gradle` の `rootProject.name = "BTserialTest"`）。
- **IME アプリとの連携**：第2弾の記事で「最終的には IME アプリとセットで完成させたい」とある。`res/layout/keyboard_view.xml` は空の `KeyboardView` だけで、どこからも参照されておらず、IME のコードはない。

### 基板・筐体

- **左右の下段基板が統一されていない**：上段のキースイッチ配置の都合で左右の下段が一致しなかった。交換や同じプログラムの共用のため統一したい（2020-11-06 の記事）。
- **KiCad ライブラリが欠けている**：`akizukit` / `ume-boshi` ライブラリと `sym-lib-table`（`.gitignore` 89 行目）がない。基板を直すにはライブラリの所在を確かめてリポジトリに入れる。KiCad 6 以降で開くとファイル形式の変換が入る。
- **部品表がない**：記事の部品表と回路図の値（抵抗値、レギュレータ、スイッチ数）が食い違う。実機を見て BOM を作る。バッテリーの品番も不明。
- **筐体が持ちにくい**：記事では「言うほど持ちやすくない」こと、部品との干渉、書き込みのたびに分解が要ること、電源スイッチの操作性、ジョイスティックのパッドでサポート材が取れないことが挙がっている。手首バンドでの固定、キーキャップ自作による小型化も今後の案として挙がっていた。元の 3D CAD データがリポジトリにないので、STL から作り直すか元データを探す。

### リポジトリ

- **`.gitignore` が `README.md` を除外している**：103 行目。このファイルは追跡済みなので影響しないが、サブフォルダに README を足すと無視される。ライブラリ除外の意図（95〜103 行目）に合わせて範囲を絞る。
- **ブログのリンク先が旧アカウント**：記事は `taketake25/...` を指している。GitHub のリダイレクトが効くかは未確認。

## ライセンス

GPL-3.0（`LICENSE`）。同梱している ESP32-BLE-Keyboard 由来のファイルのライセンスとの関係は未確認。

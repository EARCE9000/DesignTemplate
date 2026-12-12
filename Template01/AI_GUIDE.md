# 画面作成ガイド（AI向けベーステンプレート）

このフォルダは、社内ツール（EARCE.NET "Simple Wireframe" 系）の**画面デザインを統一するためのベーステンプレート**です。
新しい画面をAIに作らせるときは、**このファイルと `_template/` 一式を渡し、「このテンプレートに従って○○画面を作って」** と依頼してください。

---

## このテンプレートの位置づけ(最初に読む)

**これは、デザインと操作性のテンプレートです。実装の方法を決める物でも、強いる物でもありません。**

- 主眼は、**見た目とボタンの配置などの操作性**です。ワイヤーを検討しなくても、見本の HTML を写せば、画面の見た目と使い勝手がそろう、が目的です。
- 決めること: 色・文字の大きさ・部品の class、画面の骨格、ボタンやアイコンの並べ方、モーダルやポップアップの出し方と閉じ方、言葉づかい。
- 決めないこと: データの取り方、WebAPI の形、サーバーの作り、画面を動かすスクリプトの書き方、使うライブラリ。これらは、作るサービスごとに自由に実装してください。
- 実装の方法(実現方法や内部の作り)は、このテンプレートではなく、各プロジェクトのアーキテクチャの資料で決めます。その資料も、AI に任せて作る進め方の妨げにならないよう、守る動きと安全の決まりにとどめ、書き方やライブラリまでは縛らない想定です。
- 見本の中のデータ(利用者・日時・版の値など)は、見た目を見せるための物です。項目の並びは参考になりますが、データの形を決める物ではありません。
- 見本は、できるだけスクリプトなしで開いて見られるようにしてあります(モーダルやタブは CSS だけで開き閉めする)。これは見本を見るための作りで、サービスの実装もそうしなさい、という意味ではありません。

---

## AIへの基本指示（そのままコピペ可）

> 添付の `_template/` を**唯一のデザイン基準**とすること。
> - CSSは `assets/flexbox.css` → `assets/design.css` → `assets/components.css` の順で読み込み、**新規CSSは極力書かない**。必要な部品は既存クラスを使う。
> - 画面の骨格（ヘッダ / メニューバー / `flex_container > flex_main` / `item_group`）は各テンプレHTMLを踏襲する。
> - 目的に最も近いテンプレを土台に複製して作る:
>   - メニュー/入口 → `template_menu.html`
>   - 検索・絞り込み一覧 → `template_list.html`
>   - Queueレベルの簡易登録(少項目・上入力/下直近一覧) → `template_form_simple.html`
>   - 単票の登録/編集(多項目・セクション分け・2カラム) → `template_form.html`
>   - 管理機能の画面(管理者だけ) → `template_admin.html`
>   - ツール(AI エージェント用の Skill と、公式の CLI などの案内) → `template_tools.html`
> - 独自の色や角丸を新設せず、下記トークン/クラスの範囲で構成する。
> - 見本の HTML の並びと class を写す。動き(データの読み書き、モーダルの開き閉め)と WebAPI は、テンプレートに合わせず、そのサービスの作りに合わせて実装する。

---

## ファイル構成

```
_template/
├─ assets/
│   ├─ flexbox.css       レイアウト土台(box-sizing, flex骨格) ※変更しない
│   ├─ design.css        基本スタイル(ヘッダ/メニューバー/ボタン/item_group) ※変更しない
│   ├─ components.css    共通部品(バッジ/テーブル/フォーム/フィルタ/タイル/モーダル/カード 等)
│   └─ dropzone.js       ファイルD&Dの共通挙動(全 .dropzone を自動初期化)
├─ template_menu.html         メニュー画面
├─ template_list.html         一覧+絞り込み+検索(空状態の例も内包)
├─ template_form_simple.html  簡易登録(Queueレベル): 上で入力・下で直近一覧
├─ template_form.html         単票登録/編集(標準): 多項目・セクション分け・2カラム
├─ template_form_confirm.html 登録内容の確認: form → confirm → 登録 の中間画面
├─ template_detail.html       詳細表示(読み取り専用)+編集/削除、削除確認モーダル内蔵
├─ template_monitor.html      状態モニタ/ダッシュボード: カード+ステータス+自動更新
├─ template_status.html       状態画面: 完了/エラー(403/404/500の例)
├─ template_icons.html        アイコン一覧(SVG のコピー元)と使い方の決まり。知らせ方の部品(確認・エラーのモーダル、APIキーの管理、自分の操作の履歴、右下のポップアップ、コピー、通知の On/Off、メンテナンス中の画面)と、開発モードの表示の見本
├─ template_tools.html        ツール: AI エージェント用の Skill(登録依頼文のコピー・APIキーの発行・登録の手順・ZIP)と、公式ツール(CLI など)の案内。メニューバーの右端から開く
├─ template_admin.html        管理機能の画面: 共通のタブ(利用者/セッション/監査ログ/サーバー)+サービスが足すタブ。サーバーのタブにファイルを詰める(VACUUM)の節
└─ AI_GUIDE.md                このファイル
```

### 画面の使い分けと標準フロー
- 一覧 `template_list.html` → 行の「詳細」→ `template_detail.html` → 「編集」→ `template_form.html`（→確認→完了）／「削除」→ 詳細内のモーダル。
- 登録: `template_form.html` → `template_form_confirm.html` → `template_status.html`（完了）。
- 監視系は `template_monitor.html`、結果/エラー表示は `template_status.html`。
- 管理機能は `template_admin.html`。**入口は右上の歯車(`header_icon_button` の「管理」)だけ**にし、メニューバーには出さない(メニューバーはホームだけ)。

CSSは3枚を**この順**で読み込む（後勝ちで上書きするため順序が重要）:

```html
<link rel="stylesheet" href="./assets/flexbox.css" type="text/css">
<link rel="stylesheet" href="./assets/design.css" type="text/css">
<link rel="stylesheet" href="./assets/components.css" type="text/css">
```

---

## デザイントークン（この範囲で作る）

| 用途 | 色 |
|------|-----|
| アクセント（ホバー/選択） | `#ee7800` |
| ボタンホバー地 | `#ffa500` |
| 登録・主ボタン（青） | `#187FF5` |
| ヘッダ地（黒帯） | `#16160e` |
| メニューバー地 / 見出し | `#2b2b2b` |
| 危険・エラー（赤） | `#d22222` |
| 警告（紫） | `#5a4498` |
| 罫線グレー | `#e8e8e8` / `#d0d0d0` |
| ホバー行 地 | `#fff4e5` |

- フォントサイズは **pt** 基調（見出し18pt / 本文10〜11pt / 補助9pt / バッジ8pt）。
- 角丸は `border-radius: 6〜10px`、バッジは `4px`。
- 文字のボタンは、幅 10em・左右の余白 12px(`components.css` で `design.css` の 8em を上書き)。**1 行に全角 8 文字まで**。
  幅は文字に合わせて広げない。8 文字を超えて収まらないときは `two_lines` を付けて、2 行に折り返し、文字を小さくする(3 行にしない)。
  折り返す位置は意味の切れ目に `<wbr>` を置く(例: `既定値に<wbr>リセット`)。空白で割らせたくないときは `&nbsp;`。2 行でも収まらなければ、名前を短くする。
  行の中・モーダルの中の小さなボタン(`search_btn`・`modal_actions` のボタンなど)は、10em にせず、文字に合わせた幅で 1 行に出す(このテンプレートの CSS もそうしてある)。
  画面を移るリンク(「一覧へ戻る」「編集」)や、モーダルを開く `label` をボタンの形にするときは、色の class に `link_button` を足す(`<a class="cancel_button link_button">`)。`button` と同じ幅 10em・高さ 40px になる。`style` で幅や高さを書かない。見出しの行の右に置くときは `title_actions` で包む。
- 画面の下のボタン(フォーム・確認・詳細)は `page_actions` に並べ、**左の端に戻る側(「一覧へ戻る」「戻る」「クリア」)、右の端に進む側(「確認画面へ」「この内容で登録」「編集」)**。確認のモーダルと同じく、2 つを離す。スマホでは左右の端のまま、2 つで幅を分ける。

### レスポンシブ（スマホ対応済み）
- PC〜タブレット: flex の `flex-wrap` + `min-width` で列が伸縮・折り返し。
- **700px 以下**: `components.css` 末尾の `@media (max-width:700px)` で、
  カードの固定下限幅解除・フォームのラベル上積み・ボタン縦積み・
  フィルタボタンの折り返しを行い、横はみ出しを防止する。
- 幅広テーブルは `.data_table_wrap`（`overflow-x:auto`）で横スクロール。
- 骨格を踏襲すれば新規画面も自動でこの挙動になる（追加CSS不要）。

> 補足: 元の `flexbox.css` にはバグがあり修正済み。
> ① media query のセレクタ誤字 `.flex-container`→`.flex_container`
> ② `.flex_item3` 重複定義 → `.flex_item4` に修正。
> スマホ幅の横はみ出し主因だった `design.css` の `.item_group{min-width:480px}`
> は `components.css` の media query で 700px 以下のみ上書きして無効化している。

---

## 画面の骨格（全画面共通）

```html
<body>
  <div class="header">                                       <!-- 黒帯 左:システム名 / 右:ユーザー名+アイコン -->
    <div class="header_title">{{システム名}}</div>
    <div class="header_actions">
      <span class="header_user">{{ユーザー名}}</span>
      <a href="#" class="header_icon_button" title="APIキー管理" aria-label="APIキー管理"><svg>…</svg></a>
      <a href="#" class="header_icon_button" title="通知" aria-label="通知"><svg>…</svg></a>
      <a href="#" class="header_icon_button" title="管理" aria-label="管理"><svg>…</svg></a>
      <a href="#" class="header_icon_button" title="操作履歴" aria-label="操作履歴"><svg>…</svg></a>
      <a href="#" class="header_icon_button" title="ログアウト" aria-label="ログアウト"><svg>…</svg></a>
    </div>
  </div>
  <div class="flex_menubar"> … ホーム / パンくず … </div>    <!-- 濃灰ナビ -->
  <div class="flex_container">
    <div class="flex_main">
      <div class="item_group"> … カード単位のコンテンツ … </div>
    </div>
  </div>
  <div class="footer">                                       <!-- 黒帯 左:コピーライト / 右:バージョン -->
    <span class="footer_copyright">&copy; {{年}} {{会社名}}</span>
    <span class="footer_version">Ver. {{バージョン}}</span>
  </div>
</body>
```

- ヘッダーの鍵(APIキーの管理)と時計(自分の操作の履歴)は、**押すと、いまの画面の中で広いモーダルを開く。ほかの画面へは移らない**(`href="#"`。閉じたら元の画面のまま)。どの見本にも、2 つのモーダル(`m_apikeys`・`m_history`)をページの下に入れてあり、ヘッダのアイコン(`label for`)で開く。発行した直後の見た目と、ほかの知らせ方の部品は `template_icons.html` にある。歯車(管理)だけは、管理の画面へ移る。
- `header` = 全画面共通のヘッダ。管理・操作履歴・ログアウトなど**たまにしか使わない機能は右上に `header_icon_button`(アイコン)で並べる**。文字ラベルは出さず、`title`(ツールチップ)と `aria-label` に機能名を入れる。SVGは各テンプレHTMLのものをコピーし、権限のない利用者にはボタンごと出さない。**並べる順は APIキー → 通知 → 管理 → 操作履歴 → ログアウト**で、無い機能は詰める。ログアウトは常に右端。ログアウトは確認のモーダルを出さず、押したらすぐ `./logout` へ移る(サービスのセッションを捨てて、トップへ戻す。IdP のログインは残るので、そのまま入り直せる)。見本では、トップの代わりに `template_menu.html` へ移る。
- `footer` = 全画面共通のフッター。固定表示ではなくページ最下部に置く（内容が短い画面では画面下端に付く）。
- `item_group` = 1つの機能ブロック（カード）。見出しは `item_title > .title`。
- 2カラムにしたい時は `flex_container` 内に `flex_main`/`flex_side` を並べる。

---

## 主要コンポーネント早見

### ボタン（`design.css`）
```html
<button class="entry_button">登録</button>     <!-- 青:主アクション -->
<button class="cancel_button">クリア</button>   <!-- 白:副アクション -->
<button class="warning_button">再実行</button>  <!-- 紫:警告 -->
<button class="caution_button">削除</button>    <!-- 赤:危険 -->
```

### ステータスバッジ（`components.css`）
```html
<span class="status_badge pending">pending</span>
<span class="status_badge processing">processing</span>
<span class="status_badge completed">completed</span>
<span class="status_badge failed">failed</span>
<span class="status_badge unknown">unknown</span>
```

### 一覧テーブル
`.data_table` を `.data_table_wrap`（横スクロール）で包む。
行状態の強調は `<tr class="row_failed">` / `row_processing` / `row_completed`。
空値は `<span class="null_val">NULL</span>`。

### フォーム
`form_row > form_field > (form_label + form_value)`。
必須ラベルは `class="form_label required"`（自動で赤い * が付く）。
補足は `<div class="form_hint">`。

**2種類の使い分け:**
- **簡易登録**（`template_form_simple.html`）… Queueレベルの少項目。1画面で「上=入力／下=直近一覧」。
- **単票登録/編集**（`template_form.html`）… 項目が多いマスタ等。`form_section_title` でセクション分けし、`form_row` に `form_field` を2つ並べて2カラムにする（狭幅で自動1カラム）。全幅にしたい項目は `form_row` に1フィールドだけ置く。一覧は同居させず、保存後は一覧画面へ戻す。

**登録専用フォームは確認画面を挟む（form → confirm → 登録）:**
- 入力画面（`template_form.html`）の `<form>` は確認画面（`template_form_confirm.html`）へ POST する。
- 確認画面は入力値を `form_static` で読み取り専用表示し、同じ値を `<input type="hidden">` で保持したまま登録エンドポイントへ送る。
- 確認画面のボタンは「戻る」（入力画面へ、サーバはPOST値で再表示）と「この内容で登録」（entry_button）。
- 確認を挟まない軽い登録は、入力フォームの action を直接登録先にしてよい。
- **確認画面は全項目テキスト表示が標準**。トグル/チェック/ラジオも含め、値は `form_static` でラベル:値の形で見せる（可読性優先。操作部品は「触れそう」で紛らわしいため通常は出さない）。送信値は `<input type="hidden">` で保持する。
- （例外）どうしても部品の見た目で状態を見せたい場合のみ、囲む `form_value` に `readonly` を付け各 `<input>` に `tabindex="-1"` を付けて「色そのまま・操作不可」にできる（標準ではない）。

### トグルスイッチ（ON/OFF）
チェックボックスの代わりに使うスライド式スイッチ（ON=緑・右／OFF=グレー・左、右横にラベル）。
```html
<!-- 固定ラベル -->
<label class="toggle_switch">
  <input type="checkbox" name="opt" value="1" checked>
  <span class="toggle_track"></span>
  <span class="toggle_label">有効にする</span>
</label>

<!-- ON/OFFで状態語が切り替わる(JS不要) -->
<label class="toggle_switch">
  <input type="checkbox" name="is_public" value="1">
  <span class="toggle_track"></span>
  <span class="toggle_label">
    <span class="toggle_on">公開</span>
    <span class="toggle_off">非公開</span>
  </span>
</label>
```
初期ONは `<input>` に `checked`。状態語を切り替えたい時は `toggle_label` 内に `toggle_on` / `toggle_off` を置くと、`:checked` に応じてCSSだけで表示が入れ替わる（例: 受け取る/受け取らない、公開/非公開）。

### ファイル ドラッグ&ドロップ
ドロップ / クリック選択の両対応。選択済みは名前・サイズ・削除×付きで一覧表示。
```html
<div class="form_value">
  <label class="dropzone">
    <input type="file" name="attachments[]" multiple hidden>
    <div class="dz_icon"><svg>…</svg></div>   <!-- Feather paperclip。template_form.html からコピー -->
    <div class="dz_text">ここにファイルをドラッグ＆ドロップ</div>
    <div class="dz_hint">または<span class="dz_browse">クリックして選択</span>（複数可）</div>
  </label>
  <div class="dz_file_list"></div>
</div>
```
`</body>` 直前で `<script src="./assets/dropzone.js"></script>` を読み込む（全 `.dropzone` を自動初期化）。DataTransfer で `input.files` を同期するのでそのまま送信可。単一ファイルなら `multiple` を外す。確認画面では**ファイル名をテキスト表示**する（全項目テキスト方針）。

### アイコン
**アイコンだけのボタンは、場所が足りない所に限る**（一覧の行の右端、ヘッダ右上、値のすぐ横、閉じる）。それ以外は、文字の付いたボタンにする。
```html
<td class="row_actions">
  <a href="…" class="icon_button" title="詳細" aria-label="詳細"><svg>…</svg></a>
  <a href="…" class="icon_button" title="編集" aria-label="編集"><svg>…</svg></a>
  <a href="…" class="icon_button danger" title="削除" aria-label="削除"><svg>…</svg></a>
</td>
```
- SVG は `template_icons.html` からコピーする（行の操作 / ヘッダ右上 / 状態を示す印 / 大きな絵）。
- アイコンだけのボタンには、必ず `title` と `aria-label` を付ける。
- 行の右端に並べる順は **詳細 → 編集 → 別画面で開く → ダウンロード → コピー → 削除**。削除（`icon_button danger`）は右の端で、少し離れる。**削除のアイコンは、いつも警戒色（赤）で出す**（ほかのアイコンは黒）。1 行に並べるのは 3〜4 個まで。
- **絵文字は使わない**（環境によって形と色が変わるため）。タイル（`tile_icon`）・空状態（`empty_icon`）・結果表示（`result_icon`）・ドロップ欄（`dz_icon`）の大きな絵にも、SVG の線画を入れる。
- 保存・登録・発行・キャンセルと、確認モーダルの中の実行（「削除」など）は、アイコンにせず文字のボタンにする。削除は「入口はゴミ箱のアイコン、実行は文字のボタン」。
- 状態を示す印は `state_icon`（`ok` / `warn` / `error`）。押す物ではなく、必ず文字を添える。注意（三角に！）とエラー（丸に×）を同じ印にしない。
- 一覧の上の「再読み込み」は、回る矢印のアイコンのボタン(`icon_button reload_button`。`title` と `aria-label` は「再読み込み」、管理の画面のサーバーのタブでは「再確認」)。`result_meta` の右端に置き、押したらその一覧だけを読み直す。読んでいる間は `disabled` にして二度押しを受けない(アイコンが回る)。
- 文字に添える小さなアイコン（メニューバーの「ホーム」の頭など）は `inline_icon`。メニューバーの先頭は、家のアイコンと「ホーム」の文字にする。

### 絞り込み
`.filter_panel` 内に、期間トグル `.range_btn`（選択中に `.active`）と
`.search_form`（キーワード検索）を並べる。

### メッセージ
```html
<div class="msg_success">登録しました。</div>
<div class="msg_error">エラー: …</div>
```

### モーダル（確認ダイアログ・JS不要）
チェックボックス方式。削除など破壊的操作の確認に使う。`modal_toggle` の直後に置いた `modal_overlay` が `:checked` で表示される。
**ボタンは、左にキャンセル、右に実行。`modal_actions` が 2 つを左右の端に離す**（隣り合わせにすると押し間違えるため）。実行のボタンには、何をするかを書く（「削除する」。「OK」「はい」にしない）。ボタンが 1 つだけ（「閉じる」）のときは、右の端に付く。
```html
<input type="checkbox" id="del_modal" class="modal_toggle" hidden>
<label for="del_modal" class="caution_button" style="cursor:pointer;">削除</label>
...
<div class="modal_overlay">
  <label for="del_modal" class="modal_backdrop"></label>
  <div class="modal_box">
    <div class="modal_title danger">削除の確認</div>
    <div class="modal_body">「対象名」を削除します。取り消せません。</div>
    <div class="modal_actions">
      <label for="del_modal" class="cancel_button" style="cursor:pointer;">キャンセル</label>
      <form method="post" action="{{削除先}}"><button class="caution_button">削除する</button></form>
    </div>
  </div>
</div>
```

### タブ(JS不要)
1つのページの中を切り替える。ラジオボタン方式(モーダルと同じ考え方)。ラベルは上に横並び、選んだタブの中身だけが下に出る。管理機能の画面のタブは、この見た目(文字だけ、選んだタブはオレンジの下線、区切りは縦の線)にそろえる。ピル型のボタン(`range_btn`)でタブを作らない。
```html
<div class="tab_set">
  <input type="radio" name="t" id="t1" class="tab_toggle" checked><label for="t1" class="tab_label">利用者</label>
  <div class="tab_panel"> … </div>
  <input type="radio" name="t" id="t2" class="tab_toggle"><label for="t2" class="tab_label">サーバー</label>
  <div class="tab_panel"> … </div>
  <!-- サービスが足したタブは、共通のタブの後ろに。先頭のラベルに custom_first を付けると区切りが入る -->
  <input type="radio" name="t" id="t3" class="tab_toggle"><label for="t3" class="tab_label custom_first">変換サービス</label>
  <div class="tab_panel"> … </div>
</div>
```
- タブの中の説明は `panel_note`、節の見出しは `panel_section_title`(右端に操作を置くなら `panel_section_action`)。
- 版・日時などのラベルと値の組は `info_grid`(`info_label` + `info_value`)。版の文字は `version_text`(等幅。略さず、コピーできる文字で)。
- サービスで URL に残したいときは、JS で `?tab=` に切り替えてよい。
- 広い表を持つタブを置く画面は、`flex_main` に `style="min-width:0;max-width:100%;"` を付ける(表ごとの横スクロールに任せ、ページ全体を横に広げない)。

### 管理機能の画面(`template_admin.html`)
- 管理者(admin)にだけ出す。入口は右上の歯車だけ。メニューバーには出さない。**ほかの画面とは別のページにする**。
- **共通のタブ**は、どのサービスでも同じ順・同じ中身にする: **利用者 → セッション → 監査ログ → サーバー**。
- **サービスが足すタブ**(変換サービス、外部連携、データベースの点検など)は、共通のタブの後ろに `custom_first` で区切って並べる。共通のタブの中身を、足したタブへ移さない。足したタブも、このテンプレートの部品で作る。
- タブの中身は、見本のデータを書いた HTML。**並べ方・部品・言葉を写す**。データの取り方は、サービスで作る。
- 利用者: 上に追加の欄(メールアドレス・権限・「＋ 追加」)、下に一覧。行の右端は、権限を変更(鉛筆)→ 削除(ゴミ箱)。自分の行には削除を出さない。
- **セッション: 利用者ごとのカード**(`session_card`)。切断するかを判断できるよう、次を出す: 利用者・自分か・権限・セッションと APIキーの数、セッションごとの**ログイン・最終アクセス・接続元 IP・ブラウザ等(User-Agent を略さず)・期限**と「この画面」の印、APIキーごとの**名前・権限・最終利用**。記録していない値は「不明」(`null_val`)。
  - カードの右上に文字のボタン「切断」(`caution_button session_revoke`)。押すと確認のモーダル(止まる物と、元に戻せない物 = APIキーを書く。自分を切断するときは、そのことも書く)。見本は JS 不要のチェックボックス方式。
  - カードの下に、切断の履歴の表。
- 監査ログ: 上に絞り込み(期間・利用者・操作・対象)、下に新しい順の一覧。結果は Success / Denied / Error。続きがあるときだけ、一覧の下に「さらに表示」。
- 「サーバー」のタブ:
  - **上に「設定(管理者が変更可)」**(このサーバー全体の共通の設定 = API の回数の上限 → ファイルを詰める(VACUUM) → サービスが機能に応じて足す物 = 機能の On/Off、サービスの設定の節)、**下に「確認(表示だけ)」**(このサーバー → 接続の確認 → セキュリティ設定 → 稼働中の部品の版 → ライブラリ)。見出しは `panel_group`、節は `panel_section_title`。
  - 版は略さず、コピーできる文字で出す(`version_text`)。状態のバッジは英語でそろえる(Running / Connected / Error / Not set / Checking、OK / Warning / Critical、On / Off)。
  - いちばん上に、画面の中身を Markdown で書き出す欄(`export_bar`。コピー / ダウンロード、「部品表も含む」)。
  - API の回数の上限は、この画面で変えた値だけ「既定値にリセット」を出す(環境変数か既定の値に戻す)。設定元(この画面で変更 / 環境変数 / 既定)を表に書く。
  - **ファイルを詰める(VACUUM)**は、データを SQLite に置くサービスだけ。節の見出しの右に前回の結果のバッジ、説明(詰めている間はメンテナンス中になり、使えないこと・数分かかること)、ファイルの大きさ・空いている所・詰めた後の見込み・空きディスクと要る量・前回の実行と結果の表、「VACUUM を実行」(`entry_button two_lines`)。押すと確認のモーダル → 実行 → メンテナンス中の画面(`template_icons.html`)。空きディスクが足りないときは、ボタンを押せなくして理由を出す。終わって読み直したら、結果を右下のポップアップで知らせる。
- 確認のモーダルは、左にキャンセル、右に実行(「モーダル」の節)。重い操作(VACUUM など)は、止まる物と掛かる時間を書く。
- 管理者でない人には、このページを出さない(サービスが先に権限を確認する)。取りこぼして 403 が返ったときは、ページの上に 1 つだけ知らせを出す(`msg_error admin_gate`。タブごとに出さない)。
- 見出しの右の端に「元の画面へ戻る」(`cancel_button admin_back`)。
- タブの中身は、そのタブを開いたときに初めて読む。開いただけで重い処理を走らせない(重い確認はボタンで始める)。復旧・作り直し・DB の直接の書き換えなど、壊す操作は置かない。

### 知らせ方の部品(見本は `template_icons.html`)
確認とエラーはモーダル、ほかの人の操作は右下のポップアップ。見た目は `template_icons.html` の「知らせ方の部品」で開いて確かめる(JS 不要のチェックボックス方式で、開いたときの形を書いてある)。

操作の作法(どう実装しても、こう動くようにする):
- モーダルは、Esc・枠の外・× で閉じる。開いている間、Tab の移動はモーダルの中に閉じ、閉じたら元の場所へ戻す。重なったときは、いちばん上だけが閉じる。
- 確認のモーダルは、左にキャンセル、右に実行。最初にキャンセルを選んでおく(うっかり Enter を押しても実行しない)。壊す操作は、題名と実行のボタンを赤に。
- エラーのモーダルは、題名に × の丸の印と「エラー」。詳しい理由は `modal_detail`(等幅)。ボタンは右の端の「閉じる」だけ。
- ブラウザの `confirm` / `alert` は使わない。
- 右下のポップアップ(`toast_stack` の中に `toast`)は、約 6 秒で消え、マウスを乗せている間は残る。押すと対象を開く。APIキー経由の操作は `via_api_key`(左の線が紫)。自分が画面で行った操作は出さない。
- ヘッダーのベルで、ポップアップの On / Off。Off のときは `header_icon_button is_off`(薄く、斜線)。押すたびに切り替え、`title`(「通知: On(押すと Off)」/「通知: Off(押すと On)」)と `aria-pressed` も入れ替える。選んだ値は覚えておく。見本の画面のベルは、JS 不要のチェックボックス(`notify_toggle`)で同じ見た目に切り替わる。
- コピーのボタンは、押したら文字を「コピーしました」に変え、少しして戻す。
- 自分の操作が成功したとき(保存・発行など)は、右下のポップアップで短く知らせる(モーダルにしない)。左の線を緑にする(`toast own`)。
- 裏で読み直している最中のエラーは、画面の中の帯(`msg_error`)で出す(モーダルにしない)。
- **メンテナンス中の画面**: WebAPI が 503 で `code` が `maintenance` のとき、画面全体を覆って出す(`maintenance_overlay` > `maintenance_box` > `maintenance_title` + `maintenance_body`)。閉じるボタンは置かない。文は「データベースのメンテナンス中です」「※数分かかることがあります。」(1 行あける)「完了すると自動で画面を読み直します。」。`webapi/maintenance`(認証なし)を 3 秒ごとに見て、終わったら画面ごと読み直す。
- 見本のモーダルを 1 つのページに並べるときは、1 つずつ `div` で囲む(`modal_toggle` の後ろの `modal_overlay` が、すべて開いてしまうため)。

### APIキーの管理と、自分の操作の履歴(見本は `template_icons.html`)
ヘッダーの鍵と時計のアイコンから、いまの画面の中で、広いモーダル(`modal_box modal_wide`)で開く(ページを移らない)。
- 冒頭の説明(`panel_note`): 短く 3〜5 行。何のためのキーか → 付け方(`Authorization: Bearer <キー>`)→ 自分のキーだけ出ること → サービスに固有の注意(あれば 1 行)。権限ごとの説明は冒頭に書かない。
- 発行の欄(`key_form`): 期限 → 権限 → 用途のメモ → 「発行」を 1 行に(期限と権限はプルダウン)。すぐ下に、選んだ権限で何ができるかを 1〜2 行(`key_form_hint`。権限を変えたら入れ替える)と、失効の日時。1 年などの長い期限は、その場に注意(`key_warn`)。
- 発行した直後の欄(`key_issued`): 冒頭の説明のすぐ下(発行の欄の上)に、緑の枠で出す。見本の画面のモーダルでは、「発行」を押すと出る(JS 不要。`key_issued_toggle` と `key_issued_wrap`)。本番は、発行に成功したら出す。キーを 1 回だけ出し(`key_value`)、「APIキーをコピー」と「AIチャット用にコピー」(`search_btn primary`)。閉じたら消える。
- キーの一覧: キーごとに 1 枚のカード(`api_key_cards` の中に `api_key_card`)を縦 1 列に。1 行目に用途のメモ(無ければ「メモなし」)と、右端に削除のゴミ箱(`icon_button danger`)。2 行目に 権限・発行・有効期限(残り・期限切れ)・最終使用 を「項目名 中身」の組で横に(サービスに固有の項目は権限の後ろ)。期限の長い物が先、期限の切れた物は `expired`(薄く)で後。無期限は `status_badge pending` の「無期限」と、カードの枠の色(`unlimited`)。
- 一覧の右上に「期限切れのキー: N 本」と、まとめて消すゴミ箱(`icon_button danger`)。期限の切れたキーが無いときは出さない。
- 自分の操作の履歴: 日時・操作・対象・結果・経路の表。対象を開ける物はリンクにする。できなかった操作の行は `row_failed`。
- モーダルの下に、サービスの案内(配布物の場所など)を `modal_note` で足してよい。

### ツール(見本は `template_tools.html`)
決まりは「共通アーキテクチャ: AI 向けクライアントの配布」の 3.2。Skill を配らないサービスは、この画面も入口も置かない。
- 入口は、メニューバーの右端の「ツール」(`menubar_right`。データを見る画面と分ける)。どの見本のメニューバーにも置いてある。開いている間は `current`(オレンジの下線)。ログインした人なら誰でも開ける。
- いちばん上に、短い説明と「使うエージェント」(Claude Code / Codex / Antigravity)。選んだエージェントに合わせて、手順と置く場所を入れ替える(見本は JS 不要のラジオ方式。`agent_radio` を中身より前に置き、中身は `for_claude`・`for_codex`・`for_antigravity`)。本番は、選んだ値をブラウザに覚えておく。
- **Skill の枠**(`tool_card`): 見出しに名前と配っている版(`tool_version`) → 説明(何ができるか・話しかけ方の例・できないこと) → 「登録依頼文をコピー」(いちばん目立つ `entry_button`。ツールのボタンは `tool_actions` の中で 1 行に出し、幅は文字に合わせて広げる。10em より狭くはしない)と「APIキーを発行」(ヘッダの鍵と同じモーダルを開く) → 番号付きの「登録の手順」 → 折りたたみの「ZIP を自分で渡す・手で登録する場合」(ZIP のダウンロードと、手で展開するコマンド)。Skill が 2 つ以上なら、同じ枠を縦に並べる。
- 「登録依頼文をコピー」は、30 分だけ使える取得用の URL を発行し、URL・置く場所・接続先を入れた依頼文をコピーする。**平文の APIキーは依頼文に入れない**(キーはエージェントが尋ね、利用者が示されたコマンドで登録する)。
- **公式ツールの枠**(案内する物があるときだけ): 見出しの右に `tool_badge`「公式ツール」。提供元の CLI などを、配らずに入れ方と使い始め方だけ案内する。「公式の手順」は提供元のページを別のタブで開く(`target="_blank" rel="noopener"`、枠から出る矢印)。

### 開発モードの表示(見本は `template_icons.html`)
開発モード(認証なしで入る)で動いているときだけ、次の 3 つを一緒に出す。消す設定は置かない。
- 題字の横のしるし `dev_mode_badge`(黄の札・太字・三角の印「開発モード」。ツールチップに理由)
- ヘッダーの紫 `.header.dev_mode`
- ブラウザのタブの題名の先頭の【開発モード】

```html
<div class="header dev_mode">
  <div class="header_title">{{システム名}}</div>
  <span class="dev_mode_badge" title="認証を切って動いている(AUTH_DISABLED)。誰でも管理者として入れる。本番では設定しない"><svg>…</svg>開発モード</span>
  <div class="header_actions"> … </div>
</div>
```
- **しるしは、題字の要素の外**(題字のすぐ後ろ)に置く。題字の中に入れると、隠していても題字の文字に「開発モード」が混ざる。
- 各テンプレートのヘッダーには、しるしを `hidden` で置いてある。開発モードのときだけ `hidden` を外し、`.header` に `dev_mode` を付ける。

### 状態モニタ カード
```html
<div class="monitor_list">
  <div class="monitor_card is_ok">   <!-- is_ok/is_running/is_stale/is_failed -->
    <span class="monitor_name">host / job</span>
    <span class="status_badge completed">正常</span>
    <span class="status_badge elapsed_15m">3分前</span>
    <span class="monitor_meta">最終成功 09:27</span>
  </div>
</div>
```
自動更新は `<head>` に `<meta http-equiv="refresh" content="30">`。

### 空状態 / 結果状態
```html
<div class="empty_state">
  <div class="empty_icon"><svg>…</svg></div>   <!-- Feather inbox。template_list.html からコピー -->
  <div class="empty_text">該当するデータがありません</div>
  <div class="empty_hint">条件を変えるか新規追加してください。</div>
</div>

<div class="result_state ok">   <!-- ok / error -->
  <div class="result_icon"><svg>…</svg></div>   <!-- Feather check-circle。template_status.html からコピー -->
  <div class="result_title">登録が完了しました</div>
  <div class="result_desc">…</div>
  <div class="result_actions"><a href="…" class="entry_button" style="...">一覧へ戻る</a></div>
</div>
```

---

## やってはいけないこと

- `flexbox.css` / `design.css` の**改変**（土台なので全画面に影響する）。
- 独自カラー・独自フォント・重いUIライブラリの持ち込み。
- **絵文字**をアイコンや絵として使うこと（SVG の線画を使う）。
- アイコンだけのボタンを、場所がある所（一覧の上、フォームの下、モーダルの下、詳細画面）に置くこと。
- 既存クラスで表現できるものを新規CSSで作り直すこと。
- CSSリンクの読み込み順を変えること。

新しい共通部品が本当に必要な場合のみ、`components.css` に**追記**する（既存の命名規則 `snake_case` に合わせる）。

---

## 著作権・ライセンス

- Copyright (c) 2026 EARCE.NET — 本テンプレートのコードおよび画面デザインの著作権は EARCE.NET が保有します。
- ライセンス: MIT License（リポジトリ直下の `LICENSE` を参照）。
- 第三者の著作物: アイコン（ヘッダ右上、行の操作、状態を示す印、タイルや結果表示の絵）は Feather Icons（MIT）と Lucide（ISC）のもので、EARCE.NET の著作物ではありません。著作権表示とライセンス文は `THIRD_PARTY_NOTICES.md` にあります。**アイコンを追加するときは、出典とライセンスを同ファイルに追記してください。**
- 公開場所: GitHub で公開しています — <https://github.com/EARCE9000/DesignTemplate>
- 各画面フッターの `&copy; {{年}} {{会社名}}` は、このテンプレートで作る**システム側**の表記です（テンプレート自体の著作権表記ではありません）。

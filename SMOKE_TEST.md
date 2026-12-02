# SPL Quiz 手動スモークテスト

`spl_quiz` を変更したあとに実施する確認手順。所要 15〜20 分。

このファイルはリポジトリ直下に置く（`spl_quiz/` 配下に入れると tarball に同梱され、AppInspect の指摘対象になる）。

## 0. 事前準備

1. `spl_quiz/` を対象の Splunk にインストールする
2. 静的ファイルのキャッシュを破棄する。`appserver/static/` 配下の `.js` / `.css` はクライアントとサーバーの両方でキャッシュされるため必須
   - サーバー側: `http://<host>:8000/en-US/_bump` を開く
   - クライアント側: ブラウザをハードリロード（Ctrl+Shift+R）
   - 出典: [Customization options and caching](https://help.splunk.com/en/splunk-enterprise/developing-views-and-apps-for-splunk-web/10.6/customize-splunk-web/customization-options-and-caching)
3. ブラウザの開発者ツールを開き、Console と Network を表示しておく
4. 問題データを持つ index（`tutorial_*`）を検索できるロールで Splunk にログインする

確認対象の 3 ビュー:

| ビュー | URL 末尾 | データ元 |
| --- | --- | --- |
| ユーザー問題 | `/spl_quiz` | `spl_quiz_user_problems` lookup |
| サンプル問題 | `/spl_quiz_sample` | `spl_quiz_sample_problems` + `spl_quiz_sample_events` lookup |
| 問題編集 | `/spl_quiz_edit` | `spl_quiz_user_problems` lookup |

---

## A. 直近の変更に対する重点確認

2026-12 のリファクタ（死にコード削除・重複統合、393行削減）で影響を受けた箇所。**変更直後は必ずここから実施する。**

- [ ] **A-1. Category 欄の読み書き** — 編集ビューで既存問題の Edit を押し、Category 欄に既存のカテゴリが表示される。値を変えて保存すると反映される
      （`setCategoryFormFields` / `readCategoryFromForm` を削除し `sl("#sl-ef-category")` の直接操作に置換した）
- [ ] **A-2. 問題ドロップダウンのラベル** — クイズビューの選択肢が `b1 — latest event` の形式で表示される
      （`publicProblem()` を削除し `p.id` / `p.title` を直接参照するようにした）
- [ ] **A-3. Delete all** — 編集ビューで Delete all を押すと lookup が空になり、「spl_quiz_user_problems.csv is empty.」が表示される
      （`buildClearLookupSearch` を `buildEmptyLookupOutputSearch` に統合した）
- [ ] **A-4. 問題一覧がそもそも読み込める** — 3 ビューすべてで問題が表示される。Console に `inputlookup_ok` が出て `problems` が 1 以上
      （`getPreferredSplunkAppId()` を削除し `SPL_QUIZ_APP_ID` 直接参照にした。アプリコンテキストが誤ると lookup が解決せず 0 件になる）
- [ ] **A-5. 編集ビューの描画** — `/spl_quiz_edit` を開いて編集 UI が表示される
      （quiz 用と edit 用の root 探索を `resolveRootElement(spec)` に統合した。edit 側だけ壊れる可能性がある）
- [ ] **A-6. ページが勝手にスクロールしない** — ビューを開いた直後、画面が自動で下方向にスクロールしない
      （`scrollSplQuizPanelIntoView` を削除した。削除前は読み込み時に自動スクロールしていた）
- [ ] **A-7. bundle 表記** — Console の `[spl_quiz]` ログの `bundle` が `app.conf` の `version` と一致する
      （以前 `SPL_QUIZ_BUNDLE` が `0.1.1` のまま取り残されていた。リリースごとに揃える）
- [ ] **A-8. 削除した診断ログが出ない** — Console に `diag_element_from_point` / `diag_scroll_into_view` / `diag_root_layout_mismatch` が **出ない**
- [ ] **A-9. 初期表示のちらつき** — 読み込み後 5 秒ほど観察し、UI が再描画・点滅しない。Console の `diag_dom_stabilize_rebind` が繰り返し出続けない
      （`scheduleDomStabilizePass` の quiz / edit 分岐を統合し、edit 側の再バインド条件がわずかに緩くなった）

---

## B. 全ビュー共通の起動確認

各ビューを開いて確認する。

- [ ] B-1. 「Preparing the page…」が消え、UI が描画される
- [ ] B-2. 「Loading…」のオーバーレイが残らない
- [ ] B-3. ボタン・ドロップダウン・テキストエリアがクリックおよび入力できる
- [ ] B-4. Console に `diag_boot_root_found` → `diag_boot_splunkjs_ok` → `diag_init_shell_ok`（編集ビューは `diag_init_edit_shell_ok`）の順で出る
- [ ] B-5. Console に赤いエラー（`diag_js_error` / `diag_init_throw`）が出ない
- [ ] B-6. Network に 404 が連続しない

---

## C. サンプル問題ビュー `/spl_quiz_sample`

- [ ] C-1. 緑のバナー「You are viewing sample problems.」が出る
- [ ] C-2. ドロップダウンに Beginner / Intermediate / Advanced の見出しがあり、その順に並ぶ
- [ ] C-3. 問題を選ぶと Problem log に `_raw` の行が表示される
- [ ] C-4. 問題文に「Index for this problem: index=tutorial_xx」が表示される
- [ ] C-5. Hint を押すとヒントが開き、ボタンが Close に変わる。もう一度押すと閉じる
- [ ] C-6. 問題 b2 に `index=tutorial_b2 | dedup clientip | stats count` を入力して Run search → 1 行返る
- [ ] C-7. 同じ内容で Submit answer → 緑で「Correct」
- [ ] C-8. `index=tutorial_b2 | stats count` で Submit → 赤で「Incorrect」
- [ ] C-9. `index=nonexistent | stats count` で Submit → 0 行として扱われる
- [ ] C-10. `index=tutorial_b2 | outputlookup foo` を入力 → ブロックのエラーが出て検索が走らない
- [ ] C-11. `| stats count` だけ入力 → 「SPL must include index=...」
- [ ] C-12. rex を使う問題（m2 / m3 / a2 / a4）を 1 つ解いて Correct になる
- [ ] C-13. **b1 と m1 を選んで Submit** → 「Unknown search command 'status'.」が出ないこと
      （既知の不具合。下の「既知の不具合」を参照。未修正なら両問は採点できない）

### 既知の不具合

`lookups/spl_quiz_sample_problems.csv` の **b1** と **m1** の `referenceSpl` が、パイプの直後に検索条件を置いている。

| 問題 | 現在の referenceSpl |
| --- | --- |
| b1 | `\| status>=500 \| stats count` |
| m1 | `\| status>=500 \| timechart span=1h count` |

Splunk はパイプの直後にコマンド名を要求するため、`| status>=500` は `Unknown search command 'status'.` で FATAL になる（2026-12 に実機で確認）。`| search status>=500 | …` に直せば通る。他の 10 問は先頭が `dedup` / `top` / `rex` / `eval` / `streamstats` / `join` / `bin` のため影響なし。

---

## D. ユーザー問題ビュー `/spl_quiz`

- [ ] D-1. 問題が 0 件のとき「No user-created problems yet.」が出る
- [ ] D-2. 問題が 1 件以上のとき「Showing user-created problems.」が出る
- [ ] D-3. 自作問題を選んで Run search と Submit answer が動く

---

## E. 問題編集ビュー `/spl_quiz_edit`

### 作成

- [ ] E-1. Add one problem を押すとフォームが開く。各欄が空で、Extra SPL が `| sort - _time | head 100`
- [ ] E-2. ID / Category / Title / Index / Reference SPL を埋めて Save → 一覧に追加される
- [ ] E-3. ブラウザを再読み込みしても追加した問題が残る（lookup に書かれている）

### 更新

- [ ] E-4. Edit を押すと全欄に既存値が入る（**Category を特に確認、A-1 参照**）
- [ ] E-5. Title を変更して Save → 一覧に反映される
- [ ] E-6. Cancel を押すとフォームが閉じ、変更が破棄される

### 文字列の取り扱い

- [ ] E-7. Statement に改行を 2 行以上含めて保存し、再読み込み後も改行が保持される
- [ ] E-8. Title にカンマと二重引用符を含めて保存し、再読み込み後も壊れない
- [ ] E-9. `lookups/spl_quiz_user_problems.csv` を直接開き、CSV として壊れていない（列数が揃い、引用符が対応している）

### 入力検証

- [ ] E-10. 既存と同じ ID で保存 → 「A problem with this ID already exists.」
- [ ] E-11. ID に `@` などを入れて保存 → ID の形式エラー
- [ ] E-12. Index を空にして保存 → 「Enter indexName.」
- [ ] E-13. Title を空にして保存 → 「Enter a title.」

### 入出力

- [ ] E-14. Export を押すと `spl_quiz_user_problems.csv` がダウンロードされる
- [ ] E-15. Delete all で全消去したあと、E-14 の CSV を Bulk import → 元の内容に戻る（往復一致）
- [ ] E-16. Delete を押すと確認ダイアログが出て、OK で該当問題だけ消える
- [ ] E-17. 不正な CSV（列数が足りない等）を import → エラーが表示され、既存データが壊れない

---

## F. パッケージ確認（リリース前のみ）

- [ ] F-1. `spl_quiz/` 配下にテストコード・`node_modules`・`.DS_Store` などが混入していない
- [ ] F-2. `app.conf` の `version`、`app.manifest` の `info.id.version`、`spl_quiz_ui.js` の `SPL_QUIZ_BUNDLE` の 3 つが一致している
- [ ] F-2b. `app.conf` の `build` を増やした。`appserver/static/` を変更したかに関わらず、リリースごとに `version` と `build` の両方を変える必要がある
      （[app.conf](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.6/configuration-file-reference/10.6.2-configuration-file-reference/app.conf) の build 設定。ブラウザが古い静的ファイルのキャッシュを使うのを防ぐ）
- [ ] F-3. AppInspect を通す（[Test and validate](https://dev.splunk.com/enterprise/docs/developapps/testvalidate)）
- [ ] F-4. 生成した tarball をリポジトリにコミットしない

---

## 記録欄

| 日付 | 対象コミット | 実施者 | 結果 | 備考 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

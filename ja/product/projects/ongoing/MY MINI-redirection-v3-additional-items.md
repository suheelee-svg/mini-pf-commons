<!-- auto-translated: 2026-07-20 -->
---
name: MY MINI Redirection Ver.3 — Additional Items
status: IN PROGRESS
target: "TBD"
startDate: "2026-06-12"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions"
prdUrl: ""
jiraUrl: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-20
---

## 関連ドキュメント

- Follow-Up Actions Wiki：https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki（Known Limitations Appendix）：https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- DISABLE_MULTI_TAB opt-out ドキュメント：https://wiki.workers-hub.com/display/lppp/Opt+out+of+Multi-tab+feature
- Top Page 復帰 UX 案 Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=4347908235
- PM 検討 Wiki（項目 2）：https://wiki.workers-hub.com/pages/viewpage.action?pageId=4385343276
- Add to Home リサーチ結果：https://wiki.workers-hub.com/display/productux/Research+Result+-+MINI+App+Browsing

---

## 1. 背景と目的

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md)（26.9.0）以降、追加検討が必要な項目。Known Limitation 1（履歴順位更新）は 26.11.0 で別途対応中（[redirection-v2-recent-history-update.md](./redirection-v2-recent-history-update.md) 参照）。

Feasibility 確認完了後にターゲットバージョンを決定予定。

## 2. 機能要件

### 2.1 Known Limitation 2 — DISABLE_MULTI_TAB=true アプリ非対応

**現象**

`DISABLE_MULTI_TAB=true` で設定された Verified MINI App はキャッシュが保存されず、MY MINI History から開いても常に Top Page に移動する

**原因**

本機能が Multi-tab キャッシュレイヤー（`liff.preferCachedInstance=true`）を再利用する構造。`DISABLE_MULTI_TAB=true` の場合、Multi-tab インフラ自体が無効化されて WebView インスタンスが未キャッシュとなる。

**DISABLE_MULTI_TAB フラグ設計背景**

Maru-san / morikubo-san / mitsuya-san 確認結果：

- `DISABLE_MULTI_TAB` はもともと**「Recently used services」（Multi-tab）表示を opt-out する**ために導入されたフラグ（v15.12.0〜）
- Family Service、OA LIFF のように **chatMID（チャットルームコンテキスト）に依存するアプリ**が誤ったセッションで再進入されることを防ぐための目的
- ただし、**MY MINI History 対象は Verified MINI App のみ**であり、Family Service / OA LIFF はそもそも対象外
- 参考：キャッシュ除外条件は `DISABLE_MULTI_TAB` 以外に **module mode（Action Menu popup の有無）**も該当

**戦略（2026-06-16 確定）**

Maru-san のデータ確認結果、現在 Verified MINI のうち `DISABLE_MULTI_TAB=true` で設定されているサービスが **3 件**のみでユーザー影響は極めて限定的。方針：

- **26.11.0 対応対象から除外**
- 今後 MY MINI History 対象が Verified MINI 以外の MINI サービスタイプに拡大するタイミングで再対応

**Jira チケット**

- iOS：https://jira.workers-hub.com/browse/LINEIOS-219830
- Android：https://jira.workers-hub.com/browse/LINEAND-224380
- **→ 26.11.0 対応除外（方針変更時に再検討）**

---

### 2.2 Top に戻れる UI/UX 追加検討

**概要**

History から MINI アプリを開いて Redirection された際、Top ページに戻りやすい UX を追加する案。UIUX 側に別途検討を依頼予定。

例：Header ⋯ メニューに「Go to Top」追加 → Top ニーズのあるユーザーへの対応

- スターバックスのケースのようにアプリ自体に Top に戻る経路がない場合のプラットフォームレベルの補完案
- ソジョン님コメント：「特定ページからホームに移動する Spec も追加予定なので、このタイミングに合わせて機能を入れる方案も考慮可能」

**UX 案検討結果（2026-06-23）**

MINI PF/LIFF 側で実装可能なオプションの検討完了。Spec Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=4347908235

**MINI PF/LIFF 側オプション：**

| 案 | 内容 | Pros | Cons |
|---|---|---|---|
| A | Floating Button / Bar / Chip（セッション復帰時のみ表示） | 明示的、平常時 UI 追加なし | CP 既存フローティングボタンと衝突可能性あり、画面複雑度増加懸念 |
| B | Header Title 領域クリック時に Top Page 移動 | 画面複雑度増加なし | 構造変更必要、ユーザーの学習コスト必要 |
| C | Header「もっと見る」Action Menu 内に Home/Top 移動メニュー追加 | 画面複雑度増加なし | コンテキスト最適化ソリューションではない、ユーザーの学習コスト必要 |

**CP 側オプション：**
- CP がアプリ内に直接 Home/Top 復帰ナビゲーションを実装（状況・条件が CP ごとに異なる）

**UX 案内部検討会議（2026-06-23）**

参加：박보경、경민（경진님 経由）、소정

検討背景：History と Favorite 領域の UX 不一致問題によりユーザーが Favorite を避ける現象が発生。Favorite 登録解除を選ぶユーザーが増え、Redirection 機能自体の価値を半減させている状況。Top に戻る UX をプラットフォームレベルで補完することでこの問題を解消しようとしている。

各案の検討：
- **A 案（Floating Button）：** 明示的でわかりやすい構造だが、CP が自社フローティングボタンをすでに使用している場合に衝突の可能性がある。アイコンだけでは JP ユーザーに意味が伝わりにくく、初めて見る UI 要素をクリックしない JP ユーザーの特性上、実際の利用率が低くなりうる。平常時は表示しないとしても「セッション復帰タイミング」を判断するロジックが必要。
- **B 案（Header Title クリック）：** 画面複雑度は増加しないが、ユーザーが Header Title がタップ可能だということを把握しにくい。特に JP ユーザーはわからない UI をクリックする傾向が低く、学習コスト対比で実際の使用率が低くなると判断。開発コストをかけて実装しても活用されない可能性が高いと判断し**除外**。
- **C 案（Action Menu）：** 既存の Header「もっと見る」メニューに項目を追加する方式。今回のケースだけでなく Add-to-Home のディープナビゲーション、長時間ブラウジング中の復帰など様々な状況に汎用的に活用可能。一般ユーザーには UI 変化がほとんどなく非侵襲的（less intrusive）。ソジョン님の懸念：Action Menu のボリューム構成が合わないケースがある可能性。しかし全体的にデメリットが最も少なく拡張性が高い点で**採用**。

**スワイプアクションアイデア（경민님提案）：** 戻るスワイプジェスチャーに Top 移動機能を連結するアイデアを議論。ただし、現在スワイプ操作に慣れているユーザーへの影響が懸念され、既存 UX を損なうリスクがある。今回の対応範囲では保留。

**初回表示時の案内戦略：** Redirection 後にユーザーが初めて戻るボタンを押すタイミングで tooltip/notification で案内。毎回表示ではなく初回のみ表示。

**→ 最終結論：C 案（Action Menu）採用。UIUX チームに詳細懸念事項の改善を依頼予定。**

**UX チーム追加検討結果（2026-06-27）**

슬아님 Wiki 更新および Slack 回答。

Tooltip 表示フロー — 2 種類に整理：
- **Flow 1）** MY MINI で Redirection された際に Tooltip 表示
- **Flow 2）** Back Button を 3 回目に押すタイミングで Tooltip 表示

Tooltip 表示回数/ポリシー — PM 決定必要：
- 슬아님意見：表示ポリシー（初回 1 回 vs 再進入の度に表示など）は PM が決定すべき事項
- LINE アプリ共通 Tooltip ガイドラインなし。重複表示発生時にサービス/機能間の優先順位調整方式で運用中

**→ Tooltip 表示回数および条件のポリシーは PM（보경님）の決定が必要。**

**内部議論必要事項：**
- MINI App Browser 進入時に現在表示中の Tooltip 種類を把握 → 重複表示の可能性を確認
- 重複表示なしの場合：表示回数ポリシーを決定
- 重複表示ありの場合：Tooltip 以外の別の UX 方式を別途検討必要

**Action Button クリック率データ — Tooltip ポリシー参考（2026-06-30）**

出典：[202602 MINI - A/B Test Unification Navigation Bar](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3444702264)（ソジョン님 Navigation Bar ABT）

⋯（Action Button）現在クリック率（Control グループ）：

| 指標 | 数値 |
|---|---|
| Header 利用中 ⋯ クリック比率 | **10.33%** |
| Pageview 対比 ⋯ クリック率 | **約 0.15%** |
| 期間内総クリック数 | 505,332 回（約 693 万 UU、21 日基準） |

⋯ を See More（Action Sheet）に変更したときの行動変化：
- Multitab 総クリック数：-71.73%（見つけにくくなった）
- 開いたときの内部アクション利用率：むしろ上昇（add_to_home +18%、favorite +17%）
- → **「知って使うユーザーは積極的に活用」** — 認知有無が利用率を左右する

Tooltip ポリシーに活用できる解釈：
- ⋯ クリック率が低い = 現在知らないまたは使っていないユーザーが多数 → Tooltip で認知させれば意図的利用者に転換可能
- Back Button を押すユーザー = Top 復帰ニーズがあるターゲットとしてすでに絞られた状態 → **1 回の表示後も学習効果が期待できる**
- ⋯ 自体を頻繁に使う機能でない状況で繰り返し表示するとアノイングリスク → **初回 1 回方向を支持**

**LIFF Browser Depth データ（2026-07-01）**

出典：`liff.uts_line_liff_v2_pi_filtered`（JP、2026-03-31）※ MINI App だけでなく全 LIFF Browser セッション含む

| Depth | セッション数 | 比率 | 累積 |
|---|---|---|---|
| 1 | 28,560,767 | 47.18% | 47.18% |
| 2 | 12,199,104 | 20.15% | 67.34% |
| 3 | 6,463,860 | 10.68% | 78.02% |
| 4 | 3,952,056 | 6.53% | 84.54% |
| 5 | 2,574,054 | 4.25% | 88.80% |
| 6+ | — | — | ~100% |

**Tooltip ポリシー内部議論結果（2026-07-01）**

参加：박보경、경민님、경진님（Yong Min Kim）

① **Tooltip 表示フロー：Flow 1 のみ採用、Flow 2 除外**
- Flow 1（採用）：MY MINI で Redirection 発生時に Tooltip 表示
- Flow 2（除外）：Action Menu の Go to Top は critical 情報ではなく補助案内レベルで、Flow 1 の 1 回表示で十分。開発工数対比で実効性が低い。

② **Tooltip 表示回数：ユーザーあたり初回 1 回**
- Back Button を押すユーザー = Top 復帰ニーズがあるターゲットとしてすでに絞られた状態 → 1 回の認知で十分
- 繰り返し表示時のアノイングリスク。ABT データ上、認知後の積極活用パターンを確認

③ **Tooltip 表示バージョン範囲**
- 例：26.11.0 でリリース → 26.14.0 以上では Tooltip 非表示
- Known Issue（許容）：26.11.0〜26.13.0 期間中 Redirection が発生しなかったユーザーは Tooltip 永久非表示。該当期間 Redirection 未発生 = Top 復帰ニーズ自体が低いユーザーである可能性が高く、実質的損失は限定的。

④ **Tooltip 終了方式**
- 現行 LIFF Tooltip spec 準拠：画面のどこかをタップすると消える
- Ref：[LIFF Native-Web-View Type - UI Specification](https://wiki.workers-hub.com/pages/viewpage.action?pageId=493979015)
- 現在 LIFF Browser 内 Tooltip 優先順位：**Favorite > Add to Home >>>> Multi-tab**
- 本 Tooltip 追加時の優先順位内での位置決定が必要（CBD チーム協議予定）

⑤ **「displayed」マーキング条件（既存 spec 準拠）**
- Tooltip 領域タップまたは ⋯（Action Sheet）アイコンタップ時に「displayed」として記録 → 以降非表示
- 外側領域タップで閉じた場合は displayed 未記録 → 次の Redirection 時に再表示

⑥ **Tooltip 文言**
- 「Go to Home」は Add to Home メニューとの混同可能性あり → UX チームに代替表現の検討を依頼予定

**Add to Home Screen ユーザーリサーチ結果 — 関連インサイト（2026-06-27）**

MUX チーム「同一ブランド内の複数 MINI App 許容基準および Add to Home Screen ユーザーメンタルモデル調査」結果。

核心結果：
- Add to Home Screen の基本動作は**「現在見ているページに直接進入するショートカット」**がユーザー期待に近い → 現行ポリシー維持方向
- 全回答者のうち約 **40%** はショートカットを「サービスホームに進入するショートカット」と認識
- 結論：**ショートカットで特定ページに進入後、サービス Home に簡単に移動できる UX を合わせて提供することが必要**

役割分離方向（경진님整理）：
- **Add to Home Screen** = LINE アプリを経由せずに MINI App に素早く進入する Entry Point の役割
- **MY MINI（History/Favorite）** = 以前見ていた位置に素早く復帰する役割
- 2 つの領域の役割を明確に分離しつつ、進入後にサービス Home に移動できる UX（本項目）で補完

→ **本項目（Top Page 復帰 UX）が Add to Home のケースでも同様に必要な UX であることをリサーチデータで裏付け。C 案汎用性の根拠を追加確保。**

**Dev. Feasibility 依頼送付（2026-07-03）**

対象：naoki.morikubo san、takuya.ogawa san（cc. CBD チーム、UX チームメンバー）

依頼内容：
- Redirection 発生時の Overlay UI 表示（初回 1 回）+ バージョン管理：リリースバージョン基準 2 バージョン後に削除（例：26.11.0 → 26.14.0 以上で非表示）
- Action Button メニューに「Return to Top Page」ボタン追加

Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783061193230329

**フィードバック受信（2026-07-03）**

Takahashi-san：
- Favorite Redirection のカテゴリー別適合性の懸念を再言及（→ [MY MINI-redirection-v4-favorite.md](./MY%20MINI-redirection-v4-favorite.md) 参照）
- 追加提案：「全 Redirect 仕様維持時でも、クリック後に前ページへの復帰同意ポップアップを表示してユーザーが選択できる方案も考慮可能」

takuya.ogawa san 質問 2 件：

① 「Return to Top Page」ボタンの動作
- endpoint URL を開くのか（WebView URL 履歴上の次のページ）vs. Back navigate なのか？
- ボタン表示/非表示の条件有無？

② Overlay UI
- Wiki の `RE-ENTER THE SESSION` セクションに関連するのか、それとも Action Menu popup 内ボタンを Spotlight でハイライトするイメージなのか？

**→ 回答方向（보경님確認済み）：**
- ① 動作：back navigate（Top Page に戻ること）。表示/非表示の条件なし — Action Button メニューに常時表示
- ② Overlay：Action Menu popup 内の「Return to Top Page」ボタンを Spotlight で直接ハイライトする UI。`RE-ENTER THE SESSION` とは無関係。

---

### 2.3 除外サービス対象 Logic 追加

**概要**

スターバックスのように特定サービスを Redirection 対象から除外したいというリクエストが来た場合、`DISABLE_MULTI_TAB` Feature Flag ではなく **Logic 上で CP が opt-out できる構造**を整備。

制御範囲の前提：**後者（MY MINI 領域からの進入時のみ除外）** — Multi-tab タブ一覧は対象外。したがってサーバー側 query parameter 制御だけで十分な方向。

**Feasibility 確認結果（2026-06-19、onoue-san）**

専用 LIFF feature の新設が適切。**1 sprint 以内に完了可能な規模**。

**スターバックス問題の背景（2026-06-18）**

- スターバックスはカードとモバイルオーダーが同一アプリ内に存在する構造
- モバイルオーダー途中に離脱後、履歴から再進入した際、アプリ名が「LINE Starbucks Card」であるにもかかわらずオーダー画面が復元される
- 事業側から UX 課題として提起 → Feature Flag（DISABLE_MULTI_TAB）ON またはサーバー一括無効化の検討依頼
- **結論：本現象はスターバックスアプリ側のコンテンツ構造の問題。Feature Flag ON / サーバー一括無効化対応は不要。**
- 関連 Slack：https://group-workers-hub.slack.com/archives/C061QV3ERFF/p1781679501.453729

---

## チェックリスト

- [x] 項目 1 戦略確定（26.11.0 対応除外）
- [x] 項目 2 UX 案内部検討完了（C 案採用）
- [x] 項目 2 UX チームに C 案背景および追加検討依頼の共有完了
- [x] 項目 2 PM 検討 Wiki 作成完了
- [x] 項目 2 Tooltip ポリシー内部議論完了（Flow 1 / 初回 1 回）
- [x] 項目 2 Dev. Feasibility 依頼送付完了（2026-07-03）
- [ ] 項目 2 Dev. Feasibility 結果受領
- [ ] 項目 2 takuya.ogawa san 質問への回答
- [ ] 項目 2 UX チーム（슬아님）への決定内容共有
- [ ] 項目 2 CBD チーム Tooltip 優先順位協議
- [ ] 項目 3 専用 LIFF feature 新設方向確定
- [ ] ターゲットバージョン確定

---

## 進行ログ

- **6/16** 項目 1（DISABLE_MULTI_TAB）戦略確定 — 26.11.0 対応除外
- **6/18** スターバックス問題背景確認。Feature Flag ON / サーバー一括無効化対応不要で結論
- **6/19** 項目 3（除外サービス Logic）Feasibility 確認完了（onoue-san）。1 sprint 以内に実装可能。
- **6/23** 項目 2 UX 案内部検討完了。**C 案（Action Menu）採用決定。**
- **6/25** UX チーム（슬아님）に C 案採用背景および追加検討依頼の共有完了
- **6/27** UX チームの Tooltip 表示フロー 2 種類提示。Add to Home ユーザーリサーチ結果インサイト受信 — C 案汎用性の根拠を追加確保
- **6/30** 項目 2 PM 検討 Wiki 作成完了。Action Button クリック率データ収集（ABT 基準）
- **7/1** LIFF Browser Depth データ確認。Tooltip ポリシー内部議論完了（Flow 1 / 初回 1 回決定）
  - UX チーム（슬아님）共有予定。CBD チーム Tooltip 優先順位協議予定。
- **7/3** Dev. Feasibility 依頼送付（naoki.morikubo san、takuya.ogawa san）。takuya.ogawa san からボタン動作 + Overlay UI に関する質問 2 件受信 → 回答方向確定（back navigate、常時表示、Spotlight ハイライト）

---

## 効果分析データ参考事項（2026-07-02）

### 集計構造整理

| 指標 | テーブル | 集計基盤イベント | キャッシュ復元時の集計有無 |
|---|---|---|---|
| `mini_app_click_session` | （別途集計） | Native Click | **O**（タップ自体が集計トリガー → 以降の動作無関係） |
| `mini_session_from_minitab` | `liff_event_log_minimum_columns` | LiffView Start（`issueLiffView`） | **X**（キャッシュ復元時 `issueLiffView` 未呼び出し → 未集計） |

- `mini_app_click_session` は名前に「session」があるが、「MINI アプリ動線を 1 回以上クリックした session 数」基準。Redirection 動作自体（キャッシュ復元有無）はこの指標に反映されない。
- `mini_session_from_minitab` が効果分析の主指標だが、キャッシュ復元ケースでは未集計。

### キャッシュ復元未集計の背景

QA 段階（2026-06-05）で「キャッシュ復元時 `issueLiffView` 未呼び出し = PV 未カウント」で合意した結果。

- 当時の合意根拠：「`mini_app_click_session` は Native click 基盤なので `issueLiffView` と無関係に集計される」
- **見えていなかったつながり**：効果分析で使う `mini_session_from_minitab` も同様に `issueLiffView` 基盤 → キャッシュ復元ケースが抜ける構造
- 結果的に Redirection が多く発生するほど session 数が逆に減って見える構造

`issueLiffView` の構造変更は現実的に困難な状況（Dev 側で合意された結論）→ 回避方法を探索中。

### 間接推定方向（ユジン님分析、2026-07-02）

ユジン님がキャッシュ復元ケースを間接推定するためのクエリを作成：

- **テーブル**：`liff.uts_line_liff_v2_pi_filtered`（LiffView）+ `line_minitab.uts_line_minitab_v2`（click）
- **ロジック**：history click 発生時点基準、直前 12 時間内に同一ユーザー + 同一アプリの LiffView があった click = キャッシュが生きていた可能性が高いケース → Redirection 発動推定
- **現在**：click 単位集計。`minitab_session_id` を活用して session 単位でも集計すれば「全 history click session のうち Redirection 発動推定比率」を導出可能 → ユジン님に session 単位の追加確認を依頼中

- 関連 Slack：https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589

### ユジン님最終回答（2026-07-03）

内部確認結果：

> `liff_event_log の count(1)（セッション数）≒ MINI Tab の MyMINI history MINI App Click 数`

OASIS 分析が click 数基準で計算しているが、この値がセッション数とほぼ同一の数値と見なして差し支えないことを確認。したがって**既存の click 基盤の分析結果を session 数基準としても有効に活用可能**。

ただし分析結果上「12 時間以内の再訪問の目立った増加なし」→ session 基準でも同様に適用。

**現在の結論：**
- 間接推定（UTS 基盤）の数値は session 数の近似値として活用可能
- ただし UTS と Liff Event セッション数間の差異が存在 → KPI への公式反映には限界
- Redirection 貢献度を KPI に正式反映するには**開発による別途イベントロギングが必要**だが、現在は保留
- 7 月中旬〜末のデータ蓄積後、ユジン님が推定値ベースの分析を更新予定

### 追加確認事項（2026-07-03、Takahashi-san / Yoda-san）

- **Takahashi-san**：修正方式によっては Redirection ケースだけでなく、これまで LiffView Start が発火しなかった**他のケースも一斉に発火**する可能性あり → session 数が大幅に増加する可能性
- **ユジン님確認**：Multi-tab 再進入も同一構造で session 未集計（ただし現在の数値への影響は限定的）
- **Yoda-san**：現在も記録されていないログがさらにあると認識中。具体的なケースは把握できていない → 確認が必要

→ 修正前に**「LiffView Start が発火しないケースの全リスト」**の把握が先決課題。

### MTG 結論（2026-07-10）

- **ユーザー観点でクリティカルな問題なし** — KPI 達成値確認用の課題であり、UX 上の緊急対応優先度はなし
- 開発複雑度を確認後、**Top Page ランディング UI 改善のタイミングに合わせて進めるか、それ以降に先延ばしするか**を検討することに決定

_最終確認：2026-07-10_

### Dev. 議論結果（2026-07-15）

関連 Slack: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589

**短期対応：`liff_web_log` 活用 → 26.11.0 ロールアウトで迂回確認が可能**

現在 client ロジック全体を変更することは困難なため、迂回する方法で確認する方向をとる。

26.11.0 から client 側で `recordHistory` API 呼び出し時に `liff.liff_web_log` にログが出力されるよう実装されており、2026-07-15 のロールアウト開始により**当日から MY MINI History 経由のキャッシュ復元発生件数を確認可能**。

この数値をもとにデータチーム（유진님）が session 数としてカウントできる形で分析予定。

- 確認クエリ例: `select * from liff.liff_web_log where dt = '2026-07-15' and api_name = 'LiffServiceHandler.recordHistory' limit 100`

**長期対応：ログ構造の根本改善 → 別途検討が必要**

短期対応はあくまで迂回策であり、長期的には根本的な修正が必要という議論が出ている。

- onoue-san 提案：MINI 全体の分析ログを **UTS ベースに集約**し、UTS で対応できないものだけサーバーログで補完する方針を策定
- `liff_event_log` に `recordHistory` ログの追加実装（`page='LiffView'`、`request.utm.term='redirect'` 含む）を行えば、CBD KPI 集計ロジックの変更なしに Redirection session も含められる（工数：1 サイクル、拡張性あり）
- ただし、event_log と UTS 間の session 数の差異、UTS の UTM ログ未保有など未解決課題が残り**追加議論予定**

---

## 関連 Slack 議論

- DISABLE_MULTI_TAB Spec 確認スレッド：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781176292384739?thread_ts=1780898399.456399&cid=C08P8RNNJLE
- スターバックス問題：https://group-workers-hub.slack.com/archives/C061QV3ERFF/p1781679501.453729
- 項目 2 Top Page 復帰 UX 検討：https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781687968762799
- UX チーム C 案共有：https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782378585623799?thread_ts=1781687968.762799&cid=C08DKSGGEES
- UX チーム追加検討結果：https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782707535621189?thread_ts=1781687968.762799&cid=C08DKSGGEES
- Add to Home リサーチ結果：https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782457990423779
- Dev. Feasibility 依頼 + CBD/UX 議論スレッド：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783061193230329

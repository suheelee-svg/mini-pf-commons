<!-- auto-translated: 2026-07-20 -->
---
name: DAR API (Declared Age Rating)
status: DESIGN
target: "26.14.0"
startDate: "2026-05-19"
endDate: "2026-09-04"
pic: 김용민
domain: IAP
expectedImpact: "Apple MAPP手数料割引（15%）の実質適用条件を充足"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Declared+Age+Rating+API"
milestones:
  devStart: "2026-07-27"
  devEnd: "2026-08-07"
  qaStart: "2026-08-14"
  qaEnd: "2026-08-28"
owner: yongmin-kim
last_updated: 2026-07-20
---

## 関連文書

- 📄 [スペックWiki](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Declared+Age+Rating+API)
- 📄 [全体フロー図Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4171864159) (Matsumoto+Hikudo、内部レビュー未完了)
- 📄 [DAR UX Review Wiki](https://wiki.workers-hub.com/display/CommunicationCompany/Declared+Age+Rating+API+UX+Review)
- 📄 [IAP MAPP Kickoff Wiki](https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program)
- 📄 Apple MAPP Task list (Confluence page ID: 4140577652)
- 🎫 [LINEPLAN-83044](https://jira.workers-hub.com/browse/LINEPLAN-83044)
- 💬 [pj-line-dar-api](https://group-all-workers-hub.slack.com/archives/C0B05A5PE7N)
- 🔗 関連プロジェクト: [iap-apple-mini-partner.md](./iap-apple-mini-partner.md) — ACA リリース後もDAR未実装の場合はMAPP 15%割引が非適用

---

## 1. 背景と目的

Apple MAPP（Mini App Partner Program）要件への対応 — ユーザー年齢帯確認（Declared Age Rating）機能の実装。**iOS 26.0+専用**。MAPP手数料15%割引はACA + DARの両方をクリアした後に適用。

> **主目的はコンテンツフィルタリング**（IAP決済専用ではない）— 2026-05-11 定期ミーティングで再確認

> **注意**: DARデータはユーザー・保護者の自己申告ベース — 法的年齢確認手段ではない

**スコープ**
- In scope: MAPP参加 MINI App の年齢区分コンテンツフィルタリング（iOS only）
- Out of scope: LINE アプリ全体の年齢認証、Android、IAP決済タイミングの単独制御

**ハイブリッド方式の根拠（MAU数値基準、4/23）**

| 区分 | 比率 | 処理 |
|------|------|------|
| PRIVACY_AGE_RESULT 保有 | 99.83% | — |
| 18歳以上（=1） | 91.51% | DARスキップ、即時許可 |
| 18歳未満（=2） | 4.79% | DAR実施 |
| 未確認/拒否（=3） | 3.69% | DAR実施 |
| **DAR API 実際の呼び出し対象** | **~8.48%** | — |

## 2. 機能要件

### 2.1 年齢ポリシーおよび判定ロジック

**PRIVACY_AGE_RESULT（キャリア認証）— 第1ステップ**

| PRIVACY_AGE_RESULT | 判定 | Notes |
|-------------------|------|-------|
| `1`（18歳以上確認） | ✅ Allow | DAR API スキップ |
| `2`（18歳未満） | ➡️ DAR実施 | キャリア認証で未成年確認 |
| `3` / データなし（未確認） | ➡️ DAR実施 | — |

**Apple DAR API 結果 — 第2ステップ**

現フェーズ システムアクセス制御: **全年齢対象（制限なし）**。DAR同意時は年齢結果に関わらず全員アクセス許可。

| Apple DAR Result | 判定 | Notes |
|-----------------|------|-------|
| `ageIs18OrOlder` | ✅ Allow | — |
| `ageIs13To17` | ✅ Allow | 13+基準通過 |
| `ageIs0To12` | ✅ Allow | LINE全年齢ポリシーに従い許可（Matsumoto-san、2026-05-19） |
| `declinedSharing`（拒否） | ❌ Block | ユーザーの直接拒否 + Family Sharing Never Share の両方を含む（アプリでは区別不可） |
| `notAvailable` error | ✅ ASC fallback | Apple アカウント未ログインなどAPIが動作不可の場合はASC fallback。MINI App への再入場ごとにUX-1なしでDAR API を再呼び出し、`sharing`/`declinedSharing` が返るまで繰り返す（2026-07-01 確定） |
| `invalidRequest` / その他例外 | ✅ ASC fallback | Devパラメータエラーまたは旧OS/LINEバージョンを含む |

> 「13+」コンテンツ審査基準と**システムアクセス制御**は別レイヤー。「13+」は事業部門の運用ルール（過度な暴力・性的表現不許）であり、システムの年齢ベースのアクセス遮断とは無関係。

### 2.2 UX フロー

**確定方向（2026-06-29、スペックWiki v83 反映）**

#1 事前説明ポップアップを**最初の1回のみ表示**（アプリローカルフラグベース）。2回目以降はDAR結果に応じて即時分岐。リトライなし、テキスト経路案内のみ提供。

- **UX-1 フラグ設定タイミング（確定 2026-07-01）**: Continue タップ時点に「表示済」フラグを保存 → Continue なしでアプリ終了/離脱した場合、次回入場時にUX-1を再表示（morikubo san回答）

| ケース | 1回目 | 2回目以降 |
|--------|-------|-----------|
| Ask First（初回アクセス） | #1 事前説明 → システムポップアップ | —（キャッシュで判定） |
| Always Share（同意完了） | #1 事前説明 → 即時通過 | すぐ通過 |
| Never Share / 拒否 | #1 事前説明 → #3 ブロック画面 | すぐ #3 ブロック画面 |

**UX スクリーン**

| # | Name | 表示条件 | 説明 |
|---|------|----------|------|
| UX-1 | 事前説明 UI | PRIVACY_AGE_RESULT 未確認/拒否の場合、最初の1回 | Apple システムモーダル直前に表示。年齢確認の目的・個人情報非取得・Appleアカウント年齢帯のみ確認を案内。ATT best practice 適用。**Continue タップ時点でフラグ保存** |
| UX-2 | Apple DAR システムモーダル | UX-1 以降 | OS 強制ポップアップ |
| UX-3 | DAR 拒否案内 Feedback | DAR 拒否 / Family Sharing Never Share 自動拒否 | アクセス制限理由 + 設定経路テキスト案内（ディープリンク不可確定）。リトライなし。 |

**UX ケース別動作定義**

| # | ユーザータイプ | DAR 状態 | 再入場試行 | 推奨動作 |
|---|------------|---------|-----------|----------|
| 1 | 新規ユーザー | 未経験 | 初回入場 | #1 → #2 → 結果分岐 |
| 2 | 既存ユーザー（DAR導入前） | 未経験 | 既存アプリ再入場 | バージョンアップ後、初回入場時に #1 → #2 |
| 3 | 新規/既存 | 1回拒否（セッション内） | セッション内再試行 | #3 ブロッキングポップアップ → 再試行 → #2 再呼び出し |
| 4 | 新規/既存 | 1回拒否 | アプリ終了後再起動 | #1 から再スタート |
| 5 | 新規/既存 | 2回拒否（セッション内） | セッション内再試行 | Apple 再呼び出し不可 → 「アプリ再起動案内」のみ |
| 6 | 新規/既存 | Family Sharing Never Share | 再入場試行 | 設定案内必須（設定からのみ変更可能） |
| 7 | DAR 同意完了ユーザー | キャッシュ有効 | 以降の再入場 | DAR 再呼び出しなし |
| 8 | 未成年 → 成年転換 | 既存キャッシュ: 未成年 | 成年後再入場 | キャッシュ期限切れまたは再確認トリガーが必要 |
| 9 | 成年ユーザー | DAR 同意完了 | 以降すべての入場 | キャッシュ期間内は再呼び出しなし |

**2026-06-22 UX 再設計オプション検討履歴**

| オプション | フロー | 長所 | 短所 |
|------|------|------|------|
| A. #1 廃止 | MINI App 入場 → DAR API 即時呼び出し → 結果別分岐 | システムポップアップのない多数ケースで自然 | Ask First 初回アクセスユーザーに事前説明なしでシステムポップアップに直面 |
| B. #1 維持（旧案） | #1 → DAR API 呼び出し → 結果別分岐 | システムポップアップが出るケースに事前説明可能 | 多数ケースで #1 のみ表示されポップアップ不表示 → UX崩壊 |
| **B'. 最初の1回のみ表示（確定）** | #1 ローカルフラグベース1回 → DAR 結果即時分岐 | B と A の折衷 | — |

### 2.3 API 技術制約（確定、morikubo san 2026-06-21~29）

- **事前状態照会APIなし**: DAR 呼び出し前のステータス照会不可。システムポップアップが表示されるか事前に分からない
- **システムポップアップ表示条件が限定的**: 「Ask First + 初回アクセス」にのみ表示。Always Share / Never Share / 2回目以降は非表示
- **キャッシュ**: 拒否後に再呼び出しをしてもシステムポップアップは非表示。更新は応答日から1年後
- **API レスポンス区別不可**: ユーザーの直接拒否 / Family Sharing Never Share はいずれも `declinedSharing` のみ返却
- **設定ディープリンク不可**: テキスト経路案内のみ可能（`設定 > [名前] > プライバシー > アプリ用年齢範囲`）
- **再同意経路確認**: 拒否ユーザーは設定アプリの「年齢範囲を再共有」ボタンタップ後、アプリに復帰するとDAR再呼び出し + システムポップアップ再表示が可能
- **許可 → 非共有への変更不可確定**: 設定アプリに変更UIなし → PIA/GDPR 同意撤回権の問題、hikudou-san が検討要（Open Q10）
- **⚠️ parameterが変更されるとキャッシュ無効**: age range parameter が変わるとキャッシュ使用不可 → システムポップアップ再表示。現在 13+ 単一なので即時影響なし。複数等級年齢アプリ導入時は設計の先行が必要

**DAR Cache Policy**

| 項目 | 内容 |
|------|------|
| Apple システムキャッシュ | 年1回自動更新（初回レスポンス基準）。デバイス間同期、MAPPアプリ間共有。ユーザーがApple Settingsで年齢修正した場合、次回呼び出し時に反映 |
| LINE ローカルフラグ | 最初の1回の事前説明表示判断用。**フラグ保存タイミング: Continue タップ時。** Continue なしで離脱した場合、次回入場時に再表示。iOS DAR キャッシュ状態はLINEアプリで直接照会不可（morikubo san） |
| キャリア認証（PRIVACY_AGE_RESULT） | 自動更新なし（結果値保存、生年月日は未保存） |
| 未成年 → 成人転換時 | ユーザーがApple Settingsで年齢修正 → 次のDAR API 呼び出し時に反映 |

### 2.4 ポリシー

- **ハイブリッド方式**: キャリア認証優先 → 未認証の約8.5%のみDAR呼び出し。✅ Apple Review 公式承認（Matsumoto-san、2026-06-12）
- **年齢ラベル**: 新規開発なし。MINI channel の既存 metadata `許可年齢区分` ラベルを活用（Matsumoto、2026-05-14）
- **Apple Entitlement**: 別途申請不要。App Configuration ダッシュボードのON/OFF方式（現在 OFF）。開発着手時は hayaishi-san CC → sungmin.p（Ricky Park）に設定 ON を依頼
- **事前説明 UI 必須**: DAR API 呼び出し直前に事前説明 UI の実装が必須（LINE 側で年齢情報の利用目的を説明する画面）

## 3. 非機能要件

- **防御設計**: キャリア認証スキップ機能を**フラグで OFFにできる柔軟な設計** — ハイブリッド方式の Apple 拒否時に備えて
- **拡張性**: parameter（age range）変更時のキャッシュ無効化問題 — 複数等級年齢アプリ導入時は設計の先行が必要。20+ MINI App プロジェクトの予告（Matsumoto-san、2026-06-16） — 開発着手前に hayaishi-san を通じて Apple Concept Check を依頼する必要あり
- **Prerequisites**: iOS 26.0+専用。Android 非対応。

## 5. UTS 定義

**Log Design PIC**: Maru-san (TPM)。PM要件は以下の基準。

| Event | Log Name (tentative) | Trigger | Purpose |
|-------|---------------------|---------|---------|
| MINI App 入場試行 | `dar_launch_attempt` | MAPP 対象 MINI App 入場時 | DAR 全体ファネルの基準点 |
| キャリア認証 — ACA 直行 | `dar_carrier_auth_passed` | キャリア18歳以上確認 → ACA 直行時 | ACA 直行比率の測定 |
| キャリア認証 — DAR 実施 | `dar_carrier_auth_required` | キャリア未認証・未成年でDAR対象に分岐時 | DAR 実際の呼び出し対象比率 |
| ASC fallback | `dar_asc_fallback` (param: `reason` = `env_unsupported` / `not_available` / `invalid_request` / `other`) | DAR API 実行不可またはエラーレスポンス時（旧OS・アプリバージョン、iCloud 未ログイン、パラメータエラー、その他例外） | ASC fallback ケース別比率の測定（リリース初期のエラー検知を含む） |
| UX-1 事前説明表示 | `dar_ux1_impression` | UX-1 画面表示時（最初の1回） | 事前説明到達数 |
| UX-1 — Continue タップ | `dar_ux1_continue` | UX-1 で Continue タップ時 | DAR モーダル進行の転換率 |
| UX-1 — 離脱 | `dar_ux1_dismissed` | Continue なしでUX-1 離脱時 | UX-1 段階の離脱率 |
| DAR モーダル — 同意 | `dar_modal_consented` | Apple DAR モーダルで同意時 | DAR 同意率（主要指標） |
| DAR モーダル — 拒否 | `dar_modal_declined` | Apple DAR モーダルで拒否時 | 拒否率およびGMV影響 |
| DAR 結果 — 年齢区間 | `dar_age_range_result` | DAR 同意後に年齢区間確定時 | 年齢区間比率 ※PIA 検討が必要 |
| UX-3 拒否案内表示 | `dar_ux3_impression` | 拒否後に UX-3 案内画面表示時 | 拒否後離脱ファネルの基準点 |
| 最終結果 — アクセス許可 | `dar_access_granted` | キャリア/DAR/ASC fallback で入場最終許可時 | 全体入場成功数 |
| 最終結果 — アクセス遮断 | `dar_access_blocked` | DAR 拒否で MINI App 入場遮断時 | 実際の離脱率（BEP 13.7%以下目標） |

> `dar_age_range_result` は年齢情報を含む — PIA 検討要否の確認が必要。ロギング方式（UTS/Native/Server）および収集可否はTPM（Maru-san）への確認が必要。DARはNative実装なのでLIFFベースのUTSテーブルと構造が異なる場合がある。

## 6. KPI / 成果測定

- MAPP 手数料 15%割引の適用（ACA + DAR の両方完了後）
- BEP: 離脱率 13.7%以下を維持（Matsumoto-san 分析）
- ハイブリッド方式で予想離脱率 9%以下 → JPでMAPPのメリット > 損失 ✅

## 7. スケジュール

> 公式ターゲット: **v26.14.0** | Dev: 7/27~8/7 | QA: 8/14~8/28

| Part | Task | 日付 | 担当 | 備考 |
|------|------|------|------|------|
| Plan | Detail Spec | ~7/8 | Yongmin | — |
| UX | UX final review | 7/3 | 이가인 | — |
| Design | Design guide | ~7/24 | 이지연 | デザイン/ガイド 5MD + アクセシビリティ検収 6MD |
| PIA/Legal | PIA/Legal/Patent check | TBD | Yongmin | — |
| UTS | UTS spec/portal/PIA | ~7/24 | Maru san | — |
| XLT | Key prep + Translation | ~7/24 | Yongmin | 同意モーダル・事前説明UI・拒否案内テキスト |
| Apple | App Config Entitlement ON | Dev着手前（~7/24） | Yongmin | hayaishi CC + sungmin.p に依頼 |
| Security | Security consulting | Dev着手前 | Dev/PM | Dev が SIMS 申請、PM が結果リンクを記載 |
| Dev | iOS（Native）+ Server | 7/27~8/7 | morikubo/onoue | ACA 連携テストを含む |
| Prep release | Gray PPT / Pre-QA / Release scenario | ~8/13 | Yongmin | — |
| Apple QA | TestFlight 提出 / Manifest / ERB | QA 期間中 | MINI Biz | — |
| QA | 機能/Design/Data/LQA | 8/14~8/28 | QA | — |
| Release | Release | ~8/31 | — | v26.14.0 |

## 8. エッジケース

| ケース | 動作 | 備考 |
|--------|------|------|
| Family Sharing — Always Share | 親の設定に従い自動共有。モーダル非表示 | 親がiOS Settingsでポリシーを設定 |
| Family Sharing — Ask Every Time | 親にプロンプト → 承認時は共有 / 拒否時は拒否処理 | — |
| Family Sharing — Never Share | 自動拒否。モーダル非表示 | — |
| 規制地域（Regulated Region） | 拒否オプションなし。システムが自動的に年齢帯を返す | JP 該当有無の確認が必要 |
| iCloud 未ログイン | DAR API 呼び出し不可 → ASC fallback | Open Q4 と関連 |

## 担当者

| 名前 | 所属/役割 | DAR 役割 |
|------|----------|----------|
| Okamoto Takuya | MINI/CBD（Platform） | DAR = MINI Policy 提案、内部体制整備 |
| KyungMin | MINI TPM | Yongmin リード。プロジェクト体制の公式告知担当 |
| naoki.morikubo | MINI PF Native | **DAR API 実装主体（Native）** |
| onoue | MINI PF Server | **DAR API 実装主体（Server）** |
| Maru（chingwen.hu） | MINI PF TPM | TPM |
| Takuto Seki | IAP Platform PdM | 実装方式の定義、Apple Q&A 窓口 |
| Tatsuya Matsumoto | MINI Biz | 離脱率リスク、Apple Q&A対応、ビジネスインパクト分析、年齢ラベル方針決定 |
| hikudou（工藤寛敬） | ビジネスPF企画1Div | Matsumoto と共に事業要件の定義と文書化 |
| hayaishi | Apple コミュニケーション | Apple 審査窓口 |
| suda | LINE サーバー | 現行キャリア年齢認証 API 仕様の確認先 |
| 이가인 | MINI PM UX | **UX 担当** — UX スペックレビューおよび最終合意 |
| 이지연（Lee Jiyeon） | Creative Studio 1, Main Product Design 4 | **UI デザイン担当** — 11MD（デザイン/ガイド 5MD + アクセシビリティ検収 6MD）。cc 이수희 |
| 이수희（Lee Suhee） | Creative Studio 1, Main Product Design 4 | UI チームリード（이지연の配属者） |
| 與田智子（Yoda Satoko） | MINI 事業部 DA | DAR 離脱率分析担当（U026626ULRM） |
| Yongmin | **SPM + PJM（兼任確定）** | スペック作成・スケジュール管理・Apple 対応・CP コミュニケーション |

## 技術決定事項

| 項目 | 決定内容 | 確定日 |
|------|----------|--------|
| 呼び出しタイミング | MINI App 表示前/実行前（決済タイミングのみでは不十分 — Apple ガイドライン解釈） | Takuto Seki |
| 未成年処理 | 拒否方式（年齢不適合 MINI App の事前制限） | 2026-05-11 定期ミーティング |
| DAR 拒否 fallback | 既存通信会社認証優先、未認証ユーザーのみ DAR 呼び出し | Okamoto 告知 |
| 日本 UX | 通信会社情報 + DAR 併用（ハイブリッド） | Takuto Seki |
| 開発主体 | MINI PF Native/Server — LIFF ではない（LIFF 廃止予定） | Okamoto 告知 |
| 年齢ラベル | 新規開発なし。MINI channel の既存 metadata `許可年齢区分` ラベルを活用 | Matsumoto（2026-05-14） |
| キャリア未認証の一括遮断 | 不採用 — All 等級アプリのユーザー制限 + SIM ユーザーの完全遮断問題で反対 | Matsumoto（2026-05-14） |
| UX-1 フラグ設定タイミング | Continue タップ時点に「表示済」フラグ保存 | morikubo san（2026-07-01） |

## 未解決項目（Open Questions）

- [ ] **Q1**: PIA/Legal 検討 — DAR データ処理方式（HIGH、Biz）
- [ ] **Q2**: 20+ MINI App プロジェクトの予告 — DAR 拡張経路の開発有無を検討（MEDIUM、Dev）。開発着手前に hayaishi-san を通じて Apple Concept Check を依頼する必要あり
- [ ] **Q3**: グローバル（TH/TW）適用有無 — JP キャリア認証のない地域でのフロー（MEDIUM、Biz+Dev）
- [ ] **Q10**: 同意撤回の可否（iOS 26.6 検証中）— 許可→非共有への変更不可確定時はPIA/GDPR 同意撤回権の問題 → hikudou-san の検討が必要（HIGH）
- [ ] 防御戦略のスペック反映 — キャリアスキップフラグ OFF 設計
- [ ] TestFlight 提出計画の策定（ACA タイミングを考慮）
- [ ] スペックWiki の Members テーブル + Release Target（26.14.0）の更新

---

## チェックリスト

> 基準日: 2026-05-21 | 公式ターゲット: v26.14.0 | Dev: 7/27~8/7 | QA: 8/14~8/28

### Phase 0 — 体制確定

- [x] Go/No-Go ビジネス合意 — Okamoto GO 完了
- [x] PM 配属 — Yongmin 確定
- [x] プロジェクト体制確定 — MINI PF 独立アイテム
- [x] 開発担当確定 — Native: naoki.morikubo、Server: onoue、TPM: Maru
- [x] PJM 決定 — 別途配属なく Yongmin 兼任確定（2026-06-16）
- [x] Morikubo-san Native 着手/完了予定日確認 — v26.14.0 OK（2026-05-21）
- [ ] 5/21 Matsumoto-san の追加確認事項受領 → スペック確定ブロッカーの解消
- [ ] スペックWiki の Members テーブル + Release Target（26.14.0）の更新

### Phase 1 — 事前準備

- [x] Apple Entitlement 確認完了 — 別途申請不要。App Config ダッシュボードのON/OFF（現在OFF）。開発着手時に hayaishi-san CC + sungmin.p に ON を依頼（2026-05-26）
- [x] XLT 依頼完了 — 同意モーダル・事前説明UI・拒否案内テキスト（UXWL-2672、2026-07-10、윤하연님着手水曜日、**完了 7/28 予定**）
- [x] **LIFF PJ Epic チケット作成** — [LIFF-1549](https://jira.workers-hub.com/browse/LIFF-1549) 作成完了、Toda-san 回答済み（2026-07-16）
- [ ] **LIFF 修正バージョン `202608/M` チケットに LIFF-1549 Epic LINK 追加** → Toda-san 追加依頼（2026-07-16）
- [x] UTS ログ設計 — DAR 同意率/拒否率のトラッキング（スペックWiki UTS セクション反映完了、Maru-san レビュー依頼完了 2026-07-02）
- [ ] JIRA Plan BTS 登録 — Motivation + OKR 含む

### Phase 1.5 — スペック作成

- [ ] PIA 検討着手 — #pia-pm 事前問い合わせ。年齢個人情報処理のため必須
- [x] UX スペック確定 — 이가인 との合意完了（2026-07-03）
- [x] UI 着手依頼 — 이지연 のデザイン着手依頼完了（2026-07-03）
- [ ] Open Q3 解消 — グローバル適用有無 TH/TW
- [ ] Open Q10 解消 — 同意撤回の可否（hikudou-san）
- [ ] 防御戦略のスペック反映 — キャリアスキップフラグ OFF 設計
- [x] 6月 Apple HQ ミーティング結果反映 — ハイブリッド方式の Apple Review 公式承認完了（2026-06-12）

### Phase 2 — デザイン（6月末〜7月初）

- [ ] デザイン完了確認 — UX-1 事前説明UI、UX-3 拒否案内
- [ ] デザインガイド / Markup 完了
- [ ] XLT 翻訳完了確認

### Phase 3 — 開発（7/27~8/7）

- [ ] スペックレビューミーティング — Dev + QA + Design 参加、開発着手前
- [ ] セキュリティコンサルティング（Security consulting）
- [ ] 開発着手
- [ ] Apple Entitlement 設定 ON — hayaishi CC + sungmin.p に依頼
- [ ] Apple Entitlement 承認の最終確認 — 実機ビルド前
- [ ] Integration Test 計画 — ACA 連携ケースを含む

### Phase 4 — QA（8/14~8/28）

- [ ] Pre-QA — Beta でスペック/XLT/デザインの問題を直接確認
- [ ] QA 依頼（Maru）
- [ ] Apple TestFlight 提出 / Apple QA — ERB 審査準備
- [ ] Gray PPT 作成提出 — 26.14.0 Fix version 基準
- [ ] LQA（UXLT チーム）
- [ ] Data QA — UTS ログの発火確認

### Phase 5 — リリース

- [ ] リリースシナリオ作成
- [ ] ロールバックシナリオ作成
- [ ] ACA リリース時に CP に DAR スケジュールを共有
- [ ] MAPP 手数料割引適用確認 — ACA + DAR の両方完了後に 15%適用
- [ ] Project Status Wiki 反映

## 進行ログ

_最終確認: 2026-07-16 午後（LIFF-1549 Epic 作成完了、202608/M LINK 追加依頼を受信）_

- **2026-07-16 午後**: Yongmin が LIFF PJ に DAR Epic チケット **LIFF-1549** を作成完了 → Toda-san スレッドに回答。Toda-san が kamsahamnida リアクション。Toda-san の追加依頼：LIFF 修正バージョン `202608/M` チケットにも LIFF-1549 Epic LINK を追加してほしいとの依頼を受信。
- **2026-07-16**: Toda-san（U05T9NVDMQA）が team-mini_platform の DAR QA schedule スレッドで v26.14.0 QA 暫定担当確定の回答。他複数 QA との重複により後日調整の可能性あり。LIFF PJ 側に Epic チケット作成 ＋ implement ticket LINK 依頼を受信。Kudo-san gotit4 リアクション確認。→ **096 Slack TODO**
- **2026-07-15**: Apple Japan Toyama-san が MAPP 申請準備のための社内共有目的で ①ACA API ②DAR API ③Consumption API のリリース日＋MAPP 申請予定日を問い合わせるメールを送付。Matsumoto-san が Hayaishi-san・Kudo-san・Yongmin に共有。Yongmin が即座に回答：Consumption API ＝ Refund 機能でなく IAP 課金サーバー開発予定（ユーザー側の変更なし）。Matsumoto-san とリリース日確認後に Toyama-san に回答予定。Hayaishi-san が MAPP 申請完了可否を再確認する回答予定。→ **091 Slack TODO 確認項目**

_（2026-07-03 ログは以下）_

- **2026-07-03（午後）**: [Claude Code 作業]
  - スペックWiki（4149086259）韓国語読みの英語用語 → 英語原文に一括置換完了（v123→v124）。計44件: bottom sheet・popup・modal・trigger・flag・cache・error・parameter。XLT KO列の user-facing テキスト（「다음 iOS 팝업에서 허용을 누르면」）は保存。
  - dar-api.md 担当者テーブルに이가인（UX）行を追加 — スペックWiki Members テーブルと同期。
  - ファイル内の名前表記整備: 「가인 san/이지연 san/이수희 san」→ 姓+名のフルネーム（이가인・이지연・이수희）に統一。Slackメッセージ・Wiki 作成時のみ「가인님」形式を使用。
  - **待機中**: Maru-san UTS 収集可否の回答 / Matsumoto-san UXLT 文言問題の確認 / Open Q10（同意撤回有無、hikudou-san PIA/GDPR） / スペックWiki Release Target（26.14.0）の更新

- **2026-07-03**: pj-miniapp-pm-ui-ux スレッド — 이가인 と UX spec 最終合意完了。UX-3 画面削除・Retry ボタン削除・Family Sharing 包括文言の反映。이가인 が 이지연（U05TC6H94SV）にデザイン着手の公式依頼完了。スペックWiki UX Screens リンクを共有。
- **2026-07-15**: Apple Japan Toyama-san が MAPP 申請準備のため社内共有目的で①ACA API ②DAR API ③Consumption API のリリース日 + MAPP 申請予定日を問い合わせるメールを送信。Matsumoto-san が Hayaishi-san・Kudo-san・Yongmin に共有。Yongmin が即時回答: Consumption API = Refund 機能ではなくIAP ビリングサーバーの開発予定（ユーザー側の変更なし）。Matsumoto-san とリリース日を確認後に Toyama-san に返信予定。Hayaishi-san が MAPP 申請完了有無を再確認して回答予定。→ **091 Slack TODO 確認項目**

- **2026-07-07~07/10**: Hayaishi-san が Apple 担当者とミーティング後、DAR Apple QA 方式を発信。
  - DAR 実装バージョンの審査時に Apple が確認が必要との回答を受信
  - **Hayaishi-san 提案**: DAR を LINE アプリの年齢認証（18歳以上、アカウント登録/ID検索など）に含めて審査処理 → MINI App 別途審査不要。既存年齢認証 API コスト削減効果。Apple も DAR 活用を推奨（無料、Apple ID 連携、安全）。pj-line-dar-api スレッドに発信完了
  - **代替案**: LINE アプリへの組み込みが難しい場合は MINI App で審査 → Morita-san と調整予定
  - Matsumoto-san、Kudo-san に DAR API は「MAPP 適用 IAP 対応 MINI App」にのみ限定で発動することを共有。テスト用 MINI App が不要であれば最も理想的（Hayaishi-san）
  - **現時点で未解決**: DAR Apple QA 提出方式の最終決定（LINE アプリへの組み込み vs MINI App 別途） — Morita-san との調整が必要
  - 関連スレッド: [pj-line-iap-platform スレッド1](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783326425796379) [スレッド2](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783072542835179)
- **2026-07-03 朝**: Morikubo-san が DAR spec update スレッドでリアルタイムエラーモニタリング不要・temporary UTS ログで十分という意見を表明。Yongmin 同意。同時に UX レビュー完了 → Matsumoto-san に UXLT 翻訳前の各画面・ポップアップの文言表現に問題がないか確認依頼を送信完了。Matsumoto-san の確認待ち。
- **2026-07-02 13:36**: Matsumoto-san（U05SSQK3DBQ）が DAR spec update スレッドで ASC fallback 条件（notAvailable、invalidRequest、その他例外すべてを含む）に同意完了。「Yongmin 提案仕様に同意」と明示的に確認。Apple feature request 2件（①自動リトライ/ディープリンク許可 ②DAR 状態事前照会API）を Apple Japan LINE 担当 MTG で本人が直接伝達完了（フィードバック歓迎の回答）。
- **2026-07-02 14:18**: Yongmin が `dar_asc_fallback` UTS イベント（パラメータ: reason = env_unsupported/not_available/invalid_request/other）を pj-line-dar-api スレッドの UTS 要件に追加送信。Matsumoto-san の確認待ち。
- **2026-07-02 14:26~14:31**: Yongmin が team-mini_platform で Maru-san（U05SSUWFBPY）に DAR UTS 要件スレッド（pj-line-dar-api）リンクを共有完了。スペック確定後の UTS 登録・PIA 進行のためのレビュー依頼。
- **2026-07-01 夜**: DAR UTS イベントリスト（イベント名・パラメータ・発火タイミング）を pj-line-dar-api スレッドで Matsumoto-san + Maru-san に共有完了。2件の確認依頼: ①`dar_age_range_result` イベントの必要有無（事業部 KPI 観点）②`dar_access_blocked` の発火タイミング（アクセス遮断直後 vs アプリ終了時点）。Matsumoto-san は 7/2 以降に回答予定、Maru-san は UTS 収集可否を検討中。
- **2026-07-01**: UX-1 フラグ設定タイミング確定 — Continue タップ時点に「表示済」フラグ保存。Continue なしで離脱した場合は次回入場時にUX-1 を再表示（morikubo san）
- **2026-06-21~29**: morikubo san 技術検討完了 — 事前状態照会 API なし、システムポップアップは「Ask First + 初回アクセス」にのみ表示、キャッシュ1年、拒否/Family Sharing の区別不可（`declinedSharing`）、設定ディープリンク不可、再同意経路（設定アプリの「年齢範囲を再共有」）を確認、許可→非共有への変更不可確定。UX 確定方向を決定 → スペックWiki v83 反映完了
- **2026-06-17**: 與田智子（Yoda Satoko、U026626ULRM、MINI 事業部 DA）が DAR 離脱率分析担当としてスレッドに参加。`liff.uts_line_liff_v2_pi_filtered` UTS テーブルの確認および権限申請準備を依頼。Matsumoto-san の紹介後に補足コメントを依頼。Yongmin が回答完了: 「UX spec 開発検討中、スペック確定後に UTS 要件を検討 + Maru-san のサポート有無を確認予定」
- **2026-06-16**: 20+ MINI App プロジェクトの予告（Matsumoto-san）— Apple HQ ミーティングで「年齢認証後に20+の公営ギャンブル MINI App OK」を確認。別途プロジェクト開始予定。DAR 開発時の拡張性の認識が必要。開発着手前に hayaishi-san を通じて Apple Concept Check を依頼する必要あり
- **2026-06-12**: ✅ ハイブリッド方式の Apple Review 公式承認（Matsumoto-san @channel）。LY PIA 検討も並行して進行予定。R4 リスク解消
- **2026-06-12**: キャリア API ToS 問題（Morita-san 提起、hayaishi-san 経由）→ Matsumoto san 側で PIA/Legal 検討で結論。Yongmin の別途アクションなし
- **2026-06-06**: DAR フロー共有依頼（hayaishi-san）— CBD オーダー関連「DAR 適用後に13+ MINI App リリース可能かどうか」Apple 確認予定。Matsumoto-san が回答予定
- **2026-05-26**: Apple Entitlement 確認完了（hayaishi-san）— QA Critical Path リスクの解消
- **2026-05-26**: UTS ログ収集方向の確認 — 復帰後に UTS スペックを検討後、Matsumoto-san + Yoda-san に共有予定
- **2026-05-21**: MAPP BEP 事業性の公式確認（Matsumoto-san）— 離脱率 13.7%超過時は純損失。ハイブリッド方式で 9%以下確定 ✅
- **2026-05-21**: UX/UI スケジュール協議完了（pj-miniapp-pm-ui-ux）— UX レビュー（이가인）6月初、UI デザイン（이지연）UX 確定直後に着手 11MD。ターゲット v26.14.0 維持
- **2026-05-20**: 開発担当の最終確定 — Native: naoki.morikubo、Server: onoue、TPM: Maru（chingwen.hu）
- **2026-05-19**: キックオフミーティング完了（MINI PF 定期ミーティング 18:00）— Matsumoto-san、Hikudo-san 参加。年齢ポリシーの最終確定。5/21 追加確認事項の伝達予定
- **2026-05-14**: Okamoto GO 確認 — MINI PF として GO 再確認、戦略担当 Grace san のレビュー完了。SPM=Yongmin 確定、PJM は以降決定予定
- **2026-05-14**: 技術方向の確定 — 年齢ラベルの新規開発なし（既存 `許可年齢区分` ラベル活用）、キャリア未認証の一括遮断方式は不採用（Matsumoto）
- **2026-05-13**: Apple Q&A 回答（Matsumoto-san）— DAR 実装必須（「未実装は許容されません」）、ハイブリッド方式の Apple Japan ソフト承認、拒否/未成年 → MINI App アクセス遮断確定
- **2026-05-12**: 경민님が公式告知 — DAR は IAP MAPP とは別に MINI PF 独立アイテムとして推進。SPM=Yongmin 確定

### リスク状況

| # | リスク | 影響範囲 | 状態 |
|---|--------|----------|------|
| ~~R1~~ | Go/No-Go 未合意 | — | ✅ Okamoto GO 告知完了 |
| ~~R2~~ | PM 未配属 | — | ✅ Yongmin PM 確定 |
| ~~R3~~ | プロジェクト体制未確定 | — | ✅ MINI PF 独立アイテムとして確定 |
| ~~R4~~ | DAR 猶予期間 6/30、Apple 審査の変数 | — | ✅ ハイブリッド方式の Apple Review 公式承認完了 |
| R5 | **ACA とのタイミング依存** — ACA リリース後も DAR がなければ 15%非適用 | CP 期待値管理 | ACA リリース時に CP に DAR スケジュールを共に共有 |
| R6 | **Yongmin 休暇（5/28~6/12）中の進行** | スペック着手の遅延が生じる可能性 | 경민님が 5/30 復帰後に Okamoto に公式伝達 |
| ~~R7~~ | UX 再設計の必要性（システムポップアップ表示条件が限定的） | — | ✅ 最初の1回のローカルフラグ方式で UX 確定 |
| R8 | **同意撤回の可否が未確定** — PIA/GDPR 同意撤回権の問題 | PIA 承認遅延の可能性 | hikudou-san の追加調査結果を待機中（Open Q10） |

### 引き継ぎ履歴（2026-05-28~06-12）

> 📋 [引き継ぎWiki](https://wiki.workers-hub.com/display/CommunicationCompany/Product+2-A+-+Handover+-+26.05.28~06.12)

| Task | 結果 |
|------|------|
| 6月 Apple HQ ミーティング結果のモニタリング | ✅ ハイブリッド方式の Apple Review 承認完了（2026-06-12） |
| Apple Entitlement 申請状況の確認 | ✅ 別途申請不要。App Config ダッシュボードのON/OFF方式確認完了 |
| UX 確定 + UI 着手依頼 | ✅ UX 再設計 → 最初の1回方式で確定完了 |

## 関連 Slack 議論

| 日付 | 内容 | リンク |
|------|------|------|
| 2026-04-13 | 年齢確認スコープ議論 — IAP PJ スコープ外、CP 必須条件化予定 | [スレッド](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1776070852573439) |
| 2026-05-11 | 定期ミーティング — DAR 主目的のコンテンツフィルタリング再確認、未成年拒否方式確定 | — |
| 2026-05-12 | 경민님の公式告知 — DAR MINI PF 独立アイテム推進、SPM=Yongmin 確定 | [スレッド](https://group-all-workers-hub.slack.com/archives/C0B05A5PE7N/p1777358229020999) |
| 2026-05-13 | Matsumoto-san Apple Q&A 回答 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1778651459508819?thread_ts=1778651323.251369) |
| 2026-05-14 | Okamoto GO スレッド最新 — MINI PF GO 再確認、SPM=Yongmin 確定 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1778814789016439?thread_ts=1777358229.020999) |
| 2026-05-21 | MAPP BEP 事業性確認 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1779336084438629?thread_ts=1778651323.251369) |
| 2026-05-26 | Apple Entitlement 確認完了 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1779767275499329?thread_ts=1779765567.628749) |
| 2026-05-26 | UTS ログ収集方向の返信 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1779765365941989?thread_ts=1778651323.251369) |
| 2026-06-06 | DAR フロー共有依頼（hayaishi-san） | — |
| 2026-06-12 | キャリア API ToS 問題 — PIA/Legal 検討で結論 | — |
| 2026-06-12 | 🎉 ハイブリッド方式の Apple Review 公式承認（Matsumoto-san） | — |
| 2026-06-16 | 20+ MINI App プロジェクトの予告 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1781596872029789?thread_ts=1781157073.631709) |
| 2026-06-17 | DA 担当 Yoda Satoko がスレッドに参加 | [スレッド](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1778651323.251369) |
| 2026-06-21~29 | morikubo san 技術検討完了 — API 技術制約の全体確定 | [スレッド](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781592470.896419) |
| 2026-07-01 | UX-1 フラグ設定タイミング確定（Continue タップ時点） | [スレッド](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782886859091739?thread_ts=1781592470.896419) |
| 2026-07-03 | UX スペック最終合意完了、이지연 デザイン着手依頼 | [スレッド](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1783036805797749?thread_ts=1780369221.307479) |

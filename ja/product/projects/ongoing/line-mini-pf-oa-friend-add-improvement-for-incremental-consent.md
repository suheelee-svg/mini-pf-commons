<!-- auto-translated: 2026-07-15 -->
---
name: "追加権限同意画面でのOA友だち追加改善"
status: "PLAN"
target: ""
startDate: "2026-06-05"
endDate: ""
pic: "김소정"
domain: "UX"
expectedImpact: "追加権限同意画面でのユーザー離脱減少、OA友だち追加率向上、Simple Consent ON拡大交渉支援"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+OA+Friend+Add+UI+Improvement"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# 追加権限同意画面でのOA友だち追加改善 Spec & Status

- Local alias: `追加権限同意画面でのOA友だち追加改善`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画書 / UX改善 / 事業交渉支援`
- Target Reader: `企画 / UX / 開発 / PIA / 事業交渉担当者`
- Project Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+OA+Friend+Add+UI+Improvement
- Project Wiki Page: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493
- Primary Source: `LINE MINI PF - OA Friend Add UI Improvement` (`pageId=4275667493`, `v19`)
- Related Docs: `アクセス許可画面の改修` (`pageId=4211309448`, `v5`), `Sally Campaign Result Analysis` (`pageId=4099874648`), `OA add related UI change A/B Test` (`pageId=2342273350`), `Skip the channel verification screen` (`pageId=192550064`)
- Local Reference: `2026-06-25-subwindow-exposure-problem-data.md`, `2026-06-25-oa-friend-add-ui-problem-definition-refresh.md`
- Source Updated At: `2026-06-29確認`, Project Wiki `v19`
- OPERA: https://opera.linecorp.com/projects/E0002115400
- 作成日: `260608`
- 最新反映日: `260629`

## 作成時点の1行要約

- 本プロジェクトの核心は、Simple Consentで全体同意の表示負担は減ったが、追加権限同意が必要なIncremental Consent区間でユーザーが画面を必須進行ステップとして認識できずにOA友だち追加転換損失が発生する問題を減らすことである。

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 企画書状態 | `BluePLAN`、Project Wiki `v19`最終企画書基準反映 |
| 状態現況 | `PLAN`、問題定義 / KPI / ソリューション方向再整理完了、詳細仕様 / スケジュール / 成果物リンクはTBD |
| ターゲットバージョン | `TBD` |
| 関連チケット | [LINEPLAN-83291](https://jira.workers-hub.com/browse/LINEPLAN-83291) |
| 関連Wiki | `LINE MINI PF - OA Friend Add UI Improvement`、`pageId=4275667493`、`v19` |
| 核心訂正 | half modalは全MINI Appユーザーに常に表示されるAs-Is画面ではなく、包括同意後に追加権限同意が必要な場合にのみ表示されるIncremental Consent画面 |
| 核心背景 | Simple Consentにより全ユーザーの約`82%`は追加権限同意なしにMINI Appに進入し、追加権限同意画面は約`18%`にのみ表示される |
| 核心問題 | Incremental Consent画面がサービス利用に必要な必須権限同意ステップではなく、閉じてもよいイベント・プロモーション性ポップアップとして誤認される可能性がある |
| 転換参考指標 | PermissionConsent Full Screen友だち追加率約`40%`、IncrementalConsent Half Modal友だち追加率約`24~25%`; 主要CP Garden Match現在`14%`、目標`19%` |
| 核心解決方向 | 呼び出しタイミングの標準化、コンテンツ表示遅延緩和、half modal情報構造調整、OA友だち追加Benefit伝達、拒否後共通UXポリシー策定 |
| 主要依存性 | CP実装範囲、LIFF JS SDK / SubWindow / Login Web FE役割、サーバーAPI / ネットワーク遅延、PIA / UXLT / Accessibility確認、A/Bテスト設計 |

## Project Overview

| # | Description |
| --- | --- |
| **Overview** | * 本プロジェクトは包括同意後に追加権限同意が必要なMINI Appでhalf modalで表示される権限同意画面がマーケティング性ポップアップとして認識され、ユーザーが最終同意とOA友だち追加まで至らない問題を減らすためのUX改善案 |
| **Background** | * **Simple Consentは全体UXを改善したが、Incremental Consent表示区間の転換体験は追加改善が必要**<br>+ 全ユーザーの約`82%`は追加権限同意なしにMINI Appに進入し、追加権限同意画面は約`18%`にのみ表示されて全体同意表示負担を減らす効果がある状況<br>+ しかし追加権限同意が必要な場合、OA友だち追加率が既存対比低下していることを確認<br>+ これは追加権限同意half modalに出会うユーザーにOA友だち追加の目的が十分に伝わっていない可能性を示唆する |
| **Problem** | * **1) Incremental Consent画面の表示タイミング / コンテンツ呼び出し遅延 / UI形式で必須同意ステップではなく閉じてもよいポップアップとして認識**<br>+ LINE内でhalf modal形式はイベント、プロモーション等の案内性ポップアップとして多く活用され、ユーザーに軽く閉じられる画面という使用経験が形成されている<br>+ このような文脈でMINI App起動後に表示されるIncremental Consent画面もサービス利用のための必須ステップではなくマーケティング性ポップアップとして認識される可能性が高い<br>+ 実際に主要CPの現在OA友だち追加同意率は`14%`水準で目標対比低い水準<br>+ したがって現在の転換損失は拒否よりも当該画面を`進行すべきステップ`として認識できないUX構造に起因する状況 |
| **Goal** | * **追加権限同意画面をサービス利用に必要な必須ステップとして認識させるUX改善**<br>+ 追加権限同意画面がマーケティング性ポップアップではなくサービス利用に必要なステップとして認識されるよう改善<br>+ CP実装によって異なる権限同意呼び出しタイミングを整理し、ユーザーが権限リクエストに出会う文脈を予測可能に提供<br><br>* **権限同意目的とOA友だち追加Benefitを両方明確に伝える情報構成**<br>+ 権限リクエストの目的を優先伝達してサービス利用に必要な手続きであることを認識<br>+ OA友だち追加時に提供されるクーポン、イベント、特典を明確に案内して友だち追加動機強化 |

## Background

### Problem: KPI

Simple Consentは全体権限同意表示負担を減らしたが、Incremental Consentが実際に表示される区間ではOA友だち追加転換損失が残っている。

| 問題 | 核心文 | Description |
| --- | --- | --- |
| **Simple Consent拡大障壁発見** | Simple Consentで全体同意体験はシンプルになったが、追加権限同意後の友だち追加転換が低くCP説得根拠が弱くなる可能性がある | 全ユーザーの約`82%`は追加権限同意なしにMINI Appに進入し、追加権限同意画面は約`18%`にのみ表示される。ただしIncremental Consent区間で友だち追加転換が低下すると、主要CPがSimple Consent ON拡大を受け入れにくい可能性がある |
| **OA友だち追加率低下** | 簡略化権限同意適用後に友だち追加率が既存Full Screen対比約`15%p`低下した | PermissionConsent Full Screen基準友だち追加率は約`40%`水準だが、IncrementalConsent Half Modal基準は約`24~25%`水準。主要CP Garden Match基準現在友だち追加率は`14%`水準で目標`19%`対比`5%p`不足 |

## KPI

目標増加数値は任意目標値である。実際のtargetはA/Bテスト設計とデータチーム確認後に確定する。

| # | Metrics | Hypothesis & Goal | Ref. baseline / Caveat |
| --- | --- | --- | --- |
| **Primary KPI** | OA友だち追加率 | * [H1] 追加権限同意画面の呼び出しタイミングをサービス利用文脈に合わせて調整するとOA友だち追加率が上昇するだろう<br>* [H2] 追加権限同意画面UIと情報構造を変えてマーケティング性ポップアップではなくサービス利用ステップとして認識させるとOA友だち追加率が上昇するだろう<br>* [G] OA友だち追加率`+15%p`増加目標 | Simple Consent後に低下した友だち追加率回復目標<br>* PermissionConsent Full Screen: 約`40%` (`2026-01 ~ 2026-06`)<br>* IncrementalConsent Half Modal: 約`24~25%` (`2026-01 ~ 2026-06`) |
| **Secondary KPI** | 権限同意率 | * [H1] コンテンツ読み込み遅延による初期離脱を減らし画面目的を先に伝えると追加権限同意率が上昇するだろう<br>* [G] 各同意画面中最も高い権限同意率達成、約`60%`水準目標 | |

## Proposed Solution

### Solution 1: コンテンツ呼び出し速度向上

追加権限同意画面はコンテンツが完成される前にhalf modal UIと閉じるPathが先に認識されると、ユーザーが画面目的を確認する前に離脱する可能性がある。

### Solution 2: 追加権限同意呼び出しタイミング & 終了Flow

追加権限同意画面の表示タイミングがCP実装によって異なると、ユーザーはこの画面がいつなぜ表示されるか学習しにくい。Platform観点で呼び出し時点を標準化し、閉じるまたは拒否後の処理フローも共通UXで整理する。

### Solution 3: 追加権限同意UI画面改善

現在のIncremental Consent画面は権限同意とOA友だち追加Benefitが一画面に混在しており、ユーザーが画面の目的をマーケティング性選択画面として理解する可能性がある。

権限同意目的を先に伝え、OA友だち追加Benefitは選択理由を説明する情報として分離する。

## 現在の状態

- 現在のステップはProject Wiki `v19`最終企画書基準でローカル`spec_status.md`を更新した状態
- Wikiは修正しない
- 核心問題定義を`閉じてもよいポップアップとして誤認されるIncremental Consent UX構造`として再整理
- KPIは`同意率`より`OA友だち追加率`をPrimary KPIとし、低下幅をPermissionConsent Full Screen対比約`15%p`と整理
- ソリューションはコンテンツ表示遅延、呼び出しタイミング & 終了Flow、UI画面改善の3軸で整理

## Open Points

| 項目 | 現在の状態 | 確認主体 / 次のアクション |
| --- | --- | --- |
| target version | TBD | 開発feasibilityと優先順位確認 |
| PLAN JIRA Ticket | [LINEPLAN-83291](https://jira.workers-hub.com/browse/LINEPLAN-83291) | Epic生成完了、詳細サブチケット分離が必要 |
| 呼び出しタイミング標準化 | Platform共通呼び出し方向で提案 | CP実装影響、SDK / FE / Native制御可能範囲確認 |

## 参考リンク

- Project Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+OA+Friend+Add+UI+Improvement
- Project Wiki Page: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493

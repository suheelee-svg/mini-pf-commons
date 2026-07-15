<!-- auto-translated: 2026-07-15 -->
---
name: OAチャンネル同意画面
status: PLAN
target: "TBD"
startDate: "TBD"
endDate: "TBD"
pic: 김용민
domain: PLATFORM
expectedImpact: "公式OA 1,000万TR達成"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Add+MINI+OA+in+Channel+Consent"
milestones:
  devStart: "TBD"
  devEnd: "TBD"
  qaStart: "TBD"
  qaEnd: "TBD"
owner: yongmin-kim
last_updated: 2026-07-15
---

## 目的
MINI Appのチャンネル同意画面に公式OAを追加することでTarget Reachを拡大し、MINI OAの友だち獲得によるDAU増加を図る

## Expected Impact
- MINI App公式OA **1,000万TR** 達成
- 純粋DAU影響 > 0：OA新規友だち増加によるDAU増加 > チャンネル同意率低下によるDAU減少

## 現況
_最終確認: 2026-05-06_

- **状態**: DESIGN / IN DEV REVIEW — スペック草案完了、Dev Reviewステージ
- **スペック要約**: チャンネル同意画面にMINI App OA sectionを追加（Toggle デフォルトON、すでに友だちの場合は非表示）
- **Scope Out**: '包括同意'プロセスは本プロジェクトの範囲外
- **A/B Test計画**: Group A（現行仕様）vs Group B（1st View内トグル表示）/ JP対象 / 2週間テスト + 1週間分析
  - ⚠️ 当初2025年12月開始予定 → 6ヶ月以上遅延。GW以降の現在スケジュール再確認が必要

## Success Metric
| 区分 | Metric | 基準 |
|------|--------|------|
| Success | 純粋DAU影響 > 0 | DAU Gain > DAU Loss |
| Success | チャンネル同意率低下 | ≤ **5%p**（BEP基準 4.8%p） |
| Guardrail | CP OA友だち追加率 | 有意な低下がないこと（CBCと別途議論） |

## 未解決項目
- [ ] **A/B Testスケジュール再確認** — 当初2025年12月開始予定だったが遅延。現在のスケジュール把握が必要
- [ ] CP OA友だち追加率の許容基準 — CBCと別途議論必要
- [ ] DAU基準の確定（D0 vs D7）

## 参考リンク
- 📄 Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Add+MINI+OA+in+Channel+Consent
- 🎫 Plan Ticket: https://jira.workers-hub.com/browse/LINEPLAN-82627
- 🎭 OPERA: https://opera.linecorp.com/projects/E0002115400
- 🎨 Figma: https://www.figma.com/design/GJlBsDYN87Q3lxo1x192jS/Design-guide_Login?node-id=547-1300

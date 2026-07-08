<!-- auto-translated: 2026-06-24 -->

# LIFF Jira Ticket作成ガイド

## 背景

LIFF Jira Ticketは元々LIFF PMが直接作成・管理していました。  
しかし、**MINI PF KR PMが進行する案件については、LIFF TicketもKR PMが直接管理**することに変更されました。

特にサーバー作業が含まれる場合、LIFFプロジェクトにチケットを作成する必要があるため、以下のガイドを参考にしてください。

---

## Jiraプロジェクト

- **プロジェクト**: LIFF (`https://jira.workers-hub.com/projects/LIFF/issues/`)
- **Issue Type**: Epic

---

## チケット作成方法

### 1. Issue Type
- **Epic** で生成

### 2. Assignee
- **担当開発者**に指定

### 3. Fix Version (Version)
サーバーリリース基準で入力します。

| 表記 | 意味 | 例 |
|------|------|------|
| `YYYYMM/F` | 該当月上半期（初旬～中旬） | `202607/F` → 7月初まで対処必要 |
| `YYYYMM/M` | 該当月中後半期 | `202607/M` → 7月中後半まで対処必要 |

> **例**: 7月初までサーバー対処が必要な場合 → Fix Version: `202607/F`

---

## 参考

- KR PMが主導する案件であっても、LIFFサーバー作業が含まれる場合、必ずLIFFプロジェクトにチケットを作成する
- LINE PLANで生成する一般チケットと別途管理
- 関連Slackスレッド: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1773221162601329?thread_ts=1773048258.951429&cid=C08P8RNNJLE

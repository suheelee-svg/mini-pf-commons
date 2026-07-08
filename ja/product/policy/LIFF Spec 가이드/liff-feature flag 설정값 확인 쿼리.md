<!-- auto-translated: 2026-06-24 -->

# DISABLE_MULTI_TAB=true 設定 Verified MINI サービス確認クエリ

Verified MINI サービス中、`DISABLE_MULTI_TAB` feature flag(`DMT`)が true に設定されたサービスリストを照会します。

**用途**: MY MINI History Redirection Known Limitation 2 (`DISABLE_MULTI_TAB=true` アプリ非対応)の実際の影響範囲を把握すること

**確認結果 (2026-06-16)**: PROD 基準 3件

```sql
SELECT DISTINCT
    c.application_types,
    c.region,
    c.channel_id
FROM
    iu.liff.liff AS l
JOIN
    iu.chgw.channel AS c
    ON l.channel_id = c.channel_id
WHERE
    c.env = 'PROD'　　---------PUBLISHED_MINI
    AND json_array_contains(l.features, 'DMT')
ORDER BY
    c.application_types,
    c.region,
    c.channel_id
```

**参考**:
- [リダイレクションロジックの精査 — Known Limitations のフォローアップ対応](../../bokyung/projects/refine-redirection-limitations-followup.md)
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781499425735569?thread_ts=1780898399.456399&cid=C08P8RNNJLE

---

> **⚠️ 参考事項**: このクエリは `DISABLE_MULTI_TAB` (`DMT`) feature flag を確認するためのものです。他の feature flag を確認したい場合は、`json_array_contains(l.features, 'DMT')` の `'DMT'` 部分を該当の flag 値に変更してください。

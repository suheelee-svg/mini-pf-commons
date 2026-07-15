---
title: "LIFF Feature Flag 설정값 확인 쿼리"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# DISABLE_MULTI_TAB=true 설정 Verified MINI 서비스 확인 쿼리

Verified MINI 서비스 중 `DISABLE_MULTI_TAB` feature flag(`DMT`)가 true로 설정된 서비스 목록 조회.

**용도**: MY MINI History Redirection Known Limitation 2 (`DISABLE_MULTI_TAB=true` 앱 미지원) 실 영향 범위 파악

**확인 결과 (2026-06-16)**: PROD 기준 3개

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

**참고**:
- [Refine Redirection Logic — Known Limitations 후속 대응](../../bokyung/projects/refine-redirection-limitations-followup.md)
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781499425735569?thread_ts=1780898399.456399&cid=C08P8RNNJLE

---

> **⚠️ 참고사항**: 이 쿼리는 `DISABLE_MULTI_TAB` (`DMT`) feature flag를 확인하기 위한 것입니다. 다른 feature flag를 확인하려면 `json_array_contains(l.features, 'DMT')`의 `'DMT'` 부분을 해당 flag 값으로 변경하세요.

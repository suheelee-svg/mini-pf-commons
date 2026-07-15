---
title: "LIFF Jira Ticket 작성 가이드"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# LIFF Jira Ticket 작성 가이드

## 배경

LIFF Jira Ticket은 원래 LIFF PM이 직접 생성·관리했다.  
그러나 **MINI PF KR PM에서 진행하는 안건에 대해서는 LIFF Ticket도 KR PM이 직접 관리**하는 것으로 변경되었다.

특히 서버 작업이 포함된 경우 LIFF 프로젝트에 티켓을 생성해야 하므로, 아래 가이드를 참고할 것.

---

## Jira 프로젝트

- **프로젝트**: LIFF (`https://jira.workers-hub.com/projects/LIFF/issues/`)
- **Issue Type**: Epic

---

## 티켓 작성 방법

### 1. Issue Type
- **Epic** 으로 생성

### 2. Assignee
- **담당 개발자**로 지정

### 3. Fix Version (Version)
서버 릴리즈 기준으로 입력한다.

| 표기 | 의미 | 예시 |
|------|------|------|
| `YYYYMM/F` | 해당 월 상반기 (초~중순) | `202607/F` → 7월 초까지 대응 필요 |
| `YYYYMM/M` | 해당 월 중후반기 | `202607/M` → 7월 중후반까지 대응 필요 |

> **예시**: 7월 초까지 서버 대응이 필요한 경우 → Fix Version: `202607/F`

---

## 참고

- KR PM이 주도하는 안건이라도 LIFF 서버 작업이 포함된 경우 반드시 LIFF 프로젝트에 티켓을 생성한다
- LINE PLAN에서 생성하는 일반 티켓과 별도로 관리됨
- 관련 Slack 스레드: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1773221162601329?thread_ts=1773048258.951429&cid=C08P8RNNJLE

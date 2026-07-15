---
title: "PIA LIFF Consent Issue"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# PIA Issue: LIFF CP 정보이용 동의 미취득 문제

## 참조 문서
- **PIA 정리 Wiki**: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4105833219
- **PIA 상담 Slack**: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778550444736359?thread_ts=1777357425.641329&cid=C060CRYGM0V
- **Dev. 논의 Thread**: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778552090844329?thread_ts=1776911111.898189&cid=C08P8RNNJLE
- **Product 2-a 팀 Thread**: https://group-workers-hub.slack.com/archives/C0AK2BBRAAD/p1778550813368329
- **최초 발견 계기**: MY MINI History Redirection Logic spec (pageId=3365002101)

---

## 현재 결론 (2026-05)

### 1) MY MINI LIFF 5종
- **Flag OFF로 대응 가능** → 실무상 문제 없음
- 별도 PIA 미실시였으나 spec out 확정으로 해소

### 2) Redirection
- **LIFF를 로직에서 제외하고 진행하면 문제 없음**
- MINI App(ミニアプリ)만 `liff.preferCachedInstance=true` 적용 대상으로 진행

### 3) 미해결 이슈 — MultiTab
- Redirection에서 PIA가 이슈로 제기한 기준: **"특정 CP와 통신한 맥락을 담은 데이터를 사용하는가"**
- morikubo-san(Dev.) 확인 결과: **MultiTab도 내부적으로 LIFF ID + cached instance 식별자(session ID에 해당하는 값)를 매칭**하여 캐시 존재 여부 판단 및 resume 수행
- 따라서 Redirection과 동일한 로직이 MultiTab에도 존재하며, **MultiTab에서 LIFF session을 보여주는 것이 동일한 PIA 기준으로 이슈가 될 수 있음**
- Seki-san(PIA 담당)도 "MultiTabの詳細はまだ追いきれていない"고 인정 → **미확인 상태**

---

## 핵심 이슈 요약

**LIFF의 CP(Content Provider)로부터 "통신의 비밀(通信の秘密)"에 관한 동의를 일절 취득하지 않은 상태.**

### PIA 판단 기준 (Seki-san, 2026-05 확인)
- 데이터가 어디서 생성되었는가(client vs. server)는 판단 기준이 **아님**
- **"특정 통신(유저↔CP)과 연결되어 사용된 데이터인가"** 가 기준
  - 예: "이 유저가 스타벅스 LIFF에서 마지막으로 본 페이지" = 특정 통신과 연결 → 通信の秘密 해당
  - 예: 프로필의 유저 ID = 특정 통신과 미연결 → 通信の秘密 非해당
- Session ID가 client 생성이든 server 생성이든 무관하게, **그 데이터가 특정 CP와의 통신 맥락을 담으면** 규제 대상

### LIFF 접속 플로우에서의 경계선 (Seki-san, 2026-05 추가 확인)

morikubo-san이 제시한 LIFF 접속 플로우를 기반으로 Seki-san이 경계선을 명확화:

```
1. 유저가 LINE app 내에서 LIFF URL 탭
2. LINE app이 URL parse → LIFF ID 추출
3. LIFF ID로 LY server에 LIFF app configuration 요청
4. entryURL 취득
5. entryURL을 WebView에 load
6. 유저가 CP 콘텐츠 이용
```

> **통신의 비밀 경계선은 Step 1과 2 사이**

| Step | LY의 역할 | 통신의 비밀 |
|------|----------|-----------|
| 1 (LY 페이지에서 탭) | 통신의 **당사자** | 非해당 (다소 공격적 해석이나 허용) |
| 2 이후 (LIFF ID 추출 ~ CP 접속) | 통신의 **매개자** | **해당** |

### 구현 방식과 PIA 판단의 관계 (2026-05 추가 확인)

- **서버에 유저 접속 이력이 저장되고 기능에 활용** → 확실히 NG (예외 적용 불가)
- **Client 내에만 닫혀있는 데이터를 활용** → 리스크 있음, 사내 조정·의사결정 필요 (MultiTab 전례)
- Seki-san 발언: *"접속 이력 URL이 Client 내에만 저장되고 LY server에 전송되지 않는 성질이라면 — 가능성은 일정 부분 있다 (개인적으로는 높다고 생각하나 확약 불가)"*

→ 즉 현재 Redirection이 NG인 직접적 원인은 **MY MINI History 자체가 LY server에 저장된 유저 접속 이력**이며, BE가 그 이력을 기반으로 파라미터를 주입하는 구조이기 때문.

### 개발 구현 관점 체크포인트 (LIFF 관련 기능 기획 시)

> **"이 기능이 작동하기 위해, 유저가 어떤 LIFF(CP)에 접속했는지를 LY가 알아야 하는가?"**

- **YES + 서버에 데이터 존재** → 확실히 NG, PIA 검토 필수
- **YES + Client에만 닫혀있음** → MultiTab처럼 사내 조정 프로세스 필요
- **NO** → 원칙적으로 문제 없음

---

## 동의 현황

| 대상 | CP 동의 | 비고 |
|------|--------|------|
| MINI App (ミニアプリ) | **O** (취득 완료) | 모든 MINI App에서 처리 가능 |
| LIFF | **X** (미취득) | CP 동의 없음 → 원칙적으로 불가 |
| to-C 유저 (LIFF) | 혼재 | 동의한 유저에 한해 제공 가능 |

---

## PIA 최종 판단 (Seki-san, 2025-05)

- **MINI App**: 전체 구현 가능
- **LIFF**:
  - to-C 유저가 동의한 경우 → 해당 유저에 한해 제공 가능
  - to-C 유저가 동의하지 않은 경우 → 제공 불가

---

## Feature별 PIA 대응 이력

| Feature | PIA 결과 | 통신의 비밀 해당 | 통과/NG 근거 |
|---------|---------|---------------|------------|
| MY MINI LIFF 5종 (Phase 1) | N/A (미실시) | — | 단순 표시로 active processing 없음으로 처리 |
| MY MINI LIFF Backfill (Phase 2) | DONE ✅ | O | 별도 PIA 실시, 통과 |
| OA LIFF (쿠폰/쇼카드/멤버십) | DONE ✅ | 해당 없음 | LY 자사면(自社面) → 통신 당사자 조건 미충족 |
| MultiTab | DONE ✅ | O (URL 등 4개 데이터) | Client-only 보관, LY 서버 미전송 → 侵害 없음 |
| MY MINI Redirection | NG ❌ | O | LIFF CP 동의 미취득 + 특정 통신 맥락 데이터 사용 |

---

## MultiTab과 Redirection 비교

| # | | Multi Tab | MY MINI Redirection |
|---|---|-----------|-------------------|
| 1 | **기능 목적** | "이 WebView가 지금 열려있냐" (앱 상태 관리) | "유저가 이 CP에 마지막에 어디 있었냐" (접속 이력 복원) |
| 2 | 식별자 | WebView Instance Reference (OS 메모리 포인터) | LIFF Session ID (client 내부 생성, 서버 미연동) |
| 3 | **매칭에 쓰이는 LIFF ID 출처** | Client 내부 (지금 열려있는 탭) | **LY server에 저장된 유저 접속 이력** |
| 4 | 매칭 처리 위치 | Client | Client |
| 5 | 통신의 비밀 해당 데이터 존재 | ✅ URL, Screenshot | ✅ LIFF URL (접속 이력) |
| 6 | 단말 내 닫힘 예외 적용 | ✅ Client-only 보관 → 예외 적용 가능 | ❌ 출처가 이미 LY server |
| 7 | **"유저가 CP에 접속했다는 사실"을 LY가 활용하냐** | ❌ 몰라도 작동 | ✅ **알아야만 작동** |
| 8 | PIA 결과 | ⚠️ 리스크 감안 사내 조정으로 통과 | ❌ NG |

> **핵심 논점:** morikubo-san은 "매칭 처리 위치(Client)"가 같으니 동일하다고 주장했으나, PIA는 "매칭에 쓰이는 데이터의 출처"가 다르다고 판단. Client에서 처리하더라도 그 재료가 LY server 이력 유래이면 NG.

> ※ Dev.(morikubo-san) 확인: MultiTab도 내부적으로 LIFF ID + cached instance 식별자 매칭을 수행. 단 그 LIFF ID는 Client 내부(현재 열려있는 탭)에서 가져오는 것으로, LY server 이력 기반이 아님.
> ※ MultiTab은 "리스크 포함한 사내 조정·의사결정을 거쳐 통과"된 것으로, 완전히 클린한 케이스가 아님. Seki-san은 MultiTab 상세를 아직 완전히 확인하지 못한 상태(「まだ追いきれていない」) → ③번 재검토 예정.

---

## 해결 방향 (PIA 제시)

1. **LIFF CP로부터 동의를 새로 취득** (일본 미니앱 사업부 관리 영역)
2. **동의 취득 대상/Flow만 기술적으로 허용**, 미취득 경로는 차단 + 감사 체계 구축

---

## MINI PF에 미치는 영향

**이 이슈는 LIFF ID/Session ID를 활용하는 모든 MINI PF spec에 공통 제약으로 작용한다.**

향후 아래와 같은 spec 기획 시 반드시 LIFF 포함 여부를 먼저 확인해야 함:
- 세션/상태 복원 관련 기능
- LIFF ID 기반 개인화/필터링 로직
- LIFF Session 정보를 참조하는 BE 처리

**기획 단계 체크 질문:**
> "이 기능이 작동하기 위해, 유저가 어떤 LIFF(CP)에 접속했는지를 LY가 알아야 하는가?"
- YES + LY server에 이력 데이터 존재 → **즉시 PIA 검토 필요, 높은 확률로 NG**
- YES + Client 내에만 닫혀있음 → **사내 조정 프로세스 필요 (MultiTab 전례 참고)**
- NO → 원칙적으로 문제 없음

---

## 관련 Jira
- PRIVACY-3635 (Smart Gate 신청 시 자동 생성, 현재 Close 예정)
- CONSULTINGDD-279

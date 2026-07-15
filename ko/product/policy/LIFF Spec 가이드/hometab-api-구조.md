---
title: "Hometab API 구조"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# Home Tab 데이터 구조 — Recently Used vs MINI Tab MY MINI

> 마지막 확인: 2026-06-16  
> 참고 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=2262540508

---

## 핵심 요약

Home Tab의 Recently Used와 MINI Tab의 MY MINI는 **비슷해 보이지만 데이터 구조가 완전히 달라요.**

| | Recently Used (Home Tab) | MY MINI (MINI Tab) |
|---|---|---|
| 데이터 출처 | 단말 Local DB | MINI PF BE 서버 |
| API | 없음 (Home Tab Client가 Local DB 직접 읽음) | `GET /internal/mini/app-suggestions` |
| MINI PF 개입 | ❌ 없음 | ✅ 있음 |
| 3rd party MINI 표시 | ✅ (`liff.init()` 실행 이력 있으면) | ✅ |
| 서버가 유저 이력 앎 | ❌ 서버는 모름 | ✅ 서버에 기록됨 |

---

## Recently Used 구조

```
유저가 MINI App 실행
    ↓
liff.init() 실행
    ↓
단말 Local DB에 Service ID + Timestamp 저장
    ↓
Home Tab Client가 Local DB 읽어서 Recently Used 표시
```

- **MINI PF 서버 전혀 개입 안 함**
- 같은 계정이어도 단말마다 표시가 다를 수 있음 (Local DB 기준)
- 유효기간: 마지막 실행으로부터 **10일**
- 최대 표시: **2개** (최근 사용순)
- 3rd party MINI App도 `liff.init()` 실행 이력이 있으면 표시됨

### Services Section 전체 구조 (1st depth)

| 영역 | 데이터 출처 | 대상 | 최대 표시 |
|---|---|---|---|
| Recently Used | 단말 Local DB | Family Service + MINI App (3rd party 포함) | 2개 |
| Fixed Service List | CMS (HCS) | 1st party only | 5개 |

### Services 2nd depth Mini App 섹션

| 영역 | 데이터 출처 | 대상 | 최대 표시 |
|---|---|---|---|
| Mini App 섹션 | 단말 Local DB | MINI App (3rd party 포함) | 8개 (ESC 설정값 기준) |

---

## UTM 작업 관점 적용

Recently Used / Services 2nd depth에서 MINI App 기동 시 UTM 파라미터 추가 작업:
- **MINI PF 서버 작업 없음** — 데이터 자체가 서버 경유가 아님
- **Home Tab Client가 LIFF URL 생성 시 파라미터 append**하는 방식으로 구현
- 구현 요청 대상: Home Tab Client Dev

| 진입 경로 | `liff.utm_content` |
|---|---|
| Recently Used 클릭 | `recently-used` |
| Services 2nd depth > Mini App 섹션 클릭 | `services` |

---

## 관련 문서

- [MINI PF UTM 추가 과제 Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4310268051)
- [liff-utm-parameters.md](./liff-utm-parameters.md)
- Home Tab Services Section Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=2262540508

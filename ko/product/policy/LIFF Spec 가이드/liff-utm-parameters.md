---
title: "LIFF UTM Parameters"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# LIFF UTM Parameters 정리

> 원본 위키: https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=dpp&title=LIFF+-+LIFF+UTM+Parameters  
> 마지막 확인: 2026-06-04 | 위키 ID: 2845004450

---

## 개요

LIFF로의 유입 경로를 파악하고 시책 효과를 측정하기 위해 사용하는 URL 파라미터.  
LIFF 서버가 liff URL에서 `liff.utm_xxx` 파라미터를 취득하여 **서버 사이드 로그**로 수집한다.

- 파라미터 prefix: `liff.utm_*` (LIFF팀 독자 파라미터 — 일반 `utm_*`와 별개)
- 적용 대상: LIFF 및 MINI App

---

## 파라미터 정의

| 파라미터 | 필수 | 자유 설정 | 설명 | 허용값 예시 |
|---|---|---|---|---|
| `liff.utm_source` | ✅ | ❌ 목록에서만 선택 | 유입 소스 (어디서 왔는가) | `line`, `yahoo`, `meta`, `tiktok`, `mercari`, `amoad`, `criteo`, `gain`, `gda`, `gongcha`, `i-mobile`, `line_paid`, `smartnews`, `teads`, `facebook` 등 |
| `liff.utm_medium` | ✅ | ❌ 목록에서만 선택 | 유입 매체·서피스 (어떤 경로인가) | `minitab`, `wallet`, `home`, `universal_search`, `lad`, `oa`, `talk`, `display`, `email`, `social`, `video`, `referral`, `point_offerwall`, `yda`, `ytop` 등 |
| `liff.utm_campaign` | ❌ | ✅ 자유 설정 | 캠페인 제목 | `cpa-launchapp_250910`, `mini_inflow-monitoring-from-wallet` |
| `liff.utm_content` | ❌ | ✅ 자유 설정 | 서피스 상세 (하위 영역 구분) | `app-suggestions_history`, `categories_1`, `mini_oa`, `recommendations_top-slot` |
| `liff.utm_term` | ❌ | ✅ 자유 설정 | 키워드 | (자유) |
| `liff.utm_team` | ❌ | ❌ 팀명 등록 필요 | 분석 담당 팀 식별 (충돌 방지) | `mini`, `minimkt`, `mini_poc` |

> `utm_source`, `utm_medium`, `utm_team` 신규 값 추가 시 → `#help-liff-mini` 채널에 요청
> 기존 parameter에 value만 추가하는 경우 LIFF Server 구현 작업은 없지만, 값이 무질서하게 늘어나지 않도록 LIFF 팀 확인 및 관리표 담당 TR 팀 공유가 필요하다.

---

## 파라미터 역할 이해

### 계층 구조

```
source  (플랫폼/브랜드 — 어디서)
  └─ medium   (서피스/채널 — 그 안의 어떤 경로)
       └─ campaign  (시책 단위 — 어떤 캠페인/이벤트)
            └─ content  (세부 슬롯/위치 — 화면 내 어느 위치)
```

### source vs medium 구분

- **source** = 플랫폼·브랜드 단위. LINE 앱 자체인지(`line`), 유료광고인지(`line_paid`), 외부 플랫폼인지(`yahoo`, `meta`)
- **medium** = 그 플랫폼 안에서의 서피스·채널 타입. 어느 탭/기능을 통했는지 (`wallet`, `minitab`, `oa`, `lad`)

| source | medium | 의미 |
|---|---|---|
| `line` | `wallet` | LINE 앱 → Wallet Tab 경유 |
| `line` | `minitab` | LINE 앱 → MINI Tab 경유 |
| `line` | `universal_search` | LINE 앱 → Universal Search 경유 |
| `line` | `oa` | LINE 앱 → OA 경유 |
| `line_paid` | `lad` | LINE 유료광고 → LAD 지면 경유 |
| `line_paid` | `wallet` | LINE 유료광고 → Wallet 지면 경유 |
| `yahoo` | `yda` | Yahoo → YDA 광고 경유 |

### source·medium은 구조적 고정값, campaign은 운영적 변동값

| 파라미터 | 성격 | 누가 세팅 | 변경 빈도 |
|---|---|---|---|
| `source`, `medium` | 채널 타입 — 경로 구조 자체 | 개발 시 한 번 세팅 | 거의 변하지 않음 |
| `campaign` | 시책 단위 — 어떤 캠페인으로 들어왔나 | 마케터가 시책마다 직접 정의 | 시책마다 새로 생성 |
| `content` | 화면 내 세부 슬롯/위치 | 개발 시 세팅 | 모듈 구성 변경 시 |

실제 예시:
```
line → wallet → sallycp_260530         → (null)
line → wallet → game_theme_癒やし特集   → JP+MINI_ThemeModule_A_6029
line → oa     → richmenu_260410        → minioa
```

→ `wallet`은 고정. 그 안에서 **어떤 시책으로 들어왔냐**를 `campaign`으로 구분. 새 시책마다 마케터가 campaign 값을 새로 만들어 URL에 붙임.

---

## 네이밍 규칙

- **소문자만** 사용, 허용 문자: `[a-z0-9_-]`
- `-` (하이픈): 단어 구분자 (예: `app-suggestions`, `point-offerwall`)
- `_` (언더스코어): 계층·필드 구분자 (예: `app-suggestions_history`)
- 선두/말미 `-`/`_` 금지, 연속 `--`/`__` 금지
- URL 인코딩 필수 (URL 쿼리 파라미터로 전달)
- Universal Search 유입은 `liff.utm_medium=universal_search`로 정리. 2026-06-02 Slack 확인 기준, 기존 naming rule상 위화감 없고 사용 가능하다는 LIFF 팀 코멘트가 있었다.

**좋은 예시:**
```
liff.utm_content=app-suggestions_history   → App Suggestions 서피스의 history 슬롯
liff.utm_campaign=mini_inflow-monitoring-from-wallet
liff.utm_medium=point-offerwall
liff.utm_medium=universal_search
```

**나쁜 예시:**
```
mini__inflow
_wallet / wallet_
app--suggestions_history
```

---

## URL 예시

```
https://miniapp.line.me/xxxxx
  ?liff.utm_source=line
  &liff.utm_medium=wallet
  &liff.utm_campaign=cpa-launchapp_250910
  &liff.utm_content=app-suggestions_history
  &liff.utm_team=minimkt
```

Universal Search 유입 예시:
```
https://miniapp.line.me/xxxxx
  ?liff.utm_source=line
  &liff.utm_medium=universal_search
  &liff.utm_team=mini
```

---

## 실제 사용 중인 UTM 파라미터 (주요 서피스)

| 서비스 / 유입 경로 | utm_source | utm_medium | utm_team | utm_content |
|---|---|---|---|---|
| Wallet Tab > 카테고리 > 앱 | `wallet-tab:categories` | (null) | (null) | (null) |
| Wallet Tab > History / Recommend App | `wallet-tab:app-suggestions` | (null) | (null) | (null) |
| MINI App Home (MINI Tab > 2nd depth) | `line` | `mini_app_home` | (null) | `{카테고리prefix}_{categoryId}` |
| LINE Universal Search > MINI App/LIFF | `line` | `universal_search` | `mini` | (필요 시 자유 설정) |

---

## 데이터 저장 방식

- **수집 주체**: LIFF 서버 (liff URL에서 `liff.utm_xxx` 파라미터 파싱)
- **저장 위치**: LIFF event log (서버 사이드 로그)
  - 2025/09 이후: `liff.utm_source`, `liff.utm_medium`, `liff.utm_campaign` → LIFF event log 출력
  - 이후: `liff.utm_content`, `liff.utm_term`, `liff.utm_team` 추가 출력 (LIFF-934, LIFF-920)
- **value 추가 방식**:
  - Wiki 관리표에 기재된 값이 그대로 로그로 출력되는 구조라, 기존 parameter value 추가만으로는 LIFF Server 구현 작업이 필요하지 않다.
  - 기술적으로 임의 값 사용은 가능하지만, 관리 난립 방지를 위해 LIFF 팀 확인 후 관리표에 반영한다.
  - 특정 `토크룸` 유래임을 식별할 수 있는 정보가 포함되지 않는 한, 과거 PIA 협의 기준 통신 비밀 관점의 추가 우려는 낮은 것으로 정리되어 있다.
- **접근 방법**: `liff_pro.liff_event_log_minimum_columns` 테이블
  - session parameter로 파싱되는 것은 `liff.utm_*` prefix가 붙은 파라미터
  - ⚠️ `liff.utm_source=line&liff.utm_medium=wallet` 형태는 LIFF 서버 전용이며 **UTS에서 session parameter로 파싱되지 않는** 경우 있음 (보경님 W23 스크럼 확인)

---

## LIFF 서버 로그 vs UTS — 테이블 비교

| | LIFF 서버 로그 | UTS |
|---|---|---|
| 테이블 | `liff_pro.liff_event_log_minimum_columns` | `liff.uts_line_liff_v2_pi_filtered` |
| 수집 주체 | LIFF 서버 | 클라이언트 (앱) |
| 언제 잡히나 | LIFF가 열릴 때 HTTP 요청 시 | 앱 내 화면 전환·액션 발생 시 |
| 무엇을 보나 | "어디서 열렸나" (entry point) | "유저가 어떤 경로로 이동했나" (navigation flow) |
| 경로 파악 방식 | URL에 붙은 `liff.utm_*` 파라미터 | 이전 화면의 `screen_name` (referer) |
| UTM 파라미터 | ✅ 잡힘 | ✖️ 안 잡힘 (`liff.utm_*` 미파싱) |
| KPI 공식 테이블 | ✅ (Session/MAU 산출 기준) | ✖️ |

### UTM 방식과 UTS 방식의 차이

- **LIFF 서버 로그 (`liff.utm_*`)**: URL에 파라미터가 명시적으로 붙어있어야만 잡힘. 파라미터가 없으면 null. **구현 주체는 URL을 생성하는 클라이언트** (파라미터를 URL에 append하는 작업).
- **UTS**: 클라이언트 코드에 직접 로깅 로직을 삽입하는 방식. 화면 전환 시 이전 `screen_name`을 referer로 자동 기록. 파라미터 없어도 경로 추적 가능하나, KPI 공식 테이블과 수치가 맞지 않음.

→ **이 과제의 방침**: KPI 수치와 일치시키기 위해 `liff.utm_*` 방식 (LIFF 서버 로그) 을 정(正)으로 채택. UTS는 사용하지 않음.

---

## 구현 이력

| 날짜 | 내용 | Jira |
|---|---|---|
| 2025/07/22 | LIFF 서버에 UTM 파라미터 적용 (`liff.utm_source`) | LIFF-718 |
| 2025/09 | event log에 `utm_source`, `utm_medium`, `utm_campaign` 출력 | LIFF-897 |
| 2025/09~ | event log에 `utm_content`, `utm_term`, `utm_team` 추가 출력 | LIFF-934, LIFF-920 |
| 2026/01 | MINI App Home의 LIFF URL에 UTM 파라미터 추가 | LIFF-1060 |
| 2026/06/02 | Universal Search 유입 측정용 `liff.utm_medium=universal_search` 추가안 확인. 함께 사용할 값은 `liff.utm_source=line`, `liff.utm_team=mini`로 정리 | Slack `team-mini_platform` thread |

---

## 관련 문서

- [FY26 KPI 통일 — UTM 파라미터 일원화 현황](../../../kyungmin/projects/프로젝트-FY26-KPI-통일.md) (경민 로컬)
- [백로그 — Track MINI App Launch Path via UTM](../../backlog/platform/track-mini-app-launch-path-via-utm.md)
- LIFF UTM 파라미터 기본 룰 (LIFF팀 공식): https://wiki.workers-hub.com/display/dpp/LIFF+-+LIFF+UTM+Parameters
- liff.utm parameter 설정 현황 (서피스별 실제 설정값 관리표): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4065226180
- 미니앱 기동 경로 현황 정리 (CBD 작성, 진입 경로별 UTM 취득 현황): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4025872209
- Referer 정확도 이슈: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3533729017
- 신규 값 추가 요청: `#help-liff-mini` 채널
- Universal Search value 추가 논의: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780394474624199?thread_ts=1770286169.897089&cid=C08G6L1FFUJ
- LIFF UTM naming rule: https://wiki.workers-hub.com/display/dpp/LIFF+-+LIFF+UTM+Parameters+-+Rule
- PIA/DD 참고: https://wiki.workers-hub.com/pages/viewpage.action?pageId=2911997015

---

## 실제 데이터 현황 참고 (2026-05-30 기준)

> 상세 수치 및 쿼리: [utm-parameter-distribution.md](../../데이터-분석/쿼리/kyungmin/utm-parameter-distribution.md)

### UTM 부여율 — **전체의 약 1%만 UTM 있음**

| utm_source | 비율 |
|---|---|
| (null — UTM 없음) | **99.0%** |
| `line_paid` | 0.56% |
| `line` | 0.44% |
| `yahoo` 외 기타 | ~0% |

### utm_medium 분포 (UTM 있는 세션 중)

| utm_medium | 비율 | 설명 |
|---|---|---|
| `wallet` | **94%** | Wallet Tab 유입 |
| `minitab` | 3.2% | MINI Tab 직접 유입 |
| `lad` | 1.0% | LINE 광고(LAD) |
| `mini_app_home` | 0.4% | MINI App Home 2nd depth |
| `oa` | 0.3% | OA(Official Account) |
| `yda`, `email`, `display` 등 | ~0% | |

### utm_team (UTM 있는 세션 중)

| utm_team | 비율 |
|---|---|
| (null) | 99.4% |
| `minimkt` | 0.6% |
| `mini_poc` | ~0% |

### 주요 content 값 패턴

- `app-suggestions_history` / `app-suggestions_favorite` — Wallet > App Suggestions 슬롯
- `categories_{id}` — Wallet > 카테고리별
- `recommended_{slot}` — MINI App Home 추천 슬롯
- `JP+MINI_ThemeModule_A/B_{id}` — Theme Module
- `featured_mini_lp`, `minioa`, `bannercarousel_top` 등

### 주요 campaign 패턴

- `sallycp_{YYMMDD}` — Sally Campaign 날짜별 (`line_paid` × `minimkt`)
- `game_theme_{제목}` — 게임 테마 특집 모듈
- `richmenu_{YYMMDD}` — OA Rich Menu
- `{게임명}-line-{os}` — LAD 게임 광고 (`mini_poc`)
- `carousel_{미디어}{YYMM}` — Wallet 캐러셀 배너

### ⚠️ 비표준 값 실존 확인

위키 허용 목록에 없는 값이 실제 데이터에 존재:  
`offline`, `lp`, `print`, `poigeoa`, `Yahoo`(대소문자 오류)

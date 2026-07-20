---
title: "IAP Apple Mini Partner"
owner: yongmin-kim
last_updated: 2026-07-20
name: IAP Apple Mini Partner
status: DEV
domain: IAP
target: "26.14.0"
startDate: "2026-06-01"
endDate: "2026-08-28"
pic: 김용민
expectedImpact: "CP 수수료 부담 35%→20% (Apple 15%+LY 5%), FY26 GMV 목표 12억 엔"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program"
milestones:
  devStart: "2026-05-04"
  devEnd: "2026-08-05"
  qaStart: "2026-08-06"
  qaEnd: "2026-08-28"
---

## 목적
Apple Mini App Partner Program 자격조건 대응 및 인앱 구매 수수료 절감

## Expected Impact
- IAP 수수료 30% → **15%** (개발자 수익 85%)
- 기존 IAP 매출(26.01 기준 **70M JPY**) 대비 15% 추가 확보
- 신규 IAP 도입 서비스 증가 (예정: 18개 앱)

## 현황
_마지막 확인: 2026-07-20_

- **스코프**: ACA만 (Refund 제외, MINI 비즈니스 측 합의 완료)
  - Refund는 ACA 일정 확정 후 병행 검토 예정 (별도 릴리즈가 아닌 ACA와 타이밍 맞추는 방향)
- **타겟 버전**: **26.14.0 확정** (2026-06-01 IAP 정기미팅 — ACA+DAR 통합 릴리즈 결정)
- **릴리즈 방향 전환** (2026-05-12 Okamoto 동의 완료):
  - 기존: ACA 먼저 출시 (수수료 할인 없이 심사 선행 + CP 오픈)
  - **변경: DAR 동타이밍/이후 ACA 출시** — Apple Q&A 디펜던시 + GAIA migration으로 일정 확정 어려운 상황 → DAR 일정에 맞춰 함께 준비
- **일정**: 개발 완료 5월말 → Integration Test/QA 일정 미정 (ACA 타겟버전 확정 후 결정 예정)
- **GAIA**: **26.12.0 완료 확정** (혜연님 확인, 2026-05-18)
- **🆕 2026-06-18 IAP 미팅 — Apple Q&A 1차 종결 (그 후 6/19 Apple 답변으로 Q9 정정)** (스레드: [회의록](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781772792746419?thread_ts=1781517729.029359)):
  - **Q7 Display Name**: Item ID 자체는 Apple 심사 영향 없음. **Option B (Dynamic Display Name) 방향 확정** — 유저 오인 방지로 심사 리스크 최소화. 별도 TF 빌드 구현은 보류
  - **Q8 Refund URL**: 현행 방식 유지 확정. Refund link 추가 시 오히려 리젝 가능성. Send Consumption Information API로 상세 정보 전송하는 방식이 적합 → hayaishi가 Apple에 회신 예정
  - **Q9 partnerId/partnerName**: 6/18 시점에는 미니앱 단위(cpId/cpName) 방향으로 진행 가정 → **6/19 Apple 답변 수신 후 CP사 단위(provider, e.g. Playco) 방향으로 정정 확정** ([Apple 회신 스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781770456472269)). Apple 가이드라인 [Creating SKUs for the Mini App Partner Program](https://developer.apple.com/documentation/advancedcommerceapi/creating-skus-for-the-mini-app-partner-program) 기준
  - **Q10 customerConsented**: 기존 LINE IAP ToS 7.6조 동의 기반 `true` 송신 유지 확정. URL refund flow 폐기로 별도 동의 UI 불필요
- **🆕 후속 논의 사항** (Project General, 6/22 미팅 안건):
  - **1. Display Name 1:N 동적 설정 구조** (`[Mini App Name] - [Mini App Product Name]`)
    - Apple MAPP 필수 요건: 미니앱·상품별 동적 설정 필요
    - **양쪽 모두 cpId별로 다른 값이 필요** (현웅님 6/22 확인 → 용민 답변): 같은 generic ProductID를 여러 CP가 공유하더라도 `Mini App Product Name`은 CP·상품별로 별도 display name을 사용해야 함 (공통 문구 일괄 사용 금지)
    - Billing Server에서 1 ProductID : 복수 Display Name(1:N) 구조 변경 가능 여부 + ACA API request별 동적 지정 가능 여부 확인 필요
    - 혜연님 기술 feasibility ✅ (6/19), CP 영향도 최소화 방안 검토 중. MINI 측 사양·설정 협의 필요
  - **2. SKU Partner Name/ID — 식별 단위 변경** (CP사 단위)
    - Mini App Name (DisplayName): 공통 이름(LINE In-App Purchase) → 미니앱별 이름(e.g. Garden Match)
    - Mini App Partner Name: 미니앱 단위 CP Name → CP사 단위(e.g. Playco)
    - Mini App Partner ID: 미니앱 단위 CP ID → CP사 단위
    - Billing Server에 파트너사 정보 수신 경로 없음 → 신규 구현 필요. 스코프·공수·타겟 버전 영향 논의 필요

## 휴가 인수인계 (5/28~6/12)

> 📋 인수인계 위키: [Product 2-A - Handover - 26.05.28~06.12](https://wiki.workers-hub.com/display/CommunicationCompany/Product+2-A+-+Handover+-+26.05.28~06.12)
> ⚠️ 이 섹션은 2026-06-12 이후 삭제 예정

### 인수인계 태스크

| Task | Current Status | Next Action | Priority |
|------|---------------|-------------|----------|
| Apple Q&A 답변 수신 대응 (Q7/Q8/Q9/Q10) | Q7/Q8/Q9/Q10 모두 Apple 답변 대기 중. Q9/Q10은 용민이 Apple(Evelyn/Toyama)에 직접 이메일 발송 완료 (5/15) | 답변 수신 즉시 Hyeonwoong(JBI)에게 공유. 스펙 수정 필요 여부 판단 | 🔴 High |
| ACA 타겟 버전 확정 + 일정 픽스 | ACA+DAR **26.14.0** 통합 릴리즈 확정 (2026-06-01 정기미팅). QA 일정 재수립 필요 (태홍님과 협의). | Apple 답변(Q7/Q8/Q9/Q10) 수신 시 스펙 수정 여부 판단 후 혜연님 공유. 참고: [릴리즈 시나리오 위키](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4167194115) | 🟡 Medium |
| IAP 정기미팅 호스트 (6/1, 6/8) | 매주 월요일 18:00. 경민님 공동호스트 등록 완료. Zoom 링크 Google Calendar에 있음 | ① **어젠다 위키 생성** (경민님 직접): 제목 형식 `[날짜] LINE IAP Project Weekly Meeting` (예: `2026-06-01 LINE IAP Project Weekly Meeting`). 참고: [5/18 미팅 위키](https://wiki.workers-hub.com/display/CommunicationCompany/2026-05-18+LINE+IAP+Project+Weekly+Meeting) ② **슬랙 공지 발송** (당일 오전 중, pj-line-iap-platform): 형식 `"안녕하세요 *오늘 [날짜] 18:00* 예정된 [LINE IAP Platform] Project weekly의 진행상황 공유 및 논의가 필요한 내용을 작성 부탁드립니다 [위키 링크]"` ③ **미팅 시작 시 통역 설정**: KR↔JP 각 2명 / KR↔VN 1명 / JP↔VN 1명 (총 4명) | 🔴 High |
| Apple Q&A 추가 문의 (필요 시) | 현재 대기 중 | 추가 문의 필요 시 hayaishi 통해 발송. 직접 이메일 수신: Evelyn/Toyama | 🟡 Medium |

---

## 🚨 현재 리스크 (2026-05-12 기준)

> 이 섹션은 현재 일정에 영향을 주는 블로커와 리스크를 정리합니다.

### 🔴 HIGH — 즉시 액션 필요

| # | 리스크 | 영향 범위 | 필요 액션 |
|---|--------|----------|----------|
| R7 | **[입력 흐름 확정 완료 — 구현 스코프 확정 필요]** Partner Name/ID = Provider Name/ID 확정 (7/2). Reserve API(`aca.partnerId` / `aca.partnerName` / `aca.displayProductName`)로 MINI IAP → Billing 동적 전달 확정 (7/3 현웅님 API 명세 공유). Callback pgId `40A0B`(ACA)/`40A0C`(Sandbox) 확정. **남은 것: Billing 구현 공수·타겟 버전 영향 확정** | Billing Server 추가 구현 범위·타겟 버전 영향 | 경수님과 구현 스코프·공수 협의 |

### ✅ 종결

| # | 리스크 | 결과 |
|---|--------|------|
| ~~R1~~ | ~~**Apple fixed DisplayName 답변 미수신**~~ | ✅ 해소 — Q7 Option B (Dynamic Display Name) 방향 확정. 1:N 구조 변경 범위는 R1-NEW로 이관 |
| ~~R2~~ | ~~**ACA 타겟 버전 미확정**~~ | ✅ 26.14.0 확정 (2026-06-01) |
| ~~R3~~ | ~~**ACA partnerId/partnerName — Apple Q&A 답변 대기**~~ | ✅ 해소 — 6/19 Apple 답변으로 CP사 단위(provider, e.g. Playco) 방향 확정. Billing Server 구현 갭은 R7로 이관 |
| ~~R1-NEW~~ | ~~**Display Name 구성 방식 확정 중**~~ | ✅ 해소 (7/2) — (1) Partner Name/ID: Provider Name/ID 사용 확정. hikudou-san이 7/2 오전 경수님과 sync 완료. (2)(3) 우선안 합의 완료 (6/22). 구현 방식(동적 전달) 확정은 R7로 이관 |

### 🟡 MEDIUM — 일정 지연 유발 가능

| # | 리스크 | 영향 범위 | 비고 |
|---|--------|----------|------|
| R4 | **DAR 일정 미확정** — ACA/DAR 동타이밍 출시로 방향 전환했으나 DAR 개발 일정 아직 미확정. 📄 [dar-api.md](./dar-api.md) 참고 | DAR 일정 = ACA 일정 → 전체 MAPP 출시 일정 미확정 상태 | DAR Kickoff 후 일정 확정 시 ACA 타겟 버전 교체 |
| R5 | **Apple ERB 심사 + TestFlight 사전 심사 리스크** — MINI App 기능 변경은 ERB(상위 심사회의) 필수. TestFlight 조기 제공 안 하면 리젝 리스크 | Apple QA 일정 지연 | Hayaishi 권고: TestFlight 최대한 일찍 제공 |
| ~~R6~~ | ~~**ACA Callback Payload 결제 타입 필드 스펙 미공유**~~ | ✅ 해소 (7/3) — Callback API에 pgId 파라미터 추가 확정. ACA=`40A0B`, Sandbox ACA=`40A0C`. [API 명세](https://wiki.workers-hub.com/display/lybpl/%5BOne-time+Product+API%5D+Callback) | |

---

## PIA / Legal 검토 현황

### ✅ 완료 항목
| 항목 | 결과 |
|------|------|
| LY PIA (self PIA) | 완료 — 추가 대응 불필요 |
| 현행 약관 커버 여부 | LINE IAP 이용약관 범위 내 커버 가능 (약관 개정 불필요) |
| 제3자 제공 신청 | 신청 불필요 (확인·기록 의무 없음으로 확인) |
| `customerConsented` 처리 방침 | 기존 IAP 이용약관 동의 사용자 = `true` 처리. 법무(pak.kwiryong) 확인 완료 (2026-05-11) |
| 동의 철회 UI 의무 여부 | 일본법상 설치 의무 없음. 법무(pak.kwiryong) 확인 완료 (2026-05-11) |

### ⏳ 대기 중
| 항목 | 상태 |
|------|------|
| PIA 추가 의견 (프라이버시 관점) | seko에게 추가 확인 요청 예정 (pak.kwiryong 요청, 2026-05-11) |
| Apple 심사 리스크 — 별도 동의 취득 필요 여부 | **✅ 법무(pak.kwiryong) 확인 완료 (2026-05-14)** — 7.6조를 customerConsented = true 근거로 Apple에 제시하는 것은 법무 관점에서도 올바른 해석. Apple Q&A 진행 가능. 단, "API 호출 트리거가 사용자의 능동적 행동(앱 내 환불 요청)과 연동되어 사용자 의사에 반한 데이터 제공이 아님"이라는 뉘앙스를 함께 전달할 것을 권고. Apple이 "포괄동의 불충분, 명시적 옵트인 UI 필요" 답변 시 → PIA 포함 재협의 (seko san cc) |
| Consumption API 호출 시점 확인 | URL 랜딩 방식일 경우 Consumption API가 어느 시점에 호출되는지 내부 확인 필요 |

### 🆕 추가 PIA 검토 필요 항목 (2026-07-03 식별)

> 기존 PIA(pageId=3711746968)는 Send Consumption API `customerConsented` 처리에 집중. 아래 항목 미검토.  
> 개인정보 여부 불확실해도 외부 전달 행위 + 해외이전(Apple US) 경로 포함 → PIA 검토 필수.

| # | 항목 | 검토 포인트 | 우선순위 |
|---|------|-----------|---------|
| 1 | **Provider Name/ID → Apple 전달** | SKU에 포함해 Apple US로 전송. 개인명 포함 가능성(~6-9%), 해외이전 적법성 | 🔴 HIGH |
| 2 | **ACA Callback Payload 수신·저장** | Apple → Billing 수신. pgId=`40A0B`로 ACA 구분. 저장 기간·이용 목적 범위 확인 필요 | 🔴 HIGH |
| 3 | **reserve phase 동적 전달 구조** | MINI IAP Server → Billing 간 provider_name/id 전달 경로 신설 | 🔴 HIGH |
| 4 | **PGID 신설 — ACA/ASC 결제 구분 저장** | 새로운 목적(수수료 구분)으로 결제 데이터 처리 — 이용 목적 범위 확인 | 🟡 MEDIUM |
| 5 | **Declared Age Range API** | 이전 PIA에서 Out of Scope 제외. DAR이 IAP 결제 연동 구조라면 포함 검토 | 🟡 MEDIUM |

**✅ 2026-07-15 PIA 추가 검토 요청 완료**
- 위키 2차 검토 항목 작성 완료 (pageId=3711746968, version 31)
  - 데이터 플로우: Billing SDK → JWS Prepare API → Billing Server 단계 추가
  - 검토 항목 4개 확정 (Provider Name/ID 전달, Reserve API 경로, Callback pgId 저장, JWS Prepare API)
- **CONSULTINGDD-601** Smart Gate로 DD 상담 티켓 생성 완료. hyelim-san에게 공유 완료. (C060CRYGM0V 스레드)
- Billing 개발팀(현웅님) 확인 완료 — 위키 4개 항목이 전체 추가 스코프 (C07S5RLGXLL 스레드)

**✅ 2026-07-20 IAP ACA PIA 완료**
- SKU `identifier`에 유저 개인 데이터(MID 등) 미포함 확인 완료 (현웅님, 2026-07-16)
- **MINI 측 PIA (히쿠도 san)**: ProviderName 개인정보 해당 여부 확인 중 → 결과 대기 중
- **IAP PIA (Seko Shuhei san) 답변 완료 (2026-07-16)**:
  - 이용약관/계약서 충돌 없음
  - 제3자 제공 신청 불필요 (기존 스킴 범위 내)
  - → pak.kwiryong(법무) 추가 확인: 새 제3자 제공 신청 불필요, 확인·기록 의무 없음. **셀프 PIA로 승인 완료**
- **✅ IAP ACA PIA 완료 (2026-07-20)**

### Send Consumption Information API 전송 데이터 결정
| 필드 | 값 | 결정 상태 |
|------|----|---------:|
| `customerConsented` | true (IAP TOS 동의 사용자) | ✅ 확정 |
| `deliveryStatus` | DELIVERED (정상처리) / 케이스별 값 | ✅ 확정 |
| `sampleContentProvided` | false | ✅ 확정 |
| `consumptionPercentage` | **미입력** (확인 불가) | ✅ 확정 |
| `refundPreference` | **미입력 (UNDECLARED)** — takuto.seki 권고, Hyeonwoong 확인 완료 | ✅ 확정 |

- 스레드: [Send consumption API 구현 관련 문의](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1775472057227759)

## 릴리즈 플랜 / 롤백 플랜

> 📄 위키: [[LINE-IAP] Support > Apple MAPP (ACA) Deployment & Rollback Plan](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4394818007) (v4, 2026-07-20 개발팀 작성)  
> 📄 릴리즈 스케줄: [Apple MAPP Release Schedule](https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=CommunicationCompany&title=Apple+MAPP+-+Release+Schedule)

### 배포 순서 (v26.14.0 기준)

| 순서 | 컴포넌트 | 담당 |
|------|---------|------|
| 1 | GAIA Listener 배포 (one-time 콜백 pgId 송신 시작) | Billing |
| 2 | MINI IAP Server 배포 (pgId 필수 처리 + aca 필드 전송 시작) | MINI |
| 3 | GAIA API 배포 (aca 필드 필수 검증 활성화) | Billing |
| 4 | LIFF & Bridge API 배포 (ACA 판별 로직 + DAR) | MINI |
| 5 | Billing SDK iOS → LINE Client IAP Module (QA → Apple 제출) | Billing / Client |
| 6 | 활성화: LINE v26.14.0 배포 + LIFF ACA 판별 ON | — |

### 환경별 일정 프레임

| 환경 | QA 기간 | 서버 배포(1→3 완료) 데드라인 | 비고 |
|------|--------|--------------------------|------|
| BETA | 8/6 ~ 8/13 | ~8/5 | |
| RC | 8/14 ~ 8/24 | ~8/13 | RC deploy 타이밍 TBD → 파트 간 인터록 필수 |
| REAL | 8/25 ~ 8/28 | 8/25 이전 | 서버 컴포넌트 |
| Release | Apple 제출 8/31 | — | Billing SDK iOS Real / LINE Client 제출 |

> ⚠️ 구체 배포일은 파트별 협의 필요. MINI IAP Server(2번)가 타 파트 배포이므로 파트 간 일정 인터록 필수.

### 롤백 플랜

**1차 대응 — 기능 OFF (무배포, 즉시)**
- **LIFF ACA 판별 OFF** → 신규 결제 전부 ASC 폴백. 오픈 후 장애 시 최우선 대응

**2차 대응 — 배포 역순 롤백 (순서 강제)**
1. GAIA API 먼저 롤백 (MINI보다 먼저 롤백하면 mini app 예약 전면 실패)
2. MINI IAP Server 롤백
3. GAIA Listener 마지막 (MINI보다 먼저 롤백하면 콜백 전면 실패)

**⚠️ ACA 거래 발생 후 롤백 금지**: 이미 결제된 건의 확정·환불 처리 필요 → GAIA는 roll-forward 원칙

### PM 일정 관리 포인트

- [ ] **BETA 서버 배포 일정 확정** (각 파트 ~8/5 데드라인 인터록)
- [ ] **RC 배포 일정 확정** (Billing/MINI/Client 3파트 협의)
- [ ] **Apple 제출일(8/31) 역산 빌드 스케줄 Client팀 확인**
- [ ] LIFF ACA 판별 OFF 반영 소요 시간 확인 (1차 롤백 대응 속도)

## 미결 항목

### ✅ 완료
- [x] **JBI 어드민 3가지 의견 회신** — ① ASC 동기화 버튼 확정 ② 비주요국 가격 자동업데이트 OK ③ JBI 기획·개발은 ACA 출시 이후 진행 가능으로 확인 (2026-05-12, [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778229213113699))
- [x] **DAR 담당 주체 확정** — Yongmin PM, MINI PF Native(Suwa)/Server(onoue) 개발 담당. 경민님 Slack 공식 공지 (2026-05-12). 📄 [dar-api.md](./dar-api.md)
- [x] **ACA/DAR 릴리즈 방향 확정** — DAR 동타이밍/이후 ACA 출시로 변경. Okamoto 동의 완료 (2026-05-12)

### 🔴 처리 필요
- [x] **ACA QA 일정 재수립** — 태홍님 위키(IAP Platform QA Plan for ACA) 기준 16일. qaEnd 2026-08-28 역산 기준 (주말·8/17 광복절 대체공휴일 제외): qaStart 2026-08-06 / qaEnd 2026-08-28 (ACA+DAR 통합 QA)
- [x] **[MAPP] SKU & Display Name 구성 최종 확정** — (2)(3) 우선안 합의 완료 (6/22). (1) Partner Name/ID = Provider Name/ID 사용 확정 (7/2, hikudou-san ↔ 경수님 sync). R7(Billing Server 구현 입력 흐름)으로 이관
- [x] **IAP ACA PIA 완료** — 셀프 PIA 승인 완료 (2026-07-20). pak.kwiryong(법무) 확인: 제3자 제공 신청 불필요
- [ ] **릴리즈 플랜/롤백 플랜 확정** — 개발팀 위키(pageId=4394818007) 기준으로 파트 간 배포 일정 인터록 협의 필요. BETA ~8/5 데드라인
- [ ] **Consumption API 호출 시점 확인** — Refund flow에서 API 호출 시점 내부 확인 (Billing 팀)
- [ ] **PGID 신설 확인** — ASC/ACA 결제 구분용 새 PGID 발급 + ACA 콜백에 PGID 필드 추가 (현 ↔ JP Billing 확인 중)

### ✅ 완료
- [x] **Apple Q7 (Display Name)** — 2026-06-18 IAP 미팅에서 Option B (Dynamic Display Name) 방향 확정. Item ID는 심사 영향 없음
- [x] **Apple Q8 (Refund URL)** — 2026-06-18 IAP 미팅에서 현행 방식 유지 확정. Refund link 추가 시 리젝 가능. Send Consumption Information API로 상세 정보 전송. hayaishi가 Apple에 회신 예정
- [x] **Apple Q9 (partnerId/partnerName)** — 6/18 IAP 미팅에서는 미니앱 단위(cpId/cpName) 방향으로 추진했으나, **6/19 Apple 답변 수신 후 CP사 단위(provider, e.g. Playco) 방향으로 정정 확정**. [Apple 회신 스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781770456472269)
- [x] **Apple Q10 (customerConsented)** — 2026-06-18 IAP 미팅에서 IAP ToS 7.6조 기반 `true` 송신 유지 확정

### ⏳ 외부 답변 대기
- [ ] **ACA Callback Payload 스펙 공유 대기** — 임경수(Billing Dev) 4/28 "스펙 확정 후 공유" 이후 미공유 (리스크 R6)
- [ ] **RC deploy 일정 확인 대기** — 민태홍님(QA)에게 RC QA 시작(8/14) 전 빌드 완료 시점 확인 요청 중. 위키(4140577652) RC deploy 행 날짜 현재 TBD
- [ ] **Apple QA MINI 준비 방침 — Kudo-san ↔ Hayaishi-san 재확인 대기** (pj-line-iap-platform, 7/7~7/10)
  - **Kudo-san 인식 오류 인정 (7/10)**: Apple Review 프로세스 2가지(①MAPP 적용 확인 ②LINE 26.1.4 통상 Apple Review)에 대한 이해가 불충분했음을 인정. Hayaishi-san과 재확인 후 DEMO MINI 필요성 정리 예정 → **다음 주 중 결과 공유 예정**
  - **MAPP(ACA)**: Hayaishi-san Apple 담당자 확인 결과 실기기 MINI 불필요 → 단, Kudo-san이 ①MAPP 심사 시점·제출물 ②통상 Apple Review 시점·제출물 전체를 재확인 중이므로 최종 확정 **보류 상태**
  - **DAR Apple QA 방식 미결**: ①LINE 앱 연령 인증에 포함 vs ②MINI App 별도 심사 — Kudo-san↔Hayaishi-san 재확인 후 정리 예정
  - **CP 결제 테스트 우려**: CP가 실결제 환경 테스트 어려움 (Taehong-san 제기). 대안: MINI QA에서 DAR 적용 CP 데모앱으로 결제테스트 후 DAR Apple QA 가능한지 → Kudo-san 재확인 결과 대기

### 📌 모니터링
- [x] **TestFlight 빌드 방식 확정** — 2026-06-22 IAP 멤버 미팅에서 심사용 별도 TF 빌드 안 하기로 결정. 정식 TestFlight 절차대로 진행 확정 (리스크 R5)
- [ ] Refund 스펙 확정 — Apple Q8 답변 + DAR 일정 맞춰 병행 검토
- [ ] MAPP 릴리즈 범위 모니터링 — LIFF Server 일정 확정 시 위키 업데이트
- [ ] DAR 일정 확정 모니터링 (리스크 R4) → 확정 시 ACA 타겟 버전 교체

## 📋 위키 반영 대기
- [ ] ACA 출시 일정 확정(DAR 일정 픽스 후) → Project Status 위키 반영
- [ ] Apple ERB 심사 결과 → Project Status 위키 반영

## 🗓️ 정기미팅 / 호스트 위임

- **IAP 정기미팅**: 매주 월요일 18:00 (일본·한국 공휴일 제외)
- **휴가 중 호스트 위임** (용민 REFRESH: 2026-05-28 ~ 2026-06-12)

| 날짜 | 호스트 | 비고 |
|------|--------|------|
| 2026-05-18 | 용민 | 휴가 전 마지막 미팅 |
| 2026-05-25 | — | 한국 공휴일, 미팅 없음 |
| 2026-06-01 | **경민님** | 용민 휴가 중 |
| 2026-06-08 | **경민님** | 용민 휴가 중 |

## 참고 링크
- 📄 Wiki (Kickoff): https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program
- 📄 Wiki (Project Status 전체 공지): https://wiki.workers-hub.com/display/CommunicationCompany/%5BProject+Status%5D+2026+LINE+MINI+Service+PM
- 📄 Wiki (Apple MAPP Refund spec): https://wiki.workers-hub.com/display/CommunicationCompany/Apple+MAPP+Refund+spec+review
- 📄 Wiki (Generic product ID policy): https://wiki.workers-hub.com/display/CommunicationCompany/Generic+product+ID+policy+review
- 🎫 Plan Ticket: https://jira.workers-hub.com/browse/LINEPLAN-82557
- 💬 Legal 스레드: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1777368873794429?thread_ts=1773730283.213839

## 관련 Slack 논의
| 날짜 | 내용 | 링크 |
|------|------|------|
| 2026-04-13 | 연령 확인(Declared Age Range feature) 스코프 논의 — IAP PJ 스코프 외, CP 필수조건화 예정 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1776070852573439) |
| 2026-04-20 | IAP Platform 26.6.0 QA 완료 (Android & iOS) | — |
| 2026-04-20 | Apple Q&A MTG 진행 시작 (스레드 112개, 진행 중) | [Apple Q&A MTG](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1776664003752719) |
| 2026-04-21 | 연령대 API 블로커 해소 — IAP 독립 구현 가능으로 결론 | — |
| 2026-04-24 | MAPP 릴리스 스코프 확정 — ACA만 포함 (Refund 제외) | — |
| 2026-04-28 | ACA Callback Payload 확장 요청 — dayflower(Ito Nobuaki) 필드 누락 지적 | — |
| 2026-04-30 | Hayaishi Apple 전화회의 완료 — ERB 심사 필수, TestFlight 조기 제공 권고 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1777519018466049) |
| 2026-04-30 | ACA DisplayName CP별 영향도 확인 — 공통 displayName 방향 확정 | — |
| 2026-05-04 | ASC 공용 상품 Localization(5개 언어) / 세금카테고리 설정값 확인 → 답변 완료 | — |
| 2026-05-05 | Send Consumption API 필드값 결정 — `refundPreference`·`consumptionPercentage` 미입력(UNDECLARED) 확정 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1775472057227759) |
| 2026-05-05 | Apple Q7/Q8 1차 회신 수신 — Apple이 ACA/MAPP 오해한 답변. hayaishi가 슬라이드 재작성 후 재발송 | [Apple Q&A MTG](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1776664003752719) |
| 2026-05-11 | 26.7.0 iOS 버그 4건 26.8.0 이동 요청 (QA) — LINEIOS-213631 외 3건 | — |
| 2026-05-11 | Legal (pak.kwiryong) 확인 완료 — `customerConsented`=TOS동의 유효, 동의철회 UI 일본법 의무 없음 | [스레드](https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1777368873794429?thread_ts=1773730283.213839) |
| 2026-05-11 | Hyeonwoong이 ACA `partnerId`/`partnerName` 문의 → Seki san 확인 요청 중 (답변 대기) | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778464655.457019) |
| 2026-05-11 | JBI 어드민 기획 — 혜연님이 3가지 의견 요청(동기화 버튼·가격 정책·JBI 마지노선). Q3(마지노선)은 "Apple Q7/Q8 공통 블로커 해소 후 일정 재수립" 방향으로 용민 답변 완료 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778229213113699) |
| 2026-05-11 | 경민 미팅 — ① Apple Q&A 통해 별도 동의 필요 여부 문의하기로 결정 ② DAR API: IAP 결제 전용, 결제 시점 호출·미성년 거절 방식으로 구현 확정 ③ Consumption API 호출 시점 내부 확인 필요 | — |
| 2026-05-11 | IAP 정기미팅 — GAIA 전환 6/26 목표 확정 / DAR 유예 기간 6/30 종료·출시 7~8월 / PGID 신설(ASC·ACA 구분) / JBI ACA 동시 출시 불필요 방향 / Apple Q&A 추가 문의 항목 확정 | — |
| 2026-05-11 | pak.kwiryong 최종 확인 — "Apple Q&A 진행 권장. Option A 선택 시 명시적 동의 요구받을 리스크 잔존. 기존 약관 대체 가능 여부 + Option A 허용 여부 함께 문의 권고" | [Legal 스레드](https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778488607700919?thread_ts=1773730283.213839) |
| 2026-05-12 | JBI 어드민 3라운드 QA 완료 — ① ASC 동기화 버튼 확정 ② 비주요국 가격 자동업데이트 OK ③ 크로스체크 프로세스 공유 ④ JBI 기획·개발은 ACA 출시 이후 진행 가능 확인 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778229213113699) |
| 2026-05-12 | ACA/DAR 릴리즈 방향 전환 — DAR 동타이밍/이후 ACA 출시로 변경. Okamoto 동의 완료. 가칭 7월로 관리 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778565942.412829) |
| 2026-05-12 | ACA partnerId/partnerName Apple Q&A hayaishi 통해 추가 문의 발송 완료 — cpId/cpName(미니앱 단위) 사용 허용 여부 답변 대기 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778464655.457019) |
| 2026-05-13 | customerConsented = true 근거(IAP 약관 7.6조) 해석 법무(pak.kwiryong) 확인 요청 발송 | [Legal 스레드](https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1777368873794429?thread_ts=1773730283.213839) |
| 2026-05-14 | pak.kwiryong 법무 확인 완료 — 7.6조 기반 customerConsented = true 해석 올바름. Apple Q&A 진행 가능. "사용자 능동적 행동(환불 요청)과 API 트리거 연동"을 함께 설명할 것을 권고 | [Legal 스레드](https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1777368873794429?thread_ts=1773730283.213839) |
| 2026-05-14 | Apple Q&A 문의 발송 완료 — customerConsented = true 근거로 IAP 약관 7.6조 대체 가능 여부. hayaishi 통해 Apple Q&A 채널 발송. 답변 대기 중 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1778725503733569?thread_ts=1776664003.752719) |
| 2026-05-15 | Q9(partnerId/partnerName CP 식별자 사용 허용) + Q10(customerConsented 약관 7.6조 근거) — 용민이 Apple(Evelyn, Toyama)에 직접 이메일 발송. hayaishi 메일 스레드 Reply All. 답변 대기 중 | — |
| 2026-05-19 | hayaishi에게 Slack 메시지 발송 — 미국 출장 중 Apple 미팅에서 ACA/Refund 정책 확인(Display Name·Refund URL·partnerId 등) 및 리스크 해소 협조 요청 | — |
| 2026-05-22 | pj-line-iap-platform 전체 공유 — ACA 임시 타겟 26.12.0, 개발팀 IT(6/23) 대응 이슈 확인 요청, Apple Q&A 답변 6/23 데드라인 기준 미수신 시 타겟 연기 방향 안내 | — |
| 2026-05-22 | ACA 임시 타겟 26.13.0으로 변경 확정 — 혜연님 "26.12.0은 현실적으로 어려움" 의견, 현웅님 "2주 버퍼 권고". Apple 답변 내부 데드라인 6월 3주(~6/21) 설정. 미수신 시 타겟 추가 조정. | — |
| 2026-06-01 | ACA+DAR 통합 릴리즈 26.14.0 확정 — 이토 노부아키상 리스크 확인: ACA/DAR 동일 버전 릴리즈 필요. 26.13.0(ACA) + 26.14.0(DAR) → 통합 26.14.0. QA도 통합 QA로 변경. | [미팅 위키](https://wiki.workers-hub.com/display/CommunicationCompany/2026-06-01+LINE+IAP+Project+Weekly+Meeting) |
| 2026-05-27 | pj-line-iap-platform 휴가 공지 발송 — 5/28~6/12 휴가, 6/1·6/8 경민님 호스트 위임, 문의 시 경민님 멘션 요청 | — |
| 2026-06-01 | IAP 정기미팅 — ① MAPP Manifest 요건 확인 필요 ② ACA+DAR 통합 릴리즈 결정 (26.14.0) ③ QA 확인 사항 슬랙 스레드 별도 오픈 예정 | [위키](https://wiki.workers-hub.com/display/CommunicationCompany/2026-06-01+LINE+IAP+Project+Weekly+Meeting) |
| 2026-06-18 | IAP 정기미팅 Apple Q&A 1차 종결 — Q7(Option B), Q8(현행 유지), Q9(미니앱 단위 cpId/cpName, 잠정), Q10(IAP ToS 7.6조 유지). 별도 TF 빌드 보류 결정 | [회의록](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781772792746419?thread_ts=1781517729.029359) |
| 2026-06-19 | Apple Q9·Q10 답변 수신 (hayaishi 통해) — Apple 가이드라인 [Creating SKUs for Mini App Partner Program](https://developer.apple.com/documentation/advancedcommerceapi/creating-skus-for-the-mini-app-partner-program) 기준 SKU = `[Mini App SKU Identifier]\|[Mini App Partner Name]\|[Mini App Partner ID]` 3요소 필수, Display Name = `[Mini App Name] - [Mini App Product Name]` 형식 필수. Partner Name/ID는 **CP사 단위(provider, e.g. Playco)** 로 정정 확정 | [Apple 회신 스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781770456472269) |
| 2026-06-19 | 혜연님 feasibility 회신 — ① Display Name 1:N 동적 설정 기술적 가능, MINI 측 사양 협의 필요. 1:N 구조의 Apple 심사 통과 우려는 있으나 진행 ② Partner Name/ID Billing Server에 파트너사(Playco 등) 정보 수신 경로 없음 → 추가 구현 필요. 위클리 어젠다로 다뤄달라 요청 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781847295849539?thread_ts=1781770456.472269) |
| 2026-06-22 | 현웅님 추가 확인 — Display Name `[Mini App Product Name]` 부분도 cpId별 별도 display name 필요(공용 ItemID 공유 시에도 공통 문구 사용 금지) → 용민 답변 "맞다, 미팅에서 사양 협의" | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781863836305269?thread_ts=1781770456.472269) |
| 2026-06-22 | 6/22 IAP 정기미팅 어젠다 슬랙 공지 발송 — Display Name 1:N 동적 설정 + Partner Name/ID CP사 단위 변경 두 건 논의 안내 | [위키](https://wiki.workers-hub.com/display/CommunicationCompany/2026-06-22+LINE+IAP+Project+Weekly+Meeting) |
| 2026-06-22 | IAP 멤버 미팅 — 심사용 별도 TF 빌드 안 하기로 결정. 정식 TestFlight 절차로 진행 확정 | — |
| 2026-06-22 | 현웅님이 SKU/Display Name 구성 위키(4351262902) 정리. (2)(3) 우선안 합의, (1) Partner Name/ID MINI 측 확인 요청 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782458375055639?thread_ts=1782096584.437939&cid=C07S5RLGXLL) |
| 2026-06-26 | 용민 — (1) Partner Name/ID 유력안 안 3(`iap.partner.name`) 정리, MINI 측(hikudou/takuto.seki) 확인 요청. (2)(3) 우선안 진행 동의. 6/29 weekly에서 최종 확정 예정 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782458375055639?thread_ts=1782096584.437939&cid=C07S5RLGXLL) |
| 2026-06-30 | hikudou-san — **Partner Name = provider_name 방향으로 잠정 결론**, 위키(4375805033) 작성 완료. 7/1 IAP Dev Weekly에서 경수님과 인식 맞춤 후 용민에게 sync 예정. 경수님도 개발 관점 이슈 없음 확인. | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782811786520349?thread_ts=1782096584.437939) |
| 2026-07-01 | hikudou-san이 경수님·현웅님 등에게 "Partner Name = Provider name 問題없음" 사전 확인 요청. 경수님: "Provider 데이터 재사용이 개발 관점에서 가장 수월, 기획 이슈 없으면 OK". 현웅님: Billing 동적 전달 방식 선호(복사본 등록 ❌) | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782813184379269?thread_ts=1782096584.437939) |
| 2026-07-02 | **hikudou-san → 경수님과 7/2 오전 sync 완료. Mini App Partner Name/ID = Provider Name/ID 사용 최종 확정.** dayflower-san(MINI IAP Server)도 reserve phase에서 동적 전달 방안 동의. | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782880012889649?thread_ts=1782096584.437939) |
| 2026-07-03 | 현웅님 — partner ID/Name 입력 흐름 정리 후 오늘 안으로 dayflower-san에게 전달 예정. 흐름 확정 후 Billing 구현 스코프 확정 가능 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782976658940189?thread_ts=1782096584.437939) |
| 2026-07-03 | **현웅님(임경수/경수님 cc) — Reserve API & Callback API 명세 공유 완료.** ① Reserve API에 `aca.partnerId` / `aca.partnerName` / `aca.displayProductName` 신규 추가. MINI IAP Server는 mini app이면 필수 처리 예정. ② Callback API에 `pgId` 추가 — ACA=`40A0B`, Sandbox ACA=`40A0C`. R6·R7 입력 흐름 확정 해소. | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783579422077849?thread_ts=1782096584.437939) |
| 2026-07-03 | **[위키 업데이트]** Apple MAPP Check list(4140577652) v27 업데이트 완료: ① RC deploy 행 추가 (5개 컴포넌트, 일정 TBD) ② MINI Biz CMS BE+FE 전체 삭제 (IAP PF 스코프 외) ③ Prepare Apple QA submission → 2행 분리 (GrayPPT/PM, CP Preparation+App list/MINI) ④ 전체 영어 번역 완료 (VN/JP/KR 개발자 공용) | 위키: [4140577652](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4140577652) |
| 2026-07-03 | Matsumoto-san/Kudo-san(MINI Biz)에게 첫 론칭 CP + Real QA용 테스트 MINI App 준비 가능 여부 확인 요청 발송 (pj-line-iap-platform) — 답변 대기 중 | — |
| 2026-07-07~07/10 | Hayaishi-san이 Apple 담당자와 미팅 후 결과 공유: MAPP 신청 완료, ACA 심사용 실기기 MINI 불필요, DAR 구현 버전 심사 시 확인 필요. 조치: ①DEMO MINI App으로 MAPP 심사 + MAPP 개별 부여(channel feature) ②DAR은 LINE 앱 연령 인증 포함 방향 pj-line-dar-api 발신. Kudo-san에게 CP 결제 테스트·MINI QA DAR 적용 데모앱 결제테스트 가능 여부 확인 요청 발신 (답변 대기) | [스레드1](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783326425796379) [스레드2](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783072542835179) |

## TestFlight 빌드 방식 hayaishi-san 확인 결과 (2026-06-15~17 스레드)

> 스레드: [Testflight environment](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781517729029359)

### A1. 별도 TestFlight 빌드 방식 — 가능 + 권장
- 전용 브랜치에서 별도 바이너리 빌드 → Apple 심사 전용 제출 가능. hayaishi-san 권장
- Jenkins에서 브랜치 지정해 빌드. **iOS 개발자(Keonhong)와 직접 연계 필요**
- 사내 별도 문서 없음

### A2. TestFlight 환경 — Real 연결 필수
- 모두 Production(Real) 서버 연결
- TestFlight 자체는 Sandbox이므로 실제 결제 발생 없이 Apple 측 테스트 가능
- IAP뿐 아니라 **Apple 테스트용 MINI App**도 필요

### TestFlight 준비 요건 (hayaishi-san 정리, 2026-06-17 JinheeQA 질문 답변)
- 기본적으로 모두 Production(Real) 연결
- **Apple 확인용 Demo Account 필요**
- 기대하는 UX/Screen Flow 구현·실현 필요
- API 동작은 심사받고자 하는 UX가 구현되어 있으면 **Dummy도 가능**
- TF Real QA는 "심사가 정상적으로 진행될 수 있는가" 관점에서 진행 권장

### 리젝 영향
- 별도 브랜치 TF에서 Apple 리뷰가 리젝되더라도 **정식 TestFlight 심사에는 영향 없음** (TF 심사 ≠ Apple 사전 리뷰, 별개 활동)

### 6/18 인식 맞춤 미팅 (16:30~17:00)
- 참석: hayaishi-san, 용민, 경민, 혜연
- 미팅 후 정리된 인식을 개발(Keonhong/naoki.morikubo) + QA(JinheeQA)에 공유 예정

#### 어젠다

**1) TF 구현 범위 (Q별 A안)** — 위키: [Apple MAPP ACA implementation plan](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4047466918)
- A안 기준 최소 구현 범위 hayaishi-san과 인식 맞춤
- LIFF, SDK 변경 없음 / ACA 결제 LIFF 내 + Native feature flag로 제어 / 1개 CP 미니앱
- 이전 ASC 릴리즈 LIFF Demo App(Real) 재활용 가능 여부 (개발 확인 별도 진행)
- DAR TF 빌드 포함 여부

**2) Apple 심사 확인 포인트**
- Q7 (Display Name): 공통 Display Name "In-App Purchase" 방식 → 실제 바이너리 리뷰 필요
- Q8 (Refund): MAPP팀 ↔ App Review팀 해석 충돌 → TF로 확인. Help page 링크 표시 포함 여부
- Q9/Q10: 답변 대기 중이지만 TF 제출 시 함께 확인 가능한지

**3) 리젝 시 대응 방향**
- TF 리젝 → 정식 TF 심사 영향 없음 (확인 완료)
- 리젝 사유별 대응 시나리오 (Display Name 거부 / Refund 거부 등)

**4) TF 제출 시 필요 문서**
- Demo Account
- 기대하는 UX/Screen Flow 설명 자료
- Apple 측 테스트용 MINI App
- 그 외 hayaishi-san이 권장하는 문서

#### 미팅 결과 정리 (미팅 후 작성)

- TF 구현 범위:
- Apple 심사 확인 포인트:
- 리젝 대응:
- 필요 문서:
- 후속 액션:

---

## 6/15 IAP 정기미팅 주요 논의사항

_참석: 용민, 태홍, 현웅(Billing), 경민, 나오키(Dayflower), 외_

### 1. Apple Q&A 현황
- Q7~Q10 모두 Apple 답변 대기 중
- 6/9 WWDC 현장 확인 결과: **사전 Yes/No 불가, TestFlight 제출만이 심사 결과 확인 경로** 확정

### 2. TestFlight 제출 전략

**환경 요건**
- 외부(Apple)에서 결제 가능해야 하므로 **Real 환경 필수** (RC 불가)
- Billing 서버도 Real 바라봐야 함 (정확한 확인 필요)
- ACA 결제를 위한 MINI Server, Native 설정도 필요 (Billing만이 아님)

**빌드 방식 비교**
- **일반 TestFlight (LINE 공식 절차)**: ESC로 기능 ON/OFF 가능하나 정상 QA + 안정적 코드 머지 + 롤백 준비 필요
- **별도 TestFlight 빌드**: 특정 브랜치에서 별도 바이너리 → Apple 심사용으로만 제출. 일반 유저/CP 미공개. 개발 입장에서는 더 간단
- LINE 내부에서 Apple QA 전달용 TestFlight를 별도 제출한 선례 없음 (기존 PoC는 내부 확인 전용)
- **→ 별도 TestFlight 빌드가 더 간단하나, hayaishi-san 등 관련자 확인 후 방식 확정 필요**

**Option A 구현 범위 (TestFlight 최소 버전)**
- LIFF, SDK 변경 없음 → 기존 LINE MINI Demo 앱(Real) 활용 가능
- ACA 결제 LIFF 내 + Native feature flag로 제어
- 1개 CP 미니앱만으로 제출 가능 (경민님 확인)
- 데모 앱 수정 필요 여부 → 나오키상 확인 필요
- TestFlight 빌드에 DAR 포함 여부 → 별도 확인 필요 (나오키상 제기)

### 3. Refund
- Refund 스펙 확정 후 App Native에 빠르게 공유 필요. 개발 작업 필요 시 Jira 티켓 생성
- Apple Q8 답변 대기 중이나, **Help page 링크 표시는 공수가 적어 초기 TestFlight에 포함해서 Apple 확인을 받는 방향으로 진행**

### 4. 기타
- IAP PF QA 시 RC 환경에서 테스트 가능 여부 별도 확인 필요
- TestFlight 제출로 인한 리젝 가능성 → PM에서 앱팀에 사전 안내 필요

### Action Items

| 담당 | 액션 |
|------|------|
| **용민** | **TestFlight 빌드 방식(별도 vs 공식) 확인** — hayaishi-san 등 관련자에게 별도 바이너리 제출 가능 여부 문의 |
| **용민** | Refund 세부 스펙(Home/이력 링크 포함 여부) 확정 후 팀 공유 |
| **용민** | TestFlight 제출로 인한 리젝 가능성 App 네이티브팀에 사전 안내 (TestFlight 진행 전) |
| **개발팀** | TestFlight 빌드 방식 확정 후 Option A 기준 최소 버전 구현 범위 결정 (feature flag 포함) |
| **태홍** | TestFlight 빌드 배포 일정 공유 |
| **개발팀** | TestFlight 빌드에 DAR 포함 여부 확인 (나오키상) |
| **QA팀** | RC 환경에서 TestFlight 테스트 지원 가능 여부 확인 |

---

## 6/1 IAP 정기미팅 주요 결정사항 (경민 대행)
_위키: https://wiki.workers-hub.com/display/CommunicationCompany/2026-06-01+LINE+IAP+Project+Weekly+Meeting_

### 1. MAPP Manifest 요건 (4.7.4)
- 기존 미니앱 Manifest와 별개로 MAPP(ACA) 전용 Manifest 등록이 필요한 것으로 판단
- 현재 CSV Index 형식 → Apple 요구 JSON 형식으로 전환 필요 여부 포함
- **담당: matsumoto san** — 용민 액션 없음. 릴리즈 전 체크리스트로 완료 여부만 확인

### 2. ACA + DAR 통합 릴리즈 결정 → 26.14.0
- 이토 노부아키상 확인 결과: 기존에 고려하지 못한 리스크로 인해 ACA와 DAR을 **동일 버전에 릴리즈해야 함**
- **기존**: ACA 26.13.0 / DAR 26.14.0 → **변경: 통합 26.14.0**
- 일정은 뒤로 맞춰지는 방향이라 유관부서 컨선 없음
- **QA**: ACA 개발 완료 후 ACA 단독 QA 진행 예정이었으나, ACA+DAR 통합 QA로 변경 필요

### 3. QA 확인 사항 (별도 슬랙 스레드 오픈 예정)
- MINI DEMO App 준비 상황 및 6/8까지 공유 가능 여부
- QA 환경에서 ACA vs ASC 결제 구분 확인 방법
- 환불 기능 테스트 가능 시점 (개발·테스트 어느 단계부터)
- 테스트 아이템(상품) 준비 상태
- ~~구매 이력에서 ACA/ASC 구분 및 각각의 환불 플로우 비교~~ → **구분 불필요**로 MUX 논의 완료 ([스레드](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780902219213889)). 6/8 미팅에서 구두 전달 완료. QA 스레드에 공식 회신 필요
- 초기 릴리즈 대상 CP 및 연령 심사 완료 일정
- **액션**: 경민님이 관련 부서 대상 슬랙 스레드 오픈하여 확인 요청 (QA 일정 포함)

## IAP Platform UTS 로그 / LIFF ID PIA 이력

> **배경**: 2026년 6월, LY MINI Biz(与田智子)가 mini_wallet-mini 협업 채널에서 IAP 동의화면의 앱별 로그(LIFF ID 포함) 수집 가능 여부를 문의. 과거 PIA 논의 레퍼런스.

### PRIVACY-1643 — [LINE IAP Platform] UTS data collecting (2025-02-10 ~ 2025-03-25, Done)
- **Jira**: https://jira.workers-hub.com/browse/PRIVACY-1643
- **담당**: 김지훈(PIA), 최애령(IAP PM), cc. 용민·상범

#### 논의 핵심 흐름

| 날짜 | 내용 |
|------|------|
| 2025-02-10 | 田中聡志 이슈 제기: 3rd party CP LIFF 화면 로그 = 통신의 비밀 해당 가능 |
| 2025-02-13 | 김지훈(PIA) 의견: **3rd party LIFF 로그는 통비 정리 → 별도 동의+임의 필요**. Channel 인증화면으로는 통비 동의 취득 불가 |
| 2025-02-20 | 용민 Slack 답변([C07S5RLGXLL 스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1741242783430979?thread_ts=1740729849.930569)) 근거로 **통비 동의 받는 방향으로 안전하게 진행** 결정 |
| 2025-03-04 | 수집 방식 LIFF → **Billing SDK(LINE Client)** 로 변경. `iap_purchase_result/success` 결과만 수집 |
| 2025-03-19 | **Privacy Committee 최종 결론**: 결제 결과 로그(`iap_purchase_result`)만 수집 + 다른 MINI App 로그 미취득 조건 → **비통비(非通秘) 정리, 통비 동의 불필요** |
| 2025-03-25 | 이용규약 동의만으로 진행. 티켓 Close |

#### 현재 문의(LIFF ID 추가 수집)에 적용 시

| 항목 | 내용 |
|------|------|
| PRIVACY-1643 승인 범위 | `iap_purchase_result` (결제 결과) 만 / **liff_id 제외** |
| liff_id = 통신의 비밀 | **Maru(chingwen.hu)·엔지니어링 공식 의견**: liff_id 수집 시 통비 해당 → CP 동의 필요 |
| 현재 `uts_line_iap_platform_v2` | liff_id(channel_id) **미수집** 상태 |
| LIFF ID 추가 수집 결론 | PIA 재심사 + CP 동의 체계 구축 필요. "여러 강한 요청 없으면 어렵다"는 엔지니어링 의견 |

#### 관련 Slack 레퍼런스
- ext-help-application-tracking 스레드 (2025-01): `thread_ts=1736496920.424309` — liff_id 수집 제외 결정 이유 3가지
- pj-line-iap-platform 스레드: https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1739963838034859?thread_ts=1738565683.892479

---

## 메모
- 2026-06-01: ACA+DAR 통합 릴리즈 26.14.0으로 결정 (이토 노부아키상 리스크 확인)
- 2026-05-18: MAPP 릴리스 스코프 ACA + Refund 모두 포함
- 2026-04-21: age range API 블로커 해소 — IAP 개발 독립 진행 가능

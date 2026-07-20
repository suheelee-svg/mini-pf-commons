---
title: "DAR API (Declared Age Rating)"
owner: yongmin-kim
last_updated: 2026-07-20
name: DAR API (Declared Age Rating)
status: DESIGN
domain: IAP
target: "26.14.0"
startDate: "2026-05-19"
endDate: "2026-09-04"
pic: 김용민
expectedImpact: "Apple MAPP 수수료 할인(15%) 실질 적용 조건 충족"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Declared+Age+Rating+API"
milestones:
  devStart: "2026-07-27"
  devEnd: "2026-08-07"
  qaStart: "2026-08-14"
  qaEnd: "2026-08-28"
---

## 관련 문서

- 📄 [스펙 위키](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Declared+Age+Rating+API)
- 📄 [전체 흐름도 위키](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4171864159) (Matsumoto+Hikudo, 내부 리뷰 미완료)
- 📄 [DAR UX Review 위키](https://wiki.workers-hub.com/display/CommunicationCompany/Declared+Age+Rating+API+UX+Review)
- 📄 [IAP MAPP Kickoff 위키](https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program)
- 📄 Apple MAPP Task list (Confluence page ID: 4140577652)
- 🎫 [LINEPLAN-83044](https://jira.workers-hub.com/browse/LINEPLAN-83044)
- 💬 [pj-line-dar-api](https://group-all-workers-hub.slack.com/archives/C0B05A5PE7N)
- 🔗 관련 프로젝트: [iap-apple-mini-partner.md](./iap-apple-mini-partner.md) — ACA 출시 후에도 DAR 없으면 MAPP 15% 할인 미적용

---

## 1. 배경 및 목적

Apple MAPP(Mini App Partner Program) 요건 대응 — 사용자 연령대 확인(Declared Age Rating) 기능 구현. **iOS 26.0+ 전용**. MAPP 수수료 15% 할인은 ACA + DAR 모두 통과 후 적용.

> **주 목적은 콘텐츠 필터링** (IAP 결제 전용이 아님) — 2026-05-11 정기미팅 재확인

> **주의**: DAR 데이터는 사용자/보호자 자기신고 기반 — 법적 연령 확인 수단이 아님

**Scope**
- In scope: MAPP 참여 Mini App의 연령 구분 콘텐츠 필터링 (iOS only)
- Out of scope: LINE 앱 전체 연령 인증, Android, IAP 결제 시점 제어 단독

**하이브리드 방식 근거 (MAU 수치 기준, 4/23)**

| 구분 | 비율 | 처리 |
|------|------|------|
| PRIVACY_AGE_RESULT 보유 | 99.83% | — |
| 18세 이상(=1) | 91.51% | DAR 스킵, 즉시 허용 |
| 18세 미만(=2) | 4.79% | DAR 진행 |
| 미확인/거부(=3) | 3.69% | DAR 진행 |
| **DAR API 실제 호출 대상** | **~8.48%** | — |

## 2. 기능 요구사항

### 2.1 연령 정책 및 결정 로직

**PRIVACY_AGE_RESULT (캐리어 인증) — 1단계**

| PRIVACY_AGE_RESULT | 결정 | Notes |
|-------------------|------|-------|
| `1` (18세 이상 확인) | ✅ Allow | DAR API 스킵 |
| `2` (18세 미만) | ➡️ DAR 진행 | 캐리어 인증으로 미성년 확인 |
| `3` / 데이터 없음 (미확인) | ➡️ DAR 진행 | — |

**Apple DAR API 결과 — 2단계**

현 Phase 시스템 접근 제어: **전연령 대상 (제한 없음)**. DAR 동의 시 연령 결과와 무관하게 전원 접근 허용.

| Apple DAR Result | 결정 | Notes |
|-----------------|------|-------|
| `ageIs18OrOlder` | ✅ Allow | — |
| `ageIs13To17` | ✅ Allow | 13+ 기준 통과 |
| `ageIs0To12` | ✅ Allow | LINE 전연령 정책에 따라 허용 (Matsumoto-san, 2026-05-19) |
| `declinedSharing` (거부) | ❌ Block | 사용자 직접 거절 + Family Sharing Never Share 모두 포함 (앱에서 구분 불가) |
| `notAvailable` error | ✅ ASC fallback | Apple 계정 미로그인 등 API 동작 불가 시 ASC fallback. 매 재진입마다 UX-1 없이 DAR API 재호출, `sharing`/`declinedSharing` 나올 때까지 반복. (2026-07-01 확정) |
| `invalidRequest` / 기타 예외 | ✅ ASC fallback | Dev 파라미터 오류 또는 구형 OS/LINE 버전 포함 |

> **「13+」콘텐츠 심사 기준**과 **시스템 접근 제어**는 별개 레이어. 「13+」는 사업부 운영 규칙(과도한 폭력·성적 표현 불허)으로, 시스템의 연령 기반 접근 차단과 무관.

### 2.2 UX 플로우

**확정 방향 (2026-06-29, 스펙 위키 v83 반영)**

#1 사전 설명 팝업을 **최초 1회만 표시** (앱 로컬 플래그 기반). 2회차 이후는 DAR 결과에 따라 즉시 분기. Retry 없음, 텍스트 경로 안내만 제공.

- **UX-1 플래그 설정 시점 (확정 2026-07-01)**: Continue 탭 시점에 "표시됨" 플래그 저장 → Continue 없이 앱 종료/이탈 시 다음 진입에 UX-1 재노출 (morikubo san 답변)

| 케이스 | 1회차 | 2회차 이후 |
|--------|-------|-----------|
| Ask First (첫 접근) | #1 사전 설명 → 시스템 팝업 | - (캐시로 판단) |
| Always Share (동의 완료) | #1 사전 설명 → 즉시 통과 | 바로 통과 |
| Never Share / 거부 | #1 사전 설명 → #3 차단 화면 | 바로 #3 차단 화면 |

**UX Screens**

| # | Name | 표시 조건 | 설명 |
|---|------|----------|------|
| UX-1 | 사전 설명 UI | PRIVACY_AGE_RESULT 미확인/거부인 경우, 최초 1회 | Apple 시스템 모달 직전 표시. 연령 확인 목적·개인정보 미취득·Apple 계정 연령대만 확인 안내. ATT best practice 적용. **Continue 탭 시점에 플래그 저장** |
| UX-2 | Apple DAR 시스템 모달 | UX-1 이후 | OS 강제 팝업 |
| UX-3 | DAR 거부 안내 Feedback | DAR 거부 / Family Sharing Never Share 자동 거부 | 접근 제한 이유 + 설정 경로 텍스트 안내 (딥링크 불가 확정). Retry 없음. |

**UX 케이스별 동작 정의**

| # | 사용자 유형 | DAR 상태 | 재진입 시도 | 권장 동작 |
|---|------------|---------|-----------|----------|
| 1 | 신규 유저 | 미경험 | 첫 진입 | #1 → #2 → 결과 분기 |
| 2 | 기존 유저 (DAR 도입 전) | 미경험 | 기존 앱 재진입 | 버전 업 후 첫 진입 시점에 #1 → #2 |
| 3 | 신규/기존 | 1회 거부 (세션 내) | 세션 내 재시도 | #3 블로킹 팝업 → 재시도 → #2 재호출 |
| 4 | 신규/기존 | 1회 거부 | 앱 종료 후 재실행 | #1부터 재시작 |
| 5 | 신규/기존 | 2회 거부 (세션 내) | 세션 내 재시도 | Apple 재호출 불가 → "앱 재실행 안내"만 |
| 6 | 신규/기존 | Family Sharing Never Share | 재진입 시도 | 설정 안내 필수 (설정에서만 변경 가능) |
| 7 | DAR 동의 완료 유저 | 캐시 유효 | 이후 재진입 | DAR 재호출 없음 |
| 8 | 미성년자 → 성년 전환 | 기존 캐시: 미성년 | 성년 후 재진입 | 캐시 만료 또는 재확인 트리거 필요 |
| 9 | 성년 유저 | DAR 동의 완료 | 이후 모든 진입 | 캐시 기간 내 재호출 없음 |

**2026-06-22 UX 재설계 옵션 검토 이력**

| 옵션 | 흐름 | 장점 | 단점 |
|------|------|------|------|
| A. #1 폐지 | 미니앱 진입 → DAR API 즉시 호출 → 결과별 분기 | 시스템 팝업 없는 다수 케이스에서 자연스러움 | Ask First 첫 접근 사용자에 사전 설명 없이 시스템 팝업 마주침 |
| B. #1 유지 (기존안) | #1 → DAR API 호출 → 결과별 분기 | 시스템 팝업 뜨는 케이스에 사전 설명 가능 | 다수 케이스에서 #1만 뜨고 팝업 안 뜸 → UX 깨짐 |
| **B'. 최초 1회만 표시 (확정)** | #1 로컬 플래그 기반 1회 → DAR 결과 즉시 분기 | B와 A의 절충 | — |

### 2.3 API 기술 제약 (확정, morikubo san 2026-06-21~29)

- **사전 상태 조회 API 없음**: DAR 호출 전 status 조회 불가. 시스템 팝업이 뜰지 사전 알 수 없음
- **시스템 팝업 노출 조건 제한적**: "Ask First + 첫 접근"에만 표시. Always Share/Never Share/2회차 이후 미표시
- **캐시**: 거부 후 재호출해도 시스템 팝업 미표시. 갱신은 응답일로부터 1년 후
- **API 응답 구분 불가**: 사용자 직접 거부 / Family Sharing Never Share 모두 `declinedSharing`만 반환
- **설정 딥링크 불가**: 텍스트 경로 안내만 가능 (`설정 > [이름] > 개인정보 > 앱용 연령 범위`)
- **재동의 경로 확인**: 거부 사용자는 설정 앱 "연령 범위 다시 공유" 버튼 탭 후 앱 복귀 시 DAR 재호출 + 시스템 팝업 재표시 가능
- **허용 → 비공유 되돌리기 불가 확정**: 설정 앱에서 되돌리기 UI 없음 → PIA/GDPR 동의 철회권 이슈 hikudou-san 검토 필요 (Open Q10)
- **⚠️ parameter 변경 시 캐시 무효**: age range parameter가 바뀌면 캐시 사용 불가 → 시스템 팝업 재표시. 현재 13+ 단일이므로 즉각 영향 없으나 다등급 연령 앱 도입 시 설계 선행 필요

**DAR Cache Policy**

| 항목 | 내용 |
|------|------|
| Apple 시스템 캐시 | 연 1회 자동 갱신 (최초 응답 기준). 기기 간 동기화, MAPP 앱 간 공유. 사용자가 Apple Settings에서 연령 수정 시 다음 호출에 반영 |
| LINE 로컬 플래그 | 최초 1회 사전 설명 표시 판단용. **플래그 저장 시점: Continue 탭.** Continue 없이 이탈 시 다음 진입에 재노출. iOS DAR 캐시 상태는 LINE 앱에서 직접 조회 불가 (morikubo san) |
| 캐리어 인증(PRIVACY_AGE_RESULT) | 자동 갱신 없음 (결과값 저장, 생년월일 미저장) |
| 미성년 → 성인 전환 시 | 사용자가 Apple Settings에서 연령 수정 → 다음 DAR API 호출 시 반영 |

### 2.4 정책

- **하이브리드 방식**: 캐리어 인증 우선 → 미인증 ~8.5%만 DAR 호출. ✅ Apple Review 공식 승인 (Matsumoto-san, 2026-06-12)
- **연령 라벨**: 신규 개발 없음. MINI channel 기존 metadata `허가연령구분` 라벨 활용 (Matsumoto, 2026-05-14)
- **Apple Entitlement**: 별도 신청 불필요. App Configuration 대시보드 ON/OFF 방식 (현재 OFF). 개발 착수 시 hayaishi-san CC → sungmin.p(Ricky Park)에게 설정 ON 요청
- **사전 설명 UI 필수**: DAR API 호출 직전 사전 설명 UI 구현 필수 (LINE 측에서 연령 정보 사용 목적 설명 화면)

## 3. 비기능 요구사항

- **방어 설계**: 캐리어 인증 스킵 기능을 **플래그로 OFF 가능한 유연한 설계** — 하이브리드 방식 Apple 거부 시 대비
- **확장성**: parameter(age range) 변경 시 캐시 무효 이슈 — 다등급 연령 앱 도입 시 설계 선행 필요. 20+ 미니앱 프로젝트 예고 (Matsumoto-san, 2026-06-16) — 개발 착수 전 hayaishi-san 통해 Apple Concept Check 요청 필요
- **Prerequisites**: iOS 26.0+ 전용. Android 미지원.

## 5. UTS 정의

**Log Design PIC**: Maru-san (TPM). PM requirements는 아래 기준.

| Event | Log Name (tentative) | Trigger | Purpose |
|-------|---------------------|---------|---------|
| 미니앱 진입 시도 | `dar_launch_attempt` | MAPP 대상 미니앱 진입 시 | DAR 전체 퍼널 기준점 |
| 캐리어 인증 — ACA 직행 | `dar_carrier_auth_passed` | 캐리어 18세 이상 확인 → ACA 직행 시 | ACA 직행 비율 측정 |
| 캐리어 인증 — DAR 진행 | `dar_carrier_auth_required` | 캐리어 미인증·미성년으로 DAR 대상 분기 시 | DAR 실제 호출 대상 비율 |
| ASC fallback | `dar_asc_fallback` (param: `reason` = `env_unsupported` / `not_available` / `invalid_request` / `other`) | DAR API 실행 불가 또는 에러 응답 시 (구 OS·앱 버전, iCloud 미로그인, 파라미터 오류, 기타 예외) | ASC fallback 케이스별 비율 측정 (릴리즈 초기 에러 감지 포함) |
| UX-1 사전 설명 표시 | `dar_ux1_impression` | UX-1 화면 표시 시 (최초 1회) | 사전 설명 도달 수 |
| UX-1 — Continue 탭 | `dar_ux1_continue` | UX-1에서 Continue 탭 시 | DAR 모달 진행 전환율 |
| UX-1 — 이탈 | `dar_ux1_dismissed` | Continue 없이 UX-1 이탈 시 | UX-1 단계 이탈률 |
| DAR 모달 — 동의 | `dar_modal_consented` | Apple DAR 모달에서 동의 시 | DAR 동의율 (핵심 지표) |
| DAR 모달 — 거부 | `dar_modal_declined` | Apple DAR 모달에서 거부 시 | 거부율 및 GMV 영향 |
| DAR 결과 — 연령 구간 | `dar_age_range_result` | DAR 동의 후 연령 구간 확정 시 | 연령 구간 비율 ※ PIA 검토 필요 |
| UX-3 거부 안내 표시 | `dar_ux3_impression` | 거부 후 UX-3 안내 화면 표시 시 | 거부 후 이탈 퍼널 기준점 |
| 최종 결과 — 접근 허용 | `dar_access_granted` | 캐리어/DAR/ASC fallback으로 진입 최종 허용 시 | 전체 진입 성공 수 |
| 최종 결과 — 접근 차단 | `dar_access_blocked` | DAR 거부로 미니앱 진입 차단 시 | 실제 이탈률 (BEP 13.7% 이하 목표) |

> `dar_age_range_result`는 연령 정보 포함 — PIA 검토 필요 여부 확인 필요.> 로깅 방식(UTS/Native/Server) 및 수집 가능 여부는 TPM(Maru-san) 확인 필요. DAR은 Native 구현이므로 LIFF 기반 UTS 테이블과 구조가 다를 수 있음.

## 6. KPI / 성과 측정

- MAPP 수수료 15% 할인 적용 (ACA + DAR 모두 완료 후)
- BEP: 이탈률 13.7% 이하 유지 (Matsumoto-san 분석)
- 하이브리드 방식으로 예상 이탈률 9% 이하 → JP에서 MAPP 메리트 > 손실 ✅

## 7. 일정

> 공식 타겟: **v26.14.0** | Dev: 7/27~8/7 | QA: 8/14~8/28

| Part | Task | 날짜 | 담당 | 비고 |
|------|------|------|------|------|
| Plan | Detail Spec | ~7/8 | Yongmin | — |
| UX | UX final review | 7/3 | 이가인 | — |
| Design | Design guide | ~7/24 | 이지연 | 디자인/가이드 5MD + 접근성 검수 6MD |
| PIA/Legal | PIA/Legal/Patent check | TBD | Yongmin | — |
| UTS | UTS spec/portal/PIA | ~7/24 | Maru san | — |
| XLT | Key prep + Translation | ~7/24 | Yongmin | 동의 모달·사전 설명 UI·거부 안내 텍스트 |
| Apple | App Config Entitlement ON | Dev 착수 전 (~7/24) | Yongmin | hayaishi CC + sungmin.p 요청 |
| Security | Security consulting | Dev 착수 전 | Dev/PM | Dev가 SIMS 신청, PM이 결과 링크 기재 |
| Dev | iOS (Native) + Server | 7/27~8/7 | morikubo/onoue | ACA 연동 테스트 포함 |
| Prep release | Gray PPT / Pre-QA / Release scenario | ~8/13 | Yongmin | — |
| Apple QA | TestFlight 제출 / Manifest / ERB | QA 기간 중 | MINI Biz | — |
| QA | 기능/Design/Data/LQA | 8/14~8/28 | QA | — |
| Release | Release | ~8/31 | — | v26.14.0 |

## 8. 엣지케이스

| 케이스 | 동작 | 비고 |
|--------|------|------|
| Family Sharing — Always Share | 부모 설정에 따라 자동 공유. 모달 미표시 | 부모가 iOS Settings에서 정책 설정 |
| Family Sharing — Ask Every Time | 부모에게 프롬프트 → 승인 시 공유 / 거부 시 거부 처리 | — |
| Family Sharing — Never Share | 자동 거부. 모달 미표시 | — |
| 규제 지역 (Regulated Region) | 거부 옵션 없음. 시스템이 자동으로 연령대 반환 | JP 해당 여부 확인 필요 |
| iCloud 미로그인 | DAR API 호출 불가 → ASC fallback | Open Q4와 연관 |

## 담당자

| 이름 | 소속/역할 | DAR 역할 |
|------|----------|----------|
| Okamoto Takuya | MINI/CBD (Platform) | DAR = MINI Policy 제안, 내부 체제 정리 |
| KyungMin | MINI TPM | Yongmin 리드. 프로젝트 체제 공식 공지 담당 |
| naoki.morikubo | MINI PF Native | **DAR API 구현 주체 (Native)** |
| onoue | MINI PF Server | **DAR API 구현 주체 (Server)** |
| Maru (chingwen.hu) | MINI PF TPM | TPM |
| Takuto Seki | IAP Platform PdM | 구현 방식 정의, Apple Q&A 창구 |
| Tatsuya Matsumoto | MINI Biz | 이탈률 리스크, Apple Q&A 대응, 비즈니스 임팩트 분석, 연령 라벨 방침 결정 |
| hikudou (工藤寛敬) | ビジネスPF企画1Div | Matsumoto와 함께 사업 요건 정의 및 문서화 |
| hayaishi | Apple 커뮤니케이션 | Apple 심사 창구 |
| suda | LINE 서버 | 현행 캐리어 연령 인증 API 사양 확인처 |
| 이가인 | MINI PM UX | **UX 담당** — UX 스펙 리뷰 및 최종 합의 |
| 이지연 (Lee Jiyeon) | Creative Studio 1, Main Product Design 4 | **UI 디자인 담당** — 11MD (디자인/가이드 5MD + 접근성 검수 6MD). cc 이수희 |
| 이수희 (Lee Suhee) | Creative Studio 1, Main Product Design 4 | UI 팀 리드 (이지연 배정자) |
| 與田智子 (Yoda Satoko) | MINI 사업부 DA | DAR 이탈률 분석 담당 (U026626ULRM) |
| Yongmin | **SPM + PJM (겸임 확정)** | 스펙 작성·일정 관리·Apple 대응·CP 커뮤니케이션 |

## 기술 결정 사항

| 항목 | 결정 내용 | 확정일 |
|------|----------|--------|
| 호출 시점 | Mini App 표시 전/실행 전 (결제 시점만은 불충분 — Apple 가이드라인 해석) | Takuto Seki |
| 미성년 처리 | 거절 방식 (연령 부적합 Mini App 사전 제한) | 2026-05-11 정기미팅 |
| DAR 거부 fallback | 기존 통신사 인증 우선, 미인증 유저만 DAR 호출 | Okamoto 공지 |
| 일본 UX | 통신사 정보 + DAR 병행 활용 (하이브리드) | Takuto Seki |
| 개발 주체 | MINI PF Native/Server — LIFF 아님 (LIFF 폐지 예정) | Okamoto 공지 |
| 연령 라벨 | 신규 개발 안 함. MINI channel 기존 metadata `허가연령구분` 라벨 활용 | Matsumoto (2026-05-14) |
| 캐리어 미인증 일괄 차단 | 미채택 — All 등급 앱 사용자 제한 + SIM 사용자 완전 차단 문제로 반대 | Matsumoto (2026-05-14) |
| UX-1 플래그 설정 시점 | Continue 탭 시점에 "표시됨" 플래그 저장 | morikubo san (2026-07-01) |

## 미결 항목 (Open Questions)

- [ ] **Q1**: PIA/Legal 검토 — DAR 데이터 처리 방식 (HIGH, Biz)
- [ ] **Q2**: 20+ 미니앱 프로젝트 예고 — DAR 확장 경로 개발 여부 검토 (MEDIUM, Dev). 개발 착수 전 hayaishi-san 통해 Apple Concept Check 요청 필요
- [ ] **Q3**: 글로벌(TH/TW) 적용 여부 — JP 캐리어 인증 없는 지역에서의 플로우 (MEDIUM, Biz+Dev)
- [ ] **Q10**: 동의 철회 가능 여부 (iOS 26.6 검증 중) — 허용→비공유 되돌리기 불가 확정 시 PIA/GDPR 동의 철회권 이슈 → hikudou-san 검토 필요 (HIGH)
- [ ] 방어 전략 스펙 반영 — 캐리어 스킵 플래그 OFF 설계
- [ ] TestFlight 제출 계획 수립 (ACA 타이밍 고려)
- [ ] 스펙 위키 Members 테이블 + Release Target(26.14.0) 업데이트

---

## 체크리스트

> 기준일: 2026-05-21 | 공식 타겟: v26.14.0 | Dev: 7/27~8/7 | QA: 8/14~8/28

### Phase 0 — 체제 확정

- [x] Go/No-Go 비즈니스 합의 — Okamoto GO 완료
- [x] PM 배정 — Yongmin 확정
- [x] 프로젝트 체제 확정 — MINI PF 독립 아이템
- [x] 개발 담당 확정 — Native: naoki.morikubo, Server: onoue, TPM: Maru
- [x] PJM 결정 — 별도 배정 없이 Yongmin 겸임 확정 (2026-06-16)
- [x] Morikubo-san Native 착수/완료 예상일 확인 — v26.14.0 OK (2026-05-21)
- [ ] 5/21 Matsumoto-san 추가 확인 사항 수신 → 스펙 확정 블로커 해소
- [ ] 스펙 위키 Members 테이블 + Release Target(26.14.0) 업데이트

### Phase 1 — 사전 준비

- [x] Apple Entitlement 확인 완료 — 별도 신청 불필요. App Config 대시보드 ON/OFF (현재 OFF). 개발 착수 시 hayaishi-san CC + sungmin.p에게 ON 요청 (2026-05-26)
- [x] XLT 요청 완료 — 동의 모달·사전 설명 UI·거부 안내 텍스트 (UXWL-2672, 2026-07-10, 윤하연님 착수 수요일, **완료 7/28 예정**)
- [x] UTS 로그 설계 — DAR 동의율/거부율 트래킹 (스펙 위키 UTS 섹션 반영 완료, Maru-san 검토 요청 완료 2026-07-02)
- [ ] JIRA Plan BTS 등록 — Motivation + OKR 포함

### Phase 1.5 — 스펙 작성

- [ ] PIA 검토 착수 — #pia-pm 사전 문의. 연령 개인정보 처리로 필수
- [x] UX 스펙 확정 — 이가인 합의 완료 (2026-07-03)
- [x] UI 착수 요청 — 이지연 디자인 착수 요청 완료 (2026-07-03)
- [ ] Open Q3 해소 — 글로벌 적용 여부 TH/TW
- [ ] Open Q10 해소 — 동의 철회 가능 여부 (hikudou-san)
- [ ] 방어 전략 스펙 반영 — 캐리어 스킵 플래그 OFF 설계
- [x] 6월 Apple HQ 미팅 결과 반영 — 하이브리드 방식 Apple Review 공식 승인 완료 (2026-06-12)

### Phase 2 — 디자인 (6월 말~7월 초)

- [ ] 디자인 완료 확인 — UX-1 사전 설명 UI, UX-3 거부 안내
- [ ] 디자인 가이드 / Markup 완료
- [ ] XLT 번역 완료 확인

### Phase 3 — 개발 (7/27~8/7)

- [ ] 스펙 리뷰 미팅 — Dev + QA + Design 참석, 개발 착수 전
- [ ] 보안 컨설팅 (Security consulting)
- [ ] 개발 착수
- [ ] Apple Entitlement 설정 ON — hayaishi CC + sungmin.p 요청
- [ ] Apple Entitlement 승인 최종 확인 — 실기기 빌드 전
- [ ] Integration Test 계획 — ACA 연동 케이스 포함

### Phase 4 — QA (8/14~8/28)

- [ ] Pre-QA — Beta에서 스펙/XLT/디자인 이슈 직접 확인
- [ ] QA 요청 (Maru)
- [x] **LIFF PJ Epic 티켓 생성** — [LIFF-1549](https://jira.workers-hub.com/browse/LIFF-1549) 생성 완료, Toda-san 회신 완료 (2026-07-16)
- [ ] **LIFF 수정 버전 `202608/M` 티켓에 LIFF-1549 Epic LINK 추가** → Toda-san 완료 회신 (Toda-san 2026-07-16 추가 요청)
- [ ] Apple TestFlight 제출 / Apple QA — ERB 심사 준비
- [ ] Gray PPT 작성 제출 — 26.14.0 Fix version 기준
- [ ] LQA (UXLT팀)
- [ ] Data QA — UTS 로그 발화 확인

### Phase 5 — 릴리즈

- [ ] 릴리즈 시나리오 작성
- [ ] 롤백 시나리오 작성
- [ ] ACA 출시 시 CP에 DAR 일정 공유
- [ ] MAPP 수수료 할인 적용 확인 — ACA + DAR 모두 완료 후 15% 적용
- [ ] Project Status 위키 반영

## 진행 로그

_마지막 확인: 2026-07-16 오후 (LIFF-1549 Epic 생성 완료, 202608/M LINK 추가 요청 수신)_

- **2026-07-16 오후**: 용민이 LIFF PJ에 DAR Epic 티켓 **LIFF-1549** 생성 완료 → Toda-san 스레드 회신. Toda-san kamsahamnida 리액션 수신. Toda-san 추가 요청: LIFF 수정 버전 `202608/M` 티켓에도 LIFF-1549 Epic LINK 추가 요청.
- **2026-07-16**: Toda-san(U05T9NVDMQA)이 team-mini_platform DAR QA schedule 스레드에서 v26.14.0 QA 임시 담당 확정 답변. 타 다건 QA 겹침으로 추후 조정 가능. LIFF PJ 측에 Epic 티켓 생성 + implement ticket LINK 요청 수신. Kudo-san gotit4 리액션 확인. → **096 Slack TODO**

- **2026-07-03 (오후)**: [Claude Code 작업]
  - 스펙 위키(4149086259) 한국어 발음 영어 용어 → 영어 원문 일괄 치환 완료 (v123→v124). 총 44건: bottom sheet·popup·modal·trigger·flag·cache·error·parameter. XLT KO 열 user-facing 텍스트("다음 iOS 팝업에서 허용을 누르면")는 보존.
  - dar-api.md 담당자 테이블에 이가인(UX) 행 추가 — 스펙 위키 Members 테이블과 동기화.
  - 파일 내 이름 표기 정비: "가인 san/이지연 san/이수희 san" → 성+이름 풀네임(이가인·이지연·이수희)으로 통일. Slack 메시지·위키 작성 시에만 "가인님" 형식 사용.
  - **대기 중**: Maru-san UTS 수집 가능 여부 답변 / Matsumoto-san UXLT 문구 이슈 확인 / Open Q10 (동의 철회 여부, hikudou-san PIA/GDPR) / 스펙 위키 Release Target(26.14.0) 업데이트

- **2026-07-03**: pj-miniapp-pm-ui-ux 스레드 — 이가인과 UX spec 최종 합의 완료. UX-3 화면 삭제·Retry 버튼 삭제·Family Sharing 포괄 문구 반영. 이가인이 이지연(U05TC6H94SV)에게 디자인 착수 공식 요청 완료. 스펙 위키 UX Screens 링크 공유.
- **2026-07-15**: Apple Japan Toyama-san이 MAPP 신청 대비 사내 공유 목적으로 ①ACA API ②DAR API ③Consumption API 릴리즈 날짜 + MAPP 신청 예정일 문의 이메일 발송. Matsumoto-san이 Hayaishi-san·Kudo-san·용민에게 공유. 용민 즉시 답변: Consumption API = Refund 기능 아닌 IAP 빌링 서버 개발 예정(유저 단 변경 없음). Matsumoto-san과 릴리즈 날짜 확인 후 Toyama-san 회신 예정. Hayaishi-san이 MAPP 신청 완료 여부 재확인 답변 예정. → **091 Slack TODO 확인 항목**

- **2026-07-07~07/10**: Hayaishi-san이 Apple 담당자와 미팅 후 DAR Apple QA 방식 발신.
  - DAR 구현 버전 심사 시 Apple이 확인 필요하다는 답변 수신
  - **Hayaishi-san 제안**: DAR을 LINE 앱 연령 인증(18세 이상, 계정 등록/ID 검색 등)에 포함시켜 심사 처리 → MINI App 별도 심사 불필요. 기존 연령인증 API 비용 절감 효과. Apple도 DAR 활용 권장 (무료, Apple ID 연동, 안전). pj-line-dar-api 스레드 발신 완료
  - **대안**: LINE 앱 포함이 어려울 경우 MINI App으로 심사 → Morita-san과 조율 예정
  - Matsumoto-san, Kudo-san에게 DAR API는 "MAPP 적용 IAP 대응 미니앱"에만 한정 발동임을 공유. 테스트용 MINI App 불필요 시 가장 이상적 (Hayaishi-san)
  - **현재 미결**: DAR Apple QA 제출 방식 최종 결정 (LINE 앱 포함 vs MINI App 별도) — Morita-san 조율 필요
  - 관련 스레드: [pj-line-iap-platform 스레드1](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783326425796379) [스레드2](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1783072542835179)
- **2026-07-03 아침**: Morikubo-san이 DAR spec update 스레드에서 real-time 에러 모니터링 불필요·temporary UTS 로그로 충분하다는 의견 표명. 용민 동의. 동시에 UX 검토 완료 → Matsumoto-san에게 UXLT 번역 전 각 화면·팝업 문구 표현 이슈 없는지 확인 요청 발신 완료. Matsumoto-san 확인 대기.
- **2026-07-02 13:36**: Matsumoto-san(U05SSQK3DBQ) DAR spec update 스레드에서 ASC fallback 조건(notAvailable, invalidRequest, 기타 예외 모두 포함) 동의 완료. "Yongmin 제안 사양에 동의" 명시적 확인. Apple feature request 2가지(①자동 재시도/딥링크 허용 ②DAR 상태 사전 조회 API)를 Apple Japan LINE 담당 MTG에서 본인이 직접 전달 완료 (피드백 환영 답변).
- **2026-07-02 14:18**: 용민 `dar_asc_fallback` UTS 이벤트(파라미터: reason = env_unsupported/not_available/invalid_request/other) pj-line-dar-api 스레드 UTS 요구사항에 추가 발신. Matsumoto-san 확인 대기.
- **2026-07-02 14:26~14:31**: 용민이 team-mini_platform에서 Maru-san(U05SSUWFBPY)에게 DAR UTS 요구사항 스레드(pj-line-dar-api) 링크 공유 완료. 스펙 확정 후 UTS 등록·PIA 진행을 위한 검토 요청.
- **2026-07-01 저녁**: DAR UTS 이벤트 목록(이벤트명·파라미터·발화 시점) pj-line-dar-api 스레드에 Matsumoto-san + Maru-san에게 공유 완료. 2개 확인 요청: ①`dar_age_range_result` 이벤트 필요 여부(사업부 KPI 관점) ②`dar_access_blocked` 발화 시점(접근 차단 직후 vs 앱 종료 시점). Matsumoto-san 7/2 이후 회신 예정, Maru-san UTS 수집 가능 여부 검토 대기.
- **2026-07-01**: UX-1 플래그 설정 시점 확정 — Continue 탭 시점에 "표시됨" 플래그 저장. Continue 없이 이탈 시 다음 진입에 UX-1 재노출 (morikubo san)
- **2026-06-21~29**: morikubo san 기술 검토 완료 — 사전 상태 조회 API 없음, 시스템 팝업 "Ask First + 첫 접근"에만 표시, 캐시 1년, 거부/Family Sharing 구분 불가(`declinedSharing`), 설정 딥링크 불가, 재동의 경로(설정 앱 "연령 범위 다시 공유") 확인, 허용→비공유 되돌리기 불가 확정. UX 확정 방향 결정 → 스펙 위키 v83 반영 완료
- **2026-06-17**: 與田智子(Yoda Satoko, U026626ULRM, MINI 사업부 DA) DAR 이탈률 분석 담당으로 스레드 합류. `liff.uts_line_liff_v2_pi_filtered` UTS 테이블 확인 및 권한 신청 준비 요청. Matsumoto-san 소개 후 보충 코멘트 요청. 용민 답변 완료: "UX spec 개발 검토 중, 스펙 확정 후 UTS 요구사항 검토 + Maru-san 지원 여부 확인 예정"
- **2026-06-16**: 20+ 미니앱 프로젝트 예고 (Matsumoto-san) — Apple HQ 미팅에서 "연령 인증 후 20+ 공영 도박 미니앱 OK" 확인. 별도 프로젝트 시작 예정. DAR 개발 시 확장성 인지 필요. 개발 착수 전 hayaishi-san 통해 Apple Concept Check 요청 필요
- **2026-06-12**: ✅ 하이브리드 방식 Apple Review 공식 승인 (Matsumoto-san @channel). LY PIA 검토도 병행 진행 예정. R4 리스크 해소
- **2026-06-12**: 캐리어 API ToS 이슈 (Morita-san 제기, hayaishi-san 경유) → Matsumoto san 쪽에서 PIA/Legal 검토로 결론. 용민 별도 액션 없음
- **2026-06-06**: DAR 플로우 공유 요청 (hayaishi-san) — CBD 오더 관련 "DAR 적용 후 13+ 미니앱 출시 가능 여부" Apple 확인 예정. Matsumoto-san 답변 예정
- **2026-05-26**: Apple Entitlement 확인 완료 (hayaishi-san) — QA Critical Path 리스크 해소
- **2026-05-26**: UTS 로그 수집 방향 확인 — 복귀 후 UTS 스펙 검토 후 Matsumoto-san + Yoda-san에게 공유 예정
- **2026-05-21**: MAPP BEP 사업성 공식 확인 (Matsumoto-san) — 이탈률 13.7% 초과 시 순손실. 하이브리드 방식으로 9% 이하 확정 ✅
- **2026-05-21**: UX/UI 일정 협의 완료 (pj-miniapp-pm-ui-ux) — UX 검토(이가인) 6월 초, UI 디자인(이지연) UX 확정 직후 착수 11MD. 타겟 v26.14.0 유지
- **2026-05-20**: 개발 담당 최종 확정 — Native: naoki.morikubo, Server: onoue, TPM: Maru(chingwen.hu)
- **2026-05-19**: 킥오프 미팅 완료 (MINI PF 정기미팅 18:00) — Matsumoto-san, Hikudo-san 참석. 연령 정책 최종 확정. 5/21 추가 확인 사항 전달 예정
- **2026-05-14**: Okamoto GO 확인 — MINI PF로서 GO 재확인, 전략 담당 Grace san 검토 완료. SPM=Yongmin 확정, PJM은 이후 결정 예정
- **2026-05-14**: 기술 방향 확정 — 연령 라벨 신규 개발 안 함(기존 `허가연령구분` 라벨 활용), 캐리어 미인증 일괄 차단 방식 미채택 (Matsumoto)
- **2026-05-13**: Apple Q&A 회신 (Matsumoto-san) — DAR 구현 필수("未実装は許容されません"), 하이브리드 방식 Apple Japan 소프트 승인, 거부/미성년 → 미니앱 접근 차단 확정
- **2026-05-12**: 경민님 공식 공지 — DAR은 IAP MAPP와 별개로 MINI PF 독립 아이템 추진. SPM=Yongmin 확정

### 리스크 현황

| # | 리스크 | 영향 범위 | 상태 |
|---|--------|----------|------|
| ~~R1~~ | Go/No-Go 미합의 | — | ✅ Okamoto GO 공지 완료 |
| ~~R2~~ | PM 미배정 | — | ✅ Yongmin PM 확정 |
| ~~R3~~ | 프로젝트 체제 미확정 | — | ✅ MINI PF 독립 아이템으로 확정 |
| ~~R4~~ | DAR 유예기간 6/30, Apple 심사 변수 | — | ✅ 하이브리드 방식 Apple Review 공식 승인 완료 |
| R5 | **ACA와 타이밍 의존** — ACA 출시 후에도 DAR 없으면 15% 미적용 | CP 기대치 관리 | ACA 출시 시점에 CP에 DAR 일정 함께 공유 |
| R6 | **Yongmin 휴가(5/28~6/12) 중 진행** | 스펙 착수 지연 가능 | 경민님이 5/30 복귀 후 Okamoto에게 공식 전달 |
| ~~R7~~ | UX 재설계 필요 (시스템 팝업 노출 조건 제한적) | — | ✅ 최초 1회 로컬 플래그 방식으로 UX 확정 |
| R8 | **동의 철회 가능 여부 미확정** — PIA/GDPR 동의 철회권 이슈 | PIA 승인 지연 가능 | hikudou-san 추가 조사 결과 대기 (Open Q10) |

### 인수인계 이력 (2026-05-28~06-12)

> 📋 [인수인계 위키](https://wiki.workers-hub.com/display/CommunicationCompany/Product+2-A+-+Handover+-+26.05.28~06.12)

| Task | 결과 |
|------|------|
| 6월 Apple HQ 미팅 결과 모니터링 | ✅ 하이브리드 방식 Apple Review 승인 완료 (2026-06-12) |
| Apple Entitlement 신청 현황 확인 | ✅ 별도 신청 불필요. App Config 대시보드 ON/OFF 방식 확인 완료 |
| UX 확정 + UI 착수 요청 | ✅ UX 재설계 → 최초 1회 방식으로 확정 완료 |

## 관련 Slack 논의

| 날짜 | 내용 | 링크 |
|------|------|------|
| 2026-04-13 | 연령 확인 스코프 논의 — IAP PJ 스코프 외, CP 필수조건화 예정 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1776070852573439) |
| 2026-05-11 | 정기미팅 — DAR 주 목적 콘텐츠 필터링 재확인, 미성년 거절 방식 확정 | — |
| 2026-05-12 | 경민님 공식 공지 — DAR MINI PF 독립 아이템 추진, SPM=Yongmin 확정 | [스레드](https://group-all-workers-hub.slack.com/archives/C0B05A5PE7N/p1777358229020999) |
| 2026-05-13 | Matsumoto-san Apple Q&A 회신 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1778651459508819?thread_ts=1778651323.251369) |
| 2026-05-14 | Okamoto GO 스레드 최신 — MINI PF GO 재확인, SPM=Yongmin 확정 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1778814789016439?thread_ts=1777358229.020999) |
| 2026-05-21 | MAPP BEP 사업성 확인 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1779336084438629?thread_ts=1778651323.251369) |
| 2026-05-26 | Apple Entitlement 확인 완료 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1779767275499329?thread_ts=1779765567.628749) |
| 2026-05-26 | UTS 로그 수집 방향 답신 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1779765365941989?thread_ts=1778651323.251369) |
| 2026-06-06 | DAR 플로우 공유 요청 (hayaishi-san) | — |
| 2026-06-12 | 캐리어 API ToS 이슈 — PIA/Legal 검토로 결론 | — |
| 2026-06-12 | 🎉 하이브리드 방식 Apple Review 공식 승인 (Matsumoto-san) | — |
| 2026-06-16 | 20+ 미니앱 프로젝트 예고 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1781596872029789?thread_ts=1781157073.631709) |
| 2026-06-17 | DA 담당 Yoda Satoko 스레드 합류 | [스레드](https://group-workers-hub.slack.com/archives/C0B05A5PE7N/p1778651323.251369) |
| 2026-06-21~29 | morikubo san 기술 검토 완료 — API 기술 제약 전체 확정 | [스레드](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781592470.896419) |
| 2026-07-01 | UX-1 플래그 설정 시점 확정 (Continue 탭 시점) | [스레드](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782886859091739?thread_ts=1781592470.896419) |
| 2026-07-03 | UX 스펙 최종 합의 완료, 이지연 디자인 착수 요청 | [스레드](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1783036805797749?thread_ts=1780369221.307479) |

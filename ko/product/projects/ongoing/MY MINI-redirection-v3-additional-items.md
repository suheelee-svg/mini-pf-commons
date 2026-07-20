---
title: MY MINI Redirection Ver.3 — Additional Items
owner: bokyung-park
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: TBD
startDate: 2026-06-12
---


## 관련 문서

- Follow-Up Actions Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki (Known Limitations Appendix): https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- DISABLE_MULTI_TAB opt-out 문서: https://wiki.workers-hub.com/display/lppp/Opt+out+of+Multi-tab+feature
- Top Page 복귀 UX 안 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4347908235
- PM 검토 Wiki (항목 2): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4385343276
- Add to Home 리서치 결과: https://wiki.workers-hub.com/display/productux/Research+Result+-+MINI+App+Browsing


## 1. 배경 및 목적

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md) (26.9.0) 이후 추가 검토가 필요한 항목들. Known Limitation 1(히스토리 순위 갱신)은 26.11.0에서 별도 대응 중 ([redirection-v2-recent-history-update.md](./redirection-v2-recent-history-update.md) 참조).

Feasibility 확인 완료 후 타겟 버전을 결정할 예정.

## 2. 기능 요구사항

### 2.1 Known Limitation 2 — DISABLE_MULTI_TAB=true 앱 미지원

**현상**

`DISABLE_MULTI_TAB=true`로 설정된 Verified MINI App은 캐시가 저장되지 않아, MY MINI History에서 열어도 항상 Top Page로 이동함

**원인**

본 기능이 Multi-tab 캐시 레이어(`liff.preferCachedInstance=true`)를 재사용하는 구조. `DISABLE_MULTI_TAB=true`인 경우 Multi-tab 인프라 자체가 비활성화되어 WebView 인스턴스 미캐싱.

**DISABLE_MULTI_TAB 플래그 설계 배경**

Maru-san / morikubo-san / mitsuya-san 확인 결과:

- `DISABLE_MULTI_TAB`은 원래 **"Recently used services"(Multi-tab) 표시를 opt-out**하기 위한 플래그로 도입 (v15.12.0~)
- Family Service, OA LIFF처럼 **chatMID(채팅방 컨텍스트)에 의존하는 앱**이 잘못된 세션으로 재진입되는 걸 방지하기 위한 목적
- 단, **MY MINI History 대상은 Verified MINI App만**이며, Family Service / OA LIFF는 애초에 대상 외
- 참고: cache 제외 조건은 `DISABLE_MULTI_TAB` 외에 **module mode(Action Menu popup 유무)**도 해당

**전략 (2026-06-16 확정)**

Maru-san 데이터 확인 결과, 현재 Verified MINI 중 `DISABLE_MULTI_TAB=true`로 설정된 서비스가 **3개**뿐으로 유저 영향 극히 제한적. 방침:

- **26.11.0 대응 대상에서 제외**
- 향후 MY MINI History 대상이 Verified MINI 이외 MINI 서비스 타입으로 확대되는 시점에 재대응

**Jira 티켓**

- iOS: https://jira.workers-hub.com/browse/LINEIOS-219830
- Android: https://jira.workers-hub.com/browse/LINEAND-224380
- **→ 26.11.0 대응 제외 (정책 변경 시 재검토)**


### 2.2 Top으로 돌아갈 수 있는 UI/UX 추가 검토

**개요**

History에서 MINI 앱을 열어 Redirection됐을 때, Top 페이지로 돌아가기 쉬운 UX를 추가하는 방안. UIUX 측에 별도 검토 요청 예정.

예시: Header ⋯ 메뉴에 "Go to Top" 추가 → Top 니즈를 가진 유저 대응

- 스타벅스 케이스처럼 앱 자체에 Top으로 돌아가는 경로가 없는 경우의 플랫폼 레벨 보완 방안
- 소정님 코멘트: "특정 페이지에서 홈으로 이동하는 스펙도 추가 예정이니 이 시기에 맞춰 기능을 넣는 방안도 고려 가능"

**UX 안 검토 결과 (2026-06-23)**

MINI PF/LIFF 측 구현 가능한 옵션 검토 완료. Spec Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4347908235

**MINI PF/LIFF 측 옵션:**

| 안 | 내용 | Pros | Cons |
|---|---|---|---|
| A | Floating Button / Bar / Chip (세션 복귀 시만 노출) | 명시적, 평상시 UI 추가 없음 | CP 기존 플로팅 버튼과 충돌 가능, 화면 복잡도 증가 우려 |
| B | Header Title 영역 클릭 시 Top Page 이동 | 화면 복잡도 증가 없음 | 구조 변경 필요, 사용자 학습 필요 |
| C | Header '더보기' 액션 메뉴 내 Home/Top 이동 메뉴 추가 | 화면 복잡도 증가 없음 | 맥락 최적화 솔루션 아님, 사용자 학습 필요 |

**CP 측 옵션:**
- CP가 앱 내에 직접 Home/Top 복귀 내비게이션 구현 (상황·조건이 CP마다 다름)

**UX 안 내부 검토 회의 (2026-06-23)**

참석: 박보경, 경민(경진님 통해), 소정

검토 배경: History와 Favorite 영역의 UX 불일치 문제로 유저들이 Favorite을 기피하는 현상 발생. Favorite 등록 취소를 택하는 유저가 늘어, Redirection 기능 자체의 가치를 반감시키는 상황. Top으로 돌아가는 UX를 플랫폼 레벨에서 보완함으로써 이 문제를 해소하고자 함.

각 안 검토:
- **A안 (Floating Button):** 명시적이고 알아보기 쉬운 구조이나, CP가 자체 플로팅 버튼을 이미 사용 중인 경우 충돌 가능성이 있음. 아이콘만으로는 JP 유저에게 의미 전달이 어렵고, 처음 보는 UI 요소를 클릭하지 않는 JP 유저 특성상 실제 이용률이 낮을 수 있음. 평상시에는 노출하지 않더라도 "세션 복귀 시점"을 판단하는 로직이 필요함.
- **B안 (Header Title 클릭):** 화면 복잡도는 증가하지 않지만, 유저가 Header Title이 탭 가능하다는 사실을 알기 어려움. 특히 JP 유저는 알 수 없는 UI를 클릭하는 경향이 낮아, 학습 비용 대비 실제 사용률이 낮을 것으로 판단. 개발 비용을 들여 구현해도 활용되지 않을 가능성이 높다고 판단하여 **제외**.
- **C안 (Action Menu):** 기존 Header '더보기' 메뉴에 항목 추가하는 방식. 이번 케이스뿐 아니라 Add-to-Home 딥 네비게이션, 장시간 브라우징 중 복귀 등 다양한 상황에 범용적으로 활용 가능. 일반 유저에게는 UI 변화가 거의 없어 비침습적(less intrusive). 소정님 우려: 액션 메뉴의 volume 구성이 맞지 않는 케이스가 있을 수 있다는 점. 그러나 전체적으로 단점이 가장 적고 확장성이 높다는 점에서 **채택**.

**스와이프 액션 아이디어 (경민님 제안):** 뒤로 가기 스와이프 제스처에 Top 이동 기능을 연결하는 아이디어 논의. 단, 현재 스와이프 조작에 익숙한 유저에게 영향을 줄 수 있어 기존 UX를 해칠 리스크가 있음. 이번 대응 범위에서는 보류.

**첫 노출 시 안내 전략:** Redirection 후 유저가 처음으로 뒤로 가기 버튼을 누르는 시점에 tooltip/notification으로 안내. 매번 노출이 아닌 첫 경험 시에만 표시.

**→ 최종 결론: C안(Action Menu) 채택. UIUX팀에 세부 우려사항 개선 요청 예정.**

**UX팀 추가 검토 결과 (2026-06-27)**

슬아님 Wiki 업데이트 및 Slack 답변.

Tooltip 노출 Flow — 2가지로 정리:
- **Flow 1)** MY MINI에서 Redirection 되었을 때 Tooltip 노출
- **Flow 2)** Back Button을 3번째 누르는 타이밍에 Tooltip 노출

Tooltip 노출 횟수/정책 — PM 결정 필요:
- 슬아님 의견: 노출 정책(최초 1회 vs 재진입 시마다 노출 등)은 PM이 결정해야 할 사항
- LINE 앱 공통 Tooltip 가이드라인 없음. 중복 노출 발생 시 서비스/기능 간 우선순위 조정 방식으로 운영 중

**→ Tooltip 노출 횟수 및 조건 정책은 PM(보경님) 결정 필요.**

**내부 논의 필요 사항:**
- MINI App Browser 진입 시 현재 노출 중인 Tooltip 종류 파악 → 중복 노출 가능성 확인
- 중복 노출 없는 경우: 노출 횟수 정책 결정
- 중복 노출 있는 경우: Tooltip 이외의 다른 UX 방식 별도 검토 필요

**Action Button 클릭률 데이터 — Tooltip 정책 참고 (2026-06-30)**

출처: [202602 MINI - A/B Test Unification Navigation Bar](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3444702264) (소정님 Navigation Bar ABT)

⋯(Action Button) 현재 클릭률 (Control 그룹):

| 지표 | 수치 |
|---|---|
| Header 이용 중 ⋯ 클릭 비율 | **10.33%** |
| Pageview 대비 ⋯ 클릭률 | **약 0.15%** |
| 기간 내 총 클릭 수 | 505,332회 (약 693만 UU, 21일 기준) |

⋯를 See More(Action Sheet)로 변경했을 때 행동 변화:
- Multitab 총 클릭 수: -71.73% (찾기 어려워짐)
- 열었을 때 내부 액션 이용률: 오히려 상승 (add_to_home +18%, favorite +17%)
- → **"알고 쓰는 유저는 적극적으로 활용"** — 인지 여부가 이용률을 좌우

Tooltip 정책에 활용 가능한 해석:
- ⋯ 클릭률이 낮다 = 현재 모르거나 안 쓰는 유저가 다수 → Tooltip으로 인지시키면 의도적 사용자로 전환 가능
- Back Button을 누르는 유저 = Top 복귀 니즈가 있는 타겟으로 이미 좁혀진 상태 → **1회 노출 후에도 학습 효과 기대 가능**
- ⋯ 자체를 자주 쓰는 기능이 아닌 상황에서 반복 노출 시 어노잉 리스크 → **최초 1회 방향 지지**

**LIFF Browser Depth 데이터 (2026-07-01)**

출처: `liff.uts_line_liff_v2_pi_filtered` (JP, 2026-03-31) ※ MINI App만이 아닌 전체 LIFF Browser 세션 포함

| Depth | 세션 수 | 비율 | 누적 |
|---|---|---|---|
| 1 | 28,560,767 | 47.18% | 47.18% |
| 2 | 12,199,104 | 20.15% | 67.34% |
| 3 | 6,463,860 | 10.68% | 78.02% |
| 4 | 3,952,056 | 6.53% | 84.54% |
| 5 | 2,574,054 | 4.25% | 88.80% |
| 6+ | — | — | ~100% |

**Tooltip 정책 내부 논의 결과 (2026-07-01)**

참석: 박보경, 경민님, 경진님(Yong Min Kim)

① **Tooltip 노출 Flow: Flow 1만 채택, Flow 2 제외**
- Flow 1 (채택): MY MINI에서 Redirection 발생 시 Tooltip 노출
- Flow 2 (제외): Action Menu의 Go to Top은 critical 정보가 아닌 보조 안내 수준으로, Flow 1 1회 노출로 충분. 개발 공수 대비 실효성 낮음.

② **Tooltip 노출 횟수: 유저당 최초 1회**
- Back Button을 누르는 유저 = Top 복귀 니즈가 있는 타겟으로 이미 좁혀진 상태 → 1회 인지로 충분
- 반복 노출 시 어노잉 리스크. ABT 데이터상 인지 후 적극 활용 패턴 확인

③ **Tooltip 노출 버전 범위**
- 예: 26.11.0에 릴리즈 → 26.14.0 이상에서는 Tooltip 비노출
- Known Issue (수용): 26.11.0~26.13.0 기간 중 Redirection이 발생하지 않은 유저는 Tooltip 영구 미노출. 해당 기간 Redirection 미발생 = Top 복귀 니즈 자체가 낮은 유저일 가능성 높아 실질적 손실 제한적.

④ **Tooltip 종료 방식**
- 현행 LIFF Tooltip spec 준수: 화면 아무 곳 탭 시 사라짐
- Ref: [LIFF Native-Web-View Type - UI Specification](https://wiki.workers-hub.com/pages/viewpage.action?pageId=493979015)
- 현재 LIFF Browser 내 Tooltip 우선순위: **Favorite > Add to Home >>>> Multi-tab**
- 본 Tooltip 추가 시 우선순위 내 위치 결정 필요 (CBD팀 협의 예정)

⑤ **"displayed" 마킹 조건 (기존 spec 준용)**
- Tooltip 영역 탭 또는 ⋯(Action Sheet) 아이콘 탭 시 "displayed"로 기록 → 이후 미노출
- 바깥 영역 탭으로 닫은 경우는 displayed 미기록 → 다음 Redirection 시 재노출

⑥ **Tooltip 문구**
- "Go to Home"은 Add to Home 메뉴와 혼동 가능성 있음 → UX팀에 대안 표현 검토 요청 예정

**Add to Home Screen 유저 리서치 결과 — 연관 인사이트 (2026-06-27)**

MUX팀 "동일 브랜드 내 복수 MINI App 허용 기준 및 Add to Home Screen 사용자 멘탈 모델 조사" 결과.

핵심 결과:
- Add to Home Screen의 기본 동작은 **"현재 보고 있는 페이지로 바로 진입하는 숏컷"** 이 사용자 기대에 더 부합 → 현재 정책 유지 방향
- 전체 응답자 중 약 **40%** 는 숏컷을 "서비스 홈으로 진입하는 바로가기"로 인식
- 결론: **숏컷으로 특정 페이지 진입 후, 서비스 Home으로 쉽게 이동할 수 있는 UX를 함께 제공하는 것이 필요**

역할 분리 방향 (경진님 정리):
- **Add to Home Screen** = LINE 앱을 거치지 않고 MINI App에 빠르게 진입하는 Entry Point 역할
- **MY MINI (History/Favorite)** = 이전에 보던 위치로 빠르게 복귀하는 역할
- 두 영역의 역할을 명확히 분리하되, 진입 후 서비스 Home으로 이동할 수 있는 UX(본 항목)로 보완

→ **본 항목(Top Page 복귀 UX)이 Add to Home 케이스에서도 동일하게 필요한 UX임을 리서치 데이터로 뒷받침. C안 범용성 근거 추가 확보.**

**Dev. Feasibility 요청 발송 (2026-07-03)**

대상: naoki.morikubo san, takuya.ogawa san (cc. CBD팀, UX팀 멤버)

요청 내용:
- Redirection 발생 시 Overlay UI 표시 (최초 1회) + 버전 관리: 릴리즈 버전 기준 2버전 후 삭제 (예: 26.11.0 → 26.14.0 이상 비노출)
- Action Button 메뉴에 "Return to Top Page" 버튼 추가

Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783061193230329

**피드백 수신 (2026-07-03)**

Takahashi-san:
- Favorite Redirection 카테고리별 적합성 우려 재언급 (→ [MY MINI-redirection-v4-favorite.md](./MY%20MINI-redirection-v4-favorite.md) 참조)
- 추가 제안: "전체 Redirect 사양 유지 시에도, 클릭 후 이전 페이지 복귀 동의 팝업을 표시하여 유저가 선택하게 하는 방안도 고려 가능"

takuya.ogawa san 질문 2건:

① "Return to Top Page" 버튼 동작
- endpoint URL을 여는 것인지(WebView URL history상 다음 페이지) vs. Back navigate인지?
- 버튼 표시/비표시 조건 여부?

② Overlay UI
- Wiki의 `RE-ENTER THE SESSION` 섹션 관련인지, 아니면 Action Menu popup 내 버튼을 Spotlight로 highlight하는 이미지인지?

**→ 답변 방향 (보경님 확인 완료):**
- ① 동작: back navigate(Top Page로 돌아가는 것). 표시/비표시 조건 없음 — Action Button 메뉴에 상시 노출
- ② Overlay: Action Menu popup 내 "Return to Top Page" 버튼을 Spotlight로 직접 highlight하는 UI. `RE-ENTER THE SESSION`과 무관.


### 2.3 제외 서비스 대상 Logic 추가

**개요**

스타벅스처럼 특정 서비스를 Redirection 대상에서 제외하고 싶다는 요청이 들어올 경우, `DISABLE_MULTI_TAB` Feature Flag가 아닌 **Logic 상에서 CP가 opt-out 가능한 구조** 마련.

제어 범위 전제: **후자 (MY MINI 영역에서의 진입 시에만 제외)** — Multi-tab tab 목록은 대상 외. 따라서 서버 side query parameter 제어만으로 충분한 방향.

**Feasibility 확인 결과 (2026-06-19, onoue-san)**

전용 LIFF feature 신설이 적절. **1 sprint 내 완료 가능한 규모**.

**스타벅스 이슈 배경 (2026-06-18)**

- 스타벅스는 카드와 모바일 오더가 동일 앱 안에 존재하는 구조
- 모바일 오더 도중 이탈 후 히스토리에서 재진입 시, 앱 이름이 "LINE Starbucks Card"임에도 오더 화면이 복원됨
- 사업 측에서 UX 이슈로 제기 → Feature Flag(DISABLE_MULTI_TAB) ON 또는 서버 일괄 비활성화 검토 요청
- **결론: 본 현상은 스타벅스 앱 측 콘텐츠 구조 문제. Feature Flag ON / 서버 일괄 비활성화 대응 불필요.**
- 관련 Slack: https://group-workers-hub.slack.com/archives/C061QV3ERFF/p1781679501.453729


## 체크리스트

- [x] 항목 1 전략 확정 (26.11.0 대응 제외)
- [x] 항목 2 UX 안 내부 검토 완료 (C안 채택)
- [x] 항목 2 UX팀에 C안 배경 및 추가 검토 요청 공유 완료
- [x] 항목 2 PM 검토 Wiki 작성 완료
- [x] 항목 2 Tooltip 정책 내부 논의 완료 (Flow 1 / 최초 1회)
- [x] 항목 2 Dev. Feasibility 요청 발송 완료 (2026-07-03)
- [ ] 항목 2 Dev. Feasibility 결과 수신
- [ ] 항목 2 takuya.ogawa san 질문 답변
- [ ] 항목 2 UX팀(슬아님) 결정 내용 공유
- [ ] 항목 2 CBD팀 Tooltip 우선순위 협의
- [ ] 항목 3 전용 LIFF feature 신설 방향 확정
- [ ] 타겟 버전 확정


## 진행 로그

- **6/16** 항목 1 (DISABLE_MULTI_TAB) 전략 확정 — 26.11.0 대응 제외
- **6/18** 스타벅스 이슈 배경 확인. Feature Flag ON / 서버 일괄 비활성화 대응 불필요로 결론
- **6/19** 항목 3 (제외 서비스 Logic) Feasibility 확인 완료 (onoue-san). 1 sprint 내 구현 가능.
- **6/23** 항목 2 UX 안 내부 검토 완료. **C안(Action Menu) 채택 결정.**
- **6/25** UX팀(슬아님)에 C안 채택 배경 및 추가 검토 요청 공유 완료
- **6/27** UX팀 Tooltip 노출 Flow 2가지 제시. Add to Home 유저 리서치 결과 인사이트 수신 — C안 범용성 근거 추가 확보
- **6/30** 항목 2 PM 검토 Wiki 작성 완료. Action Button 클릭률 데이터 수집 (ABT 기준)
- **7/1** LIFF Browser Depth 데이터 확인. Tooltip 정책 내부 논의 완료 (Flow 1 / 최초 1회 결정)
  - UX팀(슬아님) 공유 예정. CBD팀 Tooltip 우선순위 협의 예정.
- **7/3** Dev. Feasibility 요청 발송 (naoki.morikubo san, takuya.ogawa san). takuya.ogawa san 버튼 동작 + Overlay UI 질문 2건 수신 → 답변 방향 확정 (back navigate, 상시 노출, Spotlight highlight)


## 효과 분석 데이터 참고사항 (2026-07-02)

### 집계 구조 정리

| 지표 | 테이블 | 집계 기반 이벤트 | 캐시 복원 시 집계 여부 |
|---|---|---|---|
| `mini_app_click_session` | (별도 집계) | Native Click | **O** (탭 자체가 집계 트리거 → 이후 동작 무관) |
| `mini_session_from_minitab` | `liff_event_log_minimum_columns` | LiffView Start (`issueLiffView`) | **X** (캐시 복원 시 `issueLiffView` 미호출 → 미집계) |

- `mini_app_click_session`은 이름에 "session"이 있으나, "MINI 앱 도선을 1회 이상 클릭한 session 수" 기준. Redirection 동작 자체(캐시 복원 여부)는 이 지표에 반영되지 않음.
- `mini_session_from_minitab`이 효과 분석의 주 지표이나, 캐시 복원 케이스에서는 미집계.

### 캐시 복원 미집계의 배경

QA 단계(2026-06-05)에서 "캐시 복원 시 `issueLiffView` 미호출 = PV 미카운트"로 합의한 결과.

- 당시 합의 근거: "`mini_app_click_session`은 Native click 기반이므로 `issueLiffView`와 무관하게 집계됨"
- **몰랐던 연결고리**: 효과 분석에서 쓰는 `mini_session_from_minitab`도 동일하게 `issueLiffView` 기반 → 캐시 복원 케이스가 빠지는 구조
- 결과적으로 Redirection이 많이 발생할수록 session 수가 오히려 줄어보이는 구조

`issueLiffView` 구조 변경은 현실적으로 어려운 상황 (Dev 측 합의된 결론) → 우회 방법 탐색 중.

### 간접 추정 방향 (유진님 분석, 2026-07-02)

유진님이 캐시 복원 케이스를 간접 추정하기 위한 쿼리 작성:

- **테이블**: `liff.uts_line_liff_v2_pi_filtered` (LiffView) + `line_minitab.uts_line_minitab_v2` (click)
- **로직**: history click 발생 시점 기준, 이전 12시간 내 동일 유저 + 동일 앱의 LiffView가 있었던 click = 캐시가 살아있었을 가능성이 높은 케이스 → Redirection 발동 추정
- **현재**: click 단위 집계. `minitab_session_id`를 활용해 session 단위로도 집계하면 "전체 history click session 중 Redirection 발동 추정 비율" 도출 가능 → 유진님께 session 단위 추가 확인 요청 중

- 관련 Slack: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589

### 유진님 최종 답변 (2026-07-03)

내부 확인 결과:

> `liff_event_log의 count(1) (세션 수) ≒ MINI Tab의 MyMINI history MINI App Click 수`

OASIS 분석이 click 수 기준으로 계산하고 있으나, 이 값이 세션 수와 거의 동일한 수치로 봐도 무방함을 확인. 따라서 **기존 click 기반 분석 결과를 session 수 기준으로도 유효하게 활용 가능**.

다만 분석 결과상 "12시간 내 재방문의 두드러진 증가 없음" → session 기준으로도 동일하게 적용.

**현재 결론:**
- 간접 추정(UTS 기반) 수치는 session 수와 근사값으로 활용 가능
- 단, UTS와 Liff Event 세션 수 간 차이가 존재 → KPI 공식 반영에는 한계
- Redirection 기여도를 KPI에 정식 반영하려면 **개발을 통한 별도 이벤트 로깅이 필요**하나、현재는 보류
- 7월 중순~말 데이터 축적 후 유진님이 추정치 기반 분석 업데이트 예정

### 추가 확인 사항 (2026-07-03, Takahashi-san / Yoda-san)

- **Takahashi-san**: 수정 방식에 따라 Redirection 케이스뿐 아니라 지금까지 LiffView Start가 발화하지 않던 **다른 케이스들도 한꺼번에 발화**하게 될 수 있음 → session 수가 대폭 증가할 가능성 있음
- **유진님 확인**: Multi-tab 재진입도 동일 구조로 session 미집계 (단, 현재 수치 영향은 제한적)
- **Yoda-san**: 현재도 잡히지 않는 로그가 더 있을 것으로 인식 중. 구체적인 케이스는 파악 안 됨 → 확인 필요

→ 수정 전에 **"LiffView Start가 발화하지 않는 케이스 전체 목록"** 파악이 선결 과제.

### MTG 결론 (2026-07-10)

- **유저 관점에서 크리티컬한 이슈 없음** — KPI 달성치 확인 용도의 과제이며, UX상 긴급 대응 우선순위는 없음
- 개발 복잡도 여부를 확인 후, **Top Page 랜딩 UI 개선 시점에 맞춰 진행할지, 그 이후로 미룰지** 검토하기로 결정

_마지막 확인: 2026-07-10_

### Dev. 논의 결과 (2026-07-15)

관련 Slack: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589

**단기 대응: `liff_web_log` 활용 → 26.11.0 롤아웃으로 우회 확인 가능**

현재 client 로직 전체를 변경하는 것은 어렵기 때문에, 우회 방법으로 확인하는 방향을 취함.

26.11.0부터 client 측에서 `recordHistory` API 호출 시 `liff.liff_web_log`에 로그가 출력되도록 구현되어 있으며, 2026-07-15 롤아웃 시작으로 **당일부터 MY MINI History 경유 캐시 복원 발생 건수 확인 가능**.

이 수치를 기반으로 데이터팀(유진님)이 session 수로 카운팅할 수 있는 형태로 분석할 예정.

- 확인 쿼리 예시: `select * from liff.liff_web_log where dt = '2026-07-15' and api_name = 'LiffServiceHandler.recordHistory' limit 100`

**장기 대응: 로그 구조 근본 개선 → 별도 검토 필요**

단기 대응은 어디까지나 우회책이며, 장기적으로는 근본적인 수정이 필요하다는 논의가 나옴.

- onoue-san 제안: MINI 전체 분석 로그를 **UTS 기반으로 집약**하고, UTS로 대응 불가한 것만 서버 로그로 보완하는 방침 수립
- `liff_event_log`에 `recordHistory` 로그 추가 구현 (`page='LiffView'`, `request.utm.term='redirect'` 포함) 시, CBD KPI 집계 로직 변경 없이 Redirection session도 포함 가능 (공수: 1 사이클, 확장성 있음)
- 단, event_log와 UTS 간 session 수 차이, UTS의 UTM 로그 미보유 등 해결 과제가 남아 **추가 논의 예정**

_마지막 확인: 2026-07-15_


## 관련 Slack 논의

- DISABLE_MULTI_TAB Spec 확인 스레드: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781176292384739?thread_ts=1780898399.456399&cid=C08P8RNNJLE
- 스타벅스 이슈: https://group-workers-hub.slack.com/archives/C061QV3ERFF/p1781679501.453729
- 항목 2 Top Page 복귀 UX 검토: https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781687968762799
- UX팀 C안 공유: https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782378585623799?thread_ts=1781687968.762799&cid=C08DKSGGEES
- UX팀 추가 검토 결과: https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782707535621189?thread_ts=1781687968.762799&cid=C08DKSGGEES
- Add to Home 리서치 결과: https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782457990423779
- Dev. Feasibility 요청 + CBD/UX 논의 스레드: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783061193230329

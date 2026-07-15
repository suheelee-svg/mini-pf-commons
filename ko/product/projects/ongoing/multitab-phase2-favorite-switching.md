---
name: Multi-tab Phase2 - Favorite-based switching
status: PLAN
target: "TBD"
startDate: "2026-04-06"
endDate: "TBD"
pic: 김용민
domain: UX
expectedImpact: "미니앱 세션 수 증가"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973900936"
owner: yongmin-kim
last_updated: 2026-07-15
---

## 목적
See more 중심 구조로 전환된 현재 내비게이션 안에서, Favorite 추가 이후 재진입으로 이어지지 않는 구조적 단절을 보완하고, Multi-tab을 Recently Used / Favorite / Discover를 연결하는 switching hub로 재정리해 사용자의 앱 전환 경험과 미니앱 세션 수를 함께 개선

## Expected Impact
| KPI | Baseline | Target |
|-----|----------|--------|
| 사용자 미니앱 세션 수 | — | 증가 |
| Multi-tab entry → MINI transition rate | — | 개선 |
| Favorite 기반 MINI 진입률 | 약 18% (675K UU 중 125K 이용) | 증가 |
| Favorite add 이후 7/14일 재방문율 | — | 개선 |

## 현황
_마지막 확인: 2026-05-11_

- **상태**: DESIGN — UX 검토안 완성, 팀 내부 공유 후 다음주 월요일 스크럼에서 공유 예정
- 2026-04-06: 위키 초안 작성, 데이터 분석 및 배경 정리 완료
- 2026-04-30: 팀 내부(경민/소정/보경) 검토 요청 → 동의. UXUI(이현지/주윤정) 검토 요청
- 2026-05-??: UX 검토안 위키 공유 ([링크](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4022255272)), 5시반 미팅에서 UX 공유 예정
- **다음 단계**: 다음주 월요일 스크럼 공유 → 개발 검토 일정 산정

## 배경 데이터
- Favorite 보유 UU: **675,646** (26.03.29 기준)
- MINI Tab Favorite 영역 미이용 비율: **약 80%** (단, 관측 기간 내 재방문 없는 경우 포함 — 절대값으로 단정 금지)
- Favorite 추가 후 Favorite 영역 첫 이용까지: **중앙값 0.189일**, 평균 1.53일
- Multi-tab Phase 1.5 이후 Discover CTR: 2.6% (기존 월렛탭 카테고리 see more 0.2% 대비 높음)

## 솔루션 방향
| 영역 | 방향 |
|------|------|
| Recently Used / Discover | 기존 recent 로직 유지, Action sheet 제거된 카드 UI만 개선 |
| Favorite | Multi-tab 내 별도 Favorites 영역 제공 → MINI 전환 유도. Shortcut 직접 제공 (현재 Favorite 대다수 1~2개 사용) |
| Favorite add | Entry는 See more / Action Sheet 유지. Favorite Nudge 연계 검토 (TBD) |

## Open Issues
- [ ] Favorite list See More 클릭 시 랜딩: MINI Tab으로 이동 vs 멀티탭 내 모달 (소정님 의견: 모달 선호 — MINI Tab → 멀티탭 복귀 진입점 없음 문제)
- [ ] My MINI 2depth와 역할 중복 시 별도 Favorite Landing page 필요 여부
- [ ] recent와 favorite 중복 노출 정책
- [ ] Favorite add 진입점을 See more 단일로 유지할지 → Favorite Nudge에 포함 검토
- [ ] 릴리즈 타겟 버전 확정 (기존 26.7.0 → 범위 확대로 일정 재산정 필요)

## 내부 논의 메모
- 경민(U08Q934LEEM): UI만 변경은 KPI 설득력 약함. 즐찾 포함해야 의미 있음 → 동의
- UX MUST 항목으로 등록 — KPI 직결 아니더라도 UX 기준으로 진행 가능
- Favorite 80% 미이용 수치: 관측 기간 내 재방문 없는 케이스 포함 → "MINI Tab 경로 활용 부족" 신호로만 해석

## FY25 히스토리 (Irene 인수인계)
> 출처: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3622762167

| Phase | 버전 | 주요 내용 |
|-------|------|-----------|
| Phase1 | v15.12.0 | 최근 사용 미니앱 히스토리 최대 50개, 웹뷰 인스턴스 10개, 액션시트 통합 |
| Phase1 결과 | — | 일간 20만명 진입(LIFF DAU 3.4%). 90% current 탭 복귀. 유저는 '정리·삭제' 중심 방어적 사용. 액션 메뉴 사용률 대폭 하락 |
| v15.18.0 | — | 즐겨찾기 기능 추가, 사용량 낮은 액션 버튼 더보기로 접기 |
| v26.0.0 | — | 멀티탭 즐겨찾기 툴팁 (CBD 요청, Maru san 대응) |
| Phase1.5 | v15.20.0~21.0 | 인터랙션 개선, Android 아이콘 숫자 표시, Discovery 버튼 추가 → Recommend 2nd depth UU +50.9%, PV +27.6% |
| Phase1.5 결과 | — | Discovery CTR 2.6% (월렛탭 카테고리 see more 0.2% 대비 높음). 단, 개인화 추천 필요성 시사 |

### 상표 관련
- 앱 내 명칭: **Multi-tab → All tabs** 변경 (상표 리스크 대응)
- IP 검토는 Mitsuya san(Okamoto san)께 의뢰 (LY 직원만 Anaqua 접근 가능)

## 참고 링크
- 📄 기획 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973900936
- 📄 UX 검토안 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4022255272
- 🎫 Plan Ticket: LINEPLAN-82781
- 📊 OASIS Favorite: https://oasis.linecorp.com/notebooks/69a5d023f2519029578eb825
- 📊 OASIS Multi-tab: https://oasis.linecorp.com/notebooks/686c93cfe3b919170b9191a0
- 📄 Favorite 분석 Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/202604+MINI+-+Analysis+of+Favorite+Feature+Usage+on+MINI+Tab

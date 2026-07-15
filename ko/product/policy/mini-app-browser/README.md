---
title: "2025 MINI App browser 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-07-15
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3652544018"
---

# 2025 MINI App browser 사양 자산화

## 0. Source Anchor

| 항목 | 내용 |
| --- | --- |
| Topic | `2025 MINI App browser` / `Multi-tab` / `Navigation Bar` / `Minimize` |
| Parent Source | `pageId=3652544018` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3652544018` |
| Parent 역할 | 실질 사양이 거의 없는 컨테이너 페이지 |
| 정리 기준 | direct child spec page를 기능 단위로 재구성하고, 나머지 descendant는 참조 인덱스로 보관 |
| 문서 목적 | `Multi-tab / Favorite / Navigation Bar / Minimize` 관련 상세 사양을 feature 기준으로 빠르게 찾기 |

## 1. Feature Map

| 구분 | Source Page | 역할 | 핵심 사양 축 |
| --- | --- | --- | --- |
| Core Spec | `(v15.12.0)Multi-tab feature (Action sheet improvement)` | Multi-tab 1차 기준 문서 | Action Sheet 개선, Multi-tab 기본 정책, 저장/복원, 삭제/에러 |
| Core Spec | `(v15.18.0)Multi-tab_Add favorite feature (& Action sheet menu UI improvement)` | 후속 기능 추가 | Favorite, 액션메뉴 접기/정렬, 토스트/한도/에러 |
| Core Spec | `(v15.20-21.0)Multi-tab feature _Phase1.5_Quality issue & Onboarding` | 출시 후 품질 개선 | 인터랙션 속도, 숫자 안정화, screenshot 저장, discovery CTA |
| Core Spec | `LINE MINI PF - Navigation Bar ABT Specification` | Close/Minimize/See More A/B Test | Group C/T1/T2, fallback, UTS/XLT, ESC |
| Consolidated Spec | `LINE MINI PF - Running MINI Entry Point Module` + `... Specification` | minimize 핵심 UX | Running 정의, floating icon, transition message, close button, 위치 기억 |
| Consolidated Spec | `LINE MINI PF - Use Case Expansion: Contextual Tooltip Display` | minimize 후 재진입 안내 | Wallet-tab tooltip, 우선순위, ESC, known issue |
| Consolidated Spec | `LINE MINI PF - Whether the MINI App should play audio` | minimize lifecycle 정책 | minimize/background/tab switch 오디오 |
| Supplemental Backfill | `LIFF - Minimize - Functional Specification` + `(2022) Minimize Browser IAB/LIFF - Reopen` | legacy minimize foundation | eligibility, gesture 변경, cancel flow, edge case |

## 2. Feature Files

| Feature | File | 핵심 키워드 |
| --- | --- | --- |
| Multi-tab v1 기준 사양 | [01-multi-tab-v1.md](01-multi-tab-v1.md) | `multi-tab`, `action sheet`, `snapshot`, `clear all` |
| Favorite + Action Menu 개선 | [02-favorite-action-menu.md](02-favorite-action-menu.md) | `favorite`, `see more`, `toast`, `500개 제한` |
| Phase1.5 품질 개선 | [03-phase15-quality.md](03-phase15-quality.md) | `screenshot`, `discovery CTA`, `header count`, `15.20/15.21` |
| Navigation Bar A/B Test | [04-navigation-bar-abt.md](04-navigation-bar-abt.md) | `T1`, `T2`, `See More`, `Libra`, `fallback` |
| Minimize A - Running MINI Entry Point | [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md) | `running mini`, `floating icon`, `transition message`, `close button` |
| Minimize B - Contextual Tooltip | [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md) | `wallet tooltip`, `ESC`, `MINI_HISTORY_PAGE`, `FAB priority` |
| Minimize C - Audio Policy | [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md) | `audio`, `minimize`, `background`, `tab switch` |
| Legacy Minimize Browser Reopen | [minimize-browser-reopen.md](minimize-browser-reopen.md) | `LIFF minimize`, `IAB minimize`, `DISABLE_MINIMIZE`, `cancel flow`, `edge case` |

## 3. 상세 사양 요약

### Feature 1. Multi-tab v1 기준 사양

#### 2.1 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Multi-tab 도입 및 Action Sheet UI 개선 |
| 목적 | 최근 사용 MINI를 빠르게 재진입시키고 Action Sheet를 MINI 문맥에 맞게 재정의 |
| 관련 페이지 | Action Sheet, Multi-tab area, Empty/Error state |
| 관련 플랫폼 / Surface | iOS / Android / MINI LIFF Browser |
| 우선순위 | `P0` |

#### 2.2 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Action Sheet Entry | Header / Action Sheet | `001` | 헤더 아이콘을 `Share`에서 `Multi-tab metaphor`로 변경 | 숫자 badge는 최대 `99` |
| Multi-tab Eligibility | LIFF / Config | `002` | `DISABLE_MULTI_TAB`, view type, module mode 조합으로 single/multi 동작 분기 | non-LIFF 제외 |
| Resume Behavior | Multi-tab list / reopen | `003` | `Web Snapshot` vs `WebView instance` 기준으로 복귀 위치 결정 | instance는 12시간 한정 |
| Delete / Empty / Error | Multi-tab area | `004` | 개별 삭제, 전체삭제, empty, metadata 삭제 에러 처리 | XLT 정의 있음 |

#### Spec 001. Action Sheet 진입 방식

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Sheet |
| 유저 액션 / 트리거 | 유저가 헤더 우측 아이콘 탭 |
| 기본 동작 | 기존 `Share` 성격의 아이콘 대신 `Multi-tab metaphor` 아이콘 노출, 현재 멀티탭 개수를 숫자로 표시 |
| 정책 | 숫자는 최대 `99`까지 표시, 액션시트 헤더는 title 없이 X 버튼만 유지 |
| 예외 / 에러 | 네트워크 에러여도 기존 feature area는 최대한 노출 |
| XLT / Message | title XLT 없음, 각 action item의 기존 XLT 유지 |
| 비고 / History | `pageId=1975822010`, release target `15.12.0` |

#### Spec 002. Multi-tab 노출 대상과 single/multi 분기

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LIFF config / Browser runtime |
| 유저 액션 / 트리거 | 대상 LIFF 진입 후 Action Sheet 오픈 |
| 기본 동작 | Full/Full-Flex + module mode OFF + `DISABLE_MULTI_TAB=OFF` 조건에서만 multi-tab 동작 |
| 정책 | Tall/Compact, non-LIFF, `DISABLE_MULTI_TAB=ON`, 특정 send message 계열 LIFF는 multi-tab 비대상 |
| 예외 / 에러 | unsupported case는 single tab behavior로 강등 |
| XLT / Message | `Some services may not provide your recent history.` empty/disabled 설명 존재 |
| 비고 / History | service/provider에 따라 manual override 허용 범위가 다름 |

#### Spec 003. 저장/복귀 모델

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab list / reopen |
| 유저 액션 / 트리거 | 최근 탭에서 특정 MINI 선택 |
| 기본 동작 | `Web Snapshot`이면 마지막 페이지로 복귀하되 back stack은 없음, `WebView instance`면 이전 상태와 back stack을 더 넓게 유지 |
| 정책 | Snapshot 최대 `50`, Instance 최대 `10`; 둘 다 LIFF ID 단위로 관리 |
| 예외 / 에러 | multiple LIFF sandwich, Pay LIFF, subwindow는 미지원 또는 OS별 예외 처리 |
| XLT / Message | 없음 |
| 비고 / History | Android BGM 이슈 때문에 일부 상황에서는 instance discard로 오디오 중지 |

#### Spec 004. 삭제/빈 상태/공통 에러

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab area / popup |
| 유저 액션 / 트리거 | 개별 삭제, `Clear all`, 빈 목록 진입 |
| 기본 동작 | 개별 삭제는 무팝업, 전체삭제는 confirm popup 후 현재 탭 제외 전체 삭제 |
| 정책 | empty 시 label과 `Clear all` 숨김, reorder는 미지원 |
| 예외 / 에러 | metadata DB 업데이트 오류 시 unknown error popup 노출 |
| XLT / Message | `line.miniapptabscreen.popupdesc.clearrecentlyusedhistory`, `...desc.norecentlyusedservices`, `...popupdesc.unknownerror` |
| 비고 / History | current tab은 삭제 불가 |

### Feature 2. Favorite + Action Menu 개선

#### 2.3 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Action menu 정리 + Favorite 추가 |
| 목적 | 액션메뉴 가독성을 높이고 재방문 MINI를 서버 기반 favorite로 저장 |
| 관련 페이지 | Action Menu / Favorite button / Toast / Loading |
| 관련 플랫폼 / Surface | iOS / Android / Multi-tab action menu |
| 우선순위 | `P0` |

#### 2.4 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Action Menu Layout | Action Menu | `001` | 버튼 최대 5개 + 나머지는 `See more`로 접기 | usage 순 재정렬 |
| Favorite Scope | Favorite | `002` | verified/unverified/family 등 지원범위 정의 | 최대 500개 |
| Favorite Interaction | Favorite | `003` | ON/OFF, loading, toast, long loading 시 cancel | 서버 저장 |
| Favorite Edge | Favorite | `004` | 한도 초과, 서버 오류, sub-page edge case | phase1은 공통 에러 토스트 사용 |

#### Spec 001. Action Menu 접기와 재정렬

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Action Menu |
| 유저 액션 / 트리거 | Action Menu 열기 |
| 기본 동작 | 1~5개는 그대로 노출, 6~8개는 상위 4개 + `See more` 버튼으로 접기 |
| 정책 | 버튼 순서는 `Refresh -> Share -> Add to home -> Favorite -> Minimize -> Permission -> Provider -> Report` 방향으로 재정렬 |
| 예외 / 에러 | 없음 |
| XLT / Message | `line.browseractions.button.seemore` |
| 비고 / History | 기존 과도한 스크롤 문제 해결 목적 |

#### Spec 002. Favorite 지원 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Favorite button |
| 유저 액션 / 트리거 | Action Menu에서 Favorite 버튼 확인 |
| 기본 동작 | Family service, verified/unverified 3rd party MINI, top page 기준 favorite 지원 |
| 정책 | sub-page는 top page 상태를 따르며, non-LIFF는 비지원, 최대 `500`개 |
| 예외 / 에러 | support 불가 sub-page 케이스는 phase1에서 일반 temporary error 토스트로 처리 |
| XLT / Message | `line.browseractions.button.favorites` |
| 비고 / History | 첫 노출 시 N badge 제공 |

#### Spec 003. Favorite 클릭 동작

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Favorite button / Toast |
| 유저 액션 / 트리거 | Favorite 버튼 탭 |
| 기본 동작 | 서버 상태 기준 ON/OFF 토글, 성공 시 아이콘 상태 변경과 toast 노출 |
| 정책 | background fetch로 상태를 미리 가져오고, 5초 이상 loading이면 cancel 노출 |
| 예외 / 에러 | 서버 오류 시 temporary error toast, 최대 개수 초과 시 limit exceeded toast |
| XLT / Message | `...addedtofavorites`, `...removedfromfavorites`, `...favoriteslimitexceeded`, `linemain.common.desc.temporaryerror` |
| 비고 / History | 이미 favorite 상태여도 phase1은 common success toast 사용 |

### Feature 3. Phase1.5 품질 개선

#### 2.5 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | 멀티탭 출시 후 품질 개선과 보조 UX |
| 목적 | 느린 인터랙션, 숫자 오표시, screenshot 유실, 탐색 동선 부족 개선 |
| 관련 페이지 | Header count / screenshot storage / discovery CTA |
| 관련 플랫폼 / Surface | iOS / Android |
| 우선순위 | `P1` |

#### 2.6 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Interaction | Multi-tab transition | `185401-1` | 인터랙션 속도/부드러움 개선 | `15.20.0` |
| Header Count | Header icon | `185401-2` | 숫자 1로 보였다가 재보정되는 현상 개선 | Android 중심 |
| Screenshot | Multi-tab card | `003` | screenshot 저장 위치를 cache 밖으로 이동 | `15.21.0` |
| Discovery | Multi-tab page | `004` | `Discover more services` CTA 추가 | JP only |

#### Spec 003. Screenshot 영속 저장

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab card |
| 유저 액션 / 트리거 | 멀티탭 진입 후 최근 탭 확인 |
| 기본 동작 | screenshot을 캐시가 아닌 local device의 삭제되지 않는 영역에 저장 |
| 정책 | 탭 삭제 시 screenshot도 같이 삭제, 남은 orphan file은 LIFF browser 실행 시 청소 |
| 예외 / 에러 | 원인이 캐시가 아니면 개선 효과가 제한될 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | screenshot 서버 저장은 아님, local device 저장으로 PIA 정리 |

#### Spec 004. Discovery CTA

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab empty/non-empty state |
| 유저 액션 / 트리거 | 멀티탭 페이지 진입 |
| 기본 동작 | 최근 탭이 없어도 `Discover more services` 버튼 제공, 클릭 시 추천 MINI 페이지 이동 |
| 정책 | JP만 지원, `DISABLE_MULTI_TAB=true`면 비노출 |
| 예외 / 에러 | 추천 진입만 하고 선택하지 않으면 기존 MINI와 멀티탭 상태 유지 |
| XLT / Message | `line.miniapptabscreen.desc.discovermoreservices` |
| 비고 / History | onboarding은 spec out, discovery CTA가 실질 보완책 |

### Feature 4. Navigation Bar A/B Test

#### 2.7 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Header에서 `Close / Minimize / See More` 조합을 검증하는 ABT |
| 목적 | 종료 혼란을 줄이면서 retention 하락 없이 Minimize 유지 가능성 검증 |
| 관련 페이지 | Header / Action Sheet / Multi-tab 내부 |
| 관련 플랫폼 / Surface | JP 대상 iOS/Android/iPad |
| 우선순위 | `P0` |

#### 2.8 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Group Definition | Header | `001` | `C1 / T1 / T2` 그룹과 각 버튼 조합 | minimize 비지원 앱 fallback 존재 |
| See More Behavior | Header + Action Sheet | `002` | See More로 Action Sheet 열고 닫기, 버튼 텍스트 규칙 | T1/T2 전용 |
| Fallback | Header | `003` | minimize 지원 불가 시 C fallback | client 조건 중요 |
| Log / Config | UTS / ESC / XLT | `004` | experiments, key branching, ESC string values | 운영 필수 |

#### Spec 001. 그룹별 Header 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header |
| 유저 액션 / 트리거 | 대상 앱 진입 시 Libra group 할당 |
| 기본 동작 | `C1=기존`, `T1=Header Close + See More`, `T2=Header Minimize + See More` |
| 정책 | 대상은 JP, 26.1.0+, Full/Full-Flex 중심; Family service와 minimize 비지원 앱 제외 로직 포함 |
| 예외 / 에러 | minimize 불가 앱이 T2로 배정되어도 fallback으로 C 동작 |
| XLT / Message | T1/T2용 별도 `line.browseractions.menu.*` key 분기 |
| 비고 / History | ABT 실험 id는 `LINEPLAN-82268` |

#### Spec 004. 로그/ESC/XLT 운영

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | UTS / ESC / Libra |
| 유저 액션 / 트리거 | 그룹 노출, See More/Action Sheet 사용 |
| 기본 동작 | UTS `experiments`로 group 구분, 신규 버튼 클릭 로그 추가, ESC `function.liff.navigationbar_abt`로 그룹별 값 제어 |
| 정책 | 306~1023 슬롯은 실험 제외 후 C fallback, T1/T2는 XLT key branching 필요 |
| 예외 / 에러 | minimize 비지원 앱 여부는 별도 flag/event param 필요성 검토 이력 있음 |
| XLT / Message | `access.common.icon.openmenu`, `line.browseractions.menu.alltabs`, `line.browseractions.menu.closeservice` 등 |
| 비고 / History | 실험 해석 혼선을 줄이기 위해 log segmentation이 중요 |

### Feature 5. Minimize A - Running MINI Entry Point

#### 2.9 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Running MINI Entry Point와 minimize UI 개선 |
| 목적 | 떠 있는 아이콘의 인지성, 재진입성, 삭제 방식, 위치 유지 문제를 정리 |
| 관련 페이지 | Header / Floating Icon / Transition Message / Close Button |
| 관련 플랫폼 / Surface | iOS / Android / iPad / LIFF Browser |
| 우선순위 | `P0` |

#### 2.10 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Entry Point | Running definition | `D-001` | Running 기준 정의 | 12시간 |
| Floating Icon | Minimize UI | `001/002/003` | 아이콘과 asset 규칙 | MINI/IAB fallback |
| Transition | Capsule message | `006/007/008/009` | 최초 1회 안내 | 2.5초 |
| Delete | Close button | `018` | drag 삭제 대체 | transition 제외 |
| Position | Floating icon | `015/016/020` | 위치 저장 / 기본값 | center-right |

#### Spec D-001. Running 정의

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Running MINI concept |
| 유저 액션 / 트리거 | 사용자가 MINI를 종료하지 않고 중간 상태로 남겨둠 |
| 기본 동작 | `12시간 이내 active instance`를 Running으로 보고, multitab과 같은 instant 접근성 기준으로 해석 |
| 정책 | 아직 목표를 완료하지 않은 ongoing MINI 이용 맥락을 전제로 함 |
| 예외 / 에러 | 12시간보다 빨리 cache가 소멸할 수는 있음 |
| XLT / Message | 없음 |
| 비고 / History | 이후 MINI Tab history restore와 개념적으로 연결됨 |

#### Spec 001. 떠 있는 minimize icon UI

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Floating minimize icon |
| 유저 액션 / 트리거 | 유저가 MINI를 minimize |
| 기본 동작 | 가독성이 높은 원형 아이콘을 띄우고, MINI LIFF는 logo, IAB는 favicon 또는 기본 브라우저 아이콘을 사용 |
| 정책 | dark mode에서도 icon과 close 영역 가독성을 유지해야 함 |
| 예외 / 에러 | icon 등록 실패/다운로드 실패 시 fallback icon 사용 |
| XLT / Message | 없음 |
| 비고 / History | `pageId=2796063831`의 실동작 기준 |

#### Spec 006. Transition message

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Capsule icon / transition message |
| 유저 액션 / 트리거 | 도입 이후 첫 minimize 수행 |
| 기본 동작 | minimize 직후 capsule icon과 문구를 1회 노출하고, `2.5초` 후 원형 icon으로 전환 |
| 정책 | transition 중에는 close button 비노출, fade-out 중에도 capsule 영역 탭으로 재확장 가능 |
| 예외 / 에러 | transition 완료 전 뒤 영역은 클릭되지 않도록 차단 |
| XLT / Message | iOS `line.miniapp.desc.minimizedminiapp`, Android `line_miniapp_desc_minimizedminiapp` |
| 비고 / History | duration과 interaction 방향이 여러 차례 수정된 최종안 |

#### Spec 018. Delete는 close button 기준

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Minimize icon / close button |
| 유저 액션 / 트리거 | 떠 있는 icon 옆 close button 클릭 |
| 기본 동작 | transition 상태가 아니면 close button을 항상 노출하고, 클릭 즉시 minimized icon을 삭제 |
| 정책 | drag-and-drop 삭제는 spec out, 로그도 close button click 기준으로 수집 |
| 예외 / 에러 | transition message 노출 중에는 close button 비노출 |
| XLT / Message | 별도 close XLT 확장안은 spec out |
| 비고 / History | OS별 상이하던 삭제 UX를 버튼 기반으로 통일 |

#### Spec 015. 위치 기억과 기본 위치

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Floating icon position |
| 유저 액션 / 트리거 | 사용자가 icon을 드래그하거나, 다른 MINI를 minimize |
| 기본 동작 | 마지막 위치를 저장하고 다음 minimize에서 복원 |
| 정책 | 배치 가능 영역은 기존 left/right 제한을 유지하고, 첫 사용자의 기본 위치는 `center-right` |
| 예외 / 에러 | drag 후 삭제하지 않았으면 현재 위치를 last position으로 간주 |
| XLT / Message | 없음 |
| 비고 / History | 기존 `top-right` 기본값을 변경 |

### Feature 6. Minimize B - Contextual Tooltip

#### 2.11 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Wallet-tab re-entry tooltip |
| 목적 | Home/Chat 이용자에게 MINI가 Wallet tab에도 있다는 점을 학습시키고 재방문을 유도 |
| 관련 페이지 | Navigation Bar Close / Home-Chat Minimize Deletion / Tooltip |
| 관련 플랫폼 / Surface | JP / Home tab / Chat tab / Wallet tab |
| 우선순위 | `P0` |

#### 2.12 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Exposure | Home/Chat / GNB | `001` | 최초 1회 노출 조건 | close + minimize delete |
| Close / Priority | Tooltip lifecycle | `002` | 닫힘 조건과 우선순위 | FAB / Hometab tooltip |
| Re-exposure | App lifecycle | `003/004` | 재노출 / 유지 조건 | 일부 spec out |
| Operation | ESC / XLT | `007` | 문구와 노출 기간 제어 | ESC 기반 |

#### Spec 001. 노출 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Home / Chat / Navigation Bar / Wallet-tab linked tooltip |
| 유저 액션 / 트리거 | 1) Home/Chat 경유 MINI에서 navigation bar의 `Close` 클릭 2) Home/Chat에서 minimized icon close button 클릭 |
| 기본 동작 | 두 액션 중 사용자가 처음 수행한 시점에 tooltip을 1회 노출 |
| 정책 | JP만 대상, `MINI_HISTORY_PAGE=ON`인 MINI/LIFF만 대상, non-LIFF는 제외 |
| 예외 / 에러 | Wallet tab이 꺼져 있으면 tooltip ESC가 켜져 있어도 비노출 |
| XLT / Message | iOS `line.miniapp.tooltip.recentlyseenminiapps`, Android `line_miniapp_tooltip_recentlyseenminiapps` |
| 비고 / History | Home/Chat 진입 문맥이 있을 때만 의미가 있는 안내로 정의 |

#### Spec 002. 닫힘 조건과 우선순위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Tooltip / Home tab FAB / Hometab tooltip |
| 유저 액션 / 트리거 | 클릭, empty area tap, scroll, swipe, FAB 등장 |
| 기본 동작 | 사용자가 어떤 상호작용을 하거나 Home tab FAB가 뜨면 tooltip을 닫음 |
| 정책 | 원칙은 `FAB > MINI tooltip`; 단 최신 합의로 Hometab tooltip과 MINI tooltip의 동시 노출을 예외 허용 |
| 예외 / 에러 | 사용자가 못 본 상태에서 FAB가 우선한 경우 다음 조건 충족 시 다시 노출 시도 가능 |
| XLT / Message | 없음 |
| 비고 / History | owner 협의가 많이 반영된 운영성 스펙 |

#### Spec 003. 재노출 / 유지 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Tooltip lifecycle |
| 유저 액션 / 트리거 | LINE 강제 종료, 회전/리사이즈, 기기 버튼 사용 |
| 기본 동작 | tooltip 표시 중 강제 종료되면 즉시 재노출하지 않고, 다음 노출 조건 충족 시 다시 표시 |
| 정책 | iOS는 회전과 기기 버튼 조작에서 유지, Android는 background/resize 관련 일부 유지 스펙이 구현 제약으로 빠짐 |
| 예외 / 에러 | background -> foreground 유지 스펙은 known issue로 spec out |
| XLT / Message | 없음 |
| 비고 / History | Android known issue는 별도 JIRA로 관리 |

#### Spec 007. ESC 운영

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | ESC / rollout setting |
| 유저 액션 / 트리거 | 운영자가 대상 버전과 국가를 조정 |
| 기본 동작 | `function.liff.wallettab_mini_tooltip`가 켜져 있고 Wallet tab도 활성화된 경우에만 tooltip 동작 |
| 정책 | 기본 운영 범위는 `15.20.0 ~ 15.21.0`, `JP`; 기존 2버전 유지 정책을 ESC로 제어 |
| 예외 / 에러 | Wallet tab ESC `main_tab.wallettab`가 꺼져 있으면 tooltip 강제 비노출 |
| XLT / Message | 한 줄 고정, `W` 기준 최대 13자 |
| 비고 / History | 정적 기간 정책이 ESC 제어 방식으로 바뀜 |

### Feature 7. Minimize C - Audio Policy

#### 2.13 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | minimize / background / tab switch 시 오디오 정책 통일 |
| 목적 | iOS/Android 간 불일치를 해소하고 minimize의 의미를 “일시 보관”으로 맞춤 |
| 관련 페이지 | MINI Browser / Multi-tab / Minimize icon |
| 관련 플랫폼 / Surface | iOS / Android / iPad |
| 우선순위 | `P0` |

#### 2.14 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Audio Policy | Browser lifecycle | `001` | 기본 lifecycle 정책 | 예외 없음 |
| Multi-tab Switch | A/B tabs | `001-2` | 탭 전환 상세 케이스 | Android 동일화 |
| Minimize / Close | Minimize icon | `001-3` | minimize 관점 종료 조건 | close면 stop |

#### Spec 001. 기본 lifecycle 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Browser / Multi-tab / Minimize |
| 유저 액션 / 트리거 | 사용자가 MINI를 minimize, background, tab switch |
| 기본 동작 | `Minimize = continue`, `Background = continue`, `Tab switch = stop`을 iOS/Android 공통으로 적용 |
| 정책 | 오디오가 핵심 기능인지 여부와 관계없이 모든 MINI/LIFF에 동일 적용 |
| 예외 / 에러 | 서비스 타입별 차등 정책은 spec out |
| XLT / Message | 없음 |
| 비고 / History | target `26.2.0` |

##### 상태표

| 조건 | 결과 |
| --- | --- |
| MINI A 재생 중 minimize | A 계속 재생 |
| LINE background 전환 | 현재 오디오 계속 재생 |
| MINI A -> MINI B 전환 | A 중지 |
| B에서 다시 A로 복귀 | A 재생 재개 |
| minimize 후 A close | A 중지 |

#### Spec 001-2. 탭 전환 상세 케이스

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab window switching |
| 유저 액션 / 트리거 | A에서 B로 전환, B 재생, 다시 A 복귀 |
| 기본 동작 | 전환 시 이전 탭 오디오를 끄고, 복귀하면 해당 탭 오디오를 다시 재생할 수 있도록 함 |
| 정책 | Android도 신규 API를 통해 iOS와 같은 mute/unmute 동작을 지원해야 함 |
| 예외 / 에러 | minimize 상태에서 새 MINI를 열 때 일부 조합 케이스는 QA 표를 기준으로 확인 필요 |
| XLT / Message | 없음 |
| 비고 / History | 2025-12-09 논의에서 Android feasibility 확인 |

#### Spec 001-3. minimize 관점 종료 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Minimize icon / Close |
| 유저 액션 / 트리거 | 오디오 재생 중 A를 minimize하거나 close |
| 기본 동작 | minimize만으로는 오디오를 유지하지만, close 또는 tab switch 상황에서는 종료 |
| 정책 | visual cue, audio badge, multi-tab audio icon은 제공하지 않음 |
| 예외 / 에러 | indicator 관련 제안은 모두 spec out |
| XLT / Message | 없음 |
| 비고 / History | 제어는 하되 시각적 피드백은 최소화한 방향 |

## 4. Descendant Index

| 분류 | 제목 | pageId | 역할 |
| --- | --- | --- | --- |
| Direct Spec | (v15.12.0)Multi-tab feature (Action sheet improvement) | `1975822010` | Multi-tab 1차 기준 |
| Direct Spec | (v15.18.0)Multi-tab_Add favorite feature (& Action sheet menu UI improvement) | `2595699894` | Favorite/Action menu |
| Direct Spec | (v15.20-21.0)Multi-tab feature _Phase1.5_Quality issue & Onboarding | `2953142445` | 출시 후 품질 개선 |
| Direct Spec | LINE MINI PF - Navigation Bar ABT Specification | `3300107213` | Header ABT |
| Consolidated Source | LINE MINI PF - Running MINI Entry Point Module | `2639015392` | minimize 상위 방향 |
| Consolidated Source | LINE MINI PF - Running MINI Entry Point Module Specification | `2796063831` | minimize 실제 스펙 |
| Consolidated Source | LINE MINI PF - Use Case Expansion: Contextual Tooltip Display | `2946763300` | Wallet tooltip 스펙 |
| Consolidated Source | LINE MINI PF - Whether the MINI App should play audio | `2951240411` | audio 정책 |
| Supplemental Source | LIFF - Minimize - Functional Specification | `917235203` | LIFF minimize 상세 spec |
| Supplemental Source | (2022) Minimize Browser IAB/LIFF - Reopen | `935607357` | reopen 배경 / rollout / 제약 |
| Support | Multi-tab feature_Problem and solution | `2123003480` | 문제/해결 근거 |
| Support | Multi-tab feature_KPI | `2221623884` | KPI 기준 |
| Support | Multi-tab feature_Issue list | `2123003433` | known issue |
| Support | Multi-tab feature_Schedule / Release checklist | `2123003393` | 일정/체크리스트 |
| Support | Multi-tab feature_Dogfooding | `2277731379` | 내부 검증 계획 |
| Support | Multi-tab feature_Dogfooding_Survey | `2439622290` | 설문 문항 |
| Support | Multi-tab feature_Dogfooding_Test guideline | `2439622401` | 테스트 가이드 |
| Support | Multi-tab feature_Dogfooding_Tester Recruitement | `2439622201` | 테스터 모집 |
| Support | Multi-tab feature_Dogfooding_Result | `2625159232` | dogfooding 결과 |
| Support | Multi-tab feature_Dashboard improvement | `2862786463` | 데이터 대시보드 |
| Support | Multi-tab feature_After Release Data Analysis | `2872793855` | 릴리즈 후 데이터 |
| Support | After release success metric | `3213871055` | success metric |
| Support | Multi-tab Phase1.5 - After release effect | `3612310526` | 효과 분석 |
| Support | Multi-tab_Favorite UX | `3451908301` | favorite UX 세부안 |

## 5. Completed Project Notes

| Source Project | File | 기준 |
| --- | --- | --- |
| DarkMode Support for ActionSheet | [darkmode-actionsheet.md](darkmode-actionsheet.md) | done `RELEASE` 문서 backfill |
| Full-Flex View (Pilot) | [full-flex-view-mini-app.md](full-flex-view-mini-app.md) | done `RELEASE` 문서 backfill |
| Support for Liquid Glass | [liquid-glass-support.md](liquid-glass-support.md) | done `RELEASE` 문서 backfill |
| Navigation ABT Implementation | [navigation-abt-implementation.md](navigation-abt-implementation.md) | done `RELEASE` 문서 backfill |
| Close Button UI Improvement on Consent Screen | [close-button-ui-improvement-on-consent-screen.md](close-button-ui-improvement-on-consent-screen.md) | done `RELEASE` 문서 backfill |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#2025 MINIアプリブラウザ仕様

## 0. Source Anchor

|アイテム|コンテンツ|
| --- | --- |
|トピック| 「2025 MINIアプリブラウザ」/「Multi-tab」/「Navigation Bar」/「Minimize」
| Parent Source | `pageId=3652544018` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3652544018` |
| Parentの役割|実質仕様がほとんどないコンテナページ
|整理基準direct child spec page を機能単位で再構成し、残りの descendant を参照インデックスとして保持します。
|文書の目的`Multi-tab/Favorite/Navigation Bar/Minimize`に関連する詳細仕様をフィーチャー基準ですばやく見つける

## 1. Feature Map|区分ソースページ|役割|コア仕様軸|
| --- | --- | --- | --- |
| Core Spec | `（v15.12.0）Multi-tab feature（Action sheet improvement）` | Multi-tab一次基準文書|アクションシートの改善、マルチタブの基本ポリシー、保存/復元、削除/エラー|
| Core Spec | `(v15.18.0)Multi-tab_Add favorite feature (& Action sheet menu UI improvement)` |その後の機能を追加お気に入り、アクションメニューの折りたたみ/並べ替え、トースト/制限/エラー|
| Core Spec | `(v15.20-21.0)Multi-tab feature _Phase1.5_Quality issue & Onboarding` |リリース後の品質改善インタラクションスピード、数値安定化、スクリーンショットの保存、discovery CTA |
| Core Spec | 「LINE MINI PF - Navigation Bar ABT Specification」 Close/Minimize/See More A/B Test | Group C / T1 / T2、フォールバック、UTS / XLT、ESC |
| Consolidated Spec | 「LINE MINI PF - Running MINI Entry Point Module」+「...仕様」 minimizeコアUX | Running 定義, floating icon, transition message, close button, 位置記憶
| Consolidated Spec | `LINE MINI PF - Use Case Expansion: Contextual Tooltip Display` | minimize後の再進入ガイド| Wallet-tab tooltip, 優先順位, ESC, known issue | REVOLVE
| Consolidated Spec | 「LINE MINI PF - Whether the MINI App should play audio」 minimize lifecycleポリシー| minimize/background/tab switchオーディオ|
| Supplemental Backfill | 「LIFF - Minimize - Functional Specification」+「（2022）Minimize Browser IAB / LIFF - Reopen」| legacy minimize foundation | eligibility, gesture 変更, cancel flow, edge case | REVOLVE

## 2. Feature Files|特集 |ファイル | 핵심 키워드 |
| --- | --- | --- |
|マルチタブ v1 のバージョン | [01-マルチタブ-v1.md](01-マルチタブ-v1.md) | `マルチタブ`、`アクションシート`、`スナップショット`、`すべてクリア` |
|お気に入り + アクション メニュー 개선 | [02-お気に入り-アクション-メニュー.md](02-お気に入り-アクション-メニュー.md) | `お気に入り`、`もっと見る`、`トースト`、`500개 제한` |
| Phase1.5 품질 개선 | [03-phase15-quality.md](03-phase15-quality.md) | `スクリーンショット`、`ディスカバリーCTA`、`ヘッダー数`、`15.20/15.21` |
|ナビゲーション バー A/B テスト | [04-ナビゲーションバー-abt.md](04-ナビゲーションバー-abt.md) | `T1`、`T2`、`もっと見る`、`Libra`、`fallback` |
| A の最小化 - MINI エントリ ポイントの実行 | [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md) | `ランニングミニ`、`フローティングアイコン`、`遷移メッセージ`、`閉じるボタン` |
|最小化 B - コンテキスト ツールチップ | [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md) | `ウォレット ツールチップ`、`ESC`、`MINI_HISTORY_PAGE`、`FAB 優先度` |
| C を最小化する - オーディオ ポリシー | [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md) | `オーディオ`、`最小化`、`背景`、`タブスイッチ` |
|従来の最小化ブラウザを再度開く | [minimize-browser-reopen.md](minimize-browser-reopen.md) | `LIFF 最小化`、`IAB 最小化`、`DISABLE_MINIMIZE`、`フローのキャンセル`、`エッジ ケース` |

## 3. 상세 사양 요약

### 機能 1. マルチタブ v1 の機能

#### 2.1 シナリオの範囲

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 |マルチタブ アクション シート UI の使い方 |
| 목적 | MINI アクション シートの操作 MINI アクション シートの作成 |
| 관련 페이지 |アクション シート、マルチタブ領域、空/エラー状態 |
| 관련 플랫폼 / 表面 | iOS / Android / MINI LIFF ブラウザ |
| 우선순위 | `P0` |

#### 2.2 スペックインデックス| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|アクションシートエントリー|ヘッド/アクションシート| `001` |ヘッダーアイコンを `Share`から `Multi-tab metaphor`に変更する数字のバッジは最大 `99` |
| Multi-tab Eligibility | LIFF / Config | `002` | `DISABLE_MULTI_TAB`、ビュータイプ、モジュールモードの組み合わせでシングル/マルチアクションブランチ非LIFFを除く
| Resume Behavior | Multi-tab list / reopen | `003` | 「Web Snapshot」対「WebView instance」に基づいて復帰位置を決定するinstanceは12時間限定
| Delete / Empty / Error |マルチタブエリア| `004` |個別削除、完全削除、empty、metadata削除エラー処理| XLT定義あり|

#### Spec 001. Action Sheet エントリー方式

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ヘッド/アクションシート|
|ユーザーアクション/トリガーユーザーヘッダー右アイコンタブ
|基本動作既存の `Share` 性格のアイコンの代わりに `Multi-tab metaphor` アイコン露出、現在のマルチタップ数を数字で表示
|ポリシー|数字は最大「99」まで表示、アクションシートヘッダーはタイトルなしでXボタンのみを保持
|例外/エラー|ネットワークエラーであっても、既存のfeature areaはできるだけ露出
| XLT /メッセージ| title XLTなし、各アクション項目の既存のXLTを保持します。
|備考/歴史`pageId=1975822010`, release target `15.12.0` |

#### Spec 002. Multi-tab 露出ターゲットと single/multi 分岐

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LIFF config /ブラウザランタイム|
|ユーザーアクション/トリガーターゲットLIFFに入った後にAction Sheetを開く
|基本動作Full / Full-Flex + module mode OFF + `DISABLE_MULTI_TAB = OFF`条件でのみマルチタブ動作
|ポリシー| Tall/Compact, non-LIFF, `DISABLE_MULTI_TAB=ON`, 特定の send message 系列 LIFF は multi-tab 非対象
|例外/エラー| unsupported case は single tab behavior で降格
| XLT /メッセージ| `Some services may not provide your recent history.` empty/disabled説明存在|
|備考/歴史service / providerによってmanual overrideの許容範囲が異なります。

#### Spec 003. 保存/復帰モデル|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Multi-tab list / reopen |
|ユーザーアクション/トリガー最近のタブで特定のMINIを選択|
|基本動作「Web Snapshot」の場合は最後のページに戻りますが、バックスタックはありません。
|ポリシー| Snapshot最大 `50`、Instance最大 `10`;どちらもLIFF IDで管理します。
|例外/エラー| multiple LIFF sandwich、Pay LIFF、subwindowは未サポートまたはOS固有の例外を処理します。
| XLT /メッセージ|なし
|備考/歴史Android BGMの問題により、状況によってはinstance discardでオーディオを停止する

#### Spec 004. 削除/空の状態/共通エラー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブエリア/ポップアップ
|ユーザーアクション/トリガー個々の削除、 `Clear all`、空のリストに入る|
|基本動作個々の削除は無ポップアップ、完全削除はconfirm popup後に現在のタブを除く
|ポリシー| empty市ラベルと「Clear all」隠し、reorderは未サポート
|例外/エラー| metadata DB更新エラー時のunknown error popup露出
| XLT /メッセージ| `line.miniapptabscreen.popupdesc.clearrecentlyusedhistory`、`...desc.norecentlyusedservices`、`...popupdesc.unknownerror` |
|備考/歴史current tabは削除できません。

### Feature 2. Favorite + Action Menuの改善

#### 2.3 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|アクションメニュークリーンアップ+お気に入りを追加|
|目的|アクションメニューの読みやすさを向上させ、再訪問MINIをサーバーベースの favoriteとして保存
|関連ページ|アクションメニュー/お気に入りボタン/トースト/読み込み|
|関連プラットフォーム/ Surface | iOS / Android / Multi-tabアクションメニュー|
|優先順位「P0」|

#### 2.4 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|アクションメニューレイアウト|アクションメニュー| `001` |ボタン最大5個+残りは「See more」に折ります。 usage正味並べ替え|
| Favorite Scope | Favorite | `002` | verified / unverified / familyなどのサポート範囲の定義最大500個|
| Favorite Interaction | Favorite | `003` | ON / OFF、ローディング、トースト、ロングローディング時のキャンセルサーバーの保存
| Favorite Edge | Favorite | `004` |制限を超えた、サーバーエラー、サブページエッジケースphase1は共通エラートーストを使用します。

#### Spec 001. アクションメニューの折りたたみと並べ替え|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |アクションメニュー|
|ユーザーアクション/トリガーアクションメニューを開く|
|基本動作1～5個はそのまま露出、6～8個は上位4個＋「See more」ボタンで折りたたむ
|ポリシー|ボタンの順序は `Refresh -> Share -> Add to home -> Favorite -> Minimize -> Permission -> Provider -> Report`方向に並べ替えます。
|例外/エラー|なし
| XLT /メッセージ| `line.browseractions.button.seemore` |
|備考/歴史従来の過度のスクロールのトラブルシューティングの目的

#### Spec 002. Favorite サポート範囲

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |お気に入りのボタン|
|ユーザーアクション/トリガーアクションメニューでお気に入りのボタンをチェック|
|基本動作Family service, verified/unverified 3rd party MINI, top page ベース favorite サポート
|ポリシー|サブページはトップページの状態に従い、非LIFFはサポートされていません、最大500個
|例外/エラー| support不可サブページケースは、phase1で通常のtemporary errorトーストとして処理されます。
| XLT /メッセージ| `line.browseractions.button.favorites` |
|備考/歴史初回露出時のNバッジ提供|

#### Spec 003. お気に入りクリック動作

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |お気に入りボタン/トースト|
|ユーザーアクション/トリガーFavoriteボタンタブ|
|基本動作サーバー状態基準ON / OFFトグル、成功時のアイコン状態変更とトースト露出
|ポリシー| background fetchに状態を事前にインポートし、5秒以上ロードする場合はキャンセル露出
|例外/エラー|サーバーエラー時のtemporary error toast、最大数を超えると limit exceeded toast |
| XLT /メッセージ| `...addedtofavorites`、`...removedfromfavorites`、`...favoriteslimitexceeded`、`linemain.common.desc.temporaryerror` |
|備考/歴史既に favorite 状態であっても phase1 は common success toast を使用します。

### Feature 3. Phase1.5 品質改善

#### 2.5 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|マルチタップリリース後の品質改善と補助UX |マウサー
|目的|遅いインタラクション、数字の誤表示、スクリーンショットの損失、ナビゲーション銅線不足の改善
|関連ページ|ヘッドカウント/スクリーンショットストレージ/ディスカバリーCTA |マウサー
|関連プラットフォーム/ Surface | iOS / Android |
|優先順位「P1」|

#### 2.6 Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Interaction | Multi-tab transition | 「185401-1」|インタラクションスピード/滑らかさの改善「15.20.0」|
| Header Count | Header icon | 「185401-2」|数字1に見えたが再補正される現象の改善Android中心|
|スクリーンショットマルチタブカード| `003` | screenshot保存場所をcacheから移動する「15.21.0」|
| Discovery |マルチタブページ| `004` | `Discover more services` CTA追加| JPのみ|

#### Spec 003. Screenshot 永続保存

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブカード|
|ユーザーアクション/トリガーマルチタブに入った後、最近のタブを確認する
|基本動作スクリーンショットをキャッシュではなくローカルデバイスの削除されていない領域に保存する
|ポリシー|タブを削除するとスクリーンショットも同じように削除され、残りのorphanファイルはLIFFブラウザ実行時にクリーニングされます。
|例外/エラー|原因がキャッシュでないと、改善効果が制限される可能性があります。
| XLT /メッセージ|なし
|備考/歴史screenshotサーバーを保存しない、ローカルデバイスを保存してPIAを整理する

#### Spec 004. Discovery CTA

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Multi-tab empty/non-empty state |
|ユーザーアクション/トリガーマルチタブページに入る
|基本動作最近のタブがなくても `Discover more services`ボタン提供、クリック時におすすめMINIページ移動
|ポリシー| JPのみサポート、 `DISABLE_MULTI_TAB = true`なら非露出
|例外/エラー|推奨エントリだけを選択しないと、既存のMINIとマルチタップ状態を維持します。
| XLT /メッセージ| `line.miniapptabscreen.desc.discovermoreservices` |
|備考/歴史onboardingはspec out、discovery CTAが実質補完策

### Feature 4. Navigation Bar A/B Test

#### 2.7 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Headerで「Close / Minimize / See More」の組み合わせを検証するABT
|目的|シャットダウンの混乱を減らし、リテンションの低下なしにMinimizeの保守性を検証します。
|関連ページ|ヘッド/アクションシート/マルチタブ内部|
|関連プラットフォーム/ Surface | JPターゲットiOS / Android / iPad |
|優先順位「P0」|

#### 2.8 Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|グループ定義| Header | `001` | 「C1 / T1 / T2」グループと各ボタンの組み合わせminimize非サポートアプリフォールバック存在|
| See More Behavior |ヘッダー+アクションシート| `002` | See MoreでAction Sheetを開いて閉じる、ボタンテキストルール| T1 / T2のみ|
|フォールバック| Header | `003` | minimize サポートできない場合 C fallback | REVOLVE client条件重要|
| Log / Config | UTS / ESC / XLT | `004` | experiments、key branching、ESC string values |運用必須

#### Spec 001. グループ別 Header ポリシー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header |
|ユーザーアクション/トリガーターゲットアプリに入ったときのLibraグループの割り当て
|基本動作「C1 =既存」、「T1 = Header Close + See More」、「T2 = Header Minimize + See More」
|ポリシー|対象はJP、26.1.0+、Full/Full-Flex中心。 Family serviceとminimize非サポートアプリ除外ロジックを含める
|例外/エラー| minimize不可アプリがT2に割り当てられてもフォールバックでC動作
| XLT /メッセージ| T1 / T2用の別々の `line.browseractions.menu.*`キー分岐|
|備考/歴史ABT実験IDは「LINEPLAN-82268」

#### Spec 004. ログ/ESC/XLT 操作

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | UTS / ESC / Libra |
|ユーザーアクション/トリガーグループインプレッション、See More / Action Sheetを使用する
|基本動作UTS `experiments`でグループを区切る、新しいボタンクリックログを追加、ESC `function.liff.navigationbar_abt`でグループごとの値を制御する
|ポリシー| 306〜1023スロットは実験を除外した後、Cフォールバック、T1 / T2はXLTキーブランチを必要とします。
|例外/エラー| minimize 非サポートアプリかどうかは別途 flag/event param 必要性レビュー履歴あり
| XLT /メッセージ| access.common.icon.openmenu、line.browseractions.menu.alltabs、line.browseractions.menu.closeserviceなど
|備考/歴史実験解析クロストークを減らすためには、log segmentationが重要です。

### Feature 5. Minimize A - Running MINI Entry Point

#### 2.9 Scenario Scope|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|ランニングミニエントリーポイントと最小化UIの改善
|目的|浮遊アイコンの認識、再進入、削除方法、位置維持の問題を整理
|関連ページ| Header / Floating Icon / Transition Message / Close Button
|関連プラットフォーム/ Surface | iOS / Android / iPad / LIFF Browser |
|優先順位「P0」|

#### 2.10 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|エントリーポイント|ランニング定義| 「D-001」ランニング基準の定義12時間|
|フローティングアイコン| Minimize UI | `001/002/003` |アイコンとアセットルール| MINI / IABフォールバック|
| Transition | Capsule message | 「006/007/008/009」|最初の1回のご案内| 2.5秒|
| Delete |クローズボタン| `018` | drag削除の置き換え| transitionを除く
| Position |フローティングアイコン| 「015/016/020」|場所を保存/デフォルト| center-right |

#### Spec D-001. Running 定義

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ランニングミニコンセプト
|ユーザーアクション/トリガーユーザーがMINIを終了せずに中間状態に残す
|基本動作「12時間以内にアクティブなインスタンス」をランニングとして見て、マルチタブのようなインスタントアクセシビリティに基づいて解釈
|ポリシー|まだ目標を完了していない ongoing MINI の利用状況を前提とする
|例外/エラー| 12時間より早くキャッ​​シュが消滅する可能性があります。
| XLT /メッセージ|なし
|備考/歴史以来、MINI Tab history restoreと概念的にリンクされています。

#### Spec 001. 浮遊 minimize icon UI

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |フローティング最小化アイコン|
|ユーザーアクション/トリガーユーザーがMINIをminimize |
|基本動作可読性の高い円形アイコンを表示し、MINI LIFFはlogo、IABはfaviconまたはデフォルトのブラウザアイコンを使用します。
|ポリシー|暗いモードでもiconとcloseゾーンの読みやすさを維持する必要があります。
|例外/エラー| icon登録失敗/ダウンロード失敗時にfallback iconを使用する
| XLT /メッセージ|なし
|備考/歴史「pageId = 2796063831」の実動基準

#### Spec 006. Transition message|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Capsule icon / transition message |
|ユーザーアクション/トリガー導入後の最初の最小化
|基本動作minimize直後にcapsule iconとフレーズを1回公開し、「2.5秒」後に円形iconに切り替えます。
|ポリシー| transition中はclose button非露出、fade-out中もcapsuleエリアタブで再拡張可能
|例外/エラー| transitionが完了する前後の領域はクリックされないようにブロックします。
| XLT /メッセージ| iOS `line.miniapp.desc.minimizedminiapp`、Android `line_miniapp_desc_minimizedminiapp` |
|備考/歴史durationとinteraction方向が複数回修正された最終案

#### Spec 018. Deleteはclose button基準

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ミニマイズアイコン/クローズボタン|
|ユーザーアクション/トリガーフローティングアイコンの横のクローズボタンをクリックします。
|基本動作transition 状態でない場合は close button を常に公開し、クリック直ちに minimized icon を削除します。
|ポリシー| drag-and-drop削除はspec out、ログもclose button clickに基づいて収集
|例外/エラー| transition message 露出中はクローズボタン非露出
| XLT /メッセージ|別のclose XLT拡張はspec out |
|備考/歴史OSごとに異なる削除UXをボタンベースで統一

#### Spec 015. 位置記憶と基本位置

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Floating icon position |
|ユーザーアクション/トリガーユーザーがアイコンをドラッグしたり、他のMINIを minimize |
|基本動作最後の場所を保存し、次のminimizeから復元します。
|ポリシー|配置可能領域は既存の左/右制限を維持し、最初のユーザーのデフォルトの場所は `center-right` |
|例外/エラー|ドラッグ後に削除しなかった場合は、現在の位置を最後の位置と見なします。
| XLT /メッセージ|なし
|備考/歴史既存の `top-right` デフォルト値を変更します。

### Feature 6. Minimize B - Contextual Tooltip

#### 2.11 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Wallet-tab re-entry tooltip |
|目的| Home / ChatユーザーにMINIがウォレットタブにもあることを学び、再訪問を促す
|関連ページ| Navigation Bar Close / Home-Chat Minimize Deletion / Tooltip |
|関連プラットフォーム/ Surface | JP / Homeタブ/チャットタブ/ウォレットタブ|
|優先順位「P0」|

#### 2.12 Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Exposure | Home / Chat / GNB | `001` |最初の1回露出条件close + minimize delete |
| Close / Priority |ツールチップライフサイクル| `002` |閉じる条件と優先順位FAB / Hometabツールチップ|
| Re-exposure |アプリライフサイクル| 「003/004」|再露出/維持条件|いくつかのスペックアウト|
| Operation | ESC / XLT | `007` |フレーズと露出期間の制御| ESCベース|

#### Spec 001. 露出条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Home / Chat / Navigation Bar / Wallet-tab linked tooltip |
|ユーザーアクション/トリガー1）ホーム/チャット経由MINIでナビゲーションバーの「閉じる」をクリック2）ホーム/チャットで最小化されたアイコンを閉じるボタン
|基本動作2つのアクションのうち、ユーザーが最初に行ったときにtooltipを1回公開する
|ポリシー| JPのみ対象、「MINI_HISTORY_PAGE = ON」のMINI / LIFFのみ対象、非LIFFは除外
|例外/エラー| Wallet tabがオフの場合、tooltip ESCがオンになっても非露出
| XLT /メッセージ| iOS `line.miniapp.tooltip.recentlyseenminiapps`、Android `line_miniapp_tooltip_recentlyseenminiapps` |
|備考/歴史Home / Chatエントリーコンテキストがある場合にのみ意味のあるガイドとして定義|

#### Spec 002. クローズ条件と優先順位

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ツールチップ/ホームタブFAB/ホームタブツールチップ|
|ユーザーアクション/トリガークリック、empty area tap、scroll、swipe、FAB登場
|基本動作ユーザーがどのようなやり取りをしたり、Home tab FABが開いたらツールチップを閉じます。
|ポリシー|原則は `FAB> MINI tooltip`;ただし、最新の合意でHometab tooltipとMINI tooltipの同時露出を例外することができます。
|例外/エラー|ユーザーが失敗した状態でFABが優先した場合、
| XLT /メッセージ|なし
|備考/歴史owner協議が多く反映された運用性仕様

#### Spec 003. 再露出/維持条件|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ツールチップライフサイクル|
|ユーザーアクション/トリガーLINE強制終了、回転/リサイズ、機器ボタンの使用|
|基本動作ツールチップ表示中に強制終了すると直ちに再露出せず、次の露出条件を満たして再表示
|ポリシー| iOSは回転とデバイスボタン操作で維持、Androidはbackground/resize関連一部保持仕様が実装制約に陥る
|例外/エラー| background -> foregroundメンテナンス仕様はknown issueでspec out |
| XLT /メッセージ|なし
|備考/歴史Android known issueは別途JIRAで管理

#### Spec 007. ESC操作

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | ESC /ロールアウト設定|
|ユーザーアクション/トリガーオペレータはターゲットバージョンと国を調整します。
|基本動作`function.liff.wallettab_mini_tooltip`がオンになっていてウォレットタブも有効になっている場合にのみtooltipアクション
|ポリシー|デフォルトの動作範囲は「15.20.0〜15.21.0」、「JP」。既存の2バージョン維持ポリシーをESCで制御
|例外/エラー| Wallet tab ESC `main_tab.wallettab`がオフの場合、tooltip強制非露出|
| XLT /メッセージ| 1行固定、 `W`で最大13文字
|備考/歴史静的期間ポリシーがESC制御方式に変更されました。

### Feature 7. Minimize C - Audio Policy

#### 2.13 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| minimize / background / tab switch時のオーディオポリシーの統一
|目的| iOS/Android間の不一致を解消し、minimizeの意味を「一時保存」に合わせる
|関連ページ|ミニブラウザ/マルチタブ/ミニマイズアイコン|
|関連プラットフォーム/ Surface | iOS / Android / iPad |
|優先順位「P0」|

#### 2.14 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|オーディオポリシー|ブラウザライフサイクル| `001` |基本的なライフサイクルポリシー|例外なし|
| Multi-tab Switch | A / Bタブ「001-2」|タップ切り替え詳細ケース| Android同一化|
| Minimize / Close | Minimize icon | `001-3` | minimize視点終了条件| closeなら stop |

#### Spec 001. 基本的なライフサイクルポリシー|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ミニブラウザ/マルチタブ/ミニマイズ|
|ユーザーアクション/トリガーユーザーがMINIをminimize、background、tab switch |
|基本動作「Minimize = continue」、「Background = continue」、「Tab switch = stop」をiOS / Androidで共通
|ポリシー|オーディオがコア機能であるかどうかにかかわらず、すべてのMINI / LIFFに同じ適用
|例外/エラー|サービスタイプ別の差分ポリシーはspec out |
| XLT /メッセージ|なし
|備考/歴史target `26.2.0` |

#####ステータステーブル

|条件結果
| --- | --- |
| MINI A再生中の最小化| A再生を続ける
| LINE背景の切り替え|現在のオーディオ再生を続ける
| MINI A -> MINI B切り替え| A停止|
| Bから再びAに戻るA再生再開|
| minimize後A close | A停止|

#### Spec 001-2.タップ切替詳細ケース

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブウィンドウスイッチング|
|ユーザーアクション/トリガーAからBに切り替え、B再生、再びAに戻る
|基本動作切り替え時に前のタブオーディオをオフにし、戻ると、そのタブオーディオを再び再生できます。
|ポリシー| Androidも新しいAPIを介してiOSなどのmute / unmute動作をサポートする必要があります。
|例外/エラー| minimize状態で新しいMINIを開くと、一部の組み合わせケースはQAテーブルに基づいて確認する必要があります。
| XLT /メッセージ|なし
|備考/歴史2025-12-09議論でAndroid feasibilityを確認する

#### Spec 001-3. minimize 視点終了条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Minimize icon / Close |
|ユーザーアクション/トリガーオーディオ再生中にAをminimizeまたはclose |
|基本動作minimizeだけではオーディオを保持しますが、closeまたはtab switchの状況では終了
|ポリシー| visual cue、オーディオバッジ、マルチタブオーディオアイコンは提供していません。
|例外/エラー| indicator関連の提案はすべてspec out |
| XLT /メッセージ|なし
|備考/歴史制御は行われますが、視覚的なフィードバックは最小限に抑えられます。

## 4. Descendant Index| 분류 | 제목 |ページID | 역할 |
| --- | --- | --- | --- |
|ダイレクトスペック | (v15.12.0)マルチタブ機能（アクションシート改善） | `1975822010` |マルチタブ 1 を使用 |
|ダイレクトスペック | (v15.18.0)マルチタブ_お気に入り機能の追加(&アクションシートメニューUI改善) | `2595699894` |お気に入り/アクションメニュー |
|ダイレクトスペック | (v15.20-21.0)マルチタブ機能_フェーズ1.5_品質の問題とオンボーディング | `2953142445` | 출시 후 품질 개선 |
|ダイレクトスペック | LINE MINI PF - ナビゲーションバー ABT 仕様 | `3300107213` |ヘッダーABT |
|統合ソース | LINE MINI PF - MINI エントリー ポイント モジュールの実行 | `2639015392` |最小化する
|統合ソース | LINE MINI PF - ランニング MINI エントリー ポイント モジュールの仕様 | `2796063831` |最小化する
|統合ソース | LINE MINI PF - ユースケースの拡張: コンテキストに応じたツールチップ表示 | `2946763300` |ウォレットのツールチップ 스펙 |
|統合ソース | LINE MINI PF - MINIアプリで音声を再生するかどうか | `2951240411` |オーディオ 정책 |
|補足情報源 | LIFF - 最小化 - 機能仕様 | `917235203` | LIFF最小化スペック |
|補足情報源 | (2022) ブラウザ IAB/LIFF の最小化 - 再開 | `935607357` |再開 배경 / ロールアウト / 제약 |
|サポート |マルチタブ機能_問題点と解決策 | `2123003480` | 문제 / 해결 근거 |
|サポート |マルチタブ機能_KPI | `2221623884` | KPI の定義 |
|サポート |マルチタブ機能_課題一覧 | `2123003433` |既知の問題 |
|サポート |マルチタブ機能_スケジュール/リリースチェックリスト | `2123003393` | 정/체크리스트 |
|サポート |マルチタブ機能_ドッグフーディング | `2277731379` | 내부 검증 계획 |
|サポート |マルチタブ機能_Dogfooding_Survey | `2439622290` | 설문 문항 |
|サポート |マルチタブ機能_ドッグフーディング_テストガイドライン | `2439622401` | 테스트 가이드 |
|サポート |マルチタブ機能_ドッグフーディング_テスター募集 | `2439622201` | 테스터 모집 ||サポート| Multi-tab feature_Dogfooding_Result | 「2625159232」| dogfooding結果|
|サポート| Multi-tab feature_Dashboard improvement |マウサー「2862786463」|データダッシュボード|
|サポート| Multi-tab feature_After Release Data Analysis | 「2872793855」|リリース後のデータ|
|サポート| After release success metric | 「3213871055」| success metric |
|サポート| Multi-tab Phase1.5 - After release effect | REVOLVE 「3612310526」|効果分析
|サポート| Multi-tab_Favorite UX | 「3451908301」| favorite UX詳細|## 5. 完了したプロジェクトのメモ

|ソースプロジェクト |ファイル | 기준 |
| --- | --- | --- |
| ActionSheet のダークモードのサポート | [ダークモード アクションシート.md](ダークモード アクションシート.md) |完了 `RELEASE` 문서 バックフィル |
|フルフレックス ビュー (パイロット) | [フルフレックスビューミニアプリ.md](フルフレックスビューミニアプリ.md) |完了 `RELEASE` 문서 バックフィル |
|液体ガラスのサポート | [液体ガラスサポート.md](液体ガラスサポート.md) |完了 `RELEASE` 문서 バックフィル |
|ナビゲーション ABT の実装 | [ナビゲーション-abt-implementation.md](ナビゲーション-abt-implementation.md) |完了 `RELEASE` 문서 バックフィル |
| Consent Screen の Close Button UI 改善 | [close-button-ui-improvement-on-consent-screen.md](close-button-ui-improvement-on-consent-screen.md) |完了 `RELEASE` 문서 バックフィル |

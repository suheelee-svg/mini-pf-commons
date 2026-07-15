---
title: "Close Button UI Improvement on Consent Screen"
owner: Jean.sjkim
last_updated: 2026-07-15
name: "Close Button UI Improvement on Consent Screen"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616"
---

# Close Button UI Improvement on Consent Screen

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [close-button-ui-improvement-on-consent-screen.md](/Users/user/mini-pm-docs/팀공통/projects/done/close-button-ui-improvement-on-consent-screen.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-app-browser` |
| Related Consent Spec | [../channel_verification_screen/02-close-button-ui-improvement.md](../channel_verification_screen/02-close-button-ui-improvement.md) |
| Related Browser Spec | [04-navigation-bar-abt.md](04-navigation-bar-abt.md) |
| Target / Release | `26.11.0` |
| Primary Source | `LINE MINI PF - Close Button UI Improvement on the Consent Screen` (`pageId=4281703616`, `v24`) |
| Jira | `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441(N/A)`, `LWEBLOGIN-870` |
| Release Analysis | `-` |
| Expected Impact | 권한 동의 화면의 닫기 버튼 UI를 조정해 동의 화면 이탈을 줄이고, 변경된 권한 동의 UI의 확산 근거 확보 |
| Keywords | `close button`, `Cancel`, `consent screen`, `subWindow`, `SUBWINDOW_HIDE_CLOSE_BUTTON`, `function.liff.consentscreen_ui_enabled`, `DenyPermission`, `26.11.0` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI App browser `subWindow`에서 권한 동의 화면의 닫기 UI를 Native `X` 중심에서 Login Web Page `Cancel` 흐름으로 이동 |
| 목적 | 권한 동의 Web 콘텐츠가 표시되기 전 Native `X` 버튼으로 즉시 이탈하는 흐름을 줄이고, 유저가 권한 내용을 본 뒤 허용 또는 취소를 선택하게 함 |
| 관련 페이지 / Surface | 권한 요청 화면, 추가 동의 화면, Native `subWindow`, Login Web Page(FE), consent screen |
| 관련 플랫폼 | iOS, iPad, Android, Android secondary, JP |
| 상태 | `RELEASE` / target `26.11.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| UI Change | Consent screen / subWindow | `001` | 우측 상단 Native `X` 버튼을 숨기고 하단 `Cancel` 선택 흐름으로 이동 | `loginv21.button.cancel` |
| Dimmed / A11y / Error | Bottom sheet / error UI | `002` | Dimmed 기존 동작 유지, 접근성 XLT와 에러 케이스 닫기 UI 정렬 | 상세 UI 일부 TBD |
| ESC | Rollout control | `003` | `function.liff.consentscreen_ui_enabled`로 UI 변경 ON/OFF와 sampling 제어 | Native 26.11.0 배포 후 ON |
| Feature Flag | LIFF App unit | `004` | `SUBWINDOW_HIDE_CLOSE_BUTTON`으로 subWindow close button 표시 여부 제어 | default OFF |
| Owner / Release Order | Native / LIFF Server / Login Web Page | `005` | 각 컴포넌트가 준비된 뒤 ESC와 Feature Flag를 마지막에 ON | release order guardrail |
| KPI / Logs | Consent funnel | `006` | `Display` 이후 전환율과 `Subwindow View` 기반 추정 손실을 분리 | `DenyPermission` 수집 |

## 3. Detailed Specs

### Spec 001. Native `X`에서 Login Web Page `Cancel`로 닫기 UI 이동

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | 권한 동의 화면 / Native `subWindow` / Login Web Page(FE) |
| 유저 액션 / 트리거 | 유저가 권한 요청 또는 추가 동의 화면에 진입 |
| 기본 동작 | As-Is는 Web 콘텐츠 호출 완료 전에도 Native 우측 상단 `X`가 먼저 노출되어 즉시 닫기 가능 |
| 정책 | To-Be는 권한 동의 콘텐츠와 함께 Login Web Page(FE)의 하단 `Cancel` 버튼을 노출하고, Native `X` 버튼은 대상 화면에서 숨김 또는 제거 |
| 예외 / 에러 | 하단 `Cancel` 버튼이 준비되기 전에 Native `X`만 숨기면 유저가 화면을 닫기 어려워질 수 있음 |
| XLT / Message | `loginv21.button.cancel` |
| 비고 / History | `26.11.0` release band 기준 Design `2026-06-09~2026-06-12`, Dev `2026-06-15~2026-06-26`, QA `2026-06-29~2026-07-13` |

#### As-Is / To-Be

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 닫기 UI | 우측 상단 Native `X` | Login Web Page(FE) 하단 `Cancel` |
| 노출 타이밍 | Web 콘텐츠 호출 완료 전에도 상시 노출 | Web 콘텐츠 표시와 함께 노출 |
| 유저 행동 | 내용을 보기 전에 닫기 쉬움 | 내용을 확인한 뒤 허용 또는 취소 선택 |
| 구현 영역 | Native | Native + Login Web Page(FE) + LIFF Server |

### Spec 002. Dimmed, 접근성 XLT, 에러 케이스 UI

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Bottom sheet / Dimmed area / error UI |
| 유저 액션 / 트리거 | 유저가 Compact type의 Dimmed 영역을 탭하거나, 권한 동의 화면에서 에러 케이스를 만남 |
| 기본 동작 | Dimmed 영역 탭으로 `subWindow`가 닫히는 기존 동작은 유지 |
| 정책 | 이번 1차 범위는 Native `X` 버튼의 노출 제어와 Login Web Page `Cancel` 버튼 정렬이며, Dimmed 닫기 방지는 제외 |
| 예외 / 에러 | 서버 접속 자체 실패는 Native, 웹 앱 서버 내부 오류는 Login Web Page(FE)가 담당 |
| XLT / Message | 접근성 유저도 동일하게 이해할 수 있도록 `Cancel` 버튼 XLT를 적용 |
| 비고 / History | 에러 케이스 상세 UI는 디자인 가이드와 각 파트 구현 가능 범위를 함께 확인 |

### Spec 003. ESC rollout control

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | ESC / consent screen UI rollout |
| 유저 액션 / 트리거 | 운영자가 UI 변경 적용 범위를 ON/OFF 또는 sampling으로 제어 |
| 기본 동작 | `function.liff.consentscreen_ui_enabled=false`면 기존 UI, `true`면 변경 UI 적용 |
| 정책 | `APP_VERSION >= 26.11.0`, `REGION: JP`, iOS/iPad/Android 조건으로 관리하고, 이슈 발생 시 sampling을 낮춤 |
| 예외 / 에러 | Native가 먼저 배포되고 FE 준비가 끝나지 않은 상태에서 ON하면 close button만 사라질 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | Native에서 FE로 ESC 값을 hash fragment로 전달하는 방식이 논의됐으나, 값 이름과 fallback 동작은 추가 확인 필요 |

### Spec 004. `SUBWINDOW_HIDE_CLOSE_BUTTON` Feature Flag

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LIFF App 단위 `subWindow` close button |
| 유저 액션 / 트리거 | 대상 LIFF App에서 권한 관리 또는 추가 동의 화면이 `subWindow`로 열림 |
| 기본 동작 | Feature Flag default는 `OFF`이며, 준비 완료 전까지 기존 Native `X` 버튼 표시를 유지 |
| 정책 | 일반 `subWindow` 전체가 아니라 권한 관리 화면 / 추가 동의 화면 LIFF App만 대상으로 한다 |
| 예외 / 에러 | LIFF App(FE) 수정은 이번 범위에 포함하지 않고, Login Web Server 수정도 최신 확인 기준 N/A |
| XLT / Message | 없음 |
| 비고 / History | LIFF Server, Native, Login Web Page(FE) 배포 완료 후 ESC와 함께 마지막에 ON |

### Spec 005. Part owner와 release order guardrail

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Native `subWindow` / LIFF Server / Login Web Page(FE) / ESC / Feature Flag |
| 유저 액션 / 트리거 | 컴포넌트별 release와 운영 ON 전환 |
| 기본 동작 | LIFF Server, Native, Login Web Page(FE)가 모두 준비되기 전까지 As-Is 유지 |
| 정책 | Feature Flag와 ESC는 관련 배포가 모두 끝난 뒤 마지막 단계에서 함께 ON |
| 예외 / 에러 | 앱 심사나 배포 과정에서 이슈가 생기면 sampling을 줄이고, 이슈 대응 후 주 단위 확대 배포를 다시 협의 |
| XLT / Message | `loginv21.button.cancel` |
| 비고 / History | 위키 최종본 기준 ESC와 Feature Flag는 Native `26.11.0` 100% 배포 이후 ON 전환 |

#### Owner split

| 파트 | 담당 영역 |
| --- | --- |
| `Native` | `subWindow` 우측 상단 `X` 버튼 표시 / 비표시 제어, 서버 접속 실패 에러 케이스 UI |
| `LIFF Server` | `subWindow` close button 표시 여부를 제어하기 위한 서버 측 수정 |
| `Login Web Page(FE)` | 하단 `Cancel` 버튼, 접근성 XLT, 웹 앱 서버 내부 오류 케이스 UI, `deny` endpoint 호출 |
| `ESC` | 유저 노출 범위와 sampling 제어 |
| `Feature Flag` | 대상 LIFF App의 Native close button 표시 여부 제어 |

### Spec 006. KPI와 로그 해석 기준

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Consent funnel / release effect analysis |
| 유저 액션 / 트리거 | To-Be UI 적용 전후 지표 비교 |
| 기본 동작 | `Display` 이후 권한 동의 전환률과 OA 친구 추가율을 primary로 본다 |
| 정책 | Web 콘텐츠 표시 전 종료 여부는 직접 분석 지표로 두지 않고, `Subwindow View`, `Display`, `Close`, `DenyPermission`을 분리해 해석 |
| 예외 / 에러 | 서버 응답 완료 전 유저가 Close하면 `Close`에는 포함될 수 있지만 `Display`에는 남지 않을 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | `2026-06-23` Slack 기준, `Cancel` 선택 시 `deny` endpoint 호출과 `DenyPermission` 이벤트 수집 예정 |

#### KPI map

| KPI | 정의 / 해석 |
| --- | --- |
| 권한 동의 전환률 | `AllowPermission / Display`, Web 콘텐츠 표시 이후 기준 |
| OA 친구 추가율 | `AllowPermission & Add Friend / Display`, Web 콘텐츠 표시 이후 기준 |
| 닫기 버튼 클릭 지수 | As-Is `Close`와 To-Be `Cancel` 클릭 수 비교 |
| 서버 응답 대기 중 추정 이탈율 | `Subwindow View` 확보 시 `(View - Display) / View`로 보조 해석 |
| 명시적 비동의율 | `DenyPermission / Display` |

## 4. Related Notes

- source project: [close-button-ui-improvement-on-consent-screen.md](/Users/user/mini-pm-docs/팀공통/projects/done/close-button-ui-improvement-on-consent-screen.md)
- category hub: [README.md](README.md)
- consent-specific policy: [../channel_verification_screen/02-close-button-ui-improvement.md](../channel_verification_screen/02-close-button-ui-improvement.md)
- browser navigation baseline: [04-navigation-bar-abt.md](04-navigation-bar-abt.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- related tickets: `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441(N/A)`, `LWEBLOGIN-870`
- release summary: Native `X` 버튼으로 Web 콘텐츠 확인 전 이탈하는 흐름을 줄이기 위해, 권한 동의 화면의 close action을 Login Web Page `Cancel` 흐름으로 이동하고 ESC / Feature Flag로 rollout을 제어한다.

---

## 日本語要約

> 多国籍チームで確認しやすいように追加した要約です。仕様判断では上部の韓国語原文と最新の担当チーム確認を優先してください。

- この release note は、MINI App browser の `subWindow` 上で表示される権限同意画面の close UI 変更をまとめる。
- As-Is では、Web コンテンツ表示前から Native の右上 `X` ボタンが出るため、ユーザーが内容を確認する前に離脱しやすい。
- To-Be では、対象画面の Native `X` を非表示にし、Login Web Page(FE) の下部 `Cancel` ボタンへ close action を移す。
- `SUBWINDOW_HIDE_CLOSE_BUTTON` Feature Flag と `function.liff.consentscreen_ui_enabled` ESC は、LIFF Server / Native / Login Web Page(FE) の準備完了後に最後に ON にする。
- Primary KPI は `Display` 後の同意 CVR と OA 友だち追加率で見る。Web コンテンツ表示前の離脱は直接測れないため、`Subwindow View`, `Display`, `Close`, `DenyPermission` を分けて補助解釈する。

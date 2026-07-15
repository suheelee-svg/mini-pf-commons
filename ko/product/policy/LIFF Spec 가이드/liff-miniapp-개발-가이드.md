---
title: "LIFF MINI App 개발 가이드"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# LINE Mini App / LIFF 개발 가이드

> 작성: 2026-05-07
> 대상: 웹앱을 LINE 미니앱 또는 LIFF 앱으로 배포하고 싶은 PM/개발자

---

## Mini App vs LIFF — 어떤 걸 선택?

| | Mini App 채널 | LINE Login 채널 (LIFF) |
|---|---|---|
| **심사** | 필수 (수 주 소요) | 없음, 즉시 배포 가능 |
| **접근 경로** | MINI Tab, 검색, 최근 앱 등 공식 노출 | URL/QR로만 접근 |
| **사용자** | 불특정 다수 | 링크 아는 사람만 |
| **적합한 경우** | 팀원 외 일반 사용자에게 공개 | 내부 도구, 빠른 프로토타입 |

**추천: LINE Login 채널 기반 LIFF** — 심사 없이 빠르게 만들 수 있고, 내부 도구 용도면 충분.

---

## 전체 개발 프로세스 (LIFF 기준)

```
1. LINE Developers Console에서 Provider 생성 (또는 기존 선택)
        ↓
2. LINE Login 채널 생성 → LIFF 앱 추가 → LIFF ID 발급
        ↓
3. 로컬에서 웹앱 개발 (Vite + React/Vanilla JS 기존 스택 그대로)
        ↓
4. LIFF SDK 추가
           npm install @line/liff
        ↓
5. liff.init() 호출 → LINE 로그인 연동
        ↓
6. LandPress에 배포 (기존 webapp-배포-가이드.md 동일)
        ↓
7. Developers Console에서 LIFF URL을 배포된 URL로 등록
        ↓
8. URL 공유 or QR코드로 LINE 앱 내에서 접근
```

---

## LIFF SDK 최소 연동 코드

```javascript
import liff from '@line/liff';

// 앱 진입 시 초기화
await liff.init({ liffId: 'YOUR_LIFF_ID' });

// 로그인 여부 확인
if (!liff.isLoggedIn()) {
  liff.login();
}

// 사용자 프로필 취득
const profile = await liff.getProfile();
console.log(profile.userId);    // MID
console.log(profile.displayName);
```

---

## 주요 LIFF API

| API | 용도 |
|-----|------|
| `liff.getProfile()` | 사용자 MID, 이름, 프로필 이미지 |
| `liff.sendMessages()` | 채팅방에 메시지 전송 |
| `liff.shareTargetPicker()` | 친구/그룹에 공유 |
| `liff.closeWindow()` | LIFF 창 닫기 |
| `liff.isInClient()` | LINE 앱 내 실행 여부 확인 |

---

## 테스트 방법

- **로컬 개발 중**: `liff.isInClient()` 가 false → 일반 브라우저에서 동작 확인 (프로필 취득 등 LINE 의존 기능은 제한)
- **실제 LINE 환경 테스트**: LIFF URL을 LINE 채팅에서 열거나 QR코드로 접근
- **일부 API 제한**: `scanCodeV2()` 등은 LIFF 브라우저에서만 동작

---

## 사내 배포 흐름

기존 LandPress 배포와 동일. 추가 작업은 Developers Console에서 LIFF URL 등록뿐.

```
코드 완성 (liff.init 포함)
    ↓
git push → LandPress 자동 빌드/배포
    ↓
배포 URL (*.website.line-apps-dev.com) 확인
    ↓
LINE Developers Console > LIFF 앱 > Endpoint URL에 배포 URL 입력
    ↓
LINE 앱에서 LIFF URL로 접근 테스트
```

> LandPress 배포 방법: `가이드/webapp-배포-가이드.md` 참조

---

## 참고 링크

- LINE Developers — LIFF 개요: https://developers.line.biz/en/docs/liff/overview/
- LINE Developers — LIFF 시작하기: https://developers.line.biz/en/docs/liff/getting-started/
- LINE Developers — Mini App 소개: https://developers.line.biz/en/docs/line-mini-app/discover/introduction/
- LIFF SDK npm: https://www.npmjs.com/package/@line/liff

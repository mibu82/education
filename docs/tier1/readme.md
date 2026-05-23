# README.md

<div class="tier-1">🔴 Tier 1 필수</div>

> **역할:** 프로젝트의 첫인상이자 공식 홍보물.
> 방문자가 30초 안에 "이게 뭔지, 써도 되는지, 어떻게 쓰는지"를 판단하게 해야 합니다.

---

## 핵심 원칙

README가 없거나 부실한 프로젝트는 아무리 코드가 훌륭해도 채택되지 않습니다.
연구에 따르면 README가 충실한 프로젝트는 그렇지 않은 프로젝트 대비 **Stars 획득률이 3배 이상** 높습니다.

---

## 필수 포함 항목

| # | 항목 | 작성 기준 |
|---|---|---|
| ☐ | 프로젝트명 + 한 줄 설명 | tagline 수준 — 무엇을 하는 도구인지 즉시 이해 가능해야 함 |
| ☐ | Badge 모음 | CI 상태, 라이선스, 최신 버전, 커버리지 (shields.io) |
| ☐ | 스크린샷 / 데모 GIF | UI 도구라면 필수. CLI라면 터미널 녹화 GIF |
| ☐ | 주요 기능 목록 | bullet 3~5개, 경쟁 도구 대비 차별점 중심 |
| ☐ | Quick Start | 복붙 후 즉시 실행 가능한 최소 예제 |
| ☐ | 설치 방법 | OS별 분기, 의존성 버전 명시 |
| ☐ | 기본 사용법 | 코드 예제 중심, 가장 자주 쓰는 패턴 |
| ☐ | 기여 방법 링크 | CONTRIBUTING.md 링크 명시 |
| ☐ | 라이선스 고지 | 한 줄 + LICENSE 파일 링크 |

---

## 구조 템플릿

```markdown
# [프로젝트명]

> 한 줄 설명 — 무엇을 하는 도구인지 즉시 이해 가능하게

![CI](https://img.shields.io/...) ![License](https://img.shields.io/...) ![Version](https://img.shields.io/...)

## Quick Start

```bash
npm install my-project   # 설치
my-project init          # 초기화
my-project run           # 실행 → http://localhost:3000
```

## Features

- ✅ 기능 A — 차별점 한 줄
- ✅ 기능 B — 차별점 한 줄
- ✅ 기능 C — 차별점 한 줄

## Installation | Usage | API Docs | Contributing | License
```

---

## 실전 레퍼런스

### facebook/react — 가치 제안 명확성

!!! example "💡 배울 점"
    `A JavaScript library for building user interfaces` 한 줄이 즉시 역할을 정의합니다.
    여러 설치 방법(npm, yarn, CDN, create-react-app)을 나란히 제공하며,
    인터랙티브 코드 예제로 방문자가 실행 전에 동작을 이해할 수 있습니다.

    **핵심:** tagline은 `동사 + 목적어` 구조로. 설치 방법은 여러 경로 병렬 제공.

    → [github.com/facebook/react](https://github.com/facebook/react)

### microsoft/vscode — 다중 기여 경로 제공

!!! example "💡 배울 점"
    코드 기여 외에도 버그 리포트, 기능 요청, 문서 기여 등
    '코드를 몰라도 기여할 수 있는 경로'를 명확히 안내합니다.
    질문은 Stack Overflow로, 버그는 이슈 트래커로 분산하는 구조도 README에서 직접 안내.

    **핵심:** 기여 진입 장벽을 낮추려면 '코드 외 기여' 항목을 README 상단에.

    → [github.com/microsoft/vscode](https://github.com/microsoft/vscode)

### vercel/next.js — 원커맨드 온보딩

!!! example "💡 배울 점"
    `npx create-next-app@latest` 단 한 줄의 Quick Start가 README 상단에 배치.
    Vercel 배포 버튼으로 클릭 한 번에 데모 배포가 가능합니다.

    **핵심:** Quick Start는 스크롤 없이 첫 화면에. '지금 바로 해볼 수 있는 것'을 최우선 배치.

    → [github.com/vercel/next.js](https://github.com/vercel/next.js)

---

!!! warning "주의"
    README는 최소 6개월에 한 번 Quick Start를 직접 실행해 검증하세요.
    설치 명령어가 깨진 README는 신뢰를 급격히 떨어뜨립니다.

# CONTRIBUTING.md

<div class="tier-1">🔴 Tier 1 필수</div>

> **역할:** 외부 기여자가 PR을 올리기 전에 읽는 기여 규칙서.
> 없으면 재현 조건 없는 버그 리포트, 테스트 없는 PR이 쏟아지고 메인테이너가 소진됩니다.

---

## 필수 포함 항목

| 섹션 | 포함 내용 |
|---|---|
| 기여 전 체크사항 | CLA 서명 여부, 이슈 선등록 원칙 |
| 개발 환경 세팅 | 로컬 빌드 절차, 필요 도구 목록, 버전 요구사항 |
| 브랜치 네이밍 규칙 | `feat/`, `fix/`, `docs/`, `release/` 등 prefix 규칙 |
| 커밋 메시지 컨벤션 | Conventional Commits 준수 |
| PR 작성 가이드 | 체크리스트, 스크린샷 첨부 기준 |
| 코드 리뷰 프로세스 | 리뷰어 배정 방식, 최소 Approve 수, 머지 기준 |
| 테스트 작성 기준 | 최소 커버리지 기준, 테스트 실행 명령어 |
| 문서 기여 방법 | 문서 전용 PR 가이드 |

---

## 커밋 메시지 컨벤션 (Conventional Commits)

```bash
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서만 변경
refactor: 기능 변경 없는 코드 구조 개선
test: 테스트 추가 또는 수정
chore: 빌드, CI 설정 변경

# Breaking Change
feat!: 기존 API 제거 및 대체 API 도입

# 또는 footer에
BREAKING CHANGE: getUser() returns userId instead of id
```

!!! tip "자동화 연동"
    이 컨벤션을 따르면 `semantic-release`, `release-please` 등 도구로
    CHANGELOG가 자동 생성됩니다.

---

## 실전 레퍼런스

### microsoft/vscode — 채널 분리 전략

!!! example "💡 배울 점"
    CONTRIBUTING.md 첫 문단에서 **'코드 외 기여 방법'**을 먼저 안내합니다.

    - 질문 → Stack Overflow (`visual-studio-code` 태그)
    - 버그 → 이슈 트래커
    - 기능 요청 → 별도 채널

    메인테이너 부하를 구조적으로 줄이는 채널 분리가 핵심입니다.

    **핵심:** CONTRIBUTING.md는 '기여 방지 문서'가 아님 — 좋은 기여로 가는 명확한 경로 제시.

    → [github.com/microsoft/vscode/CONTRIBUTING.md](https://github.com/microsoft/vscode/blob/main/CONTRIBUTING.md)

### kubernetes/kubernetes — 대형 프로젝트 온보딩 체계

!!! example "💡 배울 점"
    CLA 서명 → SIG 선택 → `good first issue` 선택 → PR → 리뷰 순서가 명시됩니다.
    각 단계마다 FAQ와 문서 링크, 커뮤니티 미팅, Slack 채널 안내로 실시간 소통 경로 연결.

    **핵심:** 프로젝트가 클수록 CONTRIBUTING.md는 '문서'가 아니라 '온보딩 시스템'이 됩니다.

    → [github.com/kubernetes/kubernetes/CONTRIBUTING.md](https://github.com/kubernetes/kubernetes/blob/master/CONTRIBUTING.md)

# 레퍼런스 프로젝트 종합 비교

이 가이드에서 분석한 실제 오픈소스 프로젝트들의 Tier 1 문서 운영 현황입니다.

---

## 프로젝트별 문서 현황

| 프로젝트 | README | LICENSE | CONTRIBUTING | CODE_OF_CONDUCT | SECURITY |
|---|---|---|---|---|---|
| [facebook/react](https://github.com/facebook/react) | ⭐⭐⭐ | MIT | ⭐⭐⭐ | Covenant | GitHub Advisory |
| [microsoft/vscode](https://github.com/microsoft/vscode) | ⭐⭐⭐ | MIT | ⭐⭐⭐ | Covenant | GitHub Advisory |
| [vercel/next.js](https://github.com/vercel/next.js) | ⭐⭐⭐ | MIT | ⭐⭐ | Covenant | GitHub Advisory |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | ⭐⭐ | Apache 2.0 | ⭐⭐⭐ | Covenant | 전용 팀 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐⭐⭐ | Apache 2.0 | ⭐⭐ | Covenant | Google 팀 |
| [curl/curl](https://github.com/curl/curl) | ⭐⭐ | MIT-like | ⭐⭐ | 자체 CoC | ⭐⭐⭐ HackerOne |
| [golang/go](https://github.com/golang/go) | ⭐⭐ | BSD 3 | ⭐⭐ | 자체 CoC | ⭐⭐⭐ 전용 DB |
| [django/django](https://github.com/django/django) | ⭐⭐ | BSD 3 | ⭐⭐ | ⭐⭐⭐ DSF 위원회 | 전용 팀 |

> ⭐⭐⭐ 업계 최고 수준 / ⭐⭐ 표준 이상 / Covenant = Contributor Covenant 채택

---

## 공통 패턴에서 배우는 핵심 원칙

!!! success "README"
    '빠른 실행 가능성'이 핵심 — Quick Start가 첫 화면에 보여야 합니다.

!!! success "LICENSE"
    선택 후 절대 수정하지 말 것 — SPDX 표준 텍스트 그대로 사용합니다.

!!! success "CONTRIBUTING"
    '기여 방지 문서'가 아님 — 좋은 기여로 가는 명확한 경로를 제시합니다.

!!! success "CODE_OF_CONDUCT"
    Contributor Covenant를 재발명할 필요 없음 — 이메일만 교체합니다.

!!! success "SECURITY"
    신고 채널이 실제로 작동하는지가 핵심 — 비공개 플랫폼 활용을 권장합니다.

---

## 참고 링크 모음

| 목적 | 링크 |
|---|---|
| 라이선스 선택 | [choosealicense.com](https://choosealicense.com) |
| CoC 템플릿 | [contributor-covenant.org](https://www.contributor-covenant.org) |
| 우수 README 큐레이션 | [github.com/matiassingers/awesome-readme](https://github.com/matiassingers/awesome-readme) |
| GitHub 오픈소스 가이드 | [opensource.guide](https://opensource.guide/starting-a-project/) |
| CHANGELOG 형식 | [keepachangelog.com](https://keepachangelog.com) |
| 커밋 컨벤션 | [conventionalcommits.org](https://www.conventionalcommits.org) |
| 보안 어드바이저리 | [github.com/security/advisories](https://github.com/security/advisories) |
| OpenSSF Scorecard | [securityscorecards.dev](https://securityscorecards.dev) |

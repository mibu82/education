# 오픈소스 프로젝트 필수 문서 가이드

> **오픈소스 프로젝트 오너와 메인테이너를 위한 문서 작성 파이프라인**
> 어떤 문서를, 언제, 어떻게 만들어야 하는지 — 실전 예시와 함께.

---

## 왜 이 가이드가 필요한가

저장소를 `public`으로 전환하는 순간 전 세계 누구나 해당 코드를 볼 수 있습니다.
그러나 **문서가 없는 오픈소스는 존재하지 않는 것과 같습니다.**

필수 문서가 미비하면 아래 문제가 즉시 발생합니다.

| 없는 문서 | 발생하는 문제 |
|---|---|
| `README.md` | 방문자가 30초 안에 이탈 |
| `LICENSE` | 법적으로 아무도 사용 불가 |
| `CONTRIBUTING.md` | 품질 낮은 PR이 쏟아져 메인테이너 소진 |
| `CODE_OF_CONDUCT.md` | 분쟁 시 대응 근거 없음 |
| `SECURITY.md` | 취약점이 공개 이슈로 올라와 0-day 상황 |

---

## 3단계 우선순위 체계

<div class="tier-1">🔴 Tier 1 — 저장소 공개 전 필수 (5종)</div>

README · LICENSE · CONTRIBUTING · CODE_OF_CONDUCT · SECURITY

<div class="tier-2">🟡 Tier 2 — 공개 후 1~2주 내 (5종)</div>

CHANGELOG · Issue 템플릿 · PR 템플릿 · GOVERNANCE · SUPPORT

<div class="tier-3">🟢 Tier 3 — 커뮤니티 성장 후 추가 (7종)</div>

ROADMAP · ARCHITECTURE · MAINTAINERS · ADOPTERS · RFC/ · RELEASE · CODEOWNERS

---

## 빠른 시작

=== "처음 공개하는 경우"

    1. [Tier 1 개요](tier1/overview.md)를 읽고 5개 문서 순서대로 작성
    2. 저장소 공개
    3. [체크리스트](appendix/checklist.md)로 최종 점검

=== "이미 공개된 저장소"

    1. [체크리스트](appendix/checklist.md)로 현재 상태 점검
    2. 빠진 Tier 1 문서부터 순서대로 보완
    3. Tier 2 문서 추가

=== "레퍼런스만 보고 싶은 경우"

    - [실전 레퍼런스 비교](appendix/references.md)로 이동

---

## 레퍼런스 프로젝트

이 가이드에서 분석한 실제 오픈소스 프로젝트:

| 프로젝트 | Stars | 주요 배울 점 |
|---|---|---|
| [facebook/react](https://github.com/facebook/react) | 230k+ | README 가치 제안 명확성 |
| [microsoft/vscode](https://github.com/microsoft/vscode) | 182k+ | CONTRIBUTING 채널 분리 |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 115k+ | 대형 프로젝트 온보딩 체계 |
| [curl/curl](https://github.com/curl/curl) | 37k+ | SECURITY 비공개 제보 채널 |
| [django/django](https://github.com/django/django) | 82k+ | CODE_OF_CONDUCT 집행 절차 |

---

!!! info "이 가이드에 대해"
    SW Developer Experience(DX) 팀이 오픈소스 프로젝트 운영 모범 사례를 기반으로 작성했습니다.
    개선 제안은 이슈 또는 PR로 기여해 주세요.

# SECURITY.md

<div class="tier-1">🔴 Tier 1 필수</div>

> **역할:** 취약점 발견자가 공개 이슈가 아닌 비공개 채널로 제보하도록 유도합니다.
> 없으면 CVE가 공개 이슈로 올라와 패치 전에 전 세계에 노출되는 **0-day 상황**이 됩니다.

---

## 필수 포함 항목

| 항목 | 작성 지침 |
|---|---|
| 지원 버전 목록 | 현재 보안 패치를 제공하는 버전 명시 (v1.x EOL 등) |
| 취약점 제보 방법 | 전용 이메일 또는 GitHub Private Security Advisory URL |
| 응답 SLA | "48시간 내 초기 응답, 7일 내 심각도 분류" 등 구체적 기준 |
| 공개(Disclosure) 정책 | 패치 배포 후 N일 후 CVE 공개 (일반적으로 90일 이내) |
| 제보자 크레딧 정책 | CHANGELOG 표기, Hall of Fame 등 인정 방식 |

---

## SECURITY.md 템플릿

```markdown
# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 2.x     | ✅ Yes     |
| 1.x     | ❌ No (EOL)|

## Reporting a Vulnerability

**Do NOT open a public issue.**

Report via one of the following:
- GitHub Private Security Advisory: [Report here](링크)
- Email: security@your-project.org

We will respond within 48 hours and aim to release
a patch within 90 days of confirmed vulnerability.

## Disclosure Policy

We follow coordinated disclosure. CVE will be published
after a patch is released, typically within 90 days.
```

---

## 실전 레퍼런스

### curl/curl — 오픈소스 보안 관리의 표준

!!! example "💡 배울 점"
    HackerOne 전용 버그바운티 프로그램을 운영하며,
    취약점 제보부터 CVE 발행까지의 전체 프로세스가 `SECURITY-PROCESS.md`에 상세히 문서화됩니다.

    - HackerOne 플랫폼 비공개 제보 → [hackerone.com/curl](https://hackerone.com/curl)
    - OpenSSF Best Practices **Gold 등급** 획득으로 보안 신뢰도 공식 인증
    - 지원 버전 목록과 EOL 버전 명시

    **핵심:** 제보 채널은 이메일보다 HackerOne / GitHub Private Advisory 같은
    전용 플랫폼이 추적·관리에 유리합니다.

    → [github.com/curl/curl/SECURITY.md](https://github.com/curl/curl/blob/master/SECURITY.md)

### golang/go — 언어 레벨 보안 관리

!!! example "💡 배울 점"
    Go 언어 팀은 취약점 관리를 위한 별도 인프라(Go Vulnerability Database, govulncheck)를 구축했습니다.
    제보된 취약점이 자동으로 CVE 데이터베이스와 연동됩니다.

    - `security@golang.org` 전용 이메일 + GitHub Security Advisory 병행
    - 취약점 공개 전 사전 통보(pre-announcement) 메일링 리스트 운영

    **핵심:** 보안 담당자 이메일과 GitHub Private Advisory를 병행 운영하면
    제보자가 선택 가능해져 접근성이 높아집니다.

    → [go.dev/security/policy](https://go.dev/security/policy)

---

!!! danger "반드시 확인"
    SECURITY.md에 작성한 이메일 주소는 **실제로 수신 가능한 팀 이메일**이어야 합니다.
    개인 이메일을 적으면 메인테이너 이탈 시 보안 신고가 공백 상태가 됩니다.

# Tier 1 — 공개 전 필수 문서

<div class="tier-1">🔴 저장소를 public으로 전환하기 전, 반드시 완성해야 하는 5개 문서</div>

---

## 왜 공개 전에 준비해야 하나

GitHub에서 저장소를 `public`으로 전환하는 순간, 구글 인덱싱이 시작됩니다.
첫 방문자가 들어왔을 때 이 5개 문서가 없으면 **다시 돌아오지 않습니다.**

---

## 5개 문서 한눈에 보기

| 문서 | 핵심 역할 | 없으면 생기는 문제 |
|---|---|---|
| [README.md](readme.md) | 첫인상 + 사용법 허브 | 방문자가 30초 안에 이탈 |
| [LICENSE](license.md) | 법적 사용 조건 명시 | 아무도 법적으로 사용 불가 |
| [CONTRIBUTING.md](contributing.md) | 기여 규칙 명문화 | 품질 낮은 PR 폭주 |
| [CODE_OF_CONDUCT.md](code-of-conduct.md) | 커뮤니티 행동 기준 | 분쟁 시 대응 근거 없음 |
| [SECURITY.md](security.md) | 취약점 비공개 제보 채널 | CVE가 공개 이슈로 노출 |

---

## 작성 권장 순서

```
LICENSE  →  README.md  →  CONTRIBUTING.md  →  CODE_OF_CONDUCT.md  →  SECURITY.md
```

!!! tip "순서의 이유"
    LICENSE를 먼저 결정해야 README와 CONTRIBUTING에서 올바른 라이선스를 참조할 수 있습니다.
    법무 검토가 필요한 경우 LICENSE부터 승인을 받은 뒤 나머지를 작성하세요.

---

## Tier 1 완료 체크리스트

- [ ] `LICENSE` 파일이 루트에 존재하고 SPDX 표준 텍스트 그대로 사용
- [ ] `README.md` Quick Start를 직접 실행해서 동작 확인
- [ ] `CONTRIBUTING.md` 브랜치 규칙, 커밋 컨벤션, PR 기준 포함
- [ ] `CODE_OF_CONDUCT.md` 신고 이메일이 실제 수신 가능한 주소
- [ ] `SECURITY.md` GitHub Private Advisory 또는 전용 이메일 설정

모두 완료했다면 → [Tier 2 문서](../tier2/overview.md)로 진행하세요.

# LICENSE

<div class="tier-1">🔴 Tier 1 필수</div>

> **역할:** 이 파일이 없으면 저작권법 기본값이 적용되어
> 타인이 코드를 복사·수정·배포하는 것이 법적으로 불가능합니다.

---

## 라이선스 선택 가이드

| 라이선스 | 유형 | 핵심 조건 | 적합한 상황 |
|---|---|---|---|
| **MIT** | Permissive | 저작권 고지만 유지, 상업적 이용 무제한 | 최대 확산, 제한 최소화 |
| **Apache 2.0** | Permissive | 저작권 고지 + 특허 명시적 허여 | 기업 친화, 특허 분쟁 보호 필요 |
| **GPL v3** | Copyleft | 파생물도 반드시 GPL 적용 | 파생물을 오픈소스로 유지하고 싶을 때 |
| **LGPL v3** | 약한 Copyleft | 라이브러리 링크 사용은 허용 | 라이브러리 프로젝트 |
| **AGPL v3** | 강한 Copyleft | 네트워크 서비스 사용도 GPL 적용 | SaaS 무임승차 방지 |

---

## 필수 기재 사항

```
Copyright (c) 2026 LG Electronics, Inc.
```

- SPDX 표준 텍스트 그대로 사용 (임의 수정 금지)
- 의존 라이브러리 라이선스 충돌 여부 사전 검토

---

## 실전 레퍼런스

### tensorflow/tensorflow — Apache 2.0의 교과서

!!! example "💡 배울 점"
    Google이 Apache 2.0을 선택한 이유는 **특허 허여 조항** 때문입니다.
    기업 사용자가 특허 소송 걱정 없이 사용할 수 있게 보장하면서도,
    파생물을 오픈소스로 강제하지 않아 기업 채택률이 높습니다.

    **핵심:** 기업 사용자가 주요 타겟이라면 Apache 2.0이 MIT보다 법적 명확성에서 유리.

    → [github.com/tensorflow/tensorflow](https://github.com/tensorflow/tensorflow/blob/master/LICENSE)

### linux/kernel — GPL v2의 강제력

!!! example "💡 배울 점"
    커널을 수정해 배포하는 제조사는 반드시 수정된 소스를 공개해야 합니다.
    이 Copyleft 조항이 Linux 생태계의 공개 원칙을 30년간 유지시킨 법적 기반입니다.

    **핵심:** 파생물의 폐쇄형 전환을 막으려면 GPL. 최대 확산을 원하면 MIT/Apache.

    → [github.com/torvalds/linux](https://github.com/torvalds/linux)

---

!!! warning "LG 내부 정책"
    법무팀 사전 검토가 필요합니다.
    기존 제품 코드 포함 여부, 3rd party 라이브러리 라이선스 충돌 여부를 반드시 확인하세요.

[:material-scale-balance: choosealicense.com 바로가기](https://choosealicense.com){ .md-button }

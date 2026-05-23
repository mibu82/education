# CHANGELOG.md

<div class="tier-2">🟡 Tier 2</div>

> 버전별 변경 이력. 사용자가 업그레이드 전 Breaking Change 여부를 확인하는 데 사용합니다.

## Keep a Changelog 형식

```markdown
## [Unreleased]

## [1.2.0] - 2026-05-23
### Added
- 새로운 OAuth 2.0 인증 방식 지원

### Changed
- API 응답 형식을 camelCase로 통일

### Fixed
- 토큰 만료 시 무한 루프 버그 수정 (#123)

### BREAKING CHANGES
- `getUser()` 반환값 구조 변경: id → userId
```

## 변경 카테고리

| 카테고리 | 내용 |
|---|---|
| `Added` | 새로운 기능 추가 |
| `Changed` | 기존 기능의 동작 변경 |
| `Deprecated` | 향후 제거 예정 기능 |
| `Removed` | 이번 버전에서 제거된 기능 |
| `Fixed` | 버그 수정 |
| `Security` | 취약점 패치 |
| `BREAKING CHANGES` | 하위 호환성이 깨지는 변경 **(별도 섹션 강조 필수)** |

[:material-web: keepachangelog.com](https://keepachangelog.com){ .md-button }

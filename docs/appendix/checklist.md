# 전체 체크리스트

저장소를 공개하기 전, 각 단계별로 완료 여부를 점검하세요.

---

## ✅ 저장소 공개 전 (Tier 1)

### README.md
- [ ] 프로젝트명 + 한 줄 tagline 작성
- [ ] Badge 모음 추가 (CI, 라이선스, 버전)
- [ ] Quick Start를 직접 실행해서 동작 확인
- [ ] 설치 방법 OS별 분기 포함
- [ ] CONTRIBUTING.md 링크 포함

### LICENSE
- [ ] 라이선스 결정 후 법무팀 검토 완료
- [ ] SPDX 표준 텍스트 그대로 사용 (수정 없음)
- [ ] `Copyright (c) 2026 LG Electronics, Inc.` 표기
- [ ] 의존 라이브러리 라이선스 충돌 여부 확인

### CONTRIBUTING.md
- [ ] 개발 환경 세팅 절차 포함
- [ ] 브랜치 네이밍 규칙 명시
- [ ] 커밋 메시지 컨벤션 명시 (Conventional Commits 권장)
- [ ] PR 작성 기준 및 리뷰 프로세스 포함
- [ ] 테스트 작성 기준 포함

### CODE_OF_CONDUCT.md
- [ ] Contributor Covenant v2.1 채택
- [ ] 신고 이메일을 실제 수신 가능한 팀 이메일로 교체
- [ ] 처리 절차 4단계 명시

### SECURITY.md
- [ ] 지원 버전 목록 작성
- [ ] GitHub Private Security Advisory 설정 완료
- [ ] 응답 SLA 명시 (48시간 이내 권장)
- [ ] 공개(Disclosure) 정책 명시

---

## ✅ 공개 후 2주 내 (Tier 2)

- [ ] CHANGELOG.md — Keep a Changelog 형식, 첫 버전부터 작성
- [ ] Issue 템플릿 3종 생성 (bug_report, feature_request, question)
- [ ] PR 템플릿 생성 (변경 유형 체크박스, 테스트 여부 포함)
- [ ] GOVERNANCE.md — 역할 정의, 의사결정 프로세스
- [ ] SUPPORT.md — 채널별 용도 구분

---

## ✅ 자동화 설정 확인

- [ ] Dependabot 또는 Renovate 설정 완료
- [ ] CI (빌드 + 테스트) GitHub Actions 워크플로우 동작 확인
- [ ] Branch protection rule — main 브랜치 직접 푸시 차단
- [ ] Semantic Release 또는 release-please 연동
- [ ] Secret scanning 활성화

---

## ✅ 커뮤니티 성장 후 (Tier 3)

- [ ] ROADMAP.md — 분기별 목표 및 장기 방향성
- [ ] ARCHITECTURE.md — 컴포넌트 구조도, 설계 결정 이유
- [ ] MAINTAINERS.md — 메인테이너 목록 및 담당 모듈
- [ ] CODEOWNERS — 파일/디렉토리별 자동 리뷰어 배정
- [ ] RFC/ 디렉토리 — Breaking Change 제안 아카이브

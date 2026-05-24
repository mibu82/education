# CLAUDE.md

## 프로젝트 개요

**Hooniee's Learning House** — 개인 학습 노트, 대학생 대상 자료, 사내 강의 자료를 한곳에 모은 MkDocs Material 기반 교육 사이트.

- **라이브 사이트**: https://mibu82.github.io/education/
- **저장소**: https://github.com/mibu82/education
- **프레임워크**: MkDocs Material
- **배포**: `main` 브랜치 push 시 GitHub Actions가 자동으로 `gh-pages` 브랜치에 배포

---

## 대상 독자

| 섹션 | 대상 |
|------|------|
| 개인 학습 노트 | 본인 공부 기록 |
| 대학생 자료 | 개발을 배우는 대학생 |
| 사내 강의 | LGE 사내 강의 수강생 |
| 오픈소스 문서 가이드 | 오픈소스 프로젝트 오너/메인테이너 |

---

## 로컬 개발 환경

```bash
# 저장소 클론
git clone https://github.com/mibu82/education.git
cd education

# 의존성 설치
pip install -r requirements.txt

# 로컬 미리보기 (http://localhost:8000)
mkdocs serve

# 빌드만 할 경우
mkdocs build
```

---

## 배포 방식

`main` 브랜치에 push하면 `.github/workflows/deploy.yml`이 자동 실행됩니다.

```bash
git add .
git commit -m "docs: 변경 내용 설명"
git push origin main
```

수동 배포가 필요한 경우:
```bash
mkdocs gh-deploy --force --clean
```

---

## 디렉토리 구조

```
education/
├── docs/
│   ├── index.md              # 홈 페이지
│   ├── notes/                # 개인 학습 노트
│   │   └── index.md
│   ├── university/           # 대학생 자료
│   │   └── index.md
│   ├── training/             # 사내 강의 자료
│   │   └── index.md
│   ├── tier1/                # 오픈소스 문서 가이드 Tier 1
│   ├── tier2/                # 오픈소스 문서 가이드 Tier 2
│   ├── tier3/                # 오픈소스 문서 가이드 Tier 3
│   ├── appendix/             # 레퍼런스 비교, 체크리스트
│   └── stylesheets/
│       └── extra.css
├── .github/
│   └── workflows/
│       └── deploy.yml        # GitHub Actions 배포 워크플로우
├── mkdocs.yml                # MkDocs 설정 파일
├── requirements.txt          # Python 의존성
└── CLAUDE.md                 # 이 파일
```

---

## 콘텐츠 작성 규칙

- 모든 문서는 한국어로 작성
- 파일명은 영어 소문자와 하이픈 사용 (예: `getting-started.md`)
- 새 섹션 추가 시 `mkdocs.yml`의 `nav`에 항목 추가 필수
- 이미지는 `docs/assets/` 하위에 섹션별로 분류
- 커밋 메시지 prefix: `docs:` (내용 추가/수정), `fix:` (오류 수정), `chore:` (설정 변경)

---

## 새 섹션 추가 방법

1. `docs/<섹션명>/` 디렉토리 생성
2. `docs/<섹션명>/index.md` 작성
3. `mkdocs.yml`의 `nav`에 항목 추가
4. `git push`로 자동 배포

---

## 의존성

| 패키지 | 용도 |
|--------|------|
| `mkdocs-material>=9.5` | Material 테마 |
| `mkdocs-glightbox` | 이미지 라이트박스 |

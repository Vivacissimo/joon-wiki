---
title: Integration - resume
description: 실제 정적 이력서 프로젝트에 Claude Code 적용
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Integration - resume

## 1. 대상 프로젝트

[resume 저장소](https://github.com/Vivacissimo/resume) 기준. HTML/CSS/Vanilla JS로 웹 이력서 및 상세 포트폴리오를 제공하고 Playwright + pdf-lib로 제출용 PDF를 생성한다. GitHub Actions 및 Cloudflare Workers Builds를 사용한다. 아래는 이전에 확인한 구조를 바탕으로 한 설정 예시이며 실제 로컬 설정은 다를 수 있다.

<br>

## 2. 추천 구조

```text
resume/
├── CLAUDE.md
├── .claude/
│   ├── rules/
│   │   ├── design.md
│   │   ├── frontend.md
│   │   ├── pdf.md
│   │   └── writing.md
│   └── skills/               # 필요한 경우만
│       └── pdf-build/SKILL.md
├── index.html
├── styles.css
├── project-detail.css
├── script.js
├── projects/
├── apply/portfolio.html
├── scripts/build-pdf.mjs
├── pdf/submission.pdf
├── package.json
├── wrangler.jsonc
└── .assetsignore
```

전역 Plugin은 frontend-design, humanizer 및 humanizer-ko를 재사용한다. 프로젝트에서 같은 Skill을 새로 정의할 필요는 없다.

<br>

## 3. CLAUDE.md

```markdown
# Project: resume.junu.dev

- DevOps / Cloud Engineer 이력서 및 포트폴리오
- HTML/CSS/Vanilla JS 정적 구조 유지
- Node.js는 PDF 생성에 사용
- UI 변경 시 frontend-design 활용
- 한국어 콘텐츠는 humanizer-ko, 영문은 humanizer 활용
- 기존 경력, 기술명, 수치, 성과 임의 변경 금지
- 웹 디자인 변경 시 PDF 출력 영향 확인
- 승인 없는 Git Push 및 배포 금지
- 모든 작업 보고는 한국어 존댓말

## Commands
- python3 -m http.server 8000
- npm ci
- npm run pdf
```

<br>

## 4. .claude/rules/design.md

```markdown
# Design Rules

- 전문적이고 간결한 문서형 디자인
- 채용 담당자와 기술 면접관의 가독성 우선
- Pretendard 폰트 유지
- Background: #FFFFFF
- Text: #1F2937
- Heading: #111827
- Accent: #3C78D8
- Surface: #F8FAFC
- Border: #E5E7EB
- Resume max-width: 980px
- Project detail max-width: 1080px
- 모바일 반응형 및 기존 Section Indicator 유지
- 과도한 그라데이션, 그림자, 애니메이션 지양
- 색상 변경은 명시 요청이 있을 때만 수행
```

<br>

## 5. .claude/rules/frontend.md

```markdown
# Frontend Rules

- Semantic HTML과 접근성 고려
- 기존 CSS Variables 재사용
- styles.css와 project-detail.css 역할 분리
- Vanilla JS 유지, 불필요한 라이브러리 금지
- 기존 링크 및 Section Indicator 동작 유지
- Desktop / Mobile / Print 화면 검증
```

<br>

## 6. .claude/rules/pdf.md

```markdown
# PDF Rules

- npm run pdf 실행 및 결과 검증
- 기존 A4 이력서 1페이지 목표 유지
- 프로젝트 페이지 잘림, 빈 페이지, 이미지 및 폰트 확인
- data-submission 및 print CSS 유지
- 제출용 프로젝트 순서와 링크 검증
- 출력 PDF에서 사실과 내용 누락 여부 확인
```

<br>

## 7. .claude/rules/writing.md

```markdown
# Writing Rules

- 한국어: humanizer-ko, 영어: humanizer
- 전문적이고 담백한 엔지니어 문체
- Problem / Action / Result 구조 유지
- 기술 선택 이유와 실제 행동을 명확히 설명
- 단순히 ~를 넘어, 이를 통해, 유기적으로 등 불필요한 표현 지양
- 개인 역할과 팀 성과를 구분
- 사실, 경력, 기술명, 수치, 기간 변경 금지
- 기존 HTML 구조 및 CSS Class 유지
- 의미 있는 개선이 없으면 원문 유지
- 변경 전후와 수정 이유를 한국어로 보고
```

<br>

## 8. 배포 제외

저장소 루트를 정적 자산으로 배포하므로 `.assetsignore`에 추가한다.

```gitignore
.claude/
CLAUDE.md
CLAUDE.local.md
```

`.gitignore`에는 개인 설정과 민감 파일을 제외한다. 공개 GitHub 저장소에 커밋한 규칙은 공개되므로 비밀값은 기록하지 않는다. `.assetsignore`는 웹 배포 제외이며 Git 공개 여부를 제어하지 않는다.

<br>

## 9. 실제 실행

```bash
cd /path/to/resume
claude
```

```text
/frontend-design:frontend-design 프로젝트 상세 페이지의 UI 개선안을 작성해줘. 기존 디자인 규칙 및 PDF 출력 호환성을 검토하고 아직 파일을 수정하지 마.
```

```text
/humanizer-ko:humanizer-ko index.html, projects/*.html, apply/portfolio.html의 한국어 문장을 검토해줘. 사실과 구조를 유지하고 변경 전후를 한국어로 보고해줘.
```

계획 검토 → 구현 → 브라우저 확인 → PDF 생성 및 시각 검증 → Git Diff → 승인 후 배포 순으로 진행한다.

<br>

## 10. 로컬 서버와 PDF

```bash
python3 -m http.server 8000
# 브라우저: http://localhost:8000
```

별도 터미널에서 PDF를 생성한다.

```bash
npm ci
npx playwright install chromium
npm run pdf
```

기존 package.json에 dev 명령이 없다면 scripts에 `"dev": "python3 -m http.server 8000"`를 추가하고 기존 pdf 스크립트를 유지하면 `npm run dev`로 실행 가능하다.

<br>

## 11. 커스텀 Skill 예시

`.claude/skills/pdf-build/SKILL.md`:

```markdown
---
name: pdf-build
description: resume 프로젝트의 제출 PDF를 생성하고 출력 상태를 검증
disable-model-invocation: true
---

1. package.json의 pdf 명령 및 의존성을 확인한다.
2. npm run pdf를 실행한다.
3. 생성 파일, 페이지 수, 텍스트 잘림, 링크와 이미지를 검증한다.
4. 검증하지 못한 항목은 명시한다.
5. Git Diff와 작업 결과를 한국어로 보고한다.
6. 승인 없이 Push하지 않는다.
```

`/pdf-build`로 실행한다. 이 스킬은 예시이며 resume 저장소 자체를 수정한 것은 아니다.

참고: [README](https://github.com/Vivacissimo/resume/blob/main/README.md) · [CSS](https://github.com/Vivacissimo/resume/blob/main/styles.css) · [package.json](https://github.com/Vivacissimo/resume/blob/main/package.json)

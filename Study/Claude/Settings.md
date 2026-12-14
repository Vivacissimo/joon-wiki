---
title: Settings
description: Claude Code 공통 규칙 프로젝트 지침 및 한국어 설정
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Settings

## 1. 파일별 역할

| 파일 | 목적 |
|---|---|
| `~/.claude/settings.json` | 개인 전역 동작 설정 |
| `~/.claude/CLAUDE.md` | 개인 공통 지침 |
| `CLAUDE.md` | 프로젝트 구조·규칙·명령 |
| `.claude/rules/*.md` | 디자인·코드·문체 등 세부 지침 |
| `.claude/settings.json` | 팀 공유 설정 |
| `.claude/settings.local.json` | 개인 프로젝트 예외 |

Rules는 기본적으로 프로젝트 지침이며 필요할 경우 YAML frontmatter의 `paths`로 특정 파일 패턴에 한정할 수 있다. 지침은 강제 보안 경계가 아니다.

<br>

## 2. 전역 응답 언어

`~/.claude/settings.json`에 아래 키를 기존 설정과 병합한다.

```json
{
  "language": "korean"
}
```

`~/.claude/CLAUDE.md` 예시:

```markdown
# Language Rules

- 사용자 응답, 작업 계획, 수정 결과는 한국어 존댓말로 작성한다.
- 스킬 원문이 영어여도 사용자 보고는 한국어로 한다.
- 기술 명칭, 코드, 명령어는 필요한 경우 원문을 유지한다.
- 콘텐츠 언어는 프로젝트와 요청에 맞춘다.
```

응답 언어와 웹사이트 콘텐츠 언어는 별개의 요구사항이다.

<br>

## 3. 프로젝트별 지침

프로젝트 목적과 주요 명령어는 CLAUDE.md에, 상세 규칙은 `.claude/rules/design.md`, `frontend.md`, `writing.md` 등으로 분리한다. 모든 프로젝트에서 사용하는 규칙만 전역에 둔다.

<br>

## 4. 권한 및 검증

`/memory`에서 지침을, `/config` 및 `/status`에서 설정을 확인한다. JSON 문법 오류는 `/doctor`로 진단한다. 승인 지침과 실제 permissions 설정은 별개이다. 민감 파일 읽기, 배포, Git Push 등의 통제에는 permissions 또는 Hooks를 검토한다. 조직 관리 정책은 사용자 설정보다 우선한다.

참고: [Settings](https://code.claude.com/docs/en/settings) · [Settings reference](https://code.claude.com/docs/en/settings-reference) · [Memory and Rules](https://code.claude.com/docs/en/memory)

---
title: Frontend Design
description: 공식 frontend-design 스킬 설치 및 프로젝트별 적용
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Frontend Design

## 1. 개요

Anthropic의 UI 설계 및 구현 지침을 활용하는 Skill이다. 기존 디자인을 유지할지 전면 개편할지는 프로젝트 Rules와 사용자의 요청에 따라 결정한다. 설치 자체로 사이트가 수정되거나 품질이 보장되지는 않는다.

<br>

## 2. 설치

일반 터미널 (User scope 권장):

```bash
claude plugin install frontend-design@claude-plugins-official --scope user
```

또는 Claude Code 내부:

```text
/plugin install frontend-design@claude-plugins-official
```

특정 저장소에 팀 공유가 필요하면 저장소 루트에서 `--scope project`로 설치한다. 이미 설치되어 있다면 중복 설치하지 않는다.

<br>

## 3. 독립 스킬 대안

Plugin 대신 공식 원본을 독립 스킬로 관리할 수도 있다.

```bash
mkdir -p ~/.claude/skills/frontend-design
curl -fL https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md -o ~/.claude/skills/frontend-design/SKILL.md
```

프로젝트 한정은 저장 경로를 `.claude/skills/frontend-design/SKILL.md`로 변경한다. 원본 링크 및 필요한 지원 파일을 확인하고 직접 업데이트한다.

<br>

## 4. 사용 방법

Plugin 직접 호출:

```text
/frontend-design:frontend-design 기존 디자인을 유지하면서 모바일 UI를 개선해줘.
```

독립 스킬이면 `/frontend-design`을 사용한다. 실제 명령은 `/` 자동완성으로 확인한다. 자연어 요청에서도 Claude가 관련 스킬을 선택할 수 있다.

<br>

## 5. 프로젝트별 디자인

전역 Plugin을 공유하되 포트폴리오는 가독성 중심, 커뮤니티는 모바일 중심 등 프로젝트마다 `.claude/rules/design.md`를 정의한다. 색상, 폰트, 여백, 디자인 토큰, 접근성, 금지 사항을 기록한다. 기존 UI를 유지하는 작업과 디자인 개편 작업은 명시적으로 구분한다.

참고: [공식 원본 SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) · [Plugins](https://code.claude.com/docs/en/plugins/install)

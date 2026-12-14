---
title: 02. Architecture
description: 전역 프로젝트 설정과 확장 기능 구조
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# 02. Architecture

## 1. 구성 요소

| 기능 | 위치 예시 | 역할 |
|---|---|---|
| Instructions | `CLAUDE.md` | 상시 지침 |
| Rules | `.claude/rules/` | 세부 지침 |
| Skill | `.claude/skills/<name>/SKILL.md` | 작업별 절차 |
| Commands | `.claude/commands/` | 기존 커스텀 명령 형식 |
| Agent | `.claude/agents/` | 작업 위임 |
| Hook | `.claude/settings.json` | 이벤트 자동 실행 |
| MCP | `.mcp.json` | 외부 시스템 연동 |
| Plugin | 설치된 패키지 | 위 확장 기능을 묶어서 제공 |

신규 커스텀 명령은 supporting files 등을 지원하는 Skills로 작성하는 것을 권장한다.

<br>

## 2. 디렉터리 구조

```text
~/.claude/
├── CLAUDE.md
├── settings.json
├── rules/
├── skills/
│   └── git-commit/SKILL.md
├── agents/
└── plugins/
    ├── cache/
    └── marketplaces/

project/
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   ├── settings.local.json
│   ├── rules/
│   ├── skills/
│   └── agents/
└── .mcp.json
```

<br>

## 3. 로딩과 재사용

개인 전역 스킬과 프로젝트 스킬은 독립적으로 등록된다. 전역에 설치한 Plugin의 스킬도 해당 Plugin이 활성화되어 있다면 프로젝트에서 사용 가능하다. 프로젝트의 skills 폴더는 전역 스킬을 선택하는 목록이 아니다.

같은 이름의 독립 스킬은 Enterprise > Personal > Project 순으로 선택된다. Plugin 스킬은 네임스페이스가 붙으므로 독립 스킬과 공존할 수 있다. 로컬 전역 설정이 클라우드 실행 환경에 자동 복제되는 것은 아니다.

<br>

## 4. 관리 원칙

- 공통 능력: 전역 Plugin 또는 개인 Skill
- 서비스 특성: 프로젝트 CLAUDE.md 및 Rules
- 서비스별 반복 작업: 프로젝트 Skill
- 실제 실행 제한: permissions 및 Hooks

참고: [Skills 로딩 위치](https://code.claude.com/docs/en/skills) · [Plugins 개요](https://code.claude.com/docs/en/plugins)

---
title: Claude
description: Claude Code 학습 및 Plugin Skill 사용 가이드
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Claude

Claude Code를 개발에 활용하기 위한 학습 허브. 범용 Plugin은 사용자 범위에 설치하고 프로젝트의 특성은 저장소 내 지침과 Rules로 관리한다. 프로젝트 고유의 반복 작업은 Skill로 분리한다.

기준일: **2026-12-14**. 로컬 CLI 버전에 따라 일부 기능이 다를 수 있다.

<br>

## 1. 학습 목차

| 문서 | 내용 |
|---|---|
| [01-Overview](/en/Study/Claude/01-Overview) | 개념 및 기본 사용법 |
| [02-Architecture](/en/Study/Claude/02-Architecture) | 구성 요소, 경로 및 로딩 구조 |
| [Plugin](/en/Study/Claude/Plugin) | Marketplace, 설치 범위 및 관리 |
| [Skill](/en/Study/Claude/Skill) | SKILL.md 작성, 호출, 제어 및 토큰 |
| [Settings](/en/Study/Claude/Settings) | CLAUDE.md, Rules, 한국어 및 권한 설정 |
| [Frontend-Design](/en/Study/Claude/Frontend-Design) | 공식 디자인 스킬 설치 및 적용 |
| [Humanizer](/en/Study/Claude/Humanizer) | Humanizer / Humanizer-ko 설치 및 문체 설정 |
| [Integration](/en/Study/Claude/Integration) | resume 프로젝트 실전 구성 |
| [Troubleshooting](/en/Study/Claude/Troubleshooting) | 스킬 미적용, 영어 출력, npm 오류 등 |

<br>

## 2. 핵심 개념

| 구성 | 역할 |
|---|---|
| Plugin | 확장 기능을 설치·공유하는 패키지 |
| Skill | 특정 작업의 지침과 절차 |
| CLAUDE.md | 프로젝트 공통 지침 |
| Rules | 영역별 세부 지침 |
| Agent | 독립적인 작업을 위임받는 에이전트 |
| Hook | 이벤트에 따른 자동 실행 |
| MCP | 외부 도구 및 데이터 연동 |

**Plugin을 설치한다고 프로젝트마다 동일한 SKILL.md를 복사할 필요는 없다.**

<br>

## 3. 빠른 시작

```bash
claude --version
claude plugin install frontend-design@claude-plugins-official --scope user
claude plugin list
claude
```

Claude Code 내부에서:

```text
/plugin
/skills
/memory
/context
```

설치 후 필요하면 `/reload-plugins`를 실행하거나 세션을 다시 시작한다.

<br>

## 4. 참고 자료

- [Claude Code 공식 문서](https://code.claude.com/docs/en/overview)
- [Skills](https://code.claude.com/docs/en/skills)
- [Plugins](https://code.claude.com/docs/en/plugins/install)
- [공식 Agent Skills 저장소](https://github.com/anthropics/skills)
- [Agent Skills 표준](https://agentskills.io/)

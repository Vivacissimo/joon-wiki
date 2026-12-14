---
title: 01. Overview
description: Claude Code 기본 개념과 실행 방법
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# 01. Overview

## 1. 개요

Claude Code는 터미널에서 저장소를 분석하고 코드 작성·수정, 테스트 및 명령 실행을 지원하는 개발 에이전트이다. Plugin이나 Skill은 모델을 변경하는 것이 아니라 작업에 필요한 지침과 도구를 확장한다.

<br>

## 2. 실행

macOS 터미널에서 프로젝트 디렉터리로 이동해 실행한다.

```bash
claude --version
claude update
cd /path/to/project
claude
```

CLI가 설치되지 않았다면 [공식 설치 안내](https://code.claude.com/docs/en/setup)를 참고한다. 패키지 관리자로 설치한 경우 해당 관리자의 업데이트 방식을 따른다.

<br>

## 3. 기본 명령어

| Claude Code 내부 | 용도 |
|---|---|
| `/help` | 도움말 |
| `/plugin` | 플러그인 관리 |
| `/skills` | 사용자 및 프로젝트 등 스킬 확인 |
| `/memory` | 지침과 메모리 확인 |
| `/agents` | 에이전트 관리 |
| `/mcp` | MCP 상태 확인 |
| `/context` | 컨텍스트 사용량 |
| `/permissions` | 권한 관리 |
| `/doctor` | 환경 진단 |
| `/config` | 설정 확인 및 변경 |
| `/reload-plugins` | 플러그인 변경 적용 |

`/` 자동완성으로 실제 호출 가능한 이름을 확인한다. 버전에 따라 표시가 달라질 수 있다.

<br>

## 4. 권장 작업 순서

1. 현재 코드 및 규칙 분석
2. 변경 계획 작성
3. 승인한 범위에서 구현
4. 테스트 및 검증
5. Git Diff 검토
6. 승인 후 커밋 및 배포

참고: [Quickstart](https://code.claude.com/docs/en/quickstart)

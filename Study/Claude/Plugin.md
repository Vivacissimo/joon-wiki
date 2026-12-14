---
title: Plugin
description: Claude Code 플러그인 설치 범위와 관리
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Plugin

## 1. Plugin과 Marketplace

Plugin은 Skill, Agent, Hook, MCP 등의 확장을 묶어 배포하는 패키지이다. Marketplace는 설치 가능한 Plugin 목록 및 가져올 위치를 제공한다. Skill만 독립적으로 설치할 수도 있다.

<br>

## 2. 설치 범위

| Scope | 적용 대상 | 설정 파일 |
|---|---|---|
| User | 내 로컬 환경의 전체 프로젝트 | `~/.claude/settings.json` |
| Project | 현재 저장소에서 공유하는 설정 | `.claude/settings.json` |
| Local | 현재 저장소에서 나만 사용 | `.claude/settings.local.json` |

설치 화면에서 Install for you는 User, Install for all collaborators는 Project, Install for you in this repo only는 Local이다. 범용 기능은 User, 팀 필수 기능은 Project를 권장한다. 프로젝트 공유 시 외부 Marketplace 정보도 필요하면 `extraKnownMarketplaces`로 관리한다.

<br>

## 3. 공식 Skills 패키지 설치

Claude Code 내부에서 실행한다.

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

| 패키지 | 용도 |
|---|---|
| document-skills | PDF, DOCX, PPTX, XLSX 작업 |
| example-skills | 디자인, 테스트, 스킬 제작 등의 예제 |

필요한 패키지만 설치한다. 별도 frontend-design Plugin과 example-skills 내 디자인 Skill이 겹칠 수 있으므로 중복을 피한다.

<br>

## 4. 관리 명령어

Claude Code 내부:

```text
/plugin
/reload-plugins
```

일반 터미널:

```bash
claude plugin list
claude plugin marketplace list
claude plugin install frontend-design@claude-plugins-official --scope user
claude plugin disable frontend-design@claude-plugins-official --scope user
claude plugin enable frontend-design@claude-plugins-official --scope user
claude plugin uninstall frontend-design@claude-plugins-official --scope user
```

마지막 명령은 제거할 때만 실행한다. Installed 탭에서 활성화, 업데이트, 제거를 관리한다. `/plugin`의 Errors 탭에서 로딩 오류를 확인한다.

<br>

## 5. 프로젝트별 제어

예시 `.claude/settings.json` (실제 설치된 Plugin ID를 사용):

```json
{
  "enabledPlugins": {
    "frontend-design@claude-plugins-official": true,
    "humanizer@humanizer": false
  }
}
```

설정은 기존 JSON과 병합한다. 개인 예외는 settings.local.json을 사용하고, 팀원이 사용할 Plugin은 Marketplace 접근 권한도 확인한다.

<br>

## 6. 보안

외부 Plugin의 manifest, SKILL.md, 실행 스크립트, Hooks, MCP 설정을 검토한다. 신뢰할 수 없는 코드나 권한을 허용하지 않는다. 비밀키는 저장소에 커밋하지 않는다.

참고: [설치 및 관리](https://code.claude.com/docs/en/plugins/install) · [공식 Skills](https://github.com/anthropics/skills)

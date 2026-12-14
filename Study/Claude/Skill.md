---
title: Skill
description: SKILL.md 작성 및 재사용 방법
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Skill

## 1. Skill의 개념

특정 업무를 위한 지침과 참고 자료를 저장하는 기능이다. 자동 호출 또는 명시적 슬래시 명령으로 사용한다. 스킬 자체가 자동으로 모든 작업을 처리하는 별도 모델은 아니다.

<br>

## 2. 설치 위치

| 범위 | 경로 |
|---|---|
| 개인 | `~/.claude/skills/<name>/SKILL.md` |
| 프로젝트 | `.claude/skills/<name>/SKILL.md` |
| Plugin | `<plugin>/skills/<name>/SKILL.md` |

파일명은 대문자 `SKILL.md`이다. 여러 스킬을 한 파일에 몰아넣지 않고 폴더별 관리한다. Plugin 캐시는 직접 수정하지 않는 것을 권장한다.

<br>

## 3. 직접 만들기

```bash
mkdir -p .claude/skills/k8s-troubleshooting
vim .claude/skills/k8s-troubleshooting/SKILL.md
```

```markdown
---
name: k8s-troubleshooting
description: Kubernetes Pod 장애와 이벤트 및 로그를 분석할 때 사용
---

# Kubernetes Troubleshooting

1. kubectl context와 namespace 확인
2. Pod 상태 및 Events 확인
3. 컨테이너 로그와 리소스 사용량 확인
4. Network와 DNS 확인
5. 원인, 검증 근거, 해결 방법을 한국어로 정리

- 조회 명령 우선 사용
- 변경·삭제 전 사용자 승인
- 확인하지 않은 원인을 단정하지 않음
```

Claude Code에서 `/k8s-troubleshooting`으로 실행한다. `description`은 자동 선택에 영향을 준다.

<br>

## 4. 호출 및 제어

| 설정 | 의미 |
|---|---|
| 기본 | 관련 작업에서 자동 선택 또는 사용자 직접 호출 |
| `disable-model-invocation: true` | 사용자 명시 호출 전용 |
| `user-invocable: false` | 사용자 메뉴에서 숨기고 모델이 활용하는 용도 |

배포 등 부작용이 있는 절차는 명시 호출 전용으로 설계하고 실행 권한도 별도로 제한한다.

독립 스킬은 `/skill-name`, Plugin 스킬은 `/plugin-name:skill-name` 형식이다. 여러 스킬을 동시에 요청할 수 있다.

<br>

## 5. 스킬 표시 제어 및 컨텍스트

지원되는 버전에서는 `settings.json`의 `skillOverrides`로 독립 스킬의 표시를 관리한다.

```json
{
  "skillOverrides": {
    "legacy-context": "name-only",
    "deploy": "user-invocable-only",
    "unused-skill": "off"
  }
}
```

값은 `on`, `off`, `name-only`, `user-invocable-only`이다. Plugin 스킬에는 적용되지 않으므로 Plugin 관리 기능을 사용한다. 스킬 설명 등 목록 정보도 컨텍스트를 사용하며 본문은 호출 시 로딩된다. `/context`, 지원 버전의 `/skill-doctor`로 비용을 확인한다.

<br>

## 6. 설치 확인

Claude Code 내부: `/skills`, `/` 자동완성, `/plugin`.

```bash
ls -la ~/.claude/skills/
ls -la .claude/skills/
ls -la ~/.claude/plugins/cache/
find -L ~/.claude -name SKILL.md 2>/dev/null
find -L .claude -name SKILL.md 2>/dev/null
```

참고: [Skills 공식 문서](https://code.claude.com/docs/en/skills) · [Agent Skills 표준](https://agentskills.io/)

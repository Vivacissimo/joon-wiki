---
title: Troubleshooting
description: 스킬 미적용과 언어 및 실행 오류 해결
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Troubleshooting

## 1. Plugin 설치했는데 Skill이 안 보임

1. `claude --version`으로 최소 버전 확인
2. `/plugin` Installed 및 Errors 확인
3. 설치 Scope와 활성화 여부 확인
4. `/reload-plugins` 또는 새 세션
5. `/` 자동완성으로 실제 네임스페이스 확인
6. `/skills`, `/doctor`로 진단

`claude plugin list`는 일반 터미널에서 실행한다. 캐시 파일이 있어도 활성 상태라는 의미는 아니다.

<br>

## 2. Skill이 호출되지 않음

자동 호출은 항상 보장되지 않는다. 직접 `/plugin-name:skill-name` 또는 `/skill-name`으로 호출한다. SKILL.md 경로, description, 이름 충돌, disable-model-invocation, skillOverrides 및 프로젝트 Scope를 확인한다. Plugin 스킬은 skillOverrides 대신 Plugin에서 관리한다.

<br>

## 3. 영어로 보고함

Humanizer가 한국어 웹 문장을 편집해도 결과 보고는 영어로 나올 수 있다. `~/.claude/settings.json`의 `language: korean` 설정과 `~/.claude/CLAUDE.md`의 한국어 보고 지침을 점검한다. 새 세션에서 한국어로 결과를 요청한다. 기존 HTML 콘텐츠 언어와 작업 보고 언어는 별개이다.

<br>

## 4. 결과가 이전과 비슷함

스킬은 별도의 자동 리라이터가 아니다. 기존 문장이 자연스럽거나 변경을 제한하는 규칙이 있으면 수정이 적을 수 있다. `git diff`로 실제 변경을 확인한다. Humanizer-ko를 한국어에 사용하고 원하는 문체의 Before/After 예시를 제공한다. UI 개선도 유지/개편 범위를 명시한다. 스킬 사용을 위해 무의미한 수정이나 사실 변경을 강제하지 않는다.

<br>

## 5. npm run 오류

| 오류 | 확인/해결 |
|---|---|
| Missing script: dev/start | npm run으로 스크립트 확인, 정적 사이트는 python3 서버 사용 |
| npm: command not found | Node.js 및 PATH 확인 |
| ENOENT package.json | 프로젝트 루트로 이동 |
| Cannot find package | npm ci |
| Playwright executable missing | npx playwright install chromium |
| EADDRINUSE | 사용 중인 포트 확인, 다른 포트 사용 |

resume는 기존에 PDF 스크립트만 정의된 정적 프로젝트이므로 npm run dev가 기본 제공되지 않는다. `npm run pdf`와 웹 서버 실행은 별도 작업이다.

<br>

## 6. 토큰 및 권한 문제

`/context`로 컨텍스트를 확인하고 사용하지 않는 Plugin과 Skill을 정리한다. Skill의 본문은 필요에 따라 로딩되지만 설명 등은 컨텍스트를 차지할 수 있다. 승인 지침만으로 배포 권한이 차단되지 않으므로 실제 권한 설정을 확인한다.

참고: [Skill troubleshooting](https://code.claude.com/docs/en/skills#troubleshooting) · [Plugin 관리](https://code.claude.com/docs/en/plugins/install)

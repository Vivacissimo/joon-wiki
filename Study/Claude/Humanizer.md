---
title: Humanizer
description: 영문 및 한국어 문체 개선 스킬 설치와 활용
published: true
date: 2026-12-14T12:08:00.000Z
tags: claude, claude-code, ai
editor: markdown
dateCreated: 2026-12-14T12:08:00.000Z
---

# Humanizer

## 1. 개요

Humanizer는 기계적으로 반복되는 표현, 어색한 문장, 과도한 수식을 검토하는 커뮤니티 Skill이다. Humanizer-ko는 한국어 문장에 맞춘 변형이다. 둘 다 Anthropic 공식 Plugin은 아니다. 영어 원본을 그대로 적용하기보다 한국어 어순과 개인 문체, 기술 문서의 사실관계 보존을 우선한다.

<br>

## 2. 설치

Claude Code 내부에서 실행:

```text
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
/plugin marketplace add IsaacEryn/humanizer-ko
/plugin install humanizer-ko@humanizer-ko
```

설치 범위는 User scope 권장. blader/humanizer Plugin은 원본 README 기준 Claude Code 2.1.142 이상이 필요하다. 구버전 또는 독립 스킬 설치 대안:

```bash
npx skills add blader/humanizer --global --agent claude-code
npx skills add IsaacEryn/humanizer-ko --global
```

같은 스킬을 두 방식으로 중복 설치하지 않는다. 외부 설치 도구 및 원본 파일을 검토한다.

<br>

## 3. 호출

```text
/humanizer:humanizer 영어 프로젝트 설명을 자연스럽게 다듬어줘.
/humanizer-ko:humanizer-ko 한국어 자기소개를 사실관계 그대로 다듬어줘.
```

위 이름은 Plugin 설치 기준이다. 독립 스킬은 `/humanizer`, `/humanizer-ko`로 확인한다. 한 문장에 두 스킬을 무조건 중복 적용할 필요는 없다.

<br>

## 4. 이력서용 문체 기준

- 사실, 기술명, 기간, 수치와 성과를 변경하지 않는다.
- Problem / Action / Result를 구분하고 본인 역할과 팀 성과를 구분한다.
- 단어 치환만 하지 않고 문단의 구조와 흐름을 검토한다.
- 한국어 번역투, 이중 피동, 불필요한 미사여구를 제거한다.
- 기존에 자연스러운 문장은 유지한다.
- 변경 이유와 작업 결과를 한국어로 보고한다.

Before: Ansible을 활용하여 반복 작업을 자동화함으로써 운영 효율성을 개선했다.

After: 워크스테이션마다 수동으로 설치하던 패키지와 마운트 설정을 Ansible Playbook으로 관리했다.

위 문장은 스타일 예시이며 실제 원문에서 뒷받침되는 사실만 사용한다.

<br>

## 5. 결과 확인

Humanizer는 글쓰기 지침이므로 변화가 적어도 정상일 수 있다. 수정 전후 비교와 Git Diff로 실제 변경을 확인한다. 한국어 응답은 전역 `language` 설정과 CLAUDE.md에서 별도로 지정한다. AI 탐지 회피나 품질 향상을 보장하지 않으며 원문에 없는 사실은 추가하지 않도록 제한한다.

참고: [Humanizer](https://github.com/blader/humanizer) · [Humanizer-ko](https://github.com/IsaacEryn/humanizer-ko)

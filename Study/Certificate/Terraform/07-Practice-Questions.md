---
title: 07. Terraform 모의고사 및 문제 사이트
description: Terraform 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 07. Terraform 모의고사 및 문제 사이트

[← Terraform 목차](/en/Study/Certificate/Terraform)

## 문제 사이트 (덤프 대체)

| 우선 | 자료 | 비용 |
|---|---|---|
| 1 | [HashiCorp 004 Sample Questions](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) | 무료 |
| 2 | [Bryan Krausen 004 Practice Exams](https://www.udemy.com/course/terraform-associate-004-practice-exams/) | 유료 |
| 3 | [공식 시험 범위 매핑](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) | 무료 |

200~300문제 풀이를 목표로 하되 답 암기보다 근거 설명을 우선한다. 60분 제한으로 처음 보는 세트를 풀고 오답을 복습한다.

<br>

## 자체 연습 문제

1. 기존 리소스를 읽기만 할 때 사용하는 블록은? → data.
2. 변경 계획을 생성하고 검토하는 명령은? → terraform plan.
3. 두 사용자의 동시 state 변경을 방지하는 기능은? → backend가 지원하는 state locking.
4. Sensitive 변수 지정만으로 state가 암호화되는가? → 아니다. state 보호가 필요하다.
5. 리소스 주소를 변경하면서 기존 객체를 유지하려면? → 적절한 moved block과 plan 검증.

실제 시험 유출 문항이 아닌 직접 작성한 예제다.

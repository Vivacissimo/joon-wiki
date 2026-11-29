---
title: 02. IaC and Terraform Workflow
description: Terraform 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 02. IaC and Terraform Workflow

[← Terraform 목차](/en/Study/Certificate/Terraform)

- 선언형 IaC, 재현성, 변경 검토, 멀티클라우드 workflow.
- Provider 설정·버전 제약, required_providers와 dependency lock file.
- init → fmt → validate → plan → apply → destroy.
- resource는 관리 대상, data source는 기존 정보 조회.

실습: 로컬 테스트 디렉터리에서 terraform_data 또는 local provider로 구성하고 변경 plan을 확인한 뒤 적용·삭제한다. `plan` 결과의 create/update/replace/destroy를 구분한다.

[공식 004 학습 경로](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-study-004)

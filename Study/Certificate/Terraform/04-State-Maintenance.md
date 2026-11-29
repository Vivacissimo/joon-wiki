---
title: 04. State and Maintenance
description: Terraform 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 04. State and Maintenance

[← Terraform 목차](/en/Study/Certificate/Terraform)

- State는 실제 리소스와 구성의 매핑 정보를 보관한다.
- Local/remote backend, state locking 및 backend별 지원 차이.
- Drift: 외부 변경을 plan에서 발견하고 수정 또는 구성을 조정한다.
- Import block/CLI, state list/show, moved block, 로그(TF_LOG).

S3 backend의 native lockfile 방식(`use_lockfile`)과 기존 DynamoDB 방식의 변경 여부를 004 기준으로 확인한다. 강제 잠금 해제는 소유한 잠금인지 확인한 후에만 사용한다.

실습: 폐기 가능한 state에서 resource 주소 변경을 moved block으로 처리하고 plan에 불필요한 재생성이 없는지 확인한다.

[State](https://developer.hashicorp.com/terraform/language/state) · [S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)

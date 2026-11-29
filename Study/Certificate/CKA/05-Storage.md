---
title: 05. Storage
description: CKA 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 05. Storage

[← CKA 목차](/en/Study/Certificate/CKA)

공식 비중 10%.

- PV와 PVC의 관계, StorageClass의 동적 프로비저닝.
- AccessMode, reclaim policy, volume binding mode.
- CSI의 역할 및 Pod 볼륨 마운트.

실습: PVC를 생성해 Pod에 마운트하고 파일을 기록한다. Pod 재생성 뒤 데이터가 유지되는지 확인한다. Pending PVC는 StorageClass, Events 및 PV 조건을 확인한다.

[Storage](https://kubernetes.io/docs/concepts/storage/)

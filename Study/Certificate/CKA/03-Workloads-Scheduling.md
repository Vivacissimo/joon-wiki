---
title: 03. Workloads and Scheduling
description: CKA 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 03. Workloads and Scheduling

[← CKA 목차](/en/Study/Certificate/CKA)

공식 비중 15%.

- Deployment 및 ReplicaSet, rolling update/rollback.
- ConfigMap, Secret, liveness/readiness/startup probe.
- Resource requests/limits, HPA, nodeSelector, node affinity, taint/toleration.
- Job/CronJob 등 워크로드 유형.

실습: Deployment 생성 후 이미지 변경 및 rollback, ConfigMap 마운트, HPA 생성. Pending Pod는 Events와 Node 조건을 통해 이유를 찾는다.

검증: `kubectl rollout status deployment/<name>`, `kubectl describe pod <name>`, `kubectl get hpa`.

[Workloads](https://kubernetes.io/docs/concepts/workloads/)

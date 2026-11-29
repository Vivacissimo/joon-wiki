---
title: 02. Cluster Architecture
description: CKA 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 02. Cluster Architecture

[← CKA 목차](/en/Study/Certificate/CKA)

공식 비중 25%.

- Control Plane: API Server, Scheduler, Controller Manager, etcd의 역할.
- kubeadm: 설치 준비, join, upgrade plan/apply, drain/uncordon, HA 구성 이해.
- RBAC: Role/ClusterRole, RoleBinding/ClusterRoleBinding과 namespace 범위.
- Helm/Kustomize: chart 설치와 values, overlay, 렌더링 검증.
- CNI/CSI/CRI, CRD 및 Operator의 역할.

실습: 특정 namespace에서 Pod를 조회할 수 있는 Role과 ServiceAccount를 구성하고 `kubectl auth can-i`로 확인한다. 테스트 노드의 업그레이드 절차를 공식 문서에 따라 연습한다.

[공식 클러스터 문서](https://kubernetes.io/docs/setup/) · [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

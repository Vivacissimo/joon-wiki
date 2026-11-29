---
title: 06. Troubleshooting
description: CKA 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 06. Troubleshooting

[← CKA 목차](/en/Study/Certificate/CKA)

공식 비중 30%. 가장 먼저 시간을 확보할 영역이다.

| 증상 | 점검 |
|---|---|
| Pod Pending | Events, requests, affinity, taints, PVC |
| CrashLoopBackOff | logs --previous, probe, command, config |
| Node NotReady | kubelet, container runtime, CNI, disk pressure |
| Service 연결 실패 | selector, endpoints, port, DNS, policy |
| Control Plane 오류 | static pod manifests, container logs, cert, etcd |

기본 순서: context/namespace 확인 → get → describe/events → logs → 원인 수정 → 상태 및 기능 검증. 테스트 노드에서 `systemctl status kubelet`, `journalctl -u kubelet`, `crictl ps -a`를 연습한다. etcd 백업/복구는 보조 실습으로 진행하고 현재 공식 범위를 우선한다.

[Debugging](https://kubernetes.io/docs/tasks/debug/)

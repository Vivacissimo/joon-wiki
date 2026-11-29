---
title: 08. CKA 실기 모의고사 및 문제 사이트
description: CKA 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 08. CKA 실기 모의고사 및 문제 사이트

[← CKA 목차](/en/Study/Certificate/CKA)

## 문제 사이트 (덤프 대체)

| 우선 | 사이트 | 비용 |
|---|---|---|
| 1 | [Killercoda CKA](https://killercoda.com/cka) | 무료/유료 |
| 2 | [Killer.sh](https://killer.sh/) | 일반 CKA 응시권에 2회 포함 |
| 3 | [KodeKloud CKA](https://kodekloud.com/courses/certified-kubernetes-administrator-cka/) | 유료 |

Killer.sh는 활성화 시 접근 기간이 시작된다(공식 안내 기준 각 36시간). 첫 회는 시험 7일 전, 두 번째는 2~3일 전을 권장한다.

<br>

## 자체 실습 문제

1. Namespace를 생성하고 nginx Deployment를 3 replica로 실행하라. → Ready replica 및 Pod 상태 확인.
2. 잘못된 Service selector를 수정하라. → EndpointSlice 및 HTTP 연결 확인.
3. PVC를 Pod에 마운트하라. → 파일 생성 후 재시작해 확인.
4. 특정 ServiceAccount에 Pod 조회 권한만 부여하라. → auth can-i로 허용/거부 검증.
5. 테스트 노드의 kubelet 장애를 복구하라. → journalctl과 Node Ready 확인.
6. Gateway API 환경에서 HTTPRoute를 연결하라. → Accepted/ResolvedRefs와 응답 검증.

위 문제는 연습용 자체 제작 문제이며 실제 시험 유출 문항이 아니다. 80~100개 실습을 목표로 하되 환경 검증과 시간 단축을 우선한다.

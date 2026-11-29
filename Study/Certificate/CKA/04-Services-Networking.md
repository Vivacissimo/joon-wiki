---
title: 04. Services and Networking
description: CKA 시험 준비 및 학습 자료
published: true
date: 2026-11-29T07:30:00.000Z
tags: certification
editor: markdown
dateCreated: 2026-11-29T07:30:00.000Z
---

# 04. Services and Networking

[← CKA 목차](/en/Study/Certificate/CKA)

공식 비중 20%.

- Pod 간 통신, Service 타입과 selector/EndpointSlice.
- CoreDNS, DNS 이름, Service 포트와 targetPort.
- NetworkPolicy ingress/egress 및 CNI 지원 여부.
- Ingress, Ingress Controller, GatewayClass/Gateway/HTTPRoute.

실습: Service selector 오류를 복구하고 EndpointSlice를 확인한다. 테스트 Pod에서 DNS 조회 및 HTTP 요청을 검증한다. Gateway API가 설치된 환경에서 HTTPRoute를 구성한다.

[Services & Networking](https://kubernetes.io/docs/concepts/services-networking/) · [Gateway API](https://gateway-api.sigs.k8s.io/)

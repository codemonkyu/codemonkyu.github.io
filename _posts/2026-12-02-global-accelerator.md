---
title: "Global Accelerator — 왜 Anycast + AWS 백본이 CDN과 다른가"
date: 2026-12-02 15:17:41 +0900
categories: ["Cloud & Infrastructure", "AWS"]
tags: ["aws", "global-accelerator", "anycast", "networking", "performance", "nlb"]
---

AWS Global Accelerator(이하 GA)를 처음 보면 "CDN이랑 뭐가 다른 거지?"라는 질문이 먼저 떠오른다. 둘 다 사용자를 가까운 엣지로 넣어주는 서비스처럼 보인다. 그런데 설계된 자리도, 해결하는 문제도 다르다. 경계를 한 번 짚어두면 둘 중 어느 것을 쓸지 헷갈릴 일이 없다.

이 글의 대상은 멀티 리전 또는 글로벌 서비스를 설계하는 사람이다. ALB/NLB를 알고 있고, 이제 그 앞에 뭘 더 넣을지 고민하는 단계가 적당하다. CloudFront와의 비교는 "왜 필요한가" 섹션에서 명확히 짚는다.

## 한 문장 정의 + 두 줄 요약

GA는 전 세계 어디에서도 같은 고정 Anycast IP로 접속해서 AWS 엣지를 거쳐 백본으로 가도록 해주는 전역 L4 네트워크 서비스다.

- CDN은 콘텐츠를 엣지에 캐싱하는 L7 서비스, GA는 패킷을 AWS 백본으로 넣어 리전까지 빠르게 보내는 L4 서비스다.
- 두 개 Anycast IP를 받고, 그 뒤에 리전·ALB/NLB·EC2를 묶는다. 리전 장애 시 자동 Failover가 수 초 안에 이루어진다.

## 왜 필요한가

### 공중망의 비효율

일반 인터넷은 수많은 ISP들이 BGP로 경로를 광고하며 얽혀 있다. 서울 사용자가 버지니아 리전에 접속한다고 하면, 패킷은 KT → 중간 Tier-1 → 미국 ISP → AWS 엣지로 여러 자치 시스템을 거쳐 간다. 각 홉마다 라우팅 정책이 다르고, 혼잡 상황도 다르다. 결과는 두 가지로 돌아온다. 하나는 지연의 불확실성, 다른 하나는 광역 장애 시 느린 수렴.

![공중망 vs AWS 백본 — 경로가 이렇게 다릅니다](/assets/img/posts/global-accelerator/01.gif)
_같은 출발지·도착지라도 공중망은 여러 ISP 홉을 거치고, GA는 가까운 엣지에서 AWS 백본으로 들어갑니다_

GA는 사용자를 가장 가까운 AWS 엣지(현재 110개 이상)로 받고, 거기서부터는 AWS가 직접 관리하는 백본으로 목적지 리전까지 보낸다. 중간의 모르는 ISP 구간이 빠진다.

### CDN(CloudFront)과의 차이

| 축 | CloudFront | Global Accelerator |
|---|---|---|
| 계층 | L7 (HTTP/HTTPS) | L4 (TCP/UDP) |
| 핵심 가치 | 콘텐츠를 엣지에 **캐싱** | 엣지에서 리전까지 **백본 전달** |
| 적합 워크로드 | 정적 자산, API 응답 캐싱, 웹사이트 | 비-HTTP, 게임 UDP, VoIP, 금융 TCP, 다수 리전 HA |
| 프로토콜 | HTTP/HTTPS only | TCP, UDP (모든 포트) |
| 고정 IP | 없음 | 두 개 Anycast IP |
| 리전 장애 대응 | Origin Failover (상대적으로 느림) | 수 초 내 Failover |

CloudFront는 "캐싱으로 응답을 당긴다". GA는 "경로 자체를 빠르게 한다". 둘은 결합해 쓰기도 한다. 다만 GA 자리에 CloudFront를 넣으려 하거나 반대로 하면 핵심 가치를 잃는다.

## 작동 원리

### Anycast IP와 지리 기반 라우팅

GA는 Accelerator 하나당 두 개의 고정 IP를 준다. 이 IP들은 전 세계 AWS 엣지에서 동시에 광고된다. 사용자가 이 IP로 접속하면 BGP가 "가장 가까운 엣지"로 라우팅한다. 지리적 가까움이 아니라 네트워크 토폴로지상의 가까움이다.

![Anycast IP — 같은 IP가 전 세계에서 광고됩니다](/assets/img/posts/global-accelerator/02.gif)
_모든 엣지가 동일한 Anycast IP를 광고하고, 사용자는 가장 가까운 엣지로 자동 라우팅됩니다_

### Listener → Endpoint Group → Endpoint

접속한 뒤의 흐름은 3단 구조다.

1. **Listener** — Accelerator에서 받을 포트와 프로토콜 (예: TCP 443)
2. **Endpoint Group** — 리전 단위로 묶는 백엔드 그룹. 리전별 트래픽 비율(가중치)과 Health Check 임계치를 둔다.
3. **Endpoint** — 실제 타겟. ALB, NLB, EC2 Elastic IP, Accelerator-enabled ALB/NLB를 지원한다.

![Listener - Endpoint Group - Endpoint 계층과 가중치 분배](/assets/img/posts/global-accelerator/03.gif)
_하나의 Listener가 리전별 Endpoint Group으로 가중치에 따라 트래픽을 분배하고, 각 EG 안에서 Endpoint로 보냅니다_

여기서 Endpoint Group의 **Traffic Dial**(0~100)로 리전별 트래픽 비중을 조정한다. 블루/그린 배포를 리전 단위로 할 때, 한쪽 리전 전체로 가는 트래픽을 10%만 보냈다가 안정되면 100%로 올리는 식이다.

### Health Check와 리전 Failover

GA는 각 Endpoint의 Health를 지속적으로 평가한다. Endpoint가 unhealthy로 바뀌면 그 Endpoint Group 안에서 라우팅에서 제외된다. Endpoint Group 전체가 unhealthy가 되면 다른 Endpoint Group으로 자동 Failover된다.

![리전 Failover — unhealthy가 되면 자동으로 다음 리전으로](/assets/img/posts/global-accelerator/04.gif)
_한 리전의 Endpoint Group이 unhealthy 판정을 받으면 수 초 내에 다음 Endpoint Group으로 자동 전환됩니다_

이 Failover가 Route 53 기반 Failover와 차별되는 지점은 두 가지다.
- IP가 바뀌지 않는다. 클라이언트 DNS 캐시나 TTL에 의존하지 않는다.
- 전환이 수 초 단위다. DNS Failover가 분 단위인 것과 대조된다.

## 실제 적용 사례

### 사례 1. 금융 API — 고정 IP + 리전 HA

증권사가 자기 매매 API를 글로벌 트레이더에게 열 때, 파트너 방화벽에 고정 IP를 등록해야 하고, 서울 리전 장애 시 도쿄로 수 초 내 Failover가 필요하다.

```
트레이더 → GA Anycast IP (2개) → Listener TCP:443
                                   ├─ EG ap-northeast-2 (weight 100, primary)
                                   └─ EG ap-northeast-1 (weight 0,   failover)
```

Traffic Dial을 평소 100:0으로 두고 서울 리전 장애 시 Failover. NLB 단독으로는 리전 간 Failover가 불가하므로 GA가 그 위에 얹힌다.

### 사례 2. UDP 게임 — 글로벌 지연 균질화

게임 서버는 리전별로 띄우되, 사용자는 가장 가까운 엣지로 들어와 백본으로 서버까지 가야 한다.

```
게임 클라이언트 → GA Anycast IP → Listener UDP:7777
                                   ├─ EG ap-northeast-2 → NLB (UDP) → EC2 Fleet
                                   ├─ EG us-east-1      → NLB (UDP) → EC2 Fleet
                                   └─ EG eu-west-1      → NLB (UDP) → EC2 Fleet
```

GA는 UDP를 지원하므로 TURN·VoIP·게임의 자연스러운 선택지가 된다. 각 Endpoint Group에 자체 Health Check를 두면, 리전 단위 문제가 생겼을 때 사용자가 다른 리전으로 옮겨가 플레이를 이어갈 수 있다.

### 사례 3. CloudFront + GA 조합

같은 서비스에서 정적 자산은 CloudFront로 캐싱하고, WebSocket·gRPC·실시간 API는 GA로 백본을 태운다. 두 서비스가 각자의 자리를 지키는 가장 흔한 패턴이다.

```
브라우저 → CloudFront → S3/ALB   (정적 콘텐츠, HTML)
브라우저 → GA Anycast → NLB → ECS (WebSocket, gRPC, 실시간)
```

### 사례 4. 하이브리드 — 온프렘이 고정 IP로 들어오기

온프렘 데이터센터에서 Direct Connect 없이 공중망을 쓰되, AWS 리소스 쪽을 Anycast IP로 받으면 경로 안정성이 올라간다. 리전 간 백업 전환도 GA의 Failover로 투명하게 처리된다.

## 흔한 오해

### "GA와 CloudFront 중에 둘 중 하나만 고르면 된다"

둘은 보완재다. 정적 자산·캐싱 가능한 HTTP는 CloudFront로, 캐싱 불가·TCP/UDP 원웨이는 GA로 가는 게 자연스럽다. 한쪽을 다른 쪽 용도로 쓰려 하면 핵심 가치가 사라진다.

### "Anycast IP니까 DDoS에 자동으로 강하다"

맞는 부분이 있고 틀린 부분이 있다. Anycast로 공격이 여러 엣지로 분산되는 효과는 있다. 하지만 L7 애플리케이션 공격은 GA 뒤 백엔드까지 도달한다. AWS Shield Standard가 기본으로 붙지만, 본격적인 방어는 Shield Advanced·WAF와 조합해야 한다.

### "Health Check 실패하면 즉시 Failover된다"

Health Check는 샘플링이다. 기본 설정은 30초 간격, 3회 연속 실패로 unhealthy 판정. 즉 최대 1분 30초 가까이 걸릴 수 있다. `HealthCheckIntervalSeconds`를 10초로 낮추고 임계치를 조정하면 더 빨라지지만, 민감도가 올라가 불필요한 Failover가 생길 수 있다.

### "Endpoint로 아무거나 넣을 수 있다"

지원되는 Endpoint는 정해져 있다: ALB(인터넷 facing), NLB, EC2 인스턴스(Elastic IP), 그리고 다른 리전의 Accelerator-enabled ALB/NLB. API Gateway, Lambda URL, CloudFront 배포를 직접 Endpoint로는 넣을 수 없다.

### "GA를 쓰면 리전 간 데이터 전송 비용이 공짜가 된다"

아니다. GA는 자체 데이터 전송 요금(DT-Premium)이 별도 과금된다. 단, 백본 경로를 쓰므로 공중망 대비 지연·패킷 손실이 적다. 비용·성능·안정성의 트레이드오프를 계산해서 쓴다.

## 요약

- GA는 L4 네트워크 가속·고정 IP·리전 Failover 세 가지를 묶어 파는 서비스다.
- CloudFront가 "콘텐츠를 엣지에 캐싱"한다면, GA는 "경로를 AWS 백본에 태운다".
- Anycast IP 두 개가 전 세계 엣지에서 광고되고, 클라이언트는 가장 가까운 엣지로 들어와 백본을 통해 리전으로 간다.
- Listener → Endpoint Group(리전별 가중치) → Endpoint(ALB/NLB/EIP) 3단 구조. Traffic Dial로 리전별 비율 조정.
- Health Check 기반 Failover는 수 초 단위, DNS 기반보다 훨씬 빠르다.

### 다음에 볼 것

- Route 53 Geo/Latency Routing과 GA의 역할 분담
- Shield Advanced와의 통합, DDoS 대응 아키텍처
- Accelerator-enabled ALB/NLB (Dual-Accelerator 구성)
- DT-Premium 요금 구조와 비용 모델링

### 참고 문서

- [AWS Global Accelerator란?](https://docs.aws.amazon.com/ko_kr/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [Global Accelerator 작동 방식](https://docs.aws.amazon.com/ko_kr/global-accelerator/latest/dg/introduction-how-it-works.html)
- [Global Accelerator의 Endpoint 종류](https://docs.aws.amazon.com/ko_kr/global-accelerator/latest/dg/introduction-how-it-works-endpoints.html)
- [Global Accelerator vs CloudFront 비교](https://aws.amazon.com/global-accelerator/faqs/)
- [Traffic Dial과 가중치 조정](https://docs.aws.amazon.com/ko_kr/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html)

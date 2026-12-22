---
title: "STUV: 학습 관리 플랫폼"
summary: "재미와 경쟁 요소로 꾸준한 학습 습관을 돕는 스터디 관리 플랫폼"
period: "2025.02 ~ 2025.03"
role: "Backend · CI/CD·배포 담당 (8인 팀)"
tags: ["Spring Boot", "MariaDB", "MongoDB", "Redis", "Docker", "Nginx", "GitHub Actions", "AWS"]
highlights:
  - "Blue-Green 무중단 배포 환경 구축"
  - "GitHub Actions로 빌드·배포 자동화"
  - "S3 이미지 관리와 Toss 포인트 결제 구현"
type: "personal"
order: 3
---

## 개요

꾸준한 학습을 장려하는 "우.아.모" 팀에서 진행한 프로젝트입니다. 혼자 학습하다 보면 의지력이 흔들리기 쉽다는 문제의식에서 출발해, 스터디 팟(포인트 배팅, 채팅), 학습 게시판, 코스튬 구매 등 재미와 경쟁 요소를 더해 사용자가 자발적으로 학습에 참여하도록 돕는 플랫폼입니다. CI/CD와 배포, 이미지 관리, 코스튬과 결제를 담당했습니다.

## 기술 스택

`Spring Boot` `Java` `MariaDB` `MongoDB` `Redis` `WebSocket` `SSE` `Grafana` `Docker` `Nginx` `GitHub Actions` `EC2` `RDS` `S3`

## 주요 기여

### 1. 배포 자동화 및 무중단 배포

백엔드를 배포할 때마다 서버가 내려가 프론트엔드 작업이 끊기는 문제를 해결하기 위해, 빌드부터 서버 전환까지의 배포 과정을 자동화했습니다.

```
GitHub push → GitHub Actions 빌드 → Docker Hub에 이미지 push
  → EC2에 SSH 접속 → 새 이미지 pull → deploy.sh 실행
  → 대기 중인 환경(Blue/Green)에 새 버전 실행 → 응답 확인 → Nginx 전환 → 이전 버전 종료
```

- **CI**: PR과 push마다 Redis·MongoDB를 띄워 빌드와 테스트를 실행하고, 결과를 PR에 표시
- **CD**: GitHub Actions로 이미지를 빌드해 EC2에 배포하고, 접속 정보와 환경 변수는 GitHub Secrets로 분리
- **Blue-Green**: Docker Compose로 두 개의 실행 환경을 나누고, 새 버전을 확인한 뒤 Nginx가 바라보는 포트를 전환
- 배포 중에도 화면을 계속 사용하며 이용에 문제가 없는지 직접 확인

#### 트러블슈팅

> **컨테이너는 실행됐지만 서버는 아직 준비되지 않은 상태**<br>
> **원인**: 컨테이너가 실행 중인지만 확인하고 Nginx를 전환해, 애플리케이션이 뜨기 전에 요청이 넘어갈 수 있는 구조.<br>
> **해결**: 새 서버의 HTTP 응답을 1초 간격으로 확인하며 기다리는 단계를 추가하고,
> 전환 직전에 `nginx -t`로 설정을 검증한 뒤 반영.

> **Nginx 컨테이너에서 SSE 요청이 애플리케이션으로 전달되지 않는 설정**<br>
> **원인**: SSE 경로의 프록시 주소가 `localhost:8080`으로 고정되어, 컨테이너 안에서는 Nginx 자신을 가리킴.<br>
> **해결**: 다른 요청과 같은 `backend` 업스트림을 바라보도록 수정.

> **배포를 반복하며 쌓이는 Docker 리소스**<br>
> **해결**: 배포가 끝나면 사용하지 않는 이미지와 볼륨을 정리하는 단계를 스크립트에 추가.

### 2. 이미지 관리 체계 설계

게시판, 팟 인증, 코스튬 등 여러 도메인에서 이미지를 다뤄야 했는데, 테이블마다 이미지 id를 저장하는 방식은 관리가 비효율적이었습니다.

- 이미지 테이블에서 Enum 클래스와 각 테이블의 id를 활용해 S3 경로와 매핑하는 구조로 재설계했습니다.
- S3 기반 이미지 업로드·수정·삭제 기능을 게시판, 팟 인증, 코스튬 전반에 구현했습니다.

또한 QueryDSL을 적용하는 과정에서 서비스 레이어가 Repository에 직접 의존하는 구조적 문제를 발견해, 서비스 로직과 데이터 접근 로직을 명확히 분리하는 리팩토링으로 계층 구조를 개선했습니다.

### 3. 코스튬 관리 및 포인트 결제

코스튬 등록·조회·수정·삭제 CRUD를 구현하고, Toss Open API를 연동한 포인트 결제와 포인트로 코스튬을 구매하는 기능을 구현했습니다.

## 결과

- GitHub Actions CI/CD와 Blue-Green 무중단 배포로 자동 배포 환경을 구축해 배포 중 서비스 중단 문제를 해소했습니다.
- S3 기반 이미지 관리 체계와 포인트 결제, 코스튬 구매 기능을 구현했습니다.
- Git-Flow 전략과 PR 코드 리뷰를 통해 팀원 간 원활한 협업 경험을 쌓았습니다.
- 소스 코드: [GitHub 저장소](https://github.com/prgrms-web-devcourse-final-project/WEB2_3_Wooamo_BE)

# 목차

- [개요](#개요)
- [작업 요약](#작업-요약)
  - [결정 사항](#결정-사항)
  - [구성](#구성)
  - [변경 파일](#변경-파일)
  - [문서별 내용](#문서별-내용)
- [남은 일](#남은-일)

---

# 개요

- 홈서버 k8s 클러스터의 choimory-dev 프로젝트에 Kafka와 MongoDB를 추가
- 참고: Notion "홈서버 k8s 클러스터에 kafka, mongodb 추가", "Back-end" 문서
- 매니페스트, SealedSecret, ResourceQuota, README까지 작성 완료. push와 검증은 작업자가 진행

---

# 작업 요약

## 결정 사항

| 항목 | 결정 |
|---|---|
| 인스턴스 단위 | 환경(stg, prod)별 1개. 도메인은 계정(와 database, 토픽 prefix)으로 구분 |
| Kafka 설치 | Strimzi 오퍼레이터(`choimory-infra`, 차트 1.4.0) + KRaft 단일 노드(Kafka 4.4.0) |
| MongoDB 설치 | 공식 이미지 StatefulSet(`mongo:8.0.40-noble`) |
| 인증 | Kafka SCRAM-SHA-512 + ACL, MongoDB 도메인 database의 readWrite 계정 |
| 도메인 계정 관리 | Kafka `KafkaUser`, MongoDB PostSync Job, PostgreSQL `managed.roles` + `Database` CR로 전환 |
| 초기 도메인 | member |
| 접속 | 클러스터 내부 Service, tailnet 기기(MagicDNS). Kafka tailnet 리스너 유지 |
| 관리 UI | Kafka는 Kafbat UI(`kafka.infra.choimory.dev`, 로그인, prod 읽기 전용), MongoDB는 DB 접속 도구(Compass 등) |
| 범위 밖 | elasticsearch, cassandra, 스키마 레지스트리, Debezium, member-api 코드 연동 |

## 구성

```mermaid
flowchart LR
    dev["내 기기<br/>(Tailscale)"]

    subgraph infra["choimory-infra"]
        strimzi["Strimzi 오퍼레이터"]
        kafbat["Kafbat UI<br/>kafka.infra.choimory.dev"]
        igw["infra-gateway"]
        ts["Tailscale 프록시"]
    end

    subgraph env["choimory-dev-{stg,prod}"]
        kafka[["Kafka<br/>choimory-dev-kafka"]]
        eo["Entity Operator"]
        mongo[("MongoDB<br/>choimory-dev-mongodb")]
        job["도메인 계정 Job<br/>(PostSync)"]
        pg[("PostgreSQL")]
    end

    strimzi --> kafka & eo
    eo -- "KafkaUser, KafkaTopic" --> kafka
    job --> mongo
    dev --> igw --> kafbat --> kafka
    dev --> ts --> kafka & mongo
```

## 변경 파일

| 구분 | 파일 |
|---|---|
| 공용 | `infrastructure/apps/strimzi.yaml`, `infrastructure/strimzi/values.yaml`, `infrastructure/apps/kafbat-ui.yaml`, `infrastructure/kafbat-ui/{values.yaml,manifests/}` |
| Kafka | `projects/choimory-dev/kafka/{base,overlays/stg,overlays/prod}` |
| MongoDB | `projects/choimory-dev/mongodb/{base,overlays/stg,overlays/prod}` |
| PostgreSQL | `projects/choimory-dev/postgres/base/{postgres.yaml,database-member.yaml,kustomization.yaml}` |
| ApplicationSet | `projects/choimory-dev/argocd/applicationset-protected.yaml` (kafka, mongodb component) |
| ResourceQuota | `projects/choimory-dev/namespaces/overlays/{stg,prod}/kustomization.yaml` (4Gi, 5Gi) |
| 문서 | `README.md` |

## 문서별 내용

| 문서 | 내용 |
|---|---|
| [plan1.md](./plan1.md) | 클러스터·리소스 현황, 인스턴스 분리 단위, 설치 방식, Back-end 문서 반영, 접속 주소와 인증서, 관리 UI, 구현 계획 |
| [plan2.md](./plan2.md) | 작업자가 할 일, SealedSecret 생성 스크립트(계정명 입력) |
| [plan3.md](./plan3.md) | main 반영과 자동 동기화, Helm 설치 불필요, 추가 구성 요소, Tailscale·도메인 추가 작업 없음, MongoDB tailnet 주소 |
| [plan4.md](./plan4.md) | ResourceQuota 초과 발견과 수정 계획 |
| [task1.md](./task1.md) | 매니페스트 작성, 확인한 버전, SealedSecret 생성 명령, 위험 요소 |
| [task2.md](./task2.md) | 주석 규칙 점검, MongoDB 도메인 구분, SealedSecret 반영 |
| [task3.md](./task3.md) | ResourceQuota 수정, README 반영 |

---

# 남은 일

1. **커밋, push**: dev에 커밋 후 main으로 머지, push (작업자)
2. **검증** (push 후)
   - ArgoCD Application 동기화: `strimzi`, `kafbat-ui`, `choimory-dev-{stg,prod}-{kafka,mongodb,postgres,namespaces}`
   - pod와 tailnet 기기: 환경마다 `choimory-dev-kafka-<env>`, `-0`, `choimory-dev-mongodb-<env>`
   - Kafka: member 계정 송수신, 다른 prefix 토픽 접근 거부(ACL)
   - MongoDB: Compass로 member 계정 접속 (`authSource=member`)
   - Kafbat UI: `https://kafka.infra.choimory.dev` 로그인, stg·prod 전환, prod 읽기 전용
   - PostgreSQL: `managed.roles`, `Database` 전환 후 member-api 정상 동작
3. **확인이 필요한 위험 요소**: Strimzi `class: tailscale`의 기기 생성, Kafbat 설정의 `${...}` 환경변수 치환, PostgreSQL 계정·DB 인계
4. **다음 작업으로 미룬 것**: 이번에 추가한 주석을 comment.md 규칙에 맞게 정리 (task2 "규칙에서 벗어난 부분")

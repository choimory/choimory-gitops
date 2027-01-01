# 목차

- [개요](#개요)
- [클러스터 현황](#클러스터-현황)
  - [답변](#답변)
  - [현재 구조](#현재-구조)
  - [kafka, mongodb를 얹는 방식 (초안)](#kafka-mongodb를-얹는-방식-초안)
  - [tailnet으로 kafka에 붙을 때 주의할 점](#tailnet으로-kafka에-붙을-때-주의할-점)
  - [추가로 확인하고 싶은 것](#추가로-확인하고-싶은-것)
- [인스턴스 분리 단위](#인스턴스-분리-단위)
  - [답변](#답변-1)
  - [구성 예시](#구성-예시)
  - [이유](#이유)
  - [서비스별 인스턴스를 고려할 만한 경우](#서비스별-인스턴스를-고려할-만한-경우)
- [postgres 구성](#postgres-구성)
  - [답변](#답변-2)
  - [현재 postgres 구성](#현재-postgres-구성)
  - [한계: 서비스를 추가하는 방법이 아직 없음](#한계-서비스를-추가하는-방법이-아직-없음)
  - [정리된 방향](#정리된-방향)
- [인스턴스 분리 확정](#인스턴스-분리-확정)
  - [답변](#답변-3)
  - [지금까지 확정된 내용](#지금까지-확정된-내용)
  - [남은 결정 사항](#남은-결정-사항)
- [리소스 현황](#리소스-현황)
  - [답변](#답변-4)
  - [현재 리소스](#현재-리소스)
  - [할당 제안](#할당-제안)
    - [kafka](#kafka)
    - [mongodb](#mongodb)
  - [추가 사용량 예상](#추가-사용량-예상)
  - [남은 결정 사항](#남은-결정-사항-1)
- [설치 방식](#설치-방식)
  - [답변](#답변-5)
  - [남은 결정 사항 전체](#남은-결정-사항-전체)
  - [kafka 설치 방식](#kafka-설치-방식)
  - [mongodb 설치 방식](#mongodb-설치-방식)
- [Back-end 문서 참고](#back-end-문서-참고)
  - [답변](#답변-6)
  - [문서에서 이번 작업과 관련된 내용](#문서에서-이번-작업과-관련된-내용)
  - [이미 정한 것에 미치는 영향](#이미-정한-것에-미치는-영향)
  - [남은 결정 사항 중 판단이 바뀌는 것](#남은-결정-사항-중-판단이-바뀌는-것)
  - [새로 정할 것](#새로-정할-것)
- [결정 사항 확정과 관리 UI](#결정-사항-확정과-관리-ui)
  - [답변](#답변-7)
  - [관리 UI가 하는 일](#관리-ui가-하는-일)
  - [방식 두 가지](#방식-두-가지)
    - [A. 로컬 도구 (클러스터에 설치하지 않음)](#a-로컬-도구-클러스터에-설치하지-않음)
    - [B. 웹 UI (클러스터에 설치)](#b-웹-ui-클러스터에-설치)
  - [추천](#추천)
- [접속 주소 방식](#접속-주소-방식)
  - [답변](#답변-8)
  - [현재 접속 주소](#현재-접속-주소)
  - [kafka와 mongodb에 적용하면](#kafka와-mongodb에-적용하면)
  - [5번 다시 정리](#5번-다시-정리)
- [서브도메인 단계와 인증서](#서브도메인-단계와-인증서)
  - [답변](#답변-9)
  - [인증서가 두 종류](#인증서가-두-종류)
  - [결론](#결론)
- [관리 UI 다시 설명](#관리-ui-다시-설명)
  - [답변](#답변-10)
  - [왜 필요한가](#왜-필요한가)
  - [선택지](#선택지)
  - [각각의 도구](#각각의-도구)
  - [정리](#정리)
- [관리 UI 확정과 최종 스펙](#관리-ui-확정과-최종-스펙)
  - [답변](#답변-11)
  - [최종 스펙](#최종-스펙)
  - [확인 한 가지](#확인-한-가지)
- [관리 UI 정리](#관리-ui-정리)
  - [답변](#답변-12)
- [구현 계획](#구현-계획)
  - [답변](#답변-13)
  - [구현 단계](#구현-단계)
    - [1. Strimzi operator 설치](#1-strimzi-operator-설치)
    - [2. kafka 인스턴스](#2-kafka-인스턴스)
    - [3. mongodb 인스턴스](#3-mongodb-인스턴스)
    - [4. postgres 선언적 계정 관리로 전환](#4-postgres-선언적-계정-관리로-전환)
    - [5. protected ApplicationSet에 component 추가](#5-protected-applicationset에-component-추가)
    - [6. Kafbat UI](#6-kafbat-ui)
    - [7. 서버에서 직접 할 작업](#7-서버에서-직접-할-작업)
    - [8. 검증](#8-검증)
    - [범위 밖](#범위-밖)
  - [확인 사항](#확인-사항)
- [Kafbat UI 설정 확정](#kafbat-ui-설정-확정)
  - [답변](#답변-14)
  - [Kafbat UI 설정](#kafbat-ui-설정)
  - [다음 순서](#다음-순서)

---

# 개요

- https://app.notion.com/p/k8s-kafka-mongodb-44887e6bf65280d1ad35dac9db830787?source=copy_link
- 홈서버 k8s 클러스터에 kafka, mongodb 추가 작업 진행
- 참고
  - https://app.notion.com/p/PC-3fe87e6bf6528071ad2af10621fab4dc?source=copy_link (홈서버 미니PC 세팅)
  - 기존 작업: k8s 구축 작업(k8s-setup), 도메인 연동 작업(domain-connect)

---

# 클러스터 현황

> 일단 kube 클러스터 현황 잠깐 보여줄게
>
> ```
> choimory@choimory-server:~$ kube get ns
> NAME                STATUS   AGE
> choimory-dev-prod   Active   51d
> choimory-dev-stg    Active   51d
> choimory-infra      Active   46d
> cilium-secrets      Active   52d
> default             Active   52d
> kube-node-lease     Active   52d
> kube-public         Active   52d
> kube-system         Active   52d
> choimory@choimory-server:~$ kube get pod -n choimory-dev-stg
> NAME                                       READY   STATUS    RESTARTS      AGE
> choimory-dev-front-6747d9b8b4-9pklt        1/1     Running   0             91m
> choimory-dev-member-api-5f8977d587-mvckq   1/1     Running   4 (16d ago)   43d
> choimory-dev-postgres-1                    1/1     Running   2 (16d ago)   43d
> choimory-dev-redis-0                       1/1     Running   2 (16d ago)   43d
> choimory@choimory-server:~$ kube get pod -n choimory-dev-prod
> NAME                                       READY   STATUS    RESTARTS      AGE
> choimory-dev-front-5bddcc6c5f-kngnc        1/1     Running   2 (16d ago)   46d
> choimory-dev-member-api-5987b44fcc-9mqkr   1/1     Running   4 (16d ago)   43d
> choimory-dev-postgres-1                    1/1     Running   2 (16d ago)   43d
> choimory-dev-redis-0                       1/1     Running   2 (16d ago)   43d
> choimory@choimory-server:~$ kube get pod -n choimory-infra
> NAME                                                READY   STATUS    RESTARTS      AGE
> argocd-application-controller-0                     1/1     Running   2 (16d ago)   44d
> argocd-applicationset-controller-6666796d88-8k8hm   1/1     Running   2 (16d ago)   44d
> argocd-redis-5fc69b46c8-frrck                       1/1     Running   2 (16d ago)   46d
> argocd-repo-server-589b795988-2tt48                 1/1     Running   2 (16d ago)   44d
> argocd-server-689989fd78-fdf4d                      1/1     Running   2 (16d ago)   44d
> cert-manager-6495489497-cjjm6                       1/1     Running   2 (16d ago)   44d
> cert-manager-cainjector-56ff59b55d-2wnmt            1/1     Running   2 (16d ago)   44d
> cert-manager-webhook-cb9b94777-h89tn                1/1     Running   2 (16d ago)   44d
> choimory-cloudflared-7fb5d945df-gxng4               1/1     Running   4 (16d ago)   45d
> cloudnative-pg-75f945f846-lczns                     1/1     Running   2 (16d ago)   46d
> envoy-gateway-65c678d44b-hwz22                      1/1     Running   2 (16d ago)   46d
> gateway-proxy-754fc67dd4-kjgz5                      2/2     Running   4 (16d ago)   45d
> infra-gateway-proxy-78cf444596-t24cr                2/2     Running   4 (16d ago)   44d
> local-path-provisioner-54745b98cf-24r7m             1/1     Running   2 (16d ago)   46d
> metrics-server-55c6b8755f-f26l9                     1/1     Running   2 (16d ago)   46d
> operator-6c7556c5ff-dmm5c                           1/1     Running   3 (16d ago)   44d
> sealed-secrets-controller-5b56d98858-wbm4r          1/1     Running   2 (16d ago)   46d
> ts-choimory-dev-postgres-tailnet-cdzsg-0            1/1     Running   3 (16d ago)   43d
> ts-choimory-dev-postgres-tailnet-fvn9v-0            1/1     Running   2 (16d ago)   43d
> ts-choimory-dev-redis-tailnet-g7gqq-0               1/1     Running   2 (16d ago)   44d
> ts-choimory-dev-redis-tailnet-twqvf-0               1/1     Running   3 (16d ago)   44d
> ts-infra-gateway-proxy-9nwld-0                      1/1     Running   3 (16d ago)   44d
> choimory@choimory-server:~$
> ```

## 답변

클러스터 현황이 저장소 매니페스트와 그대로 맞는다. 이 구조에 kafka와 mongodb를 어떻게 얹을지 정리한다.

## 현재 구조

- **네임스페이스**: 서비스는 `choimory-dev-stg`와 `choimory-dev-prod` 두 곳에 postgres와 redis가 각각 하나씩 있다. 공용 도구는 `choimory-infra`에 모여 있다.
- **데이터 계층 관리 방식**
  - postgres는 `choimory-infra`의 CloudNativePG operator가 관리한다.
  - redis는 operator 없이 StatefulSet 하나로 띄운다.
  - 둘 다 `choimory-dev-protected` ApplicationSet으로 배포된다. `prune: false`에 `preserveResourcesOnDeletion`이 걸려 있어 매니페스트를 지워도 데이터가 남는다.
- **tailnet 접속**: `*-tailnet` Service(`loadBalancerClass: tailscale`)를 만들면 Tailscale operator가 기기로 노출한다. 환경마다 하나씩이라 `ts-*` pod가 4개 떠 있다.
- **스토리지**: `local-path-choimory-dev` StorageClass를 쓴다.

## kafka, mongodb를 얹는 방식 (초안)

기존 패턴을 그대로 따르는 안.

| 항목 | kafka | mongodb |
|---|---|---|
| operator | Strimzi를 `infrastructure/strimzi`에 두고 `choimory-infra`에서 실행 | 선택지 두 가지: ① redis처럼 StatefulSet ② operator (MongoDB Community Operator 등) |
| 인스턴스 | `projects/choimory-dev/kafka`, KRaft 단일 노드, base/overlays(stg·prod) | `projects/choimory-dev/mongodb`, 단일 노드, base/overlays(stg·prod) |
| 배포 | `choimory-dev-protected`의 component에 추가 | 같음 |
| 접속 | 클러스터 내부 Service와 tailnet Service | 같음 |
| 시크릿 | SealedSecret | 같음 |

추천

- **kafka**: Strimzi 추천. KRaft 설정, 리스너, 토픽과 사용자 관리를 CRD로 할 수 있어서 직접 StatefulSet을 짜는 것보다 훨씬 수월하다.
- **mongodb**: 단일 노드라면 redis처럼 StatefulSet 추천. operator는 replica set을 전제로 해서 단일 노드 홈서버에는 과하다.

## tailnet으로 kafka에 붙을 때 주의할 점

kafka 클라이언트는 처음 접속한 뒤 브로커가 알려주는 `advertised.listeners` 주소로 다시 접속한다. 그래서 tailnet으로 접속하려면 Strimzi에 외부 리스너를 따로 두고, 그 주소를 tailnet 기기 이름으로 광고하게 설정해야 한다. redis나 postgres처럼 Service 하나만 노출해서는 동작하지 않는다.

## 추가로 확인하고 싶은 것

1. **리소스 여유**: 한 환경에 kafka가 1GB 안팎, mongodb가 0.5~1GB 정도 메모리를 쓴다. stg와 prod 둘 다 띄우면 여유가 얼마나 남는지 봐야 한다.
   ```
   kube top node
   kube top pod -A --sort-by=memory | head -20
   free -h
   df -h /data
   ```
2. **용도**: 어떤 서비스가 kafka와 mongodb를 쓸 예정인지 (member-api의 이벤트 발행인지, 새 API인지 등). stg와 prod 모두에 필요한지, 관리 UI(kafka-ui, mongo-express)도 필요한지.

---

# 인스턴스 분리 단위

> kafka와 mongodb는 통합으로 choimory-dev-stg, prod로만 분리해서 프로필별 하나만 쓰는게 좋을까? 아니면 서비스별로 쓰는게 좋을까? choimory-dev-member, choimory-dev-blog 이런식으로

## 답변

환경별로 인스턴스를 하나씩 두고, 그 안에서 서비스별로 나누는 방식을 추천한다. postgres도 이미 이렇게 되어 있다. 환경마다 `choimory-dev-postgres` 클러스터가 하나 있고, member는 `choimory-dev-postgres-member` 전용 계정으로 분리돼 있다. kafka와 mongodb도 같은 방식으로 맞추면 된다.

## 구성 예시

| | 인스턴스 | 서비스별 분리 단위 |
|---|---|---|
| kafka | `choimory-dev-kafka` (stg와 prod에 하나씩) | 토픽 이름 앞에 서비스명을 붙임(`member.*`, `blog.*`) + 서비스별 KafkaUser와 ACL |
| mongodb | `choimory-dev-mongodb` (stg와 prod에 하나씩) | 서비스별 database와 계정(`member`, `blog`) |

## 이유

1. **kafka는 서비스끼리 공유하는 것이 본래 용도다.** member가 발행한 이벤트를 blog가 구독하는 식으로 서비스 사이를 잇는 게 kafka의 핵심 역할이다. 서비스마다 클러스터를 따로 두면 서비스 간 이벤트를 주고받을 수 없어서, 결국 클러스터를 잇는 작업(MirrorMaker 등)이 추가로 필요해진다.
2. **리소스가 부족하다.**
   - kafka는 브로커 하나가 JVM이라 최소 0.5~1GB를 쓴다.
   - 서비스별로 나누면 필요한 인스턴스 수가 "서비스 수 × 2(환경)"로 늘어난다. 서비스가 2개면 kafka 4개, mongodb 4개다.
   - 미니PC 한 대에서는 감당하기 어렵다.
3. **관리 부담이 커진다.** 인스턴스가 늘어나는 만큼 관리할 것도 같이 늘어난다.
   - SealedSecret과 tailnet 기기
   - 백업, 버전 업그레이드
   - protected ApplicationSet의 component
4. **"서비스마다 DB를 따로"라는 원칙은 데이터 소유권을 나누라는 뜻이다.** 인스턴스를 물리적으로 나누라는 뜻은 아니다.
   - 서비스가 자기 database와 토픽에만 접근할 수 있도록 계정과 ACL로 막으면 충분하다.
   - 접속 정보도 서비스별로 따로 갖게 되므로, 나중에 한 서비스만 떼어내 전용 인스턴스로 옮기기도 쉽다.

## 서비스별 인스턴스를 고려할 만한 경우

- 특정 서비스의 트래픽이나 데이터가 커서 다른 서비스에 영향을 줄 때
- 서비스마다 버전, 설정, 백업 주기가 달라야 할 때
- 장애가 다른 서비스로 번지는 것을 반드시 막아야 할 때

지금 규모에서는 해당하지 않으므로, 먼저 통합으로 시작했다가 필요해질 때 그 서비스만 분리하는 방식이 좋다.

---

# postgres 구성

> kafka는 통합 메시지니까 프로필별로 두는게 맞는거 같아. postgres는 어떻게 되어있지?

## 답변

postgres도 kafka와 같은 구조다. 환경마다 클러스터가 하나 있고, 서비스는 그 안에서 database와 계정으로 나눈다.

## 현재 postgres 구성

| 항목 | 내용 |
|---|---|
| 인스턴스 | 환경(stg, prod)마다 CNPG `Cluster` `choimory-dev-postgres`가 하나씩, `instances: 1` |
| 서비스 분리 | database `member`, 계정 `choimory_dev_member` (`projects/choimory-dev/postgres/base/postgres.yaml`) |
| 계정 비밀번호 | overlay의 SealedSecret `choimory-dev-postgres-member`에서 읽음 |
| 접속 | 클러스터 안에서는 `choimory-dev-postgres-rw`, tailnet에서는 `choimory-dev-postgres-stg`/`-prod` 기기 |
| 환경별 차이 | stg는 메모리 제한 256Mi·저장 크기 5Gi, prod는 메모리 제한 512Mi·저장 크기 10Gi |

base 주석에도 "계정은 도메인별로 둔다(choimory_dev_{도메인})"라고 적혀 있어서, 처음부터 환경별 인스턴스 하나에 서비스별 계정을 두는 방향으로 설계된 것이다.

## 한계: 서비스를 추가하는 방법이 아직 없음

지금은 `bootstrap.initdb`로 member만 만들었다. initdb에는 두 가지 제약이 있다.

- 클러스터를 처음 만들 때 딱 한 번만 실행된다.
- database도 하나만 만들 수 있다.

그래서 blog 같은 서비스를 추가하려면 CNPG의 선언적 관리 기능을 써야 한다.

- `spec.managed.roles`: 서비스별 계정(예: `choimory_dev_blog`)을 선언한다. 비밀번호는 SealedSecret에서 읽는다.
- `Database` CRD: 서비스별 database(예: `blog`)를 선언한다.

kafka를 Strimzi로 띄우면 `KafkaUser`와 `KafkaTopic`으로 서비스를 추가하게 되므로, postgres도 이렇게 바꾸면 "서비스 추가 = 리소스 몇 개 추가"로 방식이 맞춰진다. 이번 작업 범위에 넣을지, 나중에 blog를 만들 때 할지는 결정 필요.

## 정리된 방향

| | 인스턴스 | 서비스 분리 |
|---|---|---|
| postgres | 환경별 1개 (기존) | database와 계정 |
| redis | 환경별 1개 (기존) | 지금은 member 전용 (ACL 계정 1개) |
| kafka | 환경별 1개 (신규) | 토픽 이름 앞에 서비스명 + KafkaUser ACL |
| mongodb | ? | ? |

mongodb도 postgres처럼 환경별로 하나를 두고 서비스별 database와 계정으로 나누는 방식을 추천한다.

---

# 인스턴스 분리 확정

> 그렇게 하자

## 답변

mongodb도 환경별로 하나를 두고, 서비스별 database와 계정으로 나누는 방식으로 정했다.

## 지금까지 확정된 내용

| | 인스턴스 | 서비스 분리 | 배포 방식 |
|---|---|---|---|
| kafka | 환경(stg, prod)별 1개 `choimory-dev-kafka` | 토픽 이름 앞에 서비스명 + KafkaUser ACL | Strimzi operator(`infrastructure/strimzi`) + KRaft 단일 노드 |
| mongodb | 환경(stg, prod)별 1개 `choimory-dev-mongodb` | 서비스별 database와 계정 | StatefulSet (redis와 같은 방식) |

두 가지 모두 공통으로 기존 방식을 따른다.

- `choimory-dev-protected` ApplicationSet의 component로 배포
- 클러스터 내부 Service와 tailnet Service로 접속
- 시크릿은 SealedSecret
- 스토리지는 `local-path-choimory-dev`

## 남은 결정 사항

1. **리소스 할당**: stg와 prod의 메모리, 저장 크기를 정해야 한다. 아래 결과를 확인한다.
   ```
   kube top node
   kube top pod -A --sort-by=memory | head -20
   free -h
   df -h /data
   ```
2. **초기 서비스**: 처음 만들 database, 계정, 토픽이 member뿐인지, blog도 같이 만드는지.
3. **관리 UI**: kafka-ui, mongo-express가 필요한지. tailnet에서 Compass나 Offset Explorer 같은 로컬 도구로 접속할 수 있으니 없어도 된다.
4. **postgres 선언적 계정 관리(`managed.roles`, `Database` CRD)**: 이번 작업 범위에 넣을지.
5. **mongodb 초기 계정 생성 방식**: 공식 이미지의 `MONGO_INITDB_*`는 root 계정만 만든다. 서비스 계정은 init 스크립트(ConfigMap)로 만들지, 직접 만들지.

---

# 리소스 현황

> ```
> choimory@choimory-server:~$ kube top node
> kube top pod -A --sort-by=memory | head -20
> free -h
> df -h /data
> NAME              CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   
> choimory-server   389m         2%       8775Mi          56%         
> NAMESPACE           NAME                                                CPU(cores)   MEMORY(bytes)   
> kube-system         kube-apiserver-choimory-server                      67m          1241Mi          
> choimory-dev-prod   choimory-dev-member-api-5987b44fcc-9mqkr            3m           420Mi           
> choimory-dev-stg    choimory-dev-member-api-5f8977d587-mvckq            3m           411Mi           
> choimory-infra      argocd-application-controller-0                     3m           357Mi           
> kube-system         cilium-kzfj8                                        31m          272Mi           
> kube-system         kube-controller-manager-choimory-server             16m          96Mi            
> choimory-dev-stg    choimory-dev-front-6747d9b8b4-9pklt                 1m           93Mi            
> kube-system         etcd-choimory-server                                38m          88Mi            
> choimory-dev-prod   choimory-dev-postgres-1                             6m           84Mi            
> choimory-infra      argocd-repo-server-589b795988-2tt48                 2m           78Mi            
> choimory-dev-stg    choimory-dev-postgres-1                             5m           73Mi            
> choimory-dev-prod   choimory-dev-front-5bddcc6c5f-kngnc                 1m           68Mi            
> choimory-infra      envoy-gateway-65c678d44b-hwz22                      2m           62Mi            
> choimory-infra      argocd-server-689989fd78-fdf4d                      1m           60Mi            
> kube-system         cilium-operator-6c4c574b46-pfvdj                    7m           53Mi            
> choimory-infra      infra-gateway-proxy-78cf444596-t24cr                8m           52Mi            
> choimory-infra      gateway-proxy-754fc67dd4-kjgz5                      8m           52Mi            
> choimory-infra      cert-manager-cainjector-56ff59b55d-2wnmt            2m           51Mi            
> kube-system         kube-scheduler-choimory-server                      7m           48Mi            
>                total        used        free      shared  buff/cache   available
> Mem:            26Gi       8.6Gi       4.9Gi       745Mi        14Gi        18Gi
> Swap:             0B          0B          0B
> Filesystem                         Size  Used Avail Use% Mounted on
> /dev/mapper/ubuntu--vg-ubuntu--lv  466G  126G  321G  29% /
> choimory@choimory-server:~$
> ```

## 답변

리소스는 충분하다. 아래처럼 할당하면 stg와 prod 모두 여유 있게 띄울 수 있다.

## 현재 리소스

| 항목 | 값 | 판단 |
|---|---|---|
| 물리 메모리 | 26Gi 중 사용 8.6Gi, 가용(available) 18Gi | 여유 많음 |
| k8s pod 메모리 합계 | 약 3.5Gi (apiserver 1.2Gi, member-api 2개 0.8Gi, argocd 0.5Gi 등) | 사용량의 나머지는 4차에서 구축한 홈서버 앱으로 보임 |
| 디스크 | `/`에서 321G 남음. `/data`는 별도 마운트가 아니고 루트 파일시스템에 있음 | 여유 많음 |
| CPU | 389m (2%) | 문제 없음 |

하나 확인할 점이 있다. `kube top node`에서 8775Mi가 56%로 나온다. 이 비율로 거꾸로 계산하면 k8s가 쓸 수 있다고 보는 메모리(allocatable)는 약 15Gi다. 실제 메모리는 26Gi이므로, kubelet 예약 설정 등으로 약 11Gi가 빠져 있을 수 있다. 또 스케줄링은 실제 사용량이 아니라 pod의 requests 합계로 판단한다. 그래서 아래 결과도 확인해두면 좋다.

```
kube describe node choimory-server | grep -A 8 -E "Capacity|Allocatable|Allocated resources"
```

## 할당 제안

### kafka

Strimzi, KRaft 단일 노드. broker와 controller 역할을 한 노드가 겸한다.

| | JVM heap | requests / limits 메모리 | 저장 크기 | 보존 정책 |
|---|---|---|---|---|
| stg | 384m | 512Mi / 768Mi | 5Gi | 3일 |
| prod | 512m | 768Mi / 1Gi | 10Gi | 7일 |

- kafka의 requests와 limits 외에 Strimzi 부가 구성 요소가 메모리를 더 쓴다.
  - **Strimzi operator**: 약 300Mi, `choimory-infra`에 하나만 둔다.
  - **Entity Operator**: 환경마다 하나씩, 약 300~400Mi. KafkaTopic과 KafkaUser CRD를 처리하는 구성 요소라, 서비스별 토픽과 ACL을 선언적으로 관리하려면 필요하다.
- 보존 정책은 디스크가 무한정 늘지 않도록 `retention.ms`로 거는 것이다. local-path는 저장 크기 제한을 실제로 적용하지 않아서 이렇게 따로 막아야 한다.

### mongodb

StatefulSet, 단일 노드.

| | WiredTiger 캐시 | requests / limits 메모리 | 저장 크기 |
|---|---|---|---|
| stg | 0.25GB | 256Mi / 512Mi | 5Gi |
| prod | 0.5GB | 512Mi / 1Gi | 10Gi |

- WiredTiger 캐시 크기는 `--wiredTigerCacheSizeGB`로 명시한다. 그냥 두면 mongodb가 메모리의 절반 가까이를 캐시로 잡으려 해서 limit에 걸려 OOM이 날 수 있다.

## 추가 사용량 예상

| | 예상 사용량 |
|---|---|
| Strimzi operator | ~0.3Gi |
| stg (kafka + Entity Operator + mongodb) | ~1.2Gi |
| prod (kafka + Entity Operator + mongodb) | ~1.8Gi |
| **합계** | **~3.3Gi** |

가용 18Gi에서 3~4Gi를 더 쓰는 정도라 stg와 prod를 모두 띄워도 괜찮다.

## 남은 결정 사항

1. **초기 서비스**: member만 만들지, blog도 같이 만들지
2. **관리 UI**: kafka-ui, mongo-express가 필요한지
3. **postgres 선언적 계정 관리(`managed.roles`, `Database` CRD)**: 이번 작업 범위에 넣을지
4. **mongodb 서비스 계정 생성 방식**: init 스크립트로 만들지, 직접 만들지

---

# 설치 방식

> 이제 stateful 뭐 이런 설치방식 결정만 남은건가?

## 답변

설치 방식 말고도 몇 가지가 더 남아 있다. 설치 방식은 앞에서 추천안(Strimzi, StatefulSet)을 확정표에 적어두긴 했지만, 명시적으로 확인받은 적은 없어서 여기서 정하고 간다.

## 남은 결정 사항 전체

| # | 항목 | 추천 |
|---|---|---|
| 1 | kafka 설치 방식 | Strimzi operator |
| 2 | mongodb 설치 방식 | StatefulSet |
| 3 | 리소스 할당안 (리소스 현황의 할당 제안) | 제안대로 |
| 4 | 초기 서비스 | member만 만들지, blog도 같이 만들지 |
| 5 | 관리 UI (kafka-ui, mongo-express) | 없이 시작하고, 로컬 도구로 tailnet 접속 |
| 6 | postgres 선언적 계정 관리 | 선택 |
| 7 | mongodb 서비스 계정 생성 방식 | init 스크립트 (2번을 StatefulSet으로 정할 때) |

## kafka 설치 방식

| 방식 | 장점 | 단점 |
|---|---|---|
| **Strimzi operator** (추천) | KRaft, 리스너, 토픽, 사용자, ACL을 CRD로 선언할 수 있음. tailnet용 외부 리스너의 `advertised` 주소 설정도 간단함. CNCF 프로젝트라 관리가 활발함 | Entity Operator 때문에 환경마다 메모리가 300~400Mi 더 듦 |
| StatefulSet 직접 작성 (`apache/kafka` 이미지) | 가장 가벼움. redis와 같은 방식 | KRaft 설정, 리스너 2개, 인증과 ACL, 토픽 생성을 모두 손으로 해야 함 |
| Bitnami Helm 차트 | 예전에는 가장 흔했음 | 2025년에 Bitnami 무료 이미지 정책이 바뀌어 지금은 추천하지 않음 |

kafka는 리스너와 인증 설정이 까다롭고, 서비스별 ACL까지 손으로 관리해야 한다. 그래서 postgres에 CNPG를 쓴 것처럼 operator를 쓰는 편이 낫다. Strimzi 설치는 cloudnative-pg와 같은 방식으로 한다. `infrastructure/strimzi/values.yaml`을 두고, `infrastructure/apps/strimzi.yaml` Application에서 Helm 차트로 설치한다.

## mongodb 설치 방식

| 방식 | 장점 | 단점 |
|---|---|---|
| **StatefulSet** (추천) | redis와 같은 방식이라 구조가 단순하고 가벼움 | 서비스 계정 생성, 백업을 직접 챙겨야 함 |
| MongoDB 공식 operator (Community Operator, 현재 MCK) | 사용자를 CRD로 관리할 수 있음 | replica set이 전제라 단일 노드에서는 구성이 과함. operator 메모리도 추가로 듦 |
| Percona operator | 백업 기능이 강력함 | 단일 노드 홈서버에는 너무 무거움 |

mongodb는 kafka만큼 설정이 복잡하지 않다. 단일 노드라면 StatefulSet과 init 스크립트만으로 충분하다.

---

# Back-end 문서 참고

> https://app.notion.com/p/Back-end-30587e6bf65280ff8226d25b659c13ad?v=44887e6bf65280acade4000c3d97f135&source=copy_link 이것도 한번 참고해보고

## 답변

Back-end 문서를 읽었다. 지금까지의 결정을 뒷받침하는 내용이 많고, 남은 결정 사항 몇 개는 판단이 바뀐다.

## 문서에서 이번 작업과 관련된 내용

- **kafka**: 모든 도메인이 기본으로 queue(kafka) 모듈을 가진다. api-gateway를 뺀 member, board, blog, career, feed, archive, game, sender, noti 9개.
  - 용도 1: 즉시 응답이 필요 없지만 유실은 없어야 하는 내부 비동기 호출
  - 용도 2: CQRS에서 command DB와 query DB를 동기화
- **mongodb**: member, blog, career, noti 4개 도메인이 쓴다.
- **클라이언트 언어가 다양함**: spring-kafka(Java/Kotlin), Nest kafka transport, kafka-clients(ktor), franz-go, confluent-kafka(Python)
- **나중에 추가될 저장소**: elasticsearch(board, feed, archive, game), cassandra(sender)

## 이미 정한 것에 미치는 영향

- **환경별 인스턴스 1개**: 맞는 결정으로 보인다. kafka는 9개 도메인을 잇는 공용 메시지 통로이고, mongodb는 4개 도메인이 나눠 쓴다. 서비스별로 인스턴스를 두면 kafka 18개, mongodb 8개가 되어 감당할 수 없다.
- **Strimzi**: 더 확실해졌다.
  - 도메인이 9개라 토픽과 ACL을 손으로 관리하기 어렵다. `KafkaTopic`과 `KafkaUser` CRD로 선언하는 편이 낫다.
  - CQRS 동기화를 나중에 CDC(Debezium)로 하게 되면 Strimzi의 `KafkaConnect` CRD를 그대로 쓸 수 있다.
- **mongodb StatefulSet**: 그대로 괜찮다. 다만 계정 생성 방식(7번)은 바꿔야 한다.

## 남은 결정 사항 중 판단이 바뀌는 것

| # | 항목 | 바뀐 판단 |
|---|---|---|
| 6 | postgres 선언적 계정 관리 | postgres를 거의 모든 도메인이 쓴다. 도메인이 늘 때마다 Cluster를 다시 만들 수는 없으므로 **이번 작업에 넣는 것을 추천**. `managed.roles`와 `Database` CRD로 바꾸면 kafka(KafkaUser), mongodb와 방식이 맞춰진다 |
| 7 | mongodb 계정 생성 | init 스크립트는 데이터 디렉토리가 비어 있을 때 한 번만 실행된다. 4개 도메인이 순차적으로 추가되므로 맞지 않는다. 대신 **ArgoCD PostSync Job**을 추천. 동기화할 때마다 ConfigMap에 적힌 계정 목록대로 "없으면 만들고 있으면 넘어가는" 스크립트를 돌린다 |
| 4 | 초기 서비스 | 지금 실제로 있는 건 member-api뿐이므로 **member만 만들기**를 추천. 나머지는 도메인을 만들 때 계정, 토픽, DB를 한 세트로 추가한다 |

## 새로 정할 것

1. **kafka 인증 방식**: SCRAM-SHA-512 추천. 위 5개 클라이언트가 모두 지원하고, Strimzi `KafkaUser`로 만들면 비밀번호가 Secret으로 자동 생성된다.
   - 리스너는 두 개를 둔다. 클러스터 내부용(9092)과 tailnet용 외부 리스너.
   - 둘 다 SCRAM 인증을 켜서 도메인별 ACL이 적용되게 한다.
2. **유실 방지의 한계**: 브로커가 하나라 복제본이 없다. 그래서 디스크 장애가 나면 메시지 유실을 막을 수 없다.
   - 단일 노드 홈서버에서는 어쩔 수 없는 부분이다.
   - 앱 쪽에서 `acks=all`, 멱등 프로듀서, 필요하면 outbox 패턴을 쓰는 것으로 보완한다. 이건 백엔드 규칙으로 가져갈 내용이다.
3. **범위 밖으로 둘 것**
   - elasticsearch, cassandra: 메모리를 꽤 쓰므로(ES는 1~2GB) 도입할 때 리소스를 다시 본다.
   - 스키마 레지스트리: 여러 언어가 같은 메시지 형식을 써야 하므로 나중에 검토한다.
   - Debezium(CDC): CQRS 동기화 방식을 정할 때 검토한다.

1~2번(Strimzi, StatefulSet)은 그대로 확정하는 것을 추천하고, 4·6·7번은 위처럼 바뀐 판단으로 간다.

---

# 결정 사항 확정과 관리 UI

> 1,2,는 그대로가고, 4,6,7은 위에서 말한 바뀐 판단으로 가고, 3도 추천대로, 5는 설명 필요함

## 답변

1·2·3·4·6·7번을 확정했다.

- 1: kafka는 Strimzi operator
- 2: mongodb는 StatefulSet
- 3: 리소스 할당은 리소스 현황의 할당 제안대로
- 4: 초기 서비스는 member만
- 6: postgres 선언적 계정 관리(`managed.roles`, `Database` CRD)를 이번 작업에 포함
- 7: mongodb 서비스 계정은 ArgoCD PostSync Job으로 생성

5번 관리 UI는 아래와 같다.

## 관리 UI가 하는 일

kafka와 mongodb 안을 눈으로 보는 도구다. 없어도 운영은 되지만, 개발하거나 장애를 확인할 때 편하다.

| | 주로 보는 것 |
|---|---|
| kafka | 토픽 목록과 설정, 토픽에 쌓인 메시지 내용, 컨슈머 그룹별 지연(lag, 아직 처리하지 못한 메시지 수), 브로커 상태 |
| mongodb | database와 컬렉션 목록, 문서 조회·수정, 인덱스, 쿼리 실행 |

postgres도 지금 전용 UI 없이 tailnet으로 DBeaver 같은 로컬 도구에서 붙고 있다. 그것과 같은 선택이다.

## 방식 두 가지

### A. 로컬 도구 (클러스터에 설치하지 않음)

- tailnet에 붙은 맥북이나 데스크톱에서 직접 접속한다. kafka는 어차피 tailnet용 외부 리스너를 만들기로 했으므로 바로 쓸 수 있다.
- mongodb: **MongoDB Compass**. 공식 무료 도구이고, 웹 UI보다 기능이 많다.
- kafka: **Offset Explorer**(개인 사용 무료), Conduktor Desktop 등. 다만 kafka 데스크톱 도구들은 무료 범위가 제한적이거나 사용성이 떨어지는 편이다.

### B. 웹 UI (클러스터에 설치)

- `choimory-infra`에 하나를 띄우고, argocd처럼 infra-gateway 뒤에 둔다. infra-gateway는 tailnet에만 열려 있으므로 외부에는 노출되지 않는다.
- 주소는 기존 규칙대로 `*.infra.choimory.dev`를 쓴다. 예: `kafka.infra.choimory.dev`
- 선택지
  - kafka: **Kafbat UI**. 흔히 말하는 kafka-ui는 원래 provectus 프로젝트였는데, 관리가 멈춰서 지금은 fork인 Kafbat이 이어가고 있다. 메모리는 약 300~400Mi.
  - mongodb: **mongo-express**. 기능이 단순하고 과거에 보안 이슈가 있었다. Compass보다 나은 점이 거의 없다.
- 웹 UI 하나로 stg와 prod 클러스터를 모두 등록해 전환하며 볼 수 있다.
- 대신 UI가 kafka에 접속할 계정이 환경마다 필요하고, 그 비밀번호를 `choimory-infra` 네임스페이스로도 가져와야 해서 시크릿 관리가 조금 늘어난다. KafkaUser 비밀번호를 SealedSecret으로 지정하고, 같은 값을 `choimory-infra`에도 하나 더 두는 방식이다.

## 추천

| | 추천 | 이유 |
|---|---|---|
| mongodb | **A. Compass** | mongo-express는 얻는 게 없음 |
| kafka | **B. Kafbat UI**를 이번 작업에 포함 | 도메인 9개가 이벤트를 주고받게 되면 어느 토픽에 무엇이 쌓였는지, 어느 컨슈머가 밀렸는지를 자주 확인하게 됨. 이건 웹 UI가 가장 편함 |

이번 작업을 가볍게 가져가고 싶다면 kafka도 일단 A로 시작하고, 실제로 이벤트를 주고받는 도메인이 생길 때 Kafbat을 추가해도 된다.

---

# 접속 주소 방식

> postgres db는 별도의 도메인이 있던가 tailscale 도메인쓰던가 기억이 안남
> argocd는 별도의 도메인 설정을 했었음 argocd.infra.choimory.dev

## 답변

기록을 찾아보니 postgres는 별도 도메인 없이 Tailscale 기기 이름(MagicDNS)을 쓴다. argocd는 `argocd.infra.choimory.dev`가 맞다.

## 현재 접속 주소

| 대상 | 주소 | 방식 |
|---|---|---|
| postgres | `choimory-dev-postgres-stg`, `choimory-dev-postgres-prod` (전체 이름은 `*.<TAILNET>.ts.net`) | Service를 tailnet 기기로 직접 노출 |
| redis | `choimory-dev-redis-stg`, `choimory-dev-redis-prod` | 같음 |
| argocd | `argocd.infra.choimory.dev` | infra-gateway(tailnet 전용)가 와일드카드 인증서 `*.infra.choimory.dev`로 HTTPS를 받아 이름별로 전달 |

근거는 `domain-connect/plan7.md`의 Service 출력과 `README.md`의 "접속 주소는 tailnet 기기 이름(MagicDNS)이다".

이렇게 나뉜 이유는 프로토콜 차이다.

- infra-gateway는 HTTPS 요청을 도메인 이름으로 구분해 나눠준다.
- postgres와 redis는 HTTP가 아니라 TCP 프로토콜이라 이 방식을 쓸 수 없다. 그래서 Service마다 기기를 하나씩 만드는 방식을 택했다.

## kafka와 mongodb에 적용하면

같은 기준으로 나눈다.

| 대상 | 프로토콜 | 주소 |
|---|---|---|
| mongodb | TCP | tailnet 기기 `choimory-dev-mongodb-stg` / `-prod` (postgres와 같은 방식) |
| kafka (브로커) | TCP | tailnet 기기 `choimory-dev-kafka-stg` / `-prod` |
| Kafbat UI (설치한다면) | HTTPS | `kafka.infra.choimory.dev`, argocd와 같은 방식. 와일드카드 인증서에 포함되므로 인증서 작업이 따로 필요 없음 |

kafka 브로커는 주의할 점이 하나 있다. Strimzi의 LoadBalancer 외부 리스너는 Service를 두 개 만든다.

- **bootstrap Service**: 처음 접속하는 주소
- **broker-0 Service**: 브로커 하나당 하나씩 생기는 주소

그래서 환경마다 tailnet 기기가 2개씩 생긴다. 예를 들면 `choimory-dev-kafka-stg`(bootstrap)와 `choimory-dev-kafka-stg-0`(broker). 브로커가 클라이언트에게 알려주는 주소(advertised)는 broker 기기 이름으로 설정한다. 이 부분은 구현할 때 자세히 정리한다.

## 5번 다시 정리

- **mongodb UI**: Compass로 `choimory-dev-mongodb-stg`에 접속한다. postgres를 DBeaver로 쓰는 것과 같은 방식.
- **kafka UI**: 두 가지 중에 고른다.
  - Kafbat을 `kafka.infra.choimory.dev`에 둠: argocd처럼 브라우저로 접속
  - 로컬 도구로 tailnet 기기에 직접 접속: Offset Explorer 같은 도구 사용

추천은 그대로 **mongodb는 Compass, kafka는 Kafbat UI를 이번 작업에 포함**.

---

# 서브도메인 단계와 인증서

> 무료 인증서라 서브도메인이 한단계까지밖에 안될텐데

## 답변

말씀하신 제약은 Cloudflare Universal SSL에 해당한다. infra 도구는 인증서가 달라서 `kafka.infra.choimory.dev`를 그대로 쓸 수 있다. 도메인 연동 작업(`domain-connect`) 때 이 부분을 나눠서 정리했었다.

## 인증서가 두 종류

| | 공개 서비스 (Cloudflare Tunnel) | infra 도구 (infra-gateway) |
|---|---|---|
| 예시 | `choimory.dev`, `staging-member-api.choimory.dev` | `argocd.infra.choimory.dev` |
| 인증서 | Cloudflare **Universal SSL** (Cloudflare 엣지 서버의 인증서) | cert-manager가 발급한 **Let's Encrypt 와일드카드** `*.infra.choimory.dev` |
| 적용 범위 | `*.choimory.dev`, 한 단계까지 | `*.infra.choimory.dev`, 그 아래 한 단계까지 |
| 트래픽 경로 | Cloudflare 프록시를 거침 (주황 구름) | Cloudflare는 DNS 안내만 하고, 트래픽은 tailnet으로 바로 감 (회색 구름) |

- "한 단계 제한"은 Universal SSL의 제약이다. 그래서 공개 서비스는 `staging.member-api.choimory.dev`처럼 두 단계로 쓰지 않고 `staging-member-api`처럼 하이픈으로 이었다.
  - 근거: `domain-connect/plan1.md`
- infra 도구는 Cloudflare 프록시를 거치지 않아서 Universal SSL을 쓸 수 없다. 그래서 `*.infra.choimory.dev` 와일드카드 인증서를 Let's Encrypt에서 따로 받았다.
  - 근거: `domain-connect/plan4.md`, `plan5.md`
- 이 인증서도 와일드카드라 한 단계만 덮는 건 같다. 인증서 주석에 "인프라 도구는 `*.infra.choimory.dev` 아래 한 단계 이름을 쓴다 (예: argocd, staging-<도구>)"라고 적혀 있다.
  - 근거: `infrastructure/infra-gateway/certificate.yaml`

## 결론

| 주소 | 가능 여부 |
|---|---|
| `kafka.infra.choimory.dev` | 가능. argocd와 같은 단계라 기존 인증서로 덮임 |
| `staging-kafka.infra.choimory.dev` | 가능 (환경별로 UI를 따로 둘 경우) |
| `kafka.staging.infra.choimory.dev` | 불가. 두 단계라 인증서로 덮이지 않음 |

Kafbat UI는 하나로 stg와 prod를 전환하며 볼 수 있으므로 `kafka.infra.choimory.dev` 하나면 된다. 인증서나 DNS 작업도 따로 필요 없다. `*.infra.choimory.dev` 레코드가 이미 infra-gateway를 가리키고 있으니, HTTPRoute만 추가하면 된다.

5번은 mongodb는 Compass, kafka는 Kafbat UI(`kafka.infra.choimory.dev`)로 정할지 결정 필요.

---

# 관리 UI 다시 설명

> 5번 다시 설명

## 답변

5번은 **kafka와 mongodb 안의 데이터를 무엇으로 들여다볼지** 정하는 항목이다.

## 왜 필요한가

운영 자체는 UI가 없어도 된다. 하지만 개발하다 보면 이런 것들을 확인하게 된다.

- **kafka**: member가 보낸 이벤트가 토픽에 실제로 들어갔는지, 메시지 내용이 맞는지, 어떤 컨슈머가 처리를 못 하고 밀려 있는지
- **mongodb**: 어떤 database와 컬렉션이 있는지, 저장된 문서가 맞는지

postgres는 지금 DBeaver 같은 로컬 도구로 tailnet에 접속해서 확인한다. 5번은 kafka와 mongodb에서 이 역할을 할 도구를 고르는 것이다.

## 선택지

| | 방법 | 사용 모습 | 설치 작업 |
|---|---|---|---|
| **로컬 도구** | 맥북에 프로그램을 깔고 tailnet 주소로 접속 | DBeaver로 postgres에 붙는 것과 같음 | 없음 |
| **웹 UI** | 클러스터에 UI를 띄우고 브라우저로 접속 | argocd를 `argocd.infra.choimory.dev`로 여는 것과 같음 | pod 하나 + HTTPRoute + 접속 계정 |

## 각각의 도구

**mongodb**

| 로컬 도구 | 웹 UI |
|---|---|
| **MongoDB Compass**: 공식 무료 도구이고 기능이 충분함 | mongo-express: 기능이 단순하고 과거 보안 이슈가 있었음 |

→ **Compass 추천**. 웹 UI를 둘 이유가 없다.

**kafka**

| 로컬 도구 | 웹 UI |
|---|---|
| Offset Explorer 등: 무료 범위가 제한적이고 불편한 편 | **Kafbat UI**: 토픽, 메시지, 컨슈머 지연을 한 화면에서 보기 좋음. stg와 prod를 한 UI에서 전환 가능 |

→ **Kafbat UI 추천**. 주소는 `kafka.infra.choimory.dev`이고, argocd와 같은 방식이라 기존 인증서와 DNS를 그대로 쓴다.

## 정리

- mongodb: Compass. 클러스터 작업 없음
- kafka: Kafbat UI를 `choimory-infra`에 설치하고 `kafka.infra.choimory.dev`로 접속. 메모리는 약 300~400Mi 추가

이번 작업을 줄이고 싶다면 Kafbat은 실제로 kafka를 쓰는 도메인이 생길 때 추가해도 된다.

---

# 관리 UI 확정과 최종 스펙

> mongodb는 db접속툴로 붙을거니까 postgres처럼 magicdns써도 됨
> kafka는 argocd처럼 web ui로 접속해서 보는게 좋을듯

## 답변

5번은 이렇게 정했다.

- **mongodb**: postgres처럼 tailnet 기기(MagicDNS)로 노출하고, DB 접속 도구로 붙는다.
- **kafka**: Kafbat UI를 `kafka.infra.choimory.dev`에 두고 argocd처럼 브라우저로 본다.

이제 결정 사항이 모두 정해졌다.

## 최종 스펙

| 항목 | kafka | mongodb |
|---|---|---|
| 인스턴스 | 환경(stg, prod)별 1개 `choimory-dev-kafka` | 환경(stg, prod)별 1개 `choimory-dev-mongodb` |
| 설치 방식 | Strimzi operator (`infrastructure/strimzi`, Helm) + KRaft 단일 노드 | StatefulSet |
| 서비스 분리 | 토픽 이름 앞에 도메인명 + KafkaUser(SCRAM-SHA-512) ACL | 도메인별 database와 계정 |
| 계정 관리 | `KafkaUser`, `KafkaTopic` CRD | ArgoCD PostSync Job (ConfigMap에 적힌 계정 목록대로, 없으면 만들고 있으면 넘어감) |
| 초기 서비스 | member | member |
| 리소스 (stg / prod) | heap 384m / 512m, 메모리 512Mi·768Mi / 768Mi·1Gi, 저장 5Gi / 10Gi, 보존 3일 / 7일 | 캐시 0.25GB / 0.5GB, 메모리 256Mi·512Mi / 512Mi·1Gi, 저장 5Gi / 10Gi |
| 클러스터 내부 접속 | 내부 리스너 9092 | Service 27017 |
| tailnet 접속 | 외부 리스너. 환경마다 bootstrap과 broker-0 기기 2개 | 기기 `choimory-dev-mongodb-stg` / `-prod` |
| 관리 UI | Kafbat UI (`choimory-infra`, `kafka.infra.choimory.dev`, stg와 prod 모두 등록) | DB 접속 도구 (Compass 등) |
| 배포 | `choimory-dev-protected`의 component에 추가 | 같음 |

- **함께 할 작업**: postgres를 `initdb`에서 `managed.roles`와 `Database` CRD 방식으로 전환한다. 기존 member 데이터는 유지한다.
- **범위 밖**: elasticsearch, cassandra, 스키마 레지스트리, Debezium

## 확인 한 가지

kafka의 tailnet 외부 리스너는 원래 로컬 도구로 접속하려고 넣은 것이었다. 이제 UI를 Kafbat으로 정했으니, 이 리스너는 맥북에서 앱을 로컬로 띄워 stg kafka에 붙을 때만 필요하다. postgres와 redis의 tailnet 주소도 같은 용도로 쓰고 있다면 남겨두는 것을 추천한다. 환경마다 tailnet 기기가 2개씩 늘어나는 비용이 있다. 결정 필요.

---

# 관리 UI 정리

> 그럼 mongodb는 compas, kafka는 webui임?

## 답변

맞다.

| | 보는 방법 | 접속 주소 |
|---|---|---|
| mongodb | DB 접속 도구 (Compass 추천. DBeaver, DataGrip 등도 가능) | tailnet 기기 `choimory-dev-mongodb-stg` / `-prod` (postgres와 같은 방식) |
| kafka | 웹 UI (Kafbat UI) | `kafka.infra.choimory.dev` (argocd와 같은 방식) |

mongodb는 클러스터에 UI를 설치하지 않고, 쓰는 DB 도구로 바로 붙는다. postgres를 DBeaver로 보고 있다면 mongodb도 DBeaver로 볼 수 있다. 다만 DBeaver에서 mongodb를 지원하는 건 유료 버전뿐이라, 무료로 쓰려면 Compass가 가장 무난하다.

남은 건 kafka tailnet 외부 리스너를 남겨둘지 여부. 맥북에서 앱을 로컬로 띄워 stg kafka에 붙을 때 쓰는 용도다.

---

# 구현 계획

> 남기자

## 답변

kafka의 tailnet 외부 리스너는 남기기로 했다. 이걸로 결정 사항이 모두 정해졌고, 기존 구조를 확인한 뒤 구현 계획을 정리했다.

## 구현 단계

### 1. Strimzi operator 설치

- **파일**: `infrastructure/apps/strimzi.yaml`, `infrastructure/strimzi/values.yaml`
- cloudnative-pg와 같은 방식이다.
  - Helm 차트와 values 파일을 쓴다.
  - sync-wave는 4.
  - CRD 크기가 커서 `ServerSideApply=true`를 켠다.
- `watchAnyNamespace: true`로 둔다. CNPG처럼 operator는 공용으로 하나만 두고, 인스턴스는 각 프로젝트 네임스페이스에 만드는 구조다.

### 2. kafka 인스턴스

- **위치**: `projects/choimory-dev/kafka/{base,overlays/stg,overlays/prod}`

**base**

- `Kafka`와 `KafkaNodePool`: KRaft 모드이고, 노드 1개가 controller와 broker를 겸한다.
  - 스토리지는 `local-path-choimory-dev`이고, `deleteClaim: false`로 PVC가 지워지지 않게 한다.
  - 리스너 두 개
    - 내부 9092: SCRAM 인증
    - 외부(LoadBalancer, tailscale 클래스): SCRAM 인증, advertised 주소는 tailnet 기기 이름
  - ACL을 켠다(`authorization: simple`).
  - 브로커가 하나이므로 replication factor 관련 설정은 전부 1로 둔다.
  - 토픽 자동 생성은 끈다. 토픽은 `KafkaTopic`으로 선언한다.
  - Entity Operator(Topic Operator, User Operator)를 켜고 메모리 제한을 건다.
- `KafkaUser` `member`: `member.` prefix 토픽과 컨슈머 그룹에 ACL을 준다. 비밀번호 Secret은 Strimzi가 자동으로 만든다.
- `KafkaUser` `kafbat`: 모든 토픽과 그룹의 조회 권한만 준다. 비밀번호는 SealedSecret으로 지정한다. 같은 값을 `choimory-infra`에도 둬야 하기 때문이다.
- 초기 토픽은 만들지 않는다. member가 발행할 이벤트가 정해질 때 `KafkaTopic`으로 추가한다.

**overlays**

- heap, 메모리, 저장 크기, 보존 기간(3일/7일)
- tailnet 기기 이름
- `kafbat` 비밀번호 SealedSecret

### 3. mongodb 인스턴스

- **위치**: `projects/choimory-dev/mongodb/{base,overlays/stg,overlays/prod}`

**base**

- `StatefulSet`: 공식 `mongo` 이미지, 인증 켬, `--wiredTigerCacheSizeGB`는 overlay에서 지정한다.
- `Service`와 `service-tailnet`: redis와 같은 방식이다.
- 계정 생성 Job과 ConfigMap
  - ConfigMap에 도메인별 계정 목록(`member` → database `member`)과, 없으면 만들고 있으면 넘어가는 스크립트를 둔다.
  - ArgoCD PostSync hook으로 실행한다. `BeforeHookCreation`으로 이전 Job을 지우고 다시 만든다.

**overlays**

- root 계정과 member 계정 SealedSecret
- 메모리, 캐시, 저장 크기
- tailnet 기기 이름

### 4. postgres 선언적 계정 관리로 전환

- **파일**: `projects/choimory-dev/postgres/base/`
- `Cluster`에 `spec.managed.roles`로 `choimory_dev_member`를 선언한다. 기존 Secret `choimory-dev-postgres-member`를 그대로 쓴다.
- `Database` CRD로 `member`를 선언한다. 소유자는 `choimory_dev_member`이고, `databaseReclaimPolicy: retain`으로 리소스를 지워도 DB는 남게 한다.
- 기존 DB와 계정은 그대로 인계받는 것이라 데이터는 바뀌지 않는다. `bootstrap.initdb`는 새로 만들 때만 쓰이므로 그대로 둔다.
- 적용 전에 사용 중인 CNPG 버전이 `Database` CRD를 지원하는지 확인한다.

### 5. protected ApplicationSet에 component 추가

- `applicationset-protected.yaml`에 `kafka`와 `mongodb`를 추가한다.
- prune이 꺼져 있고 삭제 시에도 리소스를 남기는 기존 보호 설정이 그대로 적용된다.

### 6. Kafbat UI

- **파일**: `infrastructure/apps/kafbat-ui.yaml`, `infrastructure/kafbat-ui/`
- Helm 차트로 설치하고, stg와 prod 클러스터를 둘 다 등록한다.
  - 내부 리스너로 접속한다. 예: `choimory-dev-kafka-kafka-bootstrap.choimory-dev-stg.svc:9092`
  - SCRAM 인증을 쓴다.
- HTTPRoute: infra-gateway의 `https` 섹션에 붙이고, 호스트는 `kafka.infra.choimory.dev`. 차트가 HTTPRoute를 지원하지 않으면 파일로 따로 추가한다.
- SealedSecret: stg와 prod의 `kafbat` 비밀번호를 둔다.

### 7. 서버에서 직접 할 작업

- `kubeseal`로 SealedSecret을 만든다. 명령은 작업 문서에 정리한다.
  - mongodb root와 member 계정 (stg, prod)
  - kafka `kafbat` 계정 (stg, prod, 그리고 `choimory-infra`)
  - Kafbat 로그인 계정 (아래 확인 사항에 따라)
- 커밋하고 push한 뒤 ArgoCD 동기화를 확인한다.

### 8. 검증

- pod 상태, PVC, tailnet 기기(환경마다 kafka 2개, mongodb 1개)
- kafka: member 계정으로 메시지를 보내고 받는 테스트, 다른 prefix 토픽에 접근하면 거부되는지(ACL) 확인
- mongodb: Compass로 접속, member 계정으로 `member` DB에만 접근되는지 확인
- postgres: 전환 후 member-api가 정상 동작하는지 확인
- Kafbat: `kafka.infra.choimory.dev`에 접속해 stg와 prod를 전환하며 보이는지 확인

### 범위 밖

- member-api 코드에서 kafka와 mongodb를 실제로 연동하는 작업. 이번에는 접속 정보(Secret)까지만 준비한다.

## 확인 사항

Kafbat UI는 기본 설정이면 로그인 없이 열린다. tailnet 안에서만 열리긴 하지만, argocd처럼 로그인을 켜고 prod 클러스터는 읽기 전용으로 두는 것을 추천한다. 그러면 UI에서 prod 토픽을 실수로 지우거나 메시지를 보내는 일을 막을 수 있다. 결정 필요.

---

# Kafbat UI 설정 확정

> kafbat ui도 제안대로 해줘

## 답변

Kafbat UI도 제안대로 정했다. 이제 분석 단계의 결정 사항이 모두 끝났다.

## Kafbat UI 설정

- **로그인**: 켠다. Kafbat의 로그인 폼 방식이고, 계정과 비밀번호는 `choimory-infra`의 SealedSecret에 둔다.
- **prod**: 읽기 전용(`readOnly: true`). 토픽 생성·삭제, 메시지 발행, 설정 변경이 UI에서 막힌다.
- **stg**: 쓰기를 허용한다. 개발하면서 테스트 메시지를 보낼 수 있다.

## 다음 순서

1. calendar를 `TASK:kafka, mongodb 추가 작업(kafka-mongodb-add)`로 바꾼다.
2. 구현 계획 1번(Strimzi operator)부터 순서대로 매니페스트를 작성한다. 작업 내용은 task1.md에 기록한다.
3. 단계마다 작성한 내용을 설명하고, 서버에서 할 작업(kubeseal, push 후 확인)을 안내한다.

---

# 목차

- [개요](#개요)
- [main 반영과 자동 동기화](#main-반영과-자동-동기화)
  - [답변](#답변)
  - [push 후 반영 순서](#push-후-반영-순서)
  - [처음에 잠깐 에러가 보일 수 있는 부분](#처음에-잠깐-에러가-보일-수-있는-부분)
  - [push 후 먼저 볼 것](#push-후-먼저-볼-것)
- [Helm 설치 필요 여부](#helm-설치-필요-여부)
  - [답변](#답변-1)
  - [이유](#이유)
  - [참고할 점](#참고할-점)
- [추가한 구성 요소 정리](#추가한-구성-요소-정리)
  - [답변](#답변-2)
  - [환경별 인스턴스](#환경별-인스턴스)
  - [공용 (choimory-infra)](#공용-choimory-infra)
  - [기존 변경](#기존-변경)
  - [push 후 새로 생기는 pod](#push-후-새로-생기는-pod)
- [Tailscale 설정과 Kafbat 도메인](#tailscale-설정과-kafbat-도메인)
  - [답변](#답변-3)
  - [Tailscale](#tailscale)
  - [Kafbat 도메인](#kafbat-도메인)
- [mongodb tailnet 주소](#mongodb-tailnet-주소)
  - [답변](#답변-4)
  - [생기는 주소](#생기는-주소)
  - [push 후 확인](#push-후-확인)
  - [Compass 접속 예시 (stg, member 계정)](#compass-접속-예시-stg-member-계정)

---

# 개요

- task2까지 매니페스트와 SealedSecret 반영을 마치고, 커밋·push 전에 반영 방식과 추가 작업 필요 여부를 확인
- 주석 정리(comment.md 규칙 맞추기)는 다음 작업으로 미룸
- 참고 문서: [task1.md](./task1.md), [task2.md](./task2.md), domain-connect 작업 히스토리

---

# main 반영과 자동 동기화

> 주석은 그냥 다음부터 하지 뭐 이제 커밋하고 메인브랜치로 올리면 자동반영임?

## 답변

main에 올라가면 자동으로 반영된다. ArgoCD가 보는 브랜치가 `main`이다(`bootstrap/root.yaml`, `choimory-dev.yaml`의 `targetRevision: main`). 작업 브랜치가 `dev`이므로, dev에 커밋한 뒤 main으로 머지하고 push한다. 주석 정리는 다음 작업으로 넘긴다.

## push 후 반영 순서

ArgoCD는 기본적으로 약 3분마다 저장소를 확인한다. 바로 반영하려면 ArgoCD 화면에서 `root` 앱의 Refresh를 누른다.

| 순서 | 반영되는 것 | 결과 |
|---|---|---|
| 1 | `strimzi` (wave 4) | `choimory-infra`에 Strimzi 오퍼레이터 생성, CRD 설치 |
| 2 | `kafbat-ui` (wave 7) | Kafbat UI pod와 HTTPRoute 생성 |
| 3 | `choimory-dev` (wave 7) | protected ApplicationSet이 Application 4개를 새로 만듦 (`choimory-dev-{stg,prod}-kafka`, `-mongodb`) |
| 4 | 기존 `choimory-dev-{stg,prod}-postgres` | `managed.roles`와 `Database` CR 반영 |

## 처음에 잠깐 에러가 보일 수 있는 부분

- **Kafbat UI**: kafka 클러스터가 뜨기 전에 먼저 떠서, 잠깐 접속 실패 로그를 남길 수 있다. kafka가 준비되면 정상이 된다.
- **kafka Application**: Strimzi CRD가 늦게 준비되면 한두 번 실패할 수 있다. protected ApplicationSet에 재시도(최대 10회)가 설정돼 있어서 자동으로 다시 시도한다.
- **mongodb 계정 Job**: StatefulSet이 Healthy가 된 뒤 PostSync로 실행된다.

## push 후 먼저 볼 것

```bash
# Application 동기화 상태 확인
kube get applications -n choimory-infra

# 새 pod 확인 (Strimzi, Kafbat, kafka, mongodb)
kube get pod -n choimory-infra | grep -E "strimzi|kafbat"
kube get pod -n choimory-dev-stg
kube get pod -n choimory-dev-prod
```

---

# Helm 설치 필요 여부

> 헬름설치 안해도 되는거야?

## 답변

서버에 helm을 설치하거나 `helm install`을 실행할 필요는 없다. ArgoCD가 대신 처리한다.

## 이유

`strimzi.yaml`과 `kafbat-ui.yaml` Application에는 Helm 차트 저장소 주소, 차트 이름, 버전이 적혀 있다.

```yaml
sources:
  - repoURL: https://strimzi.io/charts/
    chart: strimzi-kafka-operator
    targetRevision: 1.4.0
```

- ArgoCD의 repo-server가 이 차트를 직접 내려받는다.
- values 파일을 적용해 매니페스트로 렌더링한 뒤 클러스터에 적용한다.
- 기존 `cloudnative-pg`, `argocd`, `cert-manager`도 같은 방식으로 설치되어 있다.

## 참고할 점

- **`helm list`에는 나오지 않는다.** ArgoCD는 렌더링만 Helm으로 하고, 적용은 일반 kubectl apply 방식으로 한다. 그래서 Helm 릴리스 기록이 남지 않는다. 설치 상태는 ArgoCD 화면이나 `kube get applications -n choimory-infra`로 확인한다.
- **서버에서 인터넷 접근이 필요하다.** repo-server가 `strimzi.io`와 `ui.charts.kafbat.io`에서 차트를 받아야 한다. cloudnative-pg 차트를 받는 데 문제가 없었으니 이번에도 괜찮을 것으로 보인다.
- **버전 업그레이드**: 해당 Application의 `targetRevision`을 바꿔 push한다.

---

# 추가한 구성 요소 정리

> 지금 추가한거는 그럼 kafka, mongodb 두개고 choimory-dev의 stg, prod에 각각 놓은거지?

## 답변

맞다. kafka와 mongodb를 `choimory-dev-stg`와 `choimory-dev-prod`에 하나씩, 모두 4개 두었다. 그 외에 `choimory-infra`에 공용 구성 요소 두 개가 추가되고, postgres 설정이 바뀐다.

## 환경별 인스턴스

| 네임스페이스 | kafka | mongodb |
|---|---|---|
| `choimory-dev-stg` | `choimory-dev-kafka` (broker pod 1개 + Entity Operator pod 1개) | `choimory-dev-mongodb` (pod 1개) |
| `choimory-dev-prod` | `choimory-dev-kafka` (broker pod 1개 + Entity Operator pod 1개) | `choimory-dev-mongodb` (pod 1개) |

두 환경은 이름이 같고, 리소스·보존 기간·tailnet 기기 이름만 다르다.

## 공용 (choimory-infra)

| 구성 요소 | 역할 |
|---|---|
| Strimzi 오퍼레이터 | stg와 prod의 kafka를 관리. 오퍼레이터는 하나만 둠 (postgres의 CNPG와 같은 구조) |
| Kafbat UI | stg와 prod kafka를 한 화면에서 전환하며 조회. `kafka.infra.choimory.dev` |

## 기존 변경

| 대상 | 변경 |
|---|---|
| postgres (stg, prod) | 계정과 database를 선언적으로 관리하도록 전환 (`managed.roles`, `Database` CR). 데이터는 그대로 |

## push 후 새로 생기는 pod

- `choimory-infra`: Strimzi 오퍼레이터, Kafbat UI, Tailscale 프록시 6개
- 환경마다
  - kafka broker, Entity Operator, mongodb
  - mongodb 계정 Job (실행 후 완료)

Tailscale 프록시 6개는 환경마다 kafka bootstrap, kafka broker, mongodb tailnet 기기 하나씩이다.

---

# Tailscale 설정과 Kafbat 도메인

> tailscale 설정이나 kafbat 도메인 부여같은 해야하는거는 없음?

## 답변

둘 다 따로 할 작업이 없다. 도메인 연동 작업 때 만들어둔 설정이 그대로 적용된다.

## Tailscale

| 항목 | 상태 | 근거 |
|---|---|---|
| 기기 생성 | 자동. Service에 `loadBalancerClass: tailscale`과 기기 이름 annotation만 있으면 Tailscale Operator가 만듦 | postgres, redis와 같은 방식 |
| 태그와 OAuth | 이미 준비됨 (`tag:k8s-operator`, `tag:k8s`). 새 기기도 `tag:k8s`로 붙음 | `domain-connect/plan6.md` "Tailscale 관리 화면 작업 없음" |
| 접속 정책(grants) | 지금 "전체 허용"이라 kafka 9094와 mongodb 27017 포트도 바로 접속 가능 | `domain-connect/task4.md`에서 grants는 그대로 둠 |

나중에 grants를 포트별로 좁힌다면 `tcp:9094`(kafka)와 `tcp:27017`(mongodb)을 추가해야 한다. 도메인 연동 때 검토했던 예시(`tcp:443`, `tcp:5432`, `tcp:6379`)에 두 포트를 더하는 식이다.

## Kafbat 도메인

| 항목 | 상태 |
|---|---|
| DNS | `*.infra.choimory.dev` 와일드카드 A 레코드가 이미 infra-gateway(100.x)를 가리킴. `kafka.infra.choimory.dev`도 자동으로 포함 |
| 인증서 | `*.infra.choimory.dev` 와일드카드 인증서가 이미 있음 |
| 라우팅 | 이번에 추가한 HTTPRoute(`kafka.infra.choimory.dev` → `kafbat-ui:80`)가 담당 |

argocd를 추가할 때와 같은 구조라, push하면 `https://kafka.infra.choimory.dev`로 바로 접속된다. Tailscale을 켠 기기에서만 열린다.

---

# mongodb tailnet 주소

> mongodb 주소도 tailscale 주소로 자동 부여됨?

## 답변

자동으로 생긴다. postgres와 같은 방식이다.

## 생기는 주소

| 환경 | tailnet 기기 이름 | 전체 주소 |
|---|---|---|
| stg | `choimory-dev-mongodb-stg` | `choimory-dev-mongodb-stg.<TAILNET>.ts.net` |
| prod | `choimory-dev-mongodb-prod` | `choimory-dev-mongodb-prod.<TAILNET>.ts.net` |

- 기기 이름은 overlay의 `tailscale.com/hostname` annotation에서 정해진다. Service `choimory-dev-mongodb-tailnet`에 붙어 있다.
- MagicDNS가 켜진 기기에서는 짧은 이름 `choimory-dev-mongodb-stg:27017`로도 접속된다. 안 되면 `*.ts.net` 전체 이름을 쓴다.

## push 후 확인

```bash
# mongodb tailnet Service의 주소 확인
kube get svc choimory-dev-mongodb-tailnet -n choimory-dev-stg
kube get svc choimory-dev-mongodb-tailnet -n choimory-dev-prod
```

EXTERNAL-IP에 `100.x.x.x,choimory-dev-mongodb-stg.<TAILNET>.ts.net`처럼 나오면 준비된 것이다. Tailscale 관리 화면의 기기 목록에도 나타난다.

## Compass 접속 예시 (stg, member 계정)

```
mongodb://<member 계정>:<비밀번호>@choimory-dev-mongodb-stg:27017/member?authSource=member
```

root 계정으로 접속할 때는 `authSource=admin`.

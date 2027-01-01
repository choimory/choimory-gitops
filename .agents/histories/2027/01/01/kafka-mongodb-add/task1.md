# 목차

- [개요](#개요)
- [매니페스트 작성](#매니페스트-작성)
  - [답변](#답변)
  - [확인한 버전](#확인한-버전)
  - [변경 파일](#변경-파일)
  - [계획과 달라진 점](#계획과-달라진-점)
  - [SealedSecret 생성](#sealedsecret-생성)
  - [push 전에 봐둘 위험 요소](#push-전에-봐둘-위험-요소)
  - [다음](#다음)

---

# 개요

- plan1에서 확정한 구현 계획 1~6단계(Strimzi, kafka, mongodb, postgres 전환, ApplicationSet, Kafbat UI) 매니페스트 작성
- 참고 문서: [plan1.md](./plan1.md)의 "관리 UI 확정과 최종 스펙", "구현 계획", "Kafbat UI 설정 확정"
- 로컬에 kubectl, kustomize, helm이 없어 렌더링과 적용은 검증하지 않음
- SealedSecret 파일 7개는 자리 표시자(`REPLACE_WITH_KUBESEAL`) 상태. 서버에서 생성 후 반영 필요

---

# 매니페스트 작성

> 작업 시작

## 답변

1~6단계 매니페스트 작성을 마쳤다. calendar는 TASK로 변경했다.

## 확인한 버전

| 대상 | 버전 | 비고 |
|---|---|---|
| Strimzi 차트 | 1.4.0 (`https://strimzi.io/charts/`) | 지원 Kafka 4.3.0~4.4.0, API `kafka.strimzi.io/v1` |
| Kafka | 4.4.0 | |
| Kafbat UI 차트 | 1.6.6 (앱 v1.5.1) | 저장소가 `kafbat.github.io/helm-charts`에서 `ui.charts.kafbat.io`로 이동. HTTPRoute 미지원 |
| mongo 이미지 | `mongo:8.0.40-noble` | |
| CloudNativePG | 차트 0.29.1 = CNPG 1.30.1 | `Database` CRD 지원 (1.25+) |

## 변경 파일

| 단계 | 파일 | 내용 |
|---|---|---|
| 1. Strimzi | `infrastructure/apps/strimzi.yaml`, `infrastructure/strimzi/values.yaml` | 차트 1.4.0, sync-wave 4, ServerSideApply, `watchAnyNamespace: true`, 오퍼레이터 메모리 256Mi/384Mi |
| 2. kafka | `projects/choimory-dev/kafka/base/kafka.yaml` | KafkaNodePool `dual-role`(controller와 broker 겸용, `local-path-choimory-dev`, `deleteClaim: false`) + Kafka `choimory-dev-kafka` 4.4.0. 리스너 `plain`(9092)과 `tailnet`(9094, loadbalancer, `class: tailscale`), 둘 다 SCRAM-SHA-512. `authorization: simple`, 복제본 관련 설정 1, `auto.create.topics.enable: false`, Entity Operator 메모리 128Mi/256Mi |
| | `kafka/base/kafka-user-member.yaml` | KafkaUser `choimory-dev-kafka-member`. `member.` prefix 토픽(Describe, Read, Write)과 그룹(Describe, Read) ACL. 비밀번호는 Strimzi가 같은 이름의 Secret으로 자동 생성 |
| | `kafka/base/kafka-user-kafbat.yaml` | KafkaUser `choimory-dev-kafka-kafbat`. cluster, 전체 토픽, 전체 그룹 조회 ACL. 비밀번호는 SealedSecret `choimory-dev-kafka-kafbat-password`에서 읽음 |
| | `kafka/overlays/{stg,prod}/kustomization.yaml` | heap 384m/512m, 메모리 512Mi·768Mi / 768Mi·1Gi, 저장 5Gi/10Gi, 보존 72h/168h, tailnet 기기 이름(`choimory-dev-kafka-<env>`, `-0`)과 advertised 주소. stg만 Kafbat 쓰기 ACL(Create, Delete, Write, Alter, AlterConfigs, 그룹 Delete) 추가 |
| | `kafka/overlays/{stg,prod}/choimory-dev-kafka-kafbat-password.yaml` | Kafbat용 kafka 계정 비밀번호 SealedSecret (자리 표시자) |
| 3. mongodb | `projects/choimory-dev/mongodb/base/statefulset.yaml` | `mongo:8.0.40-noble`, root 계정 env(`MONGO_INITDB_ROOT_*`), `/data/db` PVC, tcp probe |
| | `mongodb/base/service.yaml`, `service-tailnet.yaml` | 내부 Service 27017, tailnet Service (redis와 같은 방식) |
| | `mongodb/base/users-configmap.yaml`, `users-job.yaml` | `MONGO_DOMAINS`의 도메인마다 해당 database의 readWrite 계정을 만들거나 갱신하는 스크립트와 PostSync Job(`BeforeHookCreation`) |
| | `mongodb/overlays/{stg,prod}/` | WiredTiger 캐시 0.25/0.5GB, 메모리 256Mi·512Mi / 512Mi·1Gi, 저장 5Gi/10Gi, 기기 이름 `choimory-dev-mongodb-<env>`, root·member SealedSecret (자리 표시자) |
| 4. postgres | `postgres/base/postgres.yaml` | `managed.roles`에 `choimory_dev_member` 추가 (기존 Secret `choimory-dev-postgres-member` 사용) |
| | `postgres/base/database-member.yaml`, `kustomization.yaml` | `Database` CR `choimory-dev-postgres-member` (database `member`, owner `choimory_dev_member`, `databaseReclaimPolicy: retain`) |
| 5. ApplicationSet | `argocd/applicationset-protected.yaml` | component에 `kafka`, `mongodb` 추가, 맨 위 주석 수정 |
| 6. Kafbat | `infrastructure/apps/kafbat-ui.yaml` | 차트 1.6.6 + 저장소 `infrastructure/kafbat-ui/manifests`(values 참조 겸용), sync-wave 7 |
| | `infrastructure/kafbat-ui/values.yaml` | `fullnameOverride: kafbat-ui`, 로그인 폼, stg(쓰기 허용)·prod(`readOnly: true`) 클러스터, SCRAM 접속, 메모리 256Mi/512Mi |
| | `infrastructure/kafbat-ui/manifests/` | HTTPRoute `kafka.infra.choimory.dev`(infra-gateway `https`), SealedSecret `kafbat-ui-secret` (자리 표시자) |

## 계획과 달라진 점

- **Strimzi 1.x는 API 버전이 `kafka.strimzi.io/v1`이다.** 예전의 `v1beta2`가 아니다.
- **Kafbat 차트는 HTTPRoute를 지원하지 않는다.** 그래서 `manifests/httproute.yaml`을 따로 만들었다.
- **mongodb 계정 Job은 계정이 이미 있으면 그냥 넘어가지 않고, 비밀번호와 권한을 Secret 값으로 갱신한다.** SealedSecret에서 비밀번호를 바꾸면 다음 동기화 때 DB에도 반영된다.

## SealedSecret 생성

자리 표시자(`REPLACE_WITH_KUBESEAL`)가 들어간 SealedSecret 파일이 7개 있다. 이대로 push하면 Secret이 풀리지 않는다. stg와 prod는 기존처럼 같은 비밀번호를 쓰는 방식이다.

| 파일 | Secret |
|---|---|
| `mongodb/overlays/{stg,prod}/choimory-dev-mongodb-root.yaml` | mongodb root 계정 (basic-auth) |
| `mongodb/overlays/{stg,prod}/choimory-dev-mongodb-member.yaml` | mongodb member 계정 (basic-auth) |
| `kafka/overlays/{stg,prod}/choimory-dev-kafka-kafbat-password.yaml` | Kafbat용 kafka 계정 비밀번호 |
| `infrastructure/kafbat-ui/manifests/kafbat-ui-secret.yaml` | Kafbat 로그인 계정, stg·prod kafka 계정 비밀번호 |

서버에서 실행한다.

```bash
# 계정명 입력 (mongodb root, mongodb member, kafbat 로그인)
read -r MONGO_ROOT_USER
read -r MONGO_MEMBER_USER
read -r KAFBAT_LOGIN_USER

# 비밀번호 입력 (mongodb root, mongodb member, kafbat kafka 계정, kafbat 로그인)
read -rs MONGO_ROOT_PW; echo
read -rs MONGO_MEMBER_PW; echo
read -rs KAFBAT_KAFKA_PW; echo
read -rs KAFBAT_LOGIN_PW; echo

# 환경별 mongodb root, member, kafbat kafka 계정 SealedSecret 생성
for env in stg prod; do
  kube create secret generic choimory-dev-mongodb-root -n choimory-dev-$env \
    --type=kubernetes.io/basic-auth \
    --from-literal=username="$MONGO_ROOT_USER" \
    --from-literal=password="$MONGO_ROOT_PW" \
    --dry-run=client -o yaml \
  | kubeseal --controller-namespace choimory-infra -o yaml \
  > ~/choimory-dev-mongodb-root-$env.yaml

  kube create secret generic choimory-dev-mongodb-member -n choimory-dev-$env \
    --type=kubernetes.io/basic-auth \
    --from-literal=username="$MONGO_MEMBER_USER" \
    --from-literal=password="$MONGO_MEMBER_PW" \
    --dry-run=client -o yaml \
  | kubeseal --controller-namespace choimory-infra -o yaml \
  > ~/choimory-dev-mongodb-member-$env.yaml

  kube create secret generic choimory-dev-kafka-kafbat-password -n choimory-dev-$env \
    --from-literal=password="$KAFBAT_KAFKA_PW" \
    --dry-run=client -o yaml \
  | kubeseal --controller-namespace choimory-infra -o yaml \
  > ~/choimory-dev-kafka-kafbat-password-$env.yaml
done

# Kafbat UI 로그인 계정과 kafka 계정 비밀번호 SealedSecret 생성
kube create secret generic kafbat-ui-secret -n choimory-infra \
  --from-literal=login-username="$KAFBAT_LOGIN_USER" \
  --from-literal=login-password="$KAFBAT_LOGIN_PW" \
  --from-literal=kafka-stg-password="$KAFBAT_KAFKA_PW" \
  --from-literal=kafka-prod-password="$KAFBAT_KAFKA_PW" \
  --dry-run=client -o yaml \
| kubeseal --controller-namespace choimory-infra -o yaml \
> ~/kafbat-ui-secret.yaml

unset MONGO_ROOT_USER MONGO_MEMBER_USER KAFBAT_LOGIN_USER
unset MONGO_ROOT_PW MONGO_MEMBER_PW KAFBAT_KAFKA_PW KAFBAT_LOGIN_PW
ls -l ~/choimory-dev-mongodb-*.yaml ~/choimory-dev-kafka-*.yaml ~/kafbat-ui-secret.yaml
```

- 계정명 3개(mongodb root, mongodb member, Kafbat 로그인)는 입력받는다. Kafbat용 kafka 계정명은 KafkaUser 이름(`choimory-dev-kafka-kafbat`)으로 고정
- 만든 파일의 `encryptedData` 값을 저장소의 같은 이름 파일로 옮긴다.

## push 전에 봐둘 위험 요소

아래 세 가지는 문서로 확인했지만 실제로 동작하는지는 적용해봐야 안다.

1. **Strimzi `class: tailscale`**: loadbalancer Service에 `loadBalancerClass`로 들어가서 Tailscale이 기기를 만드는지
2. **Kafbat 설정의 `${KAFBAT_KAFKA_STG_PASSWORD}`**: Spring이 이 자리 표시자를 환경변수 값으로 바꿔주는지
3. **postgres 전환**: 기존 계정과 DB를 문제없이 인계받는지. 데이터는 바뀌지 않지만, 적용 후 member-api 동작을 꼭 확인한다.

## 다음

1. 서버에서 SealedSecret 생성 후 저장소 파일에 반영
2. 커밋, push 후 ArgoCD 동기화 확인
3. plan1 구현 계획 8단계대로 검증 (pod, tailnet 기기, ACL, Compass 접속, Kafbat 접속, member-api 동작)

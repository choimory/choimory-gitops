# 목차

- [개요](#개요)
- [주석 규칙 준수 여부](#주석-규칙-준수-여부)
  - [답변](#답변)
  - [규칙대로 된 부분](#규칙대로-된-부분)
  - [규칙에서 벗어난 부분](#규칙에서-벗어난-부분)
  - [기존 파일과의 문체 차이](#기존-파일과의-문체-차이)
- [mongodb 도메인 구분 방식](#mongodb-도메인-구분-방식)
  - [답변](#답변-1)
  - [나누는 방식](#나누는-방식)
  - [도메인이 늘어나면](#도메인이-늘어나면)
  - [접속할 때 주의할 점](#접속할-때-주의할-점)
- [스크립트로 만드는 계정](#스크립트로-만드는-계정)
  - [답변](#답변-2)
- [스크립트의 환경 범위](#스크립트의-환경-범위)
  - [답변](#답변-3)
- [SealedSecret 파일 공유](#sealedsecret-파일-공유)
  - [답변](#답변-4)
- [SealedSecret 반영](#sealedsecret-반영)
  - [답변](#답변-5)
  - [반영한 파일](#반영한-파일)
  - [입력한 계정명](#입력한-계정명)
  - [서버 임시 파일](#서버-임시-파일)
  - [다음](#다음)

---

# 개요

- task1에서 자리 표시자로 둔 SealedSecret 7개를 서버에서 생성해 저장소에 반영
- 그 사이 주석 규칙 준수 여부, mongodb 도메인 구분 방식, 스크립트 계정 범위를 확인
- 참고 문서: [task1.md](./task1.md), [plan2.md](./plan2.md)
- 암호화된 값(`encryptedData`)은 문서에 남기지 않고 마스킹

---

# 주석 규칙 준수 여부

> 주석은 devops의 comment.md 규칙대로 쓴거지?

## 답변

대체로는 규칙을 따랐지만, 어긋나는 곳이 몇 군데 있다.

## 규칙대로 된 부분

- 명사형으로 끝냈다. 예: `~ 설치`, `~ 지정`, `~ 생성`, `~ 갱신`
- 리소스와 설정 블록의 시작 부분에만 달았다.
- 환경별 설정에는 대상 환경을 적었다. 예: `# stg 환경 Kafbat UI 쓰기 권한`
- 기본값과 다르게 둔 곳에만 이유를 붙였다. 예: JAVA_OPTS, WiredTiger 캐시
- 삭제·변경 시 장애가 날 수 있는 곳에만 주의를 붙였다. 예: JSON 패치 순서, `deleteClaim`
- 비밀번호 같은 민감정보는 주석에 없다.

## 규칙에서 벗어난 부분

"동작 원리나 배경을 길게 설명하지 않는다"와 "한 줄로 간결하게" 규칙을 넘은 곳.

| 파일 | 현재 | 문제 | 수정안 |
|---|---|---|---|
| `infrastructure/apps/strimzi.yaml` | `# 오퍼레이터만 공용으로 두고, Kafka 인스턴스는 각 프로젝트의 kafka 디렉토리에서 생성` | 배경 설명 | 삭제 (첫 줄 `# Kafka를 관리하는 Strimzi 오퍼레이터`만 남김) |
| `infrastructure/apps/kafbat-ui.yaml` | `# infra-gateway(tailnet 전용)의 kafka.infra.choimory.dev로 접속하므로 그 다음 wave에 설치` | 이유를 문장으로 풀어 씀 | `# infra-gateway 이후 설치` |
| `kafka/base/kafka.yaml` tailnet 리스너 | `# tailnet 접속. bootstrap과 broker Service를 Tailscale Operator가 tailnet 기기로 노출` | 동작 원리 설명 | `# tailnet 접속 (기기 이름은 overlay에서 지정)` |
| `kafka/base/kafka.yaml` Kafka | `# 주의: 삭제 시 브로커 Pod가 삭제되며, 데이터는 PVC(deleteClaim: false)에만 남음` | 길게 풀어 씀 | `# 주의: 삭제 시 브로커 삭제, 데이터는 PVC에만 유지` |
| `kafka/base/kafka-user-member.yaml` | 두 번째 줄 `# 비밀번호는 Strimzi가 같은 이름의 Secret(password, sasl.jaas.config)으로 자동 생성` | 동작 설명 | `# 비밀번호 Secret 자동 생성 (같은 이름)` |
| `kafka/base/kafka-user-kafbat.yaml` | 머리말 3줄 | 배경 설명 | `# 비밀번호는 overlay의 SealedSecret 사용 (Kafbat UI와 공유)` + 주의 1줄 |
| `mongodb/base/statefulset.yaml` env | `# root 계정 (overlay의 SealedSecret 주입). 설정 시 인증 활성화` + 주의 줄 | 동작 설명과 주의가 겹침 | `# root 계정 (SealedSecret 주입)` + `# 주의: 최초 실행 시에만 생성, 비밀번호 변경은 DB에서 직접 수행` |
| `mongodb/base/users-configmap.yaml` | 두 번째 줄 `# MONGO_DOMAINS의 도메인마다 ...` | 동작 원리 설명 | 삭제 |
| `mongodb/base/users-job.yaml` | `# 도메인 추가 시 MONGO_DOMAINS와 ...` | 절차를 문장으로 안내 | `# 도메인 추가 시 env와 SealedSecret 함께 추가` |
| `postgres/base/postgres.yaml` roles | 3줄 | 길게 풀어 씀 | `# 도메인별 계정 (도메인 추가 시 overlay SealedSecret 함께 추가)` + `# 주의: 목록에서 지워도 계정 유지, 삭제는 ensure: absent` |
| SealedSecret 파일 7개 | 머리말 2~3줄 | 약간 김 | 용도 1줄 + `# 생성: task1.md "SealedSecret 생성" 참고` |
| `applicationset-protected.yaml` 1행 | `... 구성 요소만 모은다.` | 서술형 (기존 문장을 수정하면서 문체를 그대로 둠) | `# 네임스페이스와 데이터(DB, Redis, Kafka, MongoDB) 배포` |

## 기존 파일과의 문체 차이

- `postgres.yaml`, `redis`, `infra-gateway` 같은 기존 파일은 주석이 전부 `~한다.` 서술형이고 꽤 길다.
- 이번에 추가한 주석은 규칙대로 명사형으로 썼다. 그래서 `postgres.yaml`처럼 기존 파일에 줄을 추가한 곳은 한 파일 안에 문체가 섞여 있다.
- 기존 주석까지 규칙에 맞추는 일은 이번 작업 범위 밖이라 손대지 않았다.
- 위 수정안 적용 여부는 결정 대기 중.

---

# mongodb 도메인 구분 방식

> mongodb도 도메인별로 구분할때 계정으로 구분함?

## 답변

맞다. postgres처럼 **database와 계정을 함께** 나눈다.

## 나누는 방식

| 구분 단위 | 역할 | member 예시 |
|---|---|---|
| database | 데이터를 담는 공간을 도메인별로 나눔 | `member` |
| 계정 | 자기 도메인의 database에만 접근하도록 막음 | member 계정 (`member` database의 readWrite 권한만 가짐) |

- 계정이 없으면 database를 나눠도 어떤 앱이든 다른 도메인의 database에 접근할 수 있다. 그래서 계정까지 나눈다.
- root 계정은 관리용이다. 계정을 만드는 Job과 직접 관리할 때만 쓴다. 앱에는 주지 않는다.
- postgres도 database `member`와 계정 `choimory_dev_member`로 나뉘어 있어서 구조가 같다. kafka는 database 대신 토픽 이름 앞의 도메인명(prefix)과 ACL로 나눈다.

## 도메인이 늘어나면

| 도메인 | database | 계정 | 권한 |
|---|---|---|---|
| member | `member` | member 계정 | `member` readWrite |
| blog | `blog` | blog 계정 | `blog` readWrite |
| career | `career` | career 계정 | `career` readWrite |
| noti | `noti` | noti 계정 | `noti` readWrite |

도메인을 추가하는 순서

1. 환경별 SealedSecret `choimory-dev-mongodb-<도메인>`을 만든다.
2. `users-job.yaml`에 도메인을 추가한다.
   - `MONGO_DOMAINS`에 도메인 이름을 넣는다.
   - `<DOMAIN>_USERNAME`, `<DOMAIN>_PASSWORD` env를 추가한다.

다음 동기화 때 Job이 계정을 만든다. database는 앱이 처음 데이터를 쓸 때 자동으로 생긴다.

## 접속할 때 주의할 점

계정을 자기 도메인 database 안에 만들기 때문에, 접속 정보에 인증 database(`authSource`)를 그 도메인으로 지정해야 한다.

```
mongodb://<member 계정>:<비밀번호>@choimory-dev-mongodb:27017/member?authSource=member
```

- 클러스터 안의 앱은 위 주소를 쓴다.
- Compass로 tailnet에서 접속할 때는 호스트를 `choimory-dev-mongodb-stg`로 바꾸고, Authentication Database를 `member`로 지정한다.
- root 계정으로 접속할 때는 `authSource=admin`.

---

# 스크립트로 만드는 계정

> 그럼 지금 만드는 계정은 member 도메인 계정임?

## 답변

mongodb 계정 중 하나만 member 도메인 계정이다. 스크립트에서 입력하는 계정 네 개는 용도가 각각 다르다.

| 스크립트 입력 | 용도 | 도메인 계정인지 |
|---|---|---|
| mongodb member 계정명과 비밀번호 | member-api가 `member` database에 접속하는 계정 | **member 도메인 계정** |
| mongodb root 계정명과 비밀번호 | 관리용. 계정 생성 Job과 직접 관리할 때만 사용 | 아님 |
| Kafbat용 kafka 계정 비밀번호 | Kafbat UI가 kafka를 조회하는 계정 (`choimory-dev-kafka-kafbat`) | 아님 (도구 계정) |
| Kafbat 로그인 계정명과 비밀번호 | 브라우저에서 `kafka.infra.choimory.dev`에 로그인하는 계정 | 아님 (도구 계정) |

저장소 전체의 member 도메인 계정

| 저장소 | member 도메인 계정 | 만드는 방법 |
|---|---|---|
| postgres | `choimory_dev_member` | 이미 있음 (기존 SealedSecret) |
| redis | `choimory-dev` | 이미 있음 |
| mongodb | 스크립트에서 입력 | **이번 스크립트에서 생성** |
| kafka | `choimory-dev-kafka-member` | Strimzi가 비밀번호 Secret까지 자동 생성. 스크립트 필요 없음 |

---

# 스크립트의 환경 범위

> 지금 스크립트는 stg만 만드는거야?

## 답변

아니다. `for env in stg prod; do ... done` 반복문이 같은 명령을 stg와 prod에 한 번씩 실행한다.

| 반복 | 네임스페이스 | 만들어지는 파일 |
|---|---|---|
| 1회차 | `choimory-dev-stg` | `~/choimory-dev-mongodb-root-stg.yaml`, `~/choimory-dev-mongodb-member-stg.yaml`, `~/choimory-dev-kafka-kafbat-password-stg.yaml` |
| 2회차 | `choimory-dev-prod` | `~/choimory-dev-mongodb-root-prod.yaml`, `~/choimory-dev-mongodb-member-prod.yaml`, `~/choimory-dev-kafka-kafbat-password-prod.yaml` |

- 반복문이 끝난 뒤 `choimory-infra`용 `~/kafbat-ui-secret.yaml`을 하나 더 만들어 모두 7개.
- 비밀번호는 한 번만 입력하므로 stg와 prod가 같은 계정명과 비밀번호를 쓴다. postgres와 redis를 만들 때도 이렇게 했다.

---

# SealedSecret 파일 공유

> yaml 파일들 cat으로 보여줘도 돼?

## 답변

보여줘도 된다.

- 파일 안의 값은 클러스터의 sealed-secrets 공개키로 암호화되어 있다. 풀 수 있는 건 이 클러스터의 sealed-secrets 컨트롤러뿐이다.
- 그래서 원래 public 저장소에 그대로 커밋하는 파일이다. postgres와 redis SealedSecret도 이미 같은 형태로 저장소에 있다.
- 한 파일은 그 안에 적힌 네임스페이스와 이름으로만 풀린다.

보여주기 전에 확인할 것

- 각 파일의 `kind:`가 `SealedSecret`이고, 값이 `encryptedData:` 아래에 있어야 한다.
- `kind: Secret`에 `data:`나 `stringData:`가 있는 파일은 암호화가 안 된 것이라 보여주면 안 된다. `data:` 값은 base64라 그대로 비밀번호로 되돌릴 수 있다.

---

# SealedSecret 반영

> ```
> choimory@choimory-server:~$ # 계정명 입력 (mongodb root, mongodb member, kafbat 로그인)
> read -r MONGO_ROOT_USER
> read -r MONGO_MEMBER_USER
> read -r KAFBAT_LOGIN_USER
>
> # 비밀번호 입력 (mongodb root, mongodb member, kafbat kafka 계정, kafbat 로그인)
> read -rs MONGO_ROOT_PW; echo
> read -rs MONGO_MEMBER_PW; echo
> read -rs KAFBAT_KAFKA_PW; echo
> read -rs KAFBAT_LOGIN_PW; echo
>
> (SealedSecret 생성 스크립트, plan2.md "SealedSecret 생성 스크립트"와 동일하여 생략)
>
> ls -l ~/choimory-dev-mongodb-*.yaml ~/choimory-dev-kafka-*.yaml ~/kafbat-ui-secret.yaml
> (계정명 입력 3줄, 마스킹)
>
> -rw-rw-r-- 1 choimory choimory 1002 Jan  1 22:40 /home/choimory/choimory-dev-kafka-kafbat-password-prod.yaml
> -rw-rw-r-- 1 choimory choimory 1000 Jan  1 22:40 /home/choimory/choimory-dev-kafka-kafbat-password-stg.yaml
> -rw-rw-r-- 1 choimory choimory 1766 Jan  1 22:40 /home/choimory/choimory-dev-mongodb-member-prod.yaml
> -rw-rw-r-- 1 choimory choimory 1764 Jan  1 22:40 /home/choimory/choimory-dev-mongodb-member-stg.yaml
> -rw-rw-r-- 1 choimory choimory 1754 Jan  1 22:40 /home/choimory/choimory-dev-mongodb-root-prod.yaml
> -rw-rw-r-- 1 choimory choimory 1752 Jan  1 22:40 /home/choimory/choimory-dev-mongodb-root-stg.yaml
> -rw-rw-r-- 1 choimory choimory 3190 Jan  1 22:40 /home/choimory/kafbat-ui-secret.yaml
> choimory@choimory-server:~$ cat choimory-dev-kafka-kafbat-password-prod.yaml choimory-dev-kafka-kafbat-password-stg.yaml choimory-dev-mongodb-member-prod.yaml choimory-dev-mongodb-member-stg.yaml choimory-dev-mongodb-root-prod.yaml choimory-dev-mongodb-root-stg.yaml kafbat-ui-secret.yaml
> ---
> apiVersion: bitnami.com/v1alpha1
> kind: SealedSecret
> metadata:
>   name: choimory-dev-kafka-kafbat-password
>   namespace: choimory-dev-prod
> spec:
>   encryptedData:
>     password: <마스킹>
> ...
> (나머지 6개 파일도 같은 형식, encryptedData 값 마스킹)
> ```

## 답변

서버에서 만든 SealedSecret 7개의 암호화 값을 저장소 파일에 모두 옮겼다. 저장소에 `REPLACE_WITH_KUBESEAL`이 남은 파일은 없다. 파일 맨 위 주석과 나머지 구조는 그대로 두고 `encryptedData` 값만 바꿨다.

## 반영한 파일

| 저장소 파일 | 반영한 키 |
|---|---|
| `projects/choimory-dev/kafka/overlays/{stg,prod}/choimory-dev-kafka-kafbat-password.yaml` | `password` |
| `projects/choimory-dev/mongodb/overlays/{stg,prod}/choimory-dev-mongodb-root.yaml` | `username`, `password` |
| `projects/choimory-dev/mongodb/overlays/{stg,prod}/choimory-dev-mongodb-member.yaml` | `username`, `password` |
| `infrastructure/kafbat-ui/manifests/kafbat-ui-secret.yaml` | `login-username`, `login-password`, `kafka-stg-password`, `kafka-prod-password` |

## 입력한 계정명

- 계정명은 민감정보로 보고 문서에는 마스킹한다. 실제 값은 서버 입력 기록으로 확인한다.
- mongodb member 계정명은 postgres 계정명(`choimory_dev_member`)과 다르게 입력했다. 동작에는 문제가 없다.
- Compass로 member 계정 접속을 확인할 때는 입력한 member 계정명과 `authSource=member`를 쓴다.

## 서버 임시 파일

`~/choimory-dev-*.yaml`과 `~/kafbat-ui-secret.yaml`은 암호화된 파일이라 남겨둬도 위험하지 않다. 저장소에 반영했으니 지워도 된다.

```bash
# 반영이 끝난 SealedSecret 임시 파일 삭제
rm ~/choimory-dev-mongodb-*.yaml ~/choimory-dev-kafka-*.yaml ~/kafbat-ui-secret.yaml
```

## 다음

1. 주석 정리 여부 결정 (위 "규칙에서 벗어난 부분" 수정안)
2. 커밋, push 후 ArgoCD 동기화 확인
3. plan1 구현 계획 8단계대로 검증

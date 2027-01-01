# 목차

- [개요](#개요)
- [직접 할 작업](#직접-할-작업)
  - [답변](#답변)
- [직접 할 작업 (커밋, 검증 제외)](#직접-할-작업-커밋-검증-제외)
  - [답변](#답변-1)
- [SealedSecret 계정명 입력](#sealedsecret-계정명-입력)
  - [답변](#답변-2)
  - [정할 수 있는 계정명](#정할-수-있는-계정명)
  - [SealedSecret 생성 스크립트](#sealedsecret-생성-스크립트)
  - [생성 후 할 일](#생성-후-할-일)

---

# 개요

- task1에서 작성한 매니페스트를 적용하기 전에 작업자가 직접 해야 할 작업 정리
- 직접 할 작업: 서버에서 SealedSecret 7개 생성 (계정명, 비밀번호 입력 포함)
- 참고 문서: [task1.md](./task1.md)의 "SealedSecret 생성"

---

# 직접 할 작업

> 내가 해야할 작업이 뭐랬지?

## 답변

직접 할 작업은 세 가지다.

1. **서버에서 SealedSecret 생성**: 파일 7개를 만들고, `encryptedData` 값을 저장소의 `REPLACE_WITH_KUBESEAL` 자리에 옮긴다.
2. **커밋과 push**: 규칙상 직접 한다.
3. **push 후 검증**: ArgoCD 동기화, pod와 tailnet 기기, Compass 접속, Kafbat 접속, member-api 동작 확인

---

# 직접 할 작업 (커밋, 검증 제외)

> 커밋,검증 같은거 빼고

## 답변

지금 직접 할 작업은 **서버에서 SealedSecret을 만드는 것** 하나다.

1. 아래 "SealedSecret 생성 스크립트"를 서버에서 실행한다.
2. 계정명 3개와 비밀번호 4개를 입력한다.
3. 홈 디렉토리에 파일 7개가 만들어진다.

---

# SealedSecret 계정명 입력

> 저 스크립트 계정명은 못정함?

## 답변

정할 수 있다. 스크립트에 고정으로 적혀 있던 계정명 세 개를 입력받도록 바꿨다. task1.md의 스크립트도 같은 내용으로 수정했다.

## 정할 수 있는 계정명

| 계정 | 정할 수 있는지 |
|---|---|
| mongodb root | 가능 (기본 안 `root`) |
| mongodb member | 가능 (기본 안 `choimory_dev_member`, postgres 계정명과 맞춤) |
| Kafbat 로그인 | 가능 (기본 안 `admin`) |
| Kafbat용 kafka 계정 | 불가. kafka는 KafkaUser 리소스 이름이 곧 사용자 이름이라 `choimory-dev-kafka-kafbat`로 고정. 바꾸려면 매니페스트 수정 필요 |

## SealedSecret 생성 스크립트

서버에서 실행한다. 입력 순서는 아래와 같다.

| 순서 | 입력 | 화면 표시 |
|---|---|---|
| 1 | mongodb root 계정명 | 보임 |
| 2 | mongodb member 계정명 | 보임 |
| 3 | Kafbat 로그인 계정명 | 보임 |
| 4 | mongodb root 비밀번호 | 안 보임 |
| 5 | mongodb member 비밀번호 | 안 보임 |
| 6 | Kafbat용 kafka 계정 비밀번호 | 안 보임 |
| 7 | Kafbat 로그인 비밀번호 | 안 보임 |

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

## 생성 후 할 일

만들어진 파일 7개의 `encryptedData` 값을 저장소의 같은 이름 파일에 있는 `REPLACE_WITH_KUBESEAL` 자리에 옮긴다. 파일을 보내면 에이전트가 반영한다.

| 서버 파일 | 저장소 파일 |
|---|---|
| `~/choimory-dev-mongodb-root-{stg,prod}.yaml` | `projects/choimory-dev/mongodb/overlays/{stg,prod}/choimory-dev-mongodb-root.yaml` |
| `~/choimory-dev-mongodb-member-{stg,prod}.yaml` | `projects/choimory-dev/mongodb/overlays/{stg,prod}/choimory-dev-mongodb-member.yaml` |
| `~/choimory-dev-kafka-kafbat-password-{stg,prod}.yaml` | `projects/choimory-dev/kafka/overlays/{stg,prod}/choimory-dev-kafka-kafbat-password.yaml` |
| `~/kafbat-ui-secret.yaml` | `infrastructure/kafbat-ui/manifests/kafbat-ui-secret.yaml` |

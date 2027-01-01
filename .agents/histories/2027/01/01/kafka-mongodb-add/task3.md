# 목차

- [개요](#개요)
- [ResourceQuota 수정과 README 반영](#resourcequota-수정과-readme-반영)
  - [답변](#답변)
  - [ResourceQuota 수정](#resourcequota-수정)
  - [README 반영](#readme-반영)

---

# 개요

- plan4에서 정한 ResourceQuota 상향과 README 반영을 진행
- 참고 문서: [plan4.md](./plan4.md)

---

# ResourceQuota 수정과 README 반영

> 진행해줘

## 답변

plan4의 마무리 순서 1, 2번(ResourceQuota 수정, README 반영)을 진행했다.

## ResourceQuota 수정

| 파일 | 변경 |
|---|---|
| `projects/choimory-dev/namespaces/overlays/prod/kustomization.yaml` | `limits.memory` 3Gi → **5Gi**. 주석을 "Pod 상한 합계 약 4.4Gi(kafka, mongodb 포함)에 롤링 업데이트 여유를 더한 값"으로 수정 |
| `projects/choimory-dev/namespaces/overlays/stg/kustomization.yaml` | `limits.memory` 2Gi → **4Gi**. 주석을 "Pod 상한 합계 약 3.0Gi(kafka, mongodb 포함)에 롤링 업데이트 여유를 더한 값"으로 수정 |

- 상한선만 올린 것이라 실제 메모리 사용량은 바뀌지 않는다.
- `namespaces`는 protected ApplicationSet 소속이라 push하면 kafka, mongodb와 같이 반영된다. 순서상 quota가 늦게 반영되면 kafka, mongodb pod 생성이 잠깐 거부될 수 있지만, 컨트롤러(StatefulSet, StrimziPodSet)가 다시 시도한다.

## README 반영

| 섹션 | 변경 |
|---|---|
| 구성 | DB 행에 MongoDB 추가, 메시지 행(Strimzi Kafka, Kafbat UI) 추가 |
| 전체 구조 (Mermaid) | Kafbat UI, MongoDB, Kafka 노드와 tailnet 접속 경로 추가 |
| 디렉토리 구조 | `infrastructure/strimzi`, `infrastructure/kafbat-ui`, `projects/<프로젝트>/kafka`, `mongodb` 추가, postgres 설명 수정 |
| 공용 도구와 설치 순서 | wave 4 strimzi(차트 `1.4.0`, Kafka `4.4.0`), wave 7 kafbat-ui(차트 `1.6.6`) 추가 |
| 인프라 도구 접속 | 도구 목록에 Kafbat UI(`https://kafka.infra.choimory.dev`) 추가 |
| 네임스페이스와 Application | protected ApplicationSet에 kafka, mongodb 추가 |
| 자원 | Kafka broker, Entity Operator, MongoDB 자원 추가, ResourceQuota 값(prod 5Gi, stg 4Gi), 공용 도구 자원, 보존 기간으로 디스크 관리 |
| 비밀값 | MongoDB root, member, Kafbat용 kafka 비밀번호, `kafbat-ui-secret` 추가. Kafka 도메인 계정은 Strimzi가 Secret 자동 생성 |
| 관리 화면과 DB 접속 | Kafbat UI, MongoDB, Kafka 접속 주소와 계정 규칙, port-forward 추가 |
| 도메인 추가 (DB, 메시지) | 새 섹션. PostgreSQL(`managed.roles`, `Database`), MongoDB(users-job), Kafka(KafkaUser, KafkaTopic) 도메인 추가 방법과 주의 |
| 주의 | protected 앱 목록에 kafka, mongodb 추가, Strimzi API `kafka.strimzi.io/v1` |

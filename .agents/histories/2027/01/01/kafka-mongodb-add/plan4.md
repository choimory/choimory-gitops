# 목차

- [개요](#개요)
- [작업 마무리 중 발견한 문제](#작업-마무리-중-발견한-문제)
  - [답변](#답변)
  - [문제: 네임스페이스 메모리 한도 초과](#문제-네임스페이스-메모리-한도-초과)
  - [수정안](#수정안)
  - [나머지 확인](#나머지-확인)
  - [마무리 순서](#마무리-순서)

---

# 개요

- 작업 마무리(README 반영)를 위해 README를 확인하다가, `choimory-dev` 네임스페이스의 ResourceQuota `limits.memory`가 새 pod(kafka, mongodb)의 메모리 상한 합계보다 작은 것을 발견
- 그대로 push하면 한도를 넘는 pod 생성이 거부됨. 구현 계획 단계에서 빠뜨린 부분
- ResourceQuota 수정 후 README 반영, done1 작성, calendar 변경 순서로 마무리
- 참고 파일: `projects/choimory-dev/namespaces/base/limits.yaml`, `namespaces/overlays/{stg,prod}/kustomization.yaml`

---

# 작업 마무리 중 발견한 문제

> 작업 마무리

## 답변

`작업 마무리`를 진행하기 전에 멈췄다. README를 확인하다가 이대로 push하면 kafka와 mongodb pod가 만들어지지 않는 문제를 발견했다.

## 문제: 네임스페이스 메모리 한도 초과

`projects/choimory-dev/namespaces`에 네임스페이스별 메모리 한도(ResourceQuota `limits.memory`)가 걸려 있다. 새 pod의 메모리 상한을 더하면 이 한도를 넘어서, 넘치는 pod는 생성이 거부된다.

| 대상 | prod 상한 | stg 상한 |
|---|---|---|
| 기존 (member-api, front, postgres, redis) | 약 1.6Gi | 약 1.0Gi |
| kafka broker | 1Gi | 768Mi |
| Entity Operator (Topic, User) | 512Mi | 512Mi |
| mongodb | 1Gi | 512Mi |
| mongodb 계정 Job (실행 중에만) | 256Mi | 256Mi |
| **합계** | **약 4.4Gi** | **약 3.0Gi** |
| **현재 한도** | **3Gi** | **2Gi** |

## 수정안

`namespaces/overlays/{stg,prod}/kustomization.yaml`의 한도를 올린다. 기존 주석대로 "합계에 롤링 업데이트 여유를 더한 값"으로 잡는다. 여유는 member-api 한 개가 더 뜨는 정도다.

| 환경 | 현재 | 변경 |
|---|---|---|
| prod | 3Gi | **5Gi** |
| stg | 2Gi | **4Gi** |

- 실제 사용 메모리가 늘어나는 게 아니라 상한선만 올리는 것이다. 서버 전체 여유(18Gi)로 충분히 감당된다.
- overlay의 주석("Pod 상한 합계 약 1.6Gi", "약 1.0Gi")도 새 합계로 고친다.

## 나머지 확인

- **NetworkPolicy**: 같은 네임스페이스와 `choimory-infra`에서 오는 요청만 허용한다. Strimzi 오퍼레이터, Kafbat UI, Tailscale 프록시가 모두 `choimory-infra`에 있어서 문제없다.
- **LimitRange**: 새 컨테이너에는 모두 메모리 requests와 limits를 적어 두어서 영향이 없다.

## 마무리 순서

1. ResourceQuota 수정 (위 표)
2. README 반영
   - 구성표, 전체 구조 다이어그램, 디렉토리 구조
   - 설치 순서에 Strimzi와 Kafbat 추가
   - infra-gateway 도구 목록에 Kafbat 추가
   - protected ApplicationSet 목록과 자원 표
   - SealedSecret 표
   - 접속 주소에 mongodb, kafka, Kafbat 추가
   - PostgreSQL 섹션을 선언적 계정 관리 기준으로 수정
3. done1.md 작성
4. calendar를 DONE으로 변경

아직 push와 검증 전이므로, done1.md에는 "검증은 push 후 진행"으로 남긴다. 검증까지 끝낸 뒤 마무리하려면 calendar는 TASK로 둔다. 결정 필요.

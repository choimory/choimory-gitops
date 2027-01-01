## DevOps 주석 규칙

### 적용대상

- Terraform
- Kubernetes Manifest
- Helm
- Kustomize
- ArgoCD
- GitHub Actions
- Jenkins Pipeline
- Dockerfile
- Shell Script
- YAML 기반 CI/CD 및 GitOps 설정
- 그 외 서버 및 인프라 관련 사항들

### Comment

- 주석은 해당 리소스, 설정 블록, 명령이 무엇인지만 한 줄로 간결하게 적는다.
- `~ 확인`, `~ 설치`, `~ 설정`, `~ 배포`처럼 명사형으로 끝내고, `~한다.` 같은 서술형 문장으로 풀어 쓰지 않는다.
- 동작 원리, 배경, 연계 흐름 등을 구구절절 설명하지 않는다.
- 단순히 설정값을 그대로 읽어주는 주석은 작성하지 않는다. (ex. `# replicas 2개`)
- 모든 줄에 달지 않고, 리소스·설정 블록·명령 묶음의 시작 부분에 단다.
- 환경별로 다른 설정은 대상 환경을 함께 적는다. (ex. `# QA 환경 Replica 설정`)
- 기본값과 다르게 설정했거나 삭제·변경 시 장애 가능성이 있는 경우에만, 이유나 주의사항을 짧게 덧붙인다. (ex. `# 사내 TLS 종료 구조로 HTTP 사용`)
- 비밀번호, API Key, Access Key 등의 민감정보는 주석에도 직접 작성하지 않는다.
- 아래 예시는 주석 작성 방식만 참고하며, 코드 컨벤션 기준이 아니다.

### Shell 명령어

```bash
# mergerfs 설치 패키지 및 버전 확인
dpkg-query -W mergerfs

# root 권한으로 mergerfs 버전 확인
sudo mergerfs --version

# mergerfs 지원 옵션 확인
sudo mergerfs --help

# FUSE 설정 확인
cat /etc/fuse.conf

# 확장 속성 관리 도구 설치 여부 확인
command -v getfattr
command -v setfattr

# rsync 버전 및 지원 기능 확인
rsync --version

# 물리 디스크 마운트 및 UUID 확인
findmnt -n -o TARGET,SOURCE,FSTYPE,UUID --mountpoint /mnt/disk1
```

### Shell Script

```bash
#!/bin/bash

# 명령 실패 시 즉시 종료
set -e

SERVICE_NAME="$1"
IMAGE_TAG="$2"

# GitOps 서비스 디렉터리 이동
cd "/home/jenkins/gitops/${SERVICE_NAME}"

# 배포 이미지 태그 변경
kustomize edit set image \
  "registry.example.com/${SERVICE_NAME}:${IMAGE_TAG}"

# GitOps Repository 반영
git add .
git commit -m "deploy: ${SERVICE_NAME} ${IMAGE_TAG}"
git push
```

### Terraform

```hcl
# 운영 K8s 워커 노드 Private Subnet
resource "ncloud_subnet" "prod_k8s_private" {
  vpc_no         = ncloud_vpc.prod.id
  subnet         = "10.10.10.0/24"
  zone           = "KR-1"
  network_acl_no = ncloud_network_acl.prod.id
  subnet_type    = "PRIVATE"
  usage_type     = "GEN"
}

# Private Subnet 아웃바운드 NAT 라우트
resource "ncloud_route" "prod_nat_route" {
  route_table_no         = ncloud_route_table.prod_private.id
  destination_cidr_block = "0.0.0.0/0"
  target_type            = "NATGW"
  target_no              = ncloud_nat_gateway.prod.id
}
```

### Kubernetes Manifest

```yaml
# API Gateway 배포
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: application
spec:
  replicas: 2

  selector:
    matchLabels:
      app: api-gateway

  template:
    metadata:
      labels:
        app: api-gateway

    spec:
      containers:
        - name: api-gateway
          image: registry.example.com/api-gateway:1.0.0

          ports:
            - containerPort: 8080

          env:
            # Redis 접속정보 (Secret 주입)
            - name: REDIS_HOST
              valueFrom:
                secretKeyRef:
                  name: redis-secret
                  key: host
```

### Kubernetes Service / Ingress

```yaml
# API Gateway Service (ALB 연결용 NodePort)
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
spec:
  type: NodePort

  selector:
    app: api-gateway

  ports:
    - port: 80
      targetPort: 8080
```

### Kustomize

```yaml
# QA 환경 overlay
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

images:
  # 배포 이미지 태그 (Jenkins 빌드 시 자동 변경)
  - name: registry.example.com/im-cms
    newTag: "125"

patches:
  # QA 환경 Replica 설정
  - path: deployment-patch.yaml
```

### ArgoCD

```yaml
# QA 환경 im-cms 배포 Application
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: im-cms-qa
  namespace: argocd

spec:
  source:
    repoURL: https://git.example.com/gitops/im-cms.git
    targetRevision: main
    path: saas/overlays/qa

  destination:
    server: https://kubernetes.default.svc
    namespace: application

  syncPolicy:
    automated:
      # Git에서 제거된 리소스 자동 삭제
      prune: true

      # 클러스터 수동 변경 자동 복구
      selfHeal: true
```

### Helm

```yaml
# QA 환경 ArgoCD values
server:
  replicas: 1

  service:
    # 내부 Ingress 전용 노출
    type: ClusterIP

configs:
  params:
    # 사내 TLS 종료 구조로 HTTP 사용
    server.insecure: true
```

### GitHub Actions

```yaml
# im-cms 빌드 및 GitOps 배포
name: Build and Deploy

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build Image
        run: |
          docker build \
            -t registry.example.com/im-cms:${{ github.run_number }} .

      - name: Push Image
        run: |
          docker push \
            registry.example.com/im-cms:${{ github.run_number }}

      # GitOps 이미지 태그 변경 (ArgoCD 자동 반영)
      - name: Update GitOps
        run: |
          ./scripts/update-image-tag.sh \
            im-cms \
            ${{ github.run_number }}
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any

    stages {

        // 이미지 빌드
        stage('Build') {
            steps {
                sh '''
                    nerdctl build \
                      -t ${REGISTRY}/${SERVICE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        // 이미지 Registry 업로드
        stage('Push') {
            steps {
                sh '''
                    nerdctl push \
                      ${REGISTRY}/${SERVICE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        // GitOps 이미지 태그 변경 (ArgoCD 자동 반영)
        stage('Update GitOps') {
            steps {
                sh '''
                    cd /home/jenkins/gitops/${SERVICE_NAME}

                    kustomize edit set image \
                      ${REGISTRY}/${SERVICE_NAME}:${BUILD_NUMBER}

                    git add .
                    git commit -m "deploy: ${SERVICE_NAME} ${BUILD_NUMBER}"
                    git push
                '''
            }
        }
    }
}
```

### Dockerfile

```dockerfile
# 빌드 Stage
FROM gradle:8-jdk21 AS builder

WORKDIR /app

# 의존성 다운로드 (레이어 캐시)
COPY build.gradle settings.gradle ./
RUN gradle dependencies --no-daemon

# 애플리케이션 빌드
COPY src ./src
RUN gradle clean build -x test --no-daemon


# 실행 Stage
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=builder /app/build/libs/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

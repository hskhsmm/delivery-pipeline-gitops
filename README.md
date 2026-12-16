# Delivery Pipeline GitOps

`delivery-demo`가 Kubernetes에서 어떤 이미지를 실행할지 기록하는 저장소입니다. 샌드박스와 운영 실습 환경은 같은 로컬 kind 클러스터의 별도 네임스페이스에서 동작합니다.

| 환경 | Argo CD Application | GitOps `main`의 경로 | 대상 네임스페이스 |
| --- | --- | --- | --- |
| 샌드박스 | `delivery-demo` | [apps/delivery-demo](apps/delivery-demo/) | `delivery-demo` |
| 운영 실습 | `delivery-demo-prod` | [apps/delivery-demo-prod](apps/delivery-demo-prod/) | `delivery-demo-prod` |

운영 실습 환경은 현재 샌드박스에서 검증한 이미지로 시작합니다. 이후 각 Application은 자신이 추적하는 경로의 이미지 설정을 적용합니다.

### 운영 실습 Application 등록

PR 병합 후 GitOps 저장소 루트에서 실행합니다. `kind-delivery-sandbox` 컨텍스트와 GitOps 저장소를 읽을 수 있는 Argo CD가 필요합니다.

```sh
kubectl --context kind-delivery-sandbox apply -f bootstrap/delivery-demo-prod.application.yaml
kubectl --context kind-delivery-sandbox -n argocd get application delivery-demo-prod
kubectl --context kind-delivery-sandbox -n delivery-demo-prod rollout status deployment/delivery-demo --timeout=120s
```

## 배포 설정

- [deployment.yaml](apps/delivery-demo/deployment.yaml)은 Docker Hub 이미지의 정확한 버전을 digest로 지정하고, `/health`로 새 Pod의 준비 상태를 확인합니다.
- [service.yaml](apps/delivery-demo/service.yaml)은 8080 포트로 들어온 요청을 준비된 Pod에 전달합니다.

## 배포 흐름

Jenkins가 새 이미지를 발행하면 Deployment의 이미지 digest를 갱신하는 PR을 엽니다. 사람이 PR을 검토해 병합하면 Argo CD가 변경을 자동으로 적용합니다.

- [#6 주문 화면 v2 배포](https://github.com/hskhsmm/delivery-pipeline-gitops/pull/6)
- [#4 새 Pod의 준비 상태 실패와 기존 서비스 응답 확인](https://github.com/hskhsmm/delivery-pipeline-gitops/pull/4)
- [#5 준비 상태 설정 복구](https://github.com/hskhsmm/delivery-pipeline-gitops/pull/5)

[공유 파이프라인 코드와 사용법](https://github.com/hskhsmm/delivery-pipeline) · [데모 배포 기록과 화면 캡처](https://github.com/hskhsmm/delivery-pipeline-demo/blob/main/docs/evidence/checkout-v2.md)

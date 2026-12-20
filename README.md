# seatsac-onprem-gitops — 온프레미스 폐쇄망

> SeatSAC 앱을 데스크탑 한 대 위의 폐쇄망 Kubernetes에 배포하는 ArgoCD 원본 레포.
> GitHub가 원본(Public)이고, 폐쇄망 안의 ArgoCD는 반입 서버의 **Gitea 미러**(`git.seatsac.internal`)를 읽는다.
> 앱 코드·설계 문서: [`seatsac-onprem`](https://github.com/pinodo/seatsac-onprem) (`docs/service-runtime-contract.md`가 이 레포의 기준).
> EKS 시절 매니페스트는 [`legacy-eks/`](legacy-eks/)에 보관했다(ArgoCD가 읽지 않음, 검사도 하지 않음).

## 구조

```
bootstrap/                  ArgoCD 설치 values + root Application (P3, 처음 한 번만 손으로)
apps/onprem/                App of Apps — 플랫폼 · 데이터 · 서비스 Application
platform/
  metallb/                  L2 주소 풀 192.168.100.240-250
  envoy-gateway/            Gateway API (Gateway 하나 · HTTPRoute /api · /ops · / · auth.)
  cert-manager/             내부 CA(seatsac-internal-ca) 발급
  sealed-secrets/           컨트롤러 (개인 키는 호스트 밖 비공개 백업)
  argo-rollouts/            booking · gateway 블루/그린
  kube-prometheus-stack/    Prometheus · Grafana
  loki/ · alloy/            로그 (파일시스템 PVC, 7일)
  cloudflared/              Cloudflare Tunnel (외부 노출 — 밖으로 나가는 연결 ①)
data/                       namespace cinema-data
  mysql/                    StatefulSet 1개 · 스키마 6개 · db-bootstrap Job · 백업 CronJob
  valkey/ · valkey-ai/      StatefulSet (일반 · 벡터 검색)
  elasticmq/                SQS 호환 큐 cinema-onprem-* · DLQ
  keycloak/                 realm seatsac · 클라이언트 seatsac-web · 그룹 VIP · ADMIN
  litellm/                  LLM 게이트웨이 → Gemini (밖으로 나가는 연결 ② — squid 경유)
base/{service}/             Deployment 또는 Rollout · Service · HPA · NetworkPolicy · PodMonitor · Flyway Job · SealedSecret
overlays/onprem/common/     cinema-infra-endpoints (클러스터 안 주소, 평문)
overlays/onprem/{service}/  ConfigMap {service}-config · image-tag
analysis/                   블루/그린 AnalysisTemplate (그대로)
observability/              대시보드 · 기록 규칙 (그대로, 리포트 내보내기 CronJob은 legacy로)
legacy-eks/                 EKS 시절 apps · base · components · overlays/staging · platform · report-export · README
```

## EKS 버전에서 바뀐 것

| EKS | 온프레미스 |
| --- | --- |
| `platform/karpenter` | 없음 (worker VM 2대 고정, HPA만) |
| `platform/external-secrets` · `base/*/externalsecret.yaml` | SealedSecret (`base/*/sealedsecret.yaml`) |
| `base/*/serviceaccount.yaml`의 Pod Identity | 일반 ServiceAccount (ElasticMQ는 더미 자격 증명) |
| `base/gateway/ingress.yaml`(ALB) | `platform/envoy-gateway`의 HTTPRoute |
| `observability/report-export`(Athena) | ops-api가 Loki를 직접 조회 |
| Terraform ConfigMap `cinema-infra-endpoints` · 서비스 Application(Terraform) | `overlays/onprem/common` · `apps/onprem` (이 레포) |
| 이미지 레지스트리 = ECR(Terraform이 붙임) | `registry.seatsac.internal/cinema/{svc}`(Zot) |

## 배포 흐름

1. 앱 레포 `main` 머지 → 망 밖 GitHub Actions `build-images`가 이미지 tar를 만들고 이 레포 `overlays/onprem/{svc}/image-tag`의 `newTag`를 커밋
2. 반입: 이미지 tar + 두 레포 git bundle을 반입 서버로 → `infra/airgap/load.sh`가 Zot 적재 · Gitea 미러 갱신
3. ArgoCD가 Gitea 미러를 sync (sync wave: SealedSecret -3 → ConfigMap -2 → Flyway Job -1 → 앱 0)

롤백 = 태그 커밋 revert → 미러 갱신 → sync.

## 진행 단계

| 단계 | 이 레포에서 | 상태 |
| --- | --- | --- |
| P3 | `bootstrap/` · `apps/onprem/` · `platform/*` · `observability/`·`analysis/` namespace 전환(`cinema-staging` → `cinema-onprem`, `rules.test.yaml` series 포함, 결제 비교 대시보드의 CloudWatch SQS 패널 → `elasticmq_queue_messages`) · `.coderabbit.yaml` 경로 | ⏳ |
| P4 | `data/*` | ⏳ |
| P5 | `base/*` · `overlays/onprem/*` (`common`은 완료) · `platform/cloudflared` | ⏳ |

## 규칙

- 비밀 값은 **SealedSecret 암호문만**. 평문 `kind: Secret` 금지(`gitops-validate`가 막는다). Gemini 키·Cloudflare 터널 토큰·Keycloak 관리자 비밀번호도 SealedSecret으로
- 내부 주소(`*.seatsac.internal`, `*.cinema-data`, `192.168.100.0/24`)는 공개해도 된다. 집 공인 IP·계정 ID·실제 키는 쓰지 않는다
- 클러스터 직접 수정 금지(selfHeal). 예외는 ops-api 정지/가동(replicas, 시연 뒤 되돌림). 긴급 시 해당 앱 auto-sync 끄고 작업 → Git 반영
- 이미지는 반입 묶음으로 Zot에 들어간 것만. 새 이미지는 AVX2 없이 도는지 확인

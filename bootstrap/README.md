# bootstrap (P3)

ArgoCD 설치 values와 root Application(App of Apps). 맨 처음 한 번만 `helm install` + `kubectl apply -f bootstrap/root-app.yaml`로 올리고(런북 onprem-03), 그 뒤는 ArgoCD가 스스로 관리한다. 원본은 망 안 Gitea 미러 `https://git.seatsac.internal/seatsac/seatsac-onprem-gitops.git`.

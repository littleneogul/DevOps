# 13주차 - 깃옵스 (Argo CD)

## 구성

- Argo CD 설치 (`argocd` 네임스페이스) → `https://localhost:8443` 접속
- `week13/argocd-application.yaml`
  - 감시 대상: `https://github.com/littleneogul/DevOps.git`, `main`, `guestbook/k8s`
  - `automated.prune: true`: Git에서 지우면 클러스터에서도 삭제
  - `automated.selfHeal: true`: 손으로 바꾸면 Git 상태로 원복

```
kubectl apply -f week13/argocd-application.yaml
kubectl get application -n argocd
# guestbook   Synced   Healthy
```

## 1. Git 수정 → 클러스터 반영 (replicas 2 → 4)

```
sed -i 's/replicas: 2/replicas: 4/' guestbook/k8s/deployment.yaml
# PR #6 머지 (ae577aa)
```

- Argo가 Git을 몇 분 간격으로 확인해서 바로 반영되지는 않음
- REFRESH를 누르자 `Synced to main (ae577aa)` → guestbook Pod 4개
- kubectl 명령 없이 Git 커밋만으로 클러스터가 바뀜

## 2. selfHeal (손으로 바꾸면 되돌림)

```
kubectl scale deployment guestbook --replicas=10
kubectl get pods -l app=guestbook    # 새 Pod 6개가 바로 Terminating
kubectl get pods -l app=guestbook    # 다시 4개
```

- 10주차·11주차에 `scale`, `patch`로 바꾼 값이 `apply` 한 번에 되돌아간 것을 Argo가 자동으로 해 줌

## 3. Git에서 되돌리기 (revert)

```
git revert "$SCALE_COMMIT" --no-edit
# PR #7 머지 (ed2d4a7) → Pod 2개
```

## 4. prune (Git에서 지우면 클러스터에서도 삭제)

```
# hello.yaml 추가 (PR #8, 06acc1a)
kubectl get cm hello      # hello   1   27s

# hello.yaml 삭제 (PR #9, 54727a2)
kubectl get cm hello      # Error from server (NotFound): configmaps "hello" not found
```

## 5. CI/CD 완주

```
코드 수정(제목에 CI/CD) → PR #10 → Actions 검사·빌드 → GHCR (d457fde)
→ deployment.yaml image 태그 v1 → d457fde (PR #11, 45da545)
→ Argo가 감지해서 롤링 업데이트
```

```
kubectl get deploy guestbook -o jsonpath='{.spec.template.spec.containers[0].image}'
# ghcr.io/littleneogul/guestbook:d457fde
```

- 브라우저: **현우의 방명록 CI/CD** (Pod/Host: guestbook-75d8cc8b8c-…)

## 6. 모니터링

```
minikube addons enable metrics-server
kubectl top nodes
kubectl top pods
```

```
error: Metrics API not available        # 켜자마자 실행하면 아직 준비가 안 됨

NAME       CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
minikube   291m         2%       1689Mi          10%

NAME                         CPU(cores)   MEMORY(bytes)
guestbook-75d8cc8b8c-pr9tn   1m           27Mi
guestbook-75d8cc8b8c-rzgjc   1m           27Mi
redis-57d7f66958-j6qjs       4m           4Mi
```

- 방명록 Pod 하나는 CPU 1m(0.001코어), 메모리 27Mi 정도로 매우 가벼움
- deployment.yaml의 limits(CPU 500m, 메모리 128Mi)보다 훨씬 낮게 사용 중

## 정리

- Git이 곧 진실: 바꾸고 싶으면 Git을 고치고, 손으로 바꾼 것은 사라짐
- 방향은 Git → 클러스터 한쪽뿐 (클러스터를 바꿔도 Git은 안 바뀜)
- 배포 이력이 전부 PR과 커밋으로 남아서, 무엇이 언제 바뀌었는지 Git만 보면 알 수 있음

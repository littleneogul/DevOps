# 10주차 혼자 해보기 - 쿠버네티스 배포와 서비스

## 1. replicas를 5로 늘리기

```
kubectl scale deployment guestbook --replicas=5
kubectl get pods -o wide
```

![replicas 5](images/10주차_replicas_5.jpg)

- Pod 5개 모두 STATUS는 Running
- 처음 띄운 2개(`x8865`, `x8cj4`)는 READY `0/1`
  - 원인: 앱은 시작할 때 한 번만 Redis에 연결을 시도함
  - 이 두 Pod는 Redis보다 먼저 떠서 연결에 실패했고, 그 뒤로 `/readyz`가 계속 503을 반환함
  - Running이어도 Ready가 아니면 정상 상태가 아니라는 것을 확인함

## 2. 서비스를 통과한 요청의 hostname

```
kubectl run hostcheck --rm -it --restart=Never --image=busybox -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8; do wget -qO- http://guestbook/healthz; echo; done'
```

```
{"hostname":"guestbook-7bfd568978-zqksx","status":"ok"}
{"hostname":"guestbook-7bfd568978-g8j9z","status":"ok"}
{"hostname":"guestbook-7bfd568978-g8j9z","status":"ok"}
{"hostname":"guestbook-7bfd568978-g8j9z","status":"ok"}
{"hostname":"guestbook-7bfd568978-zqksx","status":"ok"}
{"hostname":"guestbook-7bfd568978-fcsx8","status":"ok"}
{"hostname":"guestbook-7bfd568978-zqksx","status":"ok"}
{"hostname":"guestbook-7bfd568978-g8j9z","status":"ok"}
```

- 같은 주소(`http://guestbook`)로 요청했는데 서로 다른 Pod 3개(`zqksx`, `g8j9z`, `fcsx8`)가 응답함
- READY 0/1이던 `x8865`, `x8cj4`에는 요청이 한 번도 가지 않음
  - Service는 Ready 상태인 Pod에만 요청을 보낸다는 것을 확인함

## 3. Pod 강제 삭제 → 자동 복구

```
kubectl delete pod guestbook-7bfd568978-fcsx8 --force --grace-period=0
kubectl get pods
```

- `fcsx8`을 삭제하자 바로 `jcnns`가 새로 생성됨 (AGE 5s)
- ReplicaSet이 replicas 5개를 계속 유지함 (자가 치유)

## 4. v1 → v2 롤링 업데이트

```
sed -i 's/{{ title }}/{{ title }} v2/' templates/index.html
docker build -t ghcr.io/littleneogul/guestbook:v2 .
minikube image load ghcr.io/littleneogul/guestbook:v2
kubectl set image deployment/guestbook web=ghcr.io/littleneogul/guestbook:v2
kubectl rollout status deployment/guestbook
kubectl annotate deployment/guestbook kubernetes.io/change-cause="v2: 제목 변경" --overwrite
kubectl rollout history deployment/guestbook
```

```
REVISION  CHANGE-CAUSE
1         <none>
2         v2: 제목 변경
```

- `3 out of 5 → 4 out of 5 → old replicas pending termination` 순서로 Pod가 하나씩 교체됨
- 서비스를 멈추지 않고 새 버전으로 바뀜

## 5. 롤백

```
kubectl rollout undo deployment/guestbook
kubectl rollout status deployment/guestbook
kubectl rollout history deployment/guestbook
```

```
REVISION  CHANGE-CAUSE
2         v2: 제목 변경
3         <none>
```

- 롤백하면 과거 번호(1)로 돌아가는 게 아니라, v1 설정이 새 번호 3으로 다시 기록됨
- 경고: `kubectl apply`로 관리하던 리소스를 명령어로 바꾸면 YAML 파일과 실제 클러스터 상태가 달라질 수 있음
  - 나중에 "Git이 곧 진실"인 GitOps(ArgoCD)가 필요한 이유와 연결됨

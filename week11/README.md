# 11주차 혼자 해보기 - 쿠버네티스 설정과 상태 점검

## 1. Secret을 base64 -d로 읽기

```
kubectl get secret guestbook-secret -o yaml | grep REDIS_PASSWORD
kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
```

![secret](images/11_secret.png)

- Secret에 저장된 값은 `Q0hBTkdFX01F`처럼 알아보기 힘든 문자열로 보임
- 하지만 `base64 -d` 한 줄이면 원래 값 `CHANGE_ME`가 그대로 나옴
- **왜 안전하지 않은가**
  - base64는 암호화가 아니라 표기 방식만 바꾸는 **인코딩**이라 열쇠 없이 누구나 되돌릴 수 있음
  - 게다가 `-o yaml` 출력의 `last-applied-configuration` 주석에는 평문(`"CHANGE_ME"`)이 그대로 남아 있음
  - 그래서 `secret.yaml`은 `.gitignore`에 넣고, Git에는 `secret.yaml.example`(값은 `CHANGE_ME`)만 올림

## 2. ConfigMap만 바꿔서 제목과 색 변경

```
sed -i 's/APP_TITLE: .*/APP_TITLE: "현우의 방명록"/' guestbook/k8s/configmap.yaml
sed -i 's/THEME_COLOR: .*/THEME_COLOR: "#7c3aed"/' guestbook/k8s/configmap.yaml
kubectl apply -f guestbook/k8s/configmap.yaml
kubectl rollout restart deployment guestbook
kubectl rollout status deployment guestbook
```

| 변경 전 | 변경 후 |
|---|---|
| ![before](images/11_before.png) | ![after](images/11_after.png) |

![configmap](images/11_configmap.png)

- 이미지를 다시 빌드하지 않고 ConfigMap 값만 바꿔서 제목(`방명록 (k8s)` → `현우의 방명록`)과 색(초록 → 보라)을 바꿈
- `apply`만 하면 화면이 그대로임
  - 환경 변수는 Pod가 **시작할 때** 읽기 때문
  - `rollout restart`로 Pod를 새로 띄워야 새 값이 반영됨
- Pod/Host 이름도 `7bfd568978-…` → `ccdd665b5-…`로 바뀜 (새 ReplicaSet)

## 3-1. readiness 실패 (READY 0/1)

```
kubectl scale deployment redis --replicas=0
kubectl get pods -w
kubectl scale deployment redis --replicas=1
kubectl get pods -w
```

![readiness](images/11_readiness.png)

- Redis를 끄자 guestbook Pod 5개가 STATUS는 Running인 채로 READY만 `1/1` → `0/1`
  - `/readyz`가 Redis에 ping을 보내는데 실패해서 503을 반환하기 때문
  - Service는 이 Pod들을 명단에서 빼서 요청을 보내지 않음
- RESTARTS는 0 그대로임 → readiness는 컨테이너를 **재시작하지 않고 트래픽만 막음**
- Redis를 다시 켜자 몇 초 만에 다시 `1/1`로 자동 복구됨
- 10주차와 비교
  - 10주차: Redis보다 먼저 뜬 Pod는 처음 연결부터 실패해서 계속 `0/1`
  - 이번: 이미 연결된 상태에서 Redis가 잠깐 사라진 것이라 ping만 성공하면 복구됨
  - 같은 READY 0/1이라도 원인에 따라 복구 여부가 다름

## 3-2. liveness 실패 (RESTARTS 증가)

```
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},"periodSeconds":5,"failureThreshold":2}}]}}}}'
kubectl get pods -w
kubectl describe pod guestbook-6d888986f7-sh6mc | tail -15
```

![liveness](images/11_liveness.png)

![describe](images/11_describe.png)

- 없는 경로(`/devops`)로 liveness를 걸자 RESTARTS가 1 → 2 → 3 → 4 → 5로 계속 증가
- describe의 Events에서 원인 확인
  - `Liveness probe failed: HTTP probe failed with statuscode: 404`
  - `Container web failed liveness probe, will be restarted`
- 앱은 멀쩡한데 probe 경로가 틀려서 kubelet이 정상 컨테이너를 계속 죽이고 다시 띄움
  - **probe 설정 실수 하나로 멀쩡한 서비스가 계속 재시작될 수 있음**

### 원복

```
kubectl apply -f guestbook/k8s/deployment.yaml
kubectl get pods -w
```

![recovered](images/11_recovered.png)

- `apply -f`로 YAML 파일 상태로 되돌리자 RESTARTS 0인 정상 Pod로 교체됨
- 10주차에 `kubectl scale`로 5개로 늘렸던 replicas도 파일에 적힌 2개로 돌아옴
  - 명령어(`scale`, `patch`)로 바꾼 것은 임시일 뿐이고, 결국 **파일이 기준**이 됨
  - 이것이 "Git이 곧 진실"인 GitOps(13주차)로 이어짐

## 4. 트러블슈팅 3단 루틴 (내 말로)

| 단계 | 명령 | 무엇을 보나 |
|---|---|---|
| 1. 겉보기 | `kubectl get pods` | STATUS, READY, RESTARTS로 **무엇이 이상한지** 파악 |
| 2. 주변 기록 | `kubectl describe pod <이름>` | 맨 아래 Events에서 **쿠버네티스가 본 원인** 확인 (이미지, probe, 스케줄 문제 등) |
| 3. 앱 속마음 | `kubectl logs <이름>` (`--previous`) | **앱이 직접 남긴 에러** 확인, 재시작됐다면 직전 로그를 봐야 함 |

- 큰 그림 → 쿠버네티스 시점 → 앱 시점 순서로 점점 좁혀 들어가는 것
- 이번 실습에서 실제로 쓴 예
  - liveness 실패: `get pods`(RESTARTS 증가) → `describe`(Events에 404) → 원인 확인, logs까지 갈 필요 없음
  - readiness 실패: `get pods`(READY 0/1, RESTARTS 0) → 재시작이 아니라 준비가 안 된 문제라고 범위를 좁힘

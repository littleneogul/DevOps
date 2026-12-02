# 12주차 - 깃허브 액션 (CI)

## 구성

```
DevOps/
├── .github/workflows/build.yml   # CI 워크플로 (린트 → 테스트 → 이미지 빌드 → GHCR 푸시)
└── guestbook/
    └── tests/test_app.py         # /healthz, 글 등록·조회 테스트
```

- **PR**: 린트, 테스트, 빌드까지만 실행 (푸시 안 함)
- **main 머지 후**: 린트, 테스트, 빌드 후 `ghcr.io/littleneogul/guestbook:<커밋7자리>`, `latest`로 푸시

## 1. push 전 로컬 검사

```
docker run --rm -v "$PWD":/app -w /app -e PYTHONDONTWRITEBYTECODE=1 python:3.12-slim \
  sh -c "pip install -q ruff -r requirements.txt && ruff check . --select=E9,F --no-cache && python -m unittest discover -s tests -v"
```

```
All checks passed!
test_add_and_read ... ok
test_health ... ok
Ran 2 tests in 0.029s
OK
```

## 2. 실패와 해결

### 2-1. 워크플로가 안 보임 (`no runs found`)
- 증상: PR을 만들고 머지했는데 `gh pr checks`는 "no checks reported", `gh run list`는 "no runs found"
- 확인: `gh api .../actions/permissions` → Actions는 켜져 있음, `gh workflow list` → 워크플로도 등록되어 있음
- 원인: githubstatus.com 확인 결과 **GitHub Actions 장애(Incident with Webhooks and Actions)**로 실행이 지연됨
- 조치: `gh workflow run build.yml --ref main`으로 수동 실행, 이후 장애가 복구되면서 밀린 실행이 처리됨
- 배운 점: 내 설정만 의심하지 말고 외부 서비스 상태도 확인해야 함

### 2-2. GHCR 푸시 403
- 증상: 린트, 테스트, 로그인까지 통과했는데 `빌드 & 푸시` 단계에서 실패
  ```
  failed to push ghcr.io/littleneogul/guestbook:latest: denied: permission_denied: write_package
  ```
- 원인: 6주차에 로컬에서 `docker push`로 만든 패키지라 이 레포의 `GITHUB_TOKEN`에 쓰기 권한이 없음
- 조치: Package settings → Manage Actions access → `DevOps` 레포 추가, Role **Write** → `gh run rerun --failed`
- 배운 점: Actions가 쓰는 토큰은 내 계정 권한과 다름

## 3. 브랜치 보호

- Settings → Branches → classic branch protection rule (`main`)
  - Require a pull request before merging (approvals 해제)
  - Require status checks to pass: `build`
  - Do not allow bypassing the above settings
- `gh api repos/littleneogul/DevOps/branches/main --jq '.protected'` → `true`

## 4. 깨진 코드 PR (#12)

```
echo "def broken2(:" >> guestbook/app.py
git commit -am "깨진 코드로 PR" && git push -u origin feature/broken-test
gh pr create --fill
gh pr checks --watch        # X Build and Push Image/build (pull_request)
gh pr merge --squash --delete-branch
# X Pull request #12 is not mergeable: the base branch policy prohibits the merge.
```

- CI가 문법 오류를 잡고, 브랜치 보호가 머지 버튼을 막음
- 마지막 줄을 지우고 다시 push → 검사 통과(초록 ✓) → 머지 가능

```
sed -i '$ d' guestbook/app.py
git commit -am "수정" && git push
gh pr checks --watch        # ✓ All checks were successful
gh pr merge --squash --delete-branch
```

## 정리

- CI의 진짜 가치는 이미지를 만드는 것보다 **깨진 코드가 main에 들어가지 못하게 막는 것**
- 나는 `git push`와 PR만 했고, 검사·빌드·이미지 게시는 Actions가 자동으로 함

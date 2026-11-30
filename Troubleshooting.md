# Troubleshooting

자주 겪는 문제와 해결 방법이다.

처음이라면: [Getting Started](Getting-Started) · 규칙이 궁금하면: [Development Guide](Development-Guide) · [Home](Home)

## Git / GitHub

### push가 거절된다 (`non-fast-forward`, `rejected`)

원격에 내 로컬에 없는 커밋이 있다는 뜻이다. 먼저 받아서 합친 다음 다시 push한다.

```bash
git pull --rebase origin <브랜치>
git push
```

이미 push한 내 브랜치의 커밋을 `--amend`로 고쳤다면 아래처럼 덮어쓴다. main에는 쓰면 안 된다.

```bash
git push --force-with-lease origin <브랜치>
```

### SSH로 push가 안 된다 (`Connection timed out`)

네트워크에서 SSH(22번 포트)가 막혀 있는 경우다. 원격 주소를 HTTPS로 바꾸면 된다.

```bash
git remote set-url origin https://github.com/ParkJongHwan517/donga_oss.git
gh auth setup-git
```

### 내 PR을 Approve할 수 없다

GitHub는 PR 작성자가 자기 PR을 승인하지 못하게 한다. 개인 저장소라면 브랜치 보호에서 Require approvals를 끄고 PR 필수만 남긴다. 리뷰는 Comment로 남기면 된다.

### squash 병합 후 `git branch -d`가 안 된다

Squash는 커밋을 새로 만들어서 병합하기 때문에 Git이 병합되지 않았다고 판단한다. 병합이 끝난 브랜치라면 `-D`로 지운다.

```bash
git branch -D <브랜치>
```

### `LF will be replaced by CRLF` 경고

Windows 줄바꿈 변환 안내라서 오류가 아니다. 무시해도 된다.

### 실수로 `.env`나 키를 커밋했다

1. 그 키부터 바로 폐기하고 새로 발급한다. 이게 제일 중요하다.
2. `.env`를 `.gitignore`에 넣고 `git rm --cached .env`로 추적을 끊는다.
3. 이력에서도 지워야 하면 `git filter-repo` 같은 도구를 쓴다. 이미 push했다면 키는 유출된 것으로 봐야 한다.

## GitHub Actions

### 워크플로우가 안 돈다

`schedule`은 기본 브랜치(main)에 있어야 돈다. 파일은 `.github/workflows/`에 `.yml`로 있어야 하고, Actions 탭에서 그 워크플로우가 비활성화되어 있지 않은지 확인한다. 수동 실행 버튼(Run workflow)은 `workflow_dispatch`가 있어야 보인다.

### `Resource not accessible by integration`으로 실패한다

`permissions:`에 필요한 권한이 없어서 그렇다. 이슈 댓글은 `issues: write`, PR 댓글은 `pull-requests: write`를 넣는다.

### `sla-tracker`가 오래된 이슈에 라벨을 붙인다

이 워크플로우는 댓글이 없고 48시간이 지난 열린 이슈를 전부 대상으로 한다. `schedule`을 켜기 전에 오래된 이슈를 먼저 정리한다.

## 백엔드 (FastAPI / Supabase)

### `ModuleNotFoundError`

가상환경이 켜져 있지 않거나 패키지가 설치되지 않은 경우다.

```bash
source .venv/Scripts/activate   # Windows (Git Bash)
pip install -r requirements-dev.txt
```

### `Address already in use` (8000번 포트)

다른 프로그램이 포트를 쓰고 있다. 다른 포트로 실행한다.

```bash
uvicorn app.main:app --reload --port 8001
```

### Supabase 연결이 안 된다 (`Invalid API key`, `Invalid URL`)

`.env`의 `SUPABASE_URL`, `SUPABASE_KEY`에 오타나 공백, 따옴표가 없는지 본다. 프로젝트 루트에서 실행하는지, `python-dotenv`로 `.env`를 불러오는지도 확인한다. Supabase 대시보드의 Project Settings → API 값과 비교해 본다.

### 브라우저에서 CORS 오류가 난다

다른 포트에서 띄운 프런트엔드가 API를 부를 때 생긴다. FastAPI에 `CORSMiddleware`로 허용할 출처를 넣는다.

## 그래도 안 되면

[Issues](https://github.com/ParkJongHwan517/donga_oss/issues)에서 같은 문제가 있는지 찾아본다. 질문은 Discussions의 Q&A에, 버그는 Issue에 올리고, 에러 메시지 전체와 실행한 명령을 같이 적는다. 해결하면 이 문서에 추가한다.

# Troubleshooting

자주 겪는 문제와 해결 방법입니다.

처음이라면: [Getting Started](Getting-Started) · 규칙이 궁금하면: [Development Guide](Development-Guide) · [Home](Home)

## Git / GitHub

### push가 거절된다 (`non-fast-forward`, `rejected`)
원격에 내 로컬에 없는 커밋이 있다는 뜻입니다.
```bash
git pull --rebase origin <브랜치>
git push
```
커밋을 고쳐서(`--amend`) 이미 push한 내 브랜치라면 안전하게 덮어씁니다.
```bash
git push --force-with-lease origin <브랜치>
```
`main`에는 쓰지 마세요.

### 기여자(contributors)가 2명으로 뜬다
커밋 메시지 끝의 `Co-Authored-By:` 줄 때문입니다. 그 줄을 지우고 `git commit --amend`한 뒤 `--force-with-lease`로 push합니다.

### 내 PR을 Approve할 수 없다
GitHub는 PR 작성자가 자기 PR을 승인하지 못하게 합니다.
- 개인 레포라면 브랜치 보호의 **Require approvals**를 끕니다. (PR 필수만 유지)
- 리뷰는 **Comment**로 제출하면 됩니다.

### squash 병합 후 `git branch -d`가 실패한다
Squash는 커밋을 새로 만들어 병합하므로 Git이 "병합되지 않았다"고 판단합니다. 병합이 끝난 브랜치라면 `-D`로 지웁니다.
```bash
git branch -D <브랜치>
```

### `LF will be replaced by CRLF` 경고
Windows의 줄바꿈 변환 안내이며 오류가 아닙니다. 무시해도 됩니다.

### 실수로 `.env`나 키를 커밋했다
1. **해당 키를 즉시 폐기**하고 새로 발급합니다. (가장 중요)
2. `.env`를 `.gitignore`에 넣고 `git rm --cached .env`로 추적을 끊습니다.
3. 이력에서 지워야 하면 `git filter-repo` 등을 사용합니다. 이미 push했다면 키가 유출된 것으로 간주하세요.

## GitHub Actions

### 워크플로우가 실행되지 않는다
- `schedule`은 **기본 브랜치(main)** 에 있어야 동작합니다.
- 파일 위치는 `.github/workflows/`이고 확장자는 `.yml`이어야 합니다.
- Actions 탭에서 워크플로우가 비활성화되어 있지 않은지 확인합니다.
- 수동 실행은 `workflow_dispatch`가 있어야 **Run workflow** 버튼이 보입니다.

### `Resource not accessible by integration`으로 실패한다
`permissions:`에 필요한 권한이 없는 경우입니다. 이슈 댓글은 `issues: write`, PR 댓글은 `pull-requests: write`를 추가합니다.

### `sla-tracker`가 기존 이슈에 라벨을 붙인다
`schedule`을 켜기 전에 오래된 이슈를 먼저 정리하세요. 이 워크플로우는 댓글이 없고 48시간이 지난 열린 이슈 전부를 대상으로 합니다.

## 백엔드 (FastAPI / Supabase)

### `ModuleNotFoundError`
가상환경이 활성화되지 않았거나 패키지가 설치되지 않았습니다.
```bash
source .venv/Scripts/activate   # Windows (Git Bash)
pip install fastapi uvicorn supabase python-dotenv
```

### `Address already in use` (포트 8000)
다른 프로세스가 포트를 쓰고 있습니다. 다른 포트로 실행합니다.
```bash
uvicorn app.main:app --reload --port 8001
```

### Supabase 연결이 안 된다 (`Invalid API key`, `Invalid URL`)
- `.env`의 `SUPABASE_URL`, `SUPABASE_KEY`에 오타, 공백, 따옴표가 없는지 확인합니다.
- 프로젝트 루트에서 실행하고 있는지, `python-dotenv`로 `.env`를 불러오고 있는지 확인합니다.
- Supabase 대시보드의 Project Settings → API 값과 비교합니다.

### 브라우저에서 CORS 오류가 난다
프런트엔드(HTML/JS)가 다른 포트에서 API를 호출할 때 발생합니다. FastAPI에 `CORSMiddleware`로 허용 출처를 지정합니다.

## 그래도 해결되지 않으면
1. [Issues](https://github.com/ParkJongHwan517/donga_oss/issues)에서 같은 문제를 검색합니다.
2. 질문은 Discussions의 Q&A에, 버그는 Issue에 올립니다. 에러 메시지 전문과 실행한 명령을 함께 적어 주세요.
3. 해결되면 이 문서에 추가합니다. 규칙은 [Development Guide](Development-Guide)를 따릅니다.

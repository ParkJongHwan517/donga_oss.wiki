# Getting Started

저장소를 받아서 개발을 시작하기까지의 순서다.

다음: [Development Guide](Development-Guide) · 문제가 생기면: [Troubleshooting](Troubleshooting) · [Home](Home)

## 1. 준비물

Git, GitHub 계정, Python 3.10 이상, Visual Studio Code가 필요하다. PR을 명령어로 만들고 싶으면 GitHub CLI(`gh`)도 있으면 좋다.

## 2. 저장소 받기

```bash
git clone https://github.com/ParkJongHwan517/donga_oss.git
cd donga_oss
```

## 3. 저장소 구성

| 위치 | 내용 |
|---|---|
| `README.md` | 프로젝트 소개, 기술스택, 12주 마일스톤 |
| `docs/` | 주차별 문서, `adr/`(기술 결정 기록) |
| `dashboard/index.html` | DORA 지표 대시보드 (브라우저로 열면 보임) |
| `.github/` | 이슈/PR 템플릿, CODEOWNERS, GitHub Actions 워크플로우 |
| `CONTRIBUTING.md`, `REVIEW_GUIDE.md` | 협업 규칙 |

## 4. 백엔드 환경

백엔드는 Python + FastAPI + Supabase로 만든다([ADR-0001](https://github.com/ParkJongHwan517/donga_oss/blob/main/docs/adr/0001-use-fastapi-and-supabase.md)).

```bash
python -m venv .venv

# Windows (Git Bash)
source .venv/Scripts/activate
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements-dev.txt
```

### 환경 변수

프로젝트 루트에 `.env` 파일을 만든다. 이 파일은 `.gitignore`에 들어 있어서 커밋되지 않는다.

```
SUPABASE_URL=https://<프로젝트-ID>.supabase.co
SUPABASE_KEY=<anon-key>
```

키는 코드, 이슈, 커밋 메시지에 절대 붙여 넣지 않는다.

### 서버 실행

```bash
uvicorn app.main:app --reload
```

`http://127.0.0.1:8000/docs`에서 API 문서를 볼 수 있다.

## 5. 처음 기여해 보기

1. main에서 브랜치를 만든다: `git switch -c docs/my-first-change`
2. 파일을 고치고 커밋한다: `git commit -m "docs: 오타 수정"`
3. push하고 PR을 만든다.

자세한 규칙은 [Development Guide](Development-Guide)에 있다.

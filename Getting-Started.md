# Getting Started

저장소를 받아서 개발을 시작하기까지의 순서입니다.

다음 단계: [Development Guide](Development-Guide) · 문제가 생기면: [Troubleshooting](Troubleshooting) · [Home](Home)

## 1. 준비물
| 도구 | 용도 |
|---|---|
| Git | 버전 관리 |
| GitHub 계정 | 저장소, PR |
| Python 3.10 이상 | 백엔드(FastAPI) |
| Visual Studio Code | 편집기 |
| GitHub CLI(`gh`) | PR 생성 (선택) |

## 2. 저장소 받기
```bash
git clone git@github.com:ParkJongHwan517/donga_oss.git
cd donga_oss
```

## 3. 현재 저장소 구성
| 위치 | 내용 |
|---|---|
| `README.md` | 프로젝트 소개, 기술스택, 12주 마일스톤 |
| `docs/` | 주차별 문서, `adr/`(기술 결정 기록) |
| `dashboard/index.html` | DORA 지표 대시보드 (브라우저로 열면 확인) |
| `.github/` | 이슈/PR 템플릿, CODEOWNERS, GitHub Actions 워크플로우 |
| `CONTRIBUTING.md`, `REVIEW_GUIDE.md` | 협업 규칙 |

## 4. 백엔드 환경 (Week 2 구현 시 사용)
백엔드는 Python + FastAPI + Supabase로 구성합니다. ([ADR-0001](https://github.com/ParkJongHwan517/donga_oss/blob/main/docs/adr/0001-use-fastapi-and-supabase.md))
아직 백엔드 코드가 없으니, 아래는 구현을 시작할 때 따라 할 절차입니다.

```bash
python -m venv .venv

# Windows (Git Bash)
source .venv/Scripts/activate
# macOS / Linux
# source .venv/bin/activate

pip install fastapi uvicorn supabase python-dotenv
```
`requirements.txt`가 생기면 `pip install -r requirements.txt`로 바꿉니다.

### 환경 변수
프로젝트 루트에 `.env` 파일을 만듭니다. 이 파일은 `.gitignore`에 들어 있어 **커밋되지 않습니다.**
```
SUPABASE_URL=https://<프로젝트-ID>.supabase.co
SUPABASE_KEY=<anon-key>
```
키를 코드, 이슈, 커밋 메시지에 절대 붙여넣지 마세요.

### 서버 실행
```bash
uvicorn app.main:app --reload
```
`http://127.0.0.1:8000/docs`에서 API 문서를 확인할 수 있습니다. (`app/main.py`는 구현 후 생성됩니다.)

## 5. 첫 기여 해보기
1. `main`에서 브랜치를 만든다: `git switch -c docs/my-first-change`
2. 파일을 고치고 커밋한다: `git commit -m "docs: 오타 수정"`
3. push하고 PR을 만든다.

자세한 규칙은 [Development Guide](Development-Guide)에 있습니다.

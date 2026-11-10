# Development Guide

개발할 때 지키는 규칙입니다.

이전: [Getting Started](Getting-Started) · 문제가 생기면: [Troubleshooting](Troubleshooting) · [Home](Home)

## 1. 브랜치 전략 (Feature Branch)
- `main`은 항상 동작하는 상태로 유지하고, 직접 push하지 않습니다.
- 작업마다 `main`에서 브랜치를 새로 만듭니다.

| 접두사 | 용도 | 예시 |
|---|---|---|
| `feat/` | 새 기능 | `feat/size-compare` |
| `fix/` | 버그 수정 | `fix/null-size-error` |
| `docs/` | 문서 | `docs/adr-structure` |
| `chore/` | 설정, 기타 | `chore/pr-template-codeowners` |
| `ci/` | 워크플로우 | `ci/community-workflows` |

## 2. 커밋 메시지 (Conventional Commits)
```
<type>(<scope>): <설명>
```
type: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

예: `feat(compare): 기준 옷 대비 허리 차이 계산 추가`

## 3. PR과 리뷰
1. 브랜치를 push하고 PR을 만듭니다. PR 템플릿을 채웁니다.
2. 리뷰는 태그로 남깁니다.
   - **[MUST]**: 반드시 수정. 해결 전에는 병합하지 않습니다.
   - **[SHOULD]**: 권장. 수정하거나 이유를 답변합니다.
3. [MUST]를 모두 해결하면 Squash and merge하고 브랜치를 삭제합니다.

세부 규칙: [CONTRIBUTING.md](https://github.com/ParkJongHwan517/donga_oss/blob/main/CONTRIBUTING.md), [REVIEW_GUIDE.md](https://github.com/ParkJongHwan517/donga_oss/blob/main/REVIEW_GUIDE.md)

## 4. 기술 결정은 ADR로 남기기
- 큰 변경은 먼저 Discussions의 **RFC** 카테고리에서 논의합니다.
- 결론이 나면 `docs/adr/`에 [ADR 템플릿](https://github.com/ParkJongHwan517/donga_oss/blob/main/docs/adr/0000-template.md)으로 기록합니다.
- 구조와 목록: [docs/adr](https://github.com/ParkJongHwan517/donga_oss/tree/main/docs/adr)

## 5. 이슈와 Discussions
| 상황 | 어디에 |
|---|---|
| 버그 발견 | Issue (Bug report) |
| 만들 기능이 정해짐 | Issue (Feature request) |
| 방법을 모름 | Discussions → Q&A |
| 아이디어 | Discussions → Ideas |
| 구조를 크게 바꾸고 싶음 | Discussions → RFC |

## 6. 자동화 (GitHub Actions)
| 워크플로우 | 역할 |
|---|---|
| `metrics.yml` | PR 병합 시 리드타임 계산 |
| `week2-report.yml` | 주간 DORA 리포트 |
| `auto-reply.yml` | 새 이슈/PR에 안내 댓글 |
| `sla-tracker.yml` | 48시간 안에 답이 없는 이슈에 `sla-breached` 라벨 (초안, 수동 실행) |
| `weekly-summary.yml` | 매주 월요일 주간 활동 요약 이슈 생성 |

## 7. 보안 수칙
- `.env`, 키, 토큰은 커밋하지 않습니다. (`.gitignore`로 제외됨)
- 실수로 올렸다면 키를 즉시 폐기하고 새로 발급하세요. 커밋을 지워도 이력에는 남습니다. 해결 방법은 [Troubleshooting](Troubleshooting)을 보세요.

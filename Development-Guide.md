# Development Guide

개발할 때 지키는 규칙이다.

이전: [Getting Started](Getting-Started) · 문제가 생기면: [Troubleshooting](Troubleshooting) · [Home](Home)

## 1. 브랜치 전략 (Feature Branch)

main은 항상 동작하는 상태로 두고 직접 push하지 않는다. 작업할 때마다 main에서 브랜치를 새로 만든다.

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

type은 `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci` 중에서 쓴다. 예를 들면 `feat(compare): 기준 옷 대비 허리 차이 계산 추가`처럼 쓴다.

## 3. PR과 리뷰

브랜치를 push하고 PR 템플릿을 채워서 PR을 만든다. 리뷰 코멘트는 태그로 시작한다. [MUST]는 꼭 고쳐야 하는 것이라 해결하기 전에는 병합하지 않고, [SHOULD]는 고치거나 안 고치는 이유를 답글로 남긴다. [MUST]를 다 해결하면 Squash and merge로 병합하고 브랜치를 지운다.

자세한 규칙은 [CONTRIBUTING.md](https://github.com/ParkJongHwan517/donga_oss/blob/main/CONTRIBUTING.md)와 [REVIEW_GUIDE.md](https://github.com/ParkJongHwan517/donga_oss/blob/main/REVIEW_GUIDE.md)에 있다.

## 4. 기술 결정은 ADR로

큰 변경은 먼저 Discussions의 RFC 카테고리에서 논의한다. 결론이 나면 `docs/adr/`에 [ADR 템플릿](https://github.com/ParkJongHwan517/donga_oss/blob/main/docs/adr/0000-template.md)으로 남긴다. 목록은 [docs/adr](https://github.com/ParkJongHwan517/donga_oss/tree/main/docs/adr)에 있다.

## 5. 이슈와 Discussions

버그를 찾았거나 만들 기능이 정해졌으면 Issue에 쓴다. 방법을 모르면 Discussions의 Q&A, 아이디어는 Ideas, 구조를 크게 바꾸고 싶으면 RFC에 쓴다.

## 6. 자동화 (GitHub Actions)

| 워크플로우 | 하는 일 |
|---|---|
| `metrics.yml` | PR이 병합되면 리드타임 계산 |
| `week2-report.yml` | 주간 DORA 리포트 |
| `auto-reply.yml` | 새 이슈와 PR에 안내 댓글 |
| `sla-tracker.yml` | 48시간 안에 답이 없는 이슈에 `sla-breached` 라벨 (초안, 수동 실행) |
| `weekly-summary.yml` | 매주 월요일 주간 활동 요약 이슈 생성 |

## 7. 보안

`.env`, 키, 토큰은 커밋하지 않는다(`.gitignore`로 빠져 있다). 실수로 올렸으면 그 키는 바로 폐기하고 새로 발급해야 한다. 커밋을 지워도 이력에는 남는다. 자세한 건 [Troubleshooting](Troubleshooting)에 있다.

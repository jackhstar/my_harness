# Step 0: project-setup

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`

## 작업

{이 step의 구체적 구현 지시를 적는다. 파일 경로·시그니처·핵심 규칙 포함.
구현체는 에이전트에게 맡기되, 벗어나면 안 되는 규칙(멱등성·보안·데이터 무결성 등)은 명시하라.}

예: 폴더 구조 스캐폴드 · 설정 단일 출처(`config`) · 의존성 설치 · 데이터 I/O 골격.

## Acceptance Criteria

```bash
{프로젝트 테스트 커맨드}   # 스모크 테스트 통과
```

> UI/화면 step이면: 앱을 띄워(`/run`) 화면을 스크린샷으로 육안 확인하는 절차를 여기에 추가하라.

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트: ARCHITECTURE.md 구조 준수 · ADR 스택 준수 · CLAUDE.md CRITICAL 규칙 미위반.
3. 결과에 따라 `phases/example-phase/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"`
   - 3회 시도 후 실패 → `"status": "error"`, `"error_message": "..."`
   - 사용자 개입 필요 → `"status": "blocked"`, `"blocked_reason": "..."` 후 즉시 중단

## 금지사항

- {이 step에서 하지 말아야 할 것. "X를 하지 마라. 이유: Y" 형식}
- 기존 테스트를 깨뜨리지 마라

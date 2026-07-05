# my_harness — 재사용 하네스 킷

> **재사용 킷 · 적용 가이드**

주제가 다른 새 프로젝트에서도 **문서 기반 · 모듈 경계 검증 · 레이어별 phase 실행**의 하네스 개발 방식을 그대로 쓰기 위한 이식용 스타터 킷.

`nw_opt`(물류 네트워크 최적화)에서 검증된 하네스 구성을 **주제 독립적인 부분만 추출·일반화**했다. 이론은 `methodology/index.html`, 적용 절차는 이 문서.

## 무엇이 들어있나

```
my_harness/
├─ README.html                       ← (이 문서) 적용 방법론·절차
├─ methodology/
│   └─ index.html                    ← 하네스 6축 개발 방법론 (주제 무관, 이론)
├─ scripts/
│   └─ execute.py                    ← Step 실행기 (완전 제네릭 — 수정 불필요)
├─ .claude/
│   ├─ commands/
│   │   ├─ harness.md                ← /harness 워크플로우 (A탐색→E실행)
│   │   └─ review.md                 ← /review 체크리스트
│   └─ settings.json                 ← 훅 3종 (위험명령 차단·Stop 테스트·UI/코어 리마인더)
└─ templates/
    ├─ CLAUDE.md                     ← 팀 규칙 템플릿 (자리표시자)
    └─ phases/
        ├─ index.json                ← 전체 현황 인덱스 템플릿
        └─ example-phase/
            ├─ index.json            ← task 상세 템플릿
            └─ step0.md              ← step 파일 템플릿
```

**그대로 재사용:** `scripts/execute.py` · `methodology/index.html` · `.claude/commands/harness.md`(자리표시자만 치환).

**프로젝트마다 채움:** `templates/CLAUDE.md` · `templates/phases/*` · `.claude/settings.json`의 테스트 커맨드·경로.

## execute.py가 제네릭한 이유

실행기는 프로젝트 고유 지식을 코드에 담지 않는다. 실행 시 다음을 **파일에서 읽어** 매 step 프롬프트에 주입한다:

- `CLAUDE.md` + `docs/*.md` → 가드레일(규칙·스펙)
- `phases/{phase}/index.json` → step 목록·상태
- 완료된 step의 `summary` → 다음 step 컨텍스트로 누적

즉 **주제가 바뀌어도 문서와 phase 정의만 바꾸면 실행기는 동일**하다. 언어·프레임워크도 무관하다(테스트 커맨드는 AC와 훅에만 등장).

## 새 프로젝트에 적용하는 절차

1. **킷 복사** — 새 프로젝트 루트로 `scripts/`·`.claude/`·`methodology/`·`templates/CLAUDE.md`·`templates/phases/`를 복사한다.

   ```bash
   cp -r /path/to/my_harness/scripts     ./scripts
   cp -r /path/to/my_harness/.claude     ./.claude
   cp -r /path/to/my_harness/methodology ./methodology
   cp    /path/to/my_harness/templates/CLAUDE.md ./CLAUDE.md
   cp -r /path/to/my_harness/templates/phases    ./phases
   ```

2. **CLAUDE.md 채우기** — `{중괄호}` 자리표시자를 실제 값으로 치환한다. 특히 프로젝트 소개·기술 스택·레이어 구조, **테스트 러너**(pytest / vitest / go test …), 파괴적 작업 금지·정확성 앵커 규칙.

3. **settings.json 커스터마이즈** — **Stop 훅**의 `python -m pytest -q`를 프로젝트 테스트 커맨드로 교체. **PostToolUse 리마인더**의 `src/(viz|ui|…)`·`src/(engine|core|…)` 정규식을 실제 UI/코어 경로에 맞게 조정(UI 없으면 UI 절 삭제). **PreToolUse 위험명령 차단**은 그대로 재사용.

4. **스펙·설계 문서 작성** — `docs/`에 PRD·ARCHITECTURE·ADR(필요 시 UI_GUIDE·SCREENS)을 작성한다. `/harness` A단계가 이 문서를 읽는다. 설계 산출물은 `design/`.

5. **Phase·Step 설계 → 실행** — `/harness`로 워크플로우(탐색→논의→step 설계→파일 생성)를 진행하고 `phases/`에 phase별 `index.json`+`step{N}.md`를 만든 뒤 실행한다. 각 phase 사이에 `/review` 게이트.

   ```bash
   python scripts/execute.py {phase-dir}          # 순차 실행·자가 교정·자동 커밋
   python scripts/execute.py {phase-dir} --push   # 완료 후 push
   ```

## 방법론 핵심

`methodology/index.html`의 6축(구조·맥락·계획·실행·검증·안전개선) 요약:

> 1. **검증 단위 = 테스트 가능한 모듈 경계**, 화면 단위가 아니다. 의존 없는 순수 코어를 먼저 강한 회귀로 고정한다.
> 2. **실행 단위(phase) = 의존 레이어**, 사이에 리뷰 게이트. 기반 → 코어 → 표현·골격 → 화면 순.
> 3. **골든 앵커로 회귀 고정.** 참조 구현·결과 예제가 있으면 그 실측값을 기대값으로 삼는다.
> 4. **시각 산출물은 테스트로 검증되지 않는다.** UI/화면 step은 테스트 초록 ≠ 완료. `/run`·스크린샷 육안 확인을 AC에 포함한다.

## 유래

`nw_opt` 프로젝트에서 다음 실경험으로 다듬어진 구성이다:

- 시각 버그(범례-제목 간격)가 테스트 전부 통과 상태로 누락 → **원칙 4(UI 육안검증)** 추가.
- 실행 신뢰성 함정(구 서버가 포트 점유해 구코드 응답) → 검증 전 서버 정리 규칙.
- AC/훅의 `npm` 잔재 → 테스트 러너 자리표시자화.

---

적용 절차: `README.html` · 이론: `methodology/index.html` · 커맨드 규격: `.claude/commands/harness.md` · Step 실행기: `scripts/execute.py`

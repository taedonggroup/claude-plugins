---
name: audit-claude-md
description: TEDONG 표준 30점 루브릭으로 CLAUDE.md 품질을 평가합니다. 단일 파일 또는 --all로 전체 일괄.
---

# /audit-claude-md — CLAUDE.md 품질 감사

`claude-md-audit` 스킬을 호출해 TEDONG 30점 루브릭으로 CLAUDE.md 파일을 평가한다.

## 사용법

```
/audit-claude-md                                # 현재 디렉터리의 CLAUDE.md
/audit-claude-md /path/to/CLAUDE.md             # 특정 파일
/audit-claude-md --all                          # 25개+ 전체 일괄 감리
/audit-claude-md --client seolin                # 특정 고객사
```

## 워크플로우

### 1. 대상 파일 식별

```bash
# --all 모드
find /Users/seungmin/Projects ~/.claude ~/Desktop/Agent/TEDONG \
  -name "CLAUDE.md" -type f 2>/dev/null | \
  grep -v node_modules | \
  grep -v _archive
```

### 2. 파일 유형 판별

- **웹 고객사**: `package.json`에 `next` 또는 `react` 포함, `Projects/<name>/`
- **비웹**: AI 도구, CLI, 메타 프로젝트
- **글로벌**: `~/.claude/` 또는 `/Users/seungmin/CLAUDE.md`

### 3. `claude-md-audit` 스킬의 30점 루브릭 적용

각 항목을 휴리스틱으로 탐지하고 점수 합산. 스킬 SKILL.md 참조.

### 4. 보고서 출력

단일 파일 모드:
```
=== <path> ===
유형: 웹 / 비웹 / 글로벌
Score: X/30 (등급)

[카테고리별 상세]
...

권장 조치:
1. ...
```

`--all` 모드:
```
🟢 A급 (24+): N개
🟡 B급 (18~23): N개
🔴 보강 필수 (~17): N개

상세:
- seolin-website: 28/30 🟢
- sungbyuk: 26/30 🟢
- bstech: 12/30 🔴
- kareumstay-renewal: 3/30 🔴 (1줄 리다이렉트)
...

총괄: 평균 X.X점, 보강 대상 N개
```

### 5. 보고서 저장 (--all 모드 한정)

`~/Desktop/Agent/보고서/CLAUDE-md_전사감리_YYYY-MM-DD.md`에 저장.

## 출력 제약

- 단일 파일: 콘솔 직접 출력
- `--all`: 콘솔 요약 + 보고서 파일 (출력 토큰 절약)

## 주의

- node_modules, _archive 폴더는 자동 제외
- `.claude/memory/**` 하위는 자동 생성된 메타 파일이므로 별도 분류
- 1줄 미만 파일 (예: `@AGENTS.md` 리다이렉트)은 자동으로 F등급 처리

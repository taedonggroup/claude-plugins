---
name: update-claude-md
description: 세션 학습 내용을 CLAUDE.md에 반영합니다. 기본 dry-run, --apply 명시 시만 쓰기.
---

# /update-claude-md — 세션 학습 → CLAUDE.md 반영

세션에서 결정/학습한 내용을 프로젝트 CLAUDE.md에 자동 반영한다. **기본 dry-run**, 실제 쓰기는 `--apply` 플래그 필수.

## 사용법

```
/update-claude-md                          # dry-run (제안만)
/update-claude-md --apply                  # 실제 CLAUDE.md 수정
/update-claude-md --session 2026-05-15     # 특정 세션 노트만
```

## 워크플로우

### 1. 소스 수집

다음 위치에서 최근 학습 내용을 끌어온다:

- `~/.claude/notes/SESSION_<YYYY-MM-DD>.md` (최근 N일)
- `~/.claude/memory/feedback_*.md` (피드백 메모리)
- `~/.claude/memory/<client>.md` (해당 프로젝트 메모리)
- 현재 세션 컨텍스트의 결정사항 (CEO 승인 이력)

### 2. 분류

추출한 내용을 CLAUDE.md 섹션에 매핑:

| 학습 유형 | 매핑 섹션 |
|---|---|
| 비협상 결정 ("절대 X 금지") | Identity Anchor / 운영 원칙 |
| 디자인 사건 (예: Slate/Teal 사건) | 디자인 시스템 / 5중 방어 |
| CS 패턴 (반복 문의) | CS 운영 매뉴얼 |
| Codex/Claude 역할 변경 | AI 협업 |
| 신규 환경변수 | 환경 변수 |

### 3. Diff 생성 (dry-run)

```
=== /update-claude-md dry-run ===
대상: /Users/seungmin/Projects/seolin-website/CLAUDE.md

추가 제안 (3건):

[운영 원칙]
+ Vercel 배포는 커밋 이메일 taedong_group@taedong.ai.kr 필수
  근거: 2026-04-10 git author 불일치 빌드 거부 사건
  소스: ~/.claude/memory/vercel-deploy-git-author.md

[디자인 시스템]
+ Framer Motion whileInView 페이지는 스크롤 시뮬레이션 후 캡처
  근거: 2026-04-21 정적 풀페이지 opacity:0 오진단 사건
  소스: ~/.claude/memory/feedback_verify_before_fix.md

[CS 운영 매뉴얼]
+ "모바일에서 배너가 잘림" 문의 시 실기기 확인 우선
  근거: 2026-04-21 서린 모바일 배너 사건

적용하려면: /update-claude-md --apply
```

### 4. 적용 (--apply 플래그)

- 백업: `CLAUDE.md.bak.<timestamp>`
- 안전 영역에만 추가: 기존 섹션 끝에 추가, 기존 줄 수정 금지
- 적용 후 `/audit-claude-md` 자동 실행 → 점수 변화 보고

### 5. 안전장치

- **기존 줄 삭제 금지** — 추가만 허용
- **Identity Anchor / Brand Pillar 비협상 영역**은 자동 수정 불가, 제안만
- 적용 후 git diff 출력 (프로젝트가 git 저장소인 경우)

## 출력 형식

dry-run:
```
📊 변경 후 예상 점수: 24/30 → 27/30 (🟡 B → 🟢 A)

추가 3건, 수정 0건, 삭제 0건
```

--apply:
```
✅ 적용 완료
📍 /Users/seungmin/Projects/seolin-website/CLAUDE.md
💾 백업: CLAUDE.md.bak.20260515_163000
📊 점수: 24 → 27 🟢
```

## 주의

- 글로벌 `~/.claude/CLAUDE.md`는 자동 수정 거부 (CEO만 직접 편집)
- 비협상 선언 영역 수정은 항상 dry-run만, --apply도 거부
- 1세션 1회만 허용 (반복 호출 방지)

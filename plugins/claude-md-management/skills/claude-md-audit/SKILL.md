---
name: claude-md-audit
description: TEDONG 표준으로 CLAUDE.md 파일의 품질을 자동 평가하고 개선점을 식별. CEO 보고용 정량 지표(30점 만점) 산출. CLAUDE.md 품질 질문, 프로젝트 설정 검토, 신규 고객사 온보딩 시 사용.
---

# TEDONG CLAUDE.md 감사 스킬

태동그룹 표준에 맞춰 CLAUDE.md 품질을 정량 평가하는 스킬.

원전: kwonah0/claude-md-management의 평가 루브릭을 TEDONG 5중 방어 + L1~L5 자율 등급 + 60-30-10 디자인 원칙 + Identity Anchor 체계에 맞춰 재설계.

## 활성화 조건

- 사용자가 CLAUDE.md 품질에 대해 질문할 때
- 프로젝트 설정 검토, 신규 고객사 온보딩 시
- `/audit-claude-md` 슬래시 커맨드 실행 시
- 분기/월간 전사 감리 시

## 평가 기준 (총 30점)

### 1. 정체성 (6점)
- [ ] **Identity Anchor** 또는 1줄 프로젝트 정체성 선언 (2)
- [ ] **Brand Pillar** / 톤 가이드 / 디자인 철학 (1)
- [ ] **비협상 선언** ("절대 금지", "필수" 등 명시) (1)
- [ ] **타깃 사용자** 명시 (CEO / 엔지니어 / 최종 고객 등) (2)

### 2. 운영 (6점)
- [ ] **의사결정 원칙** (즉시 실행 / 선보고 / 절대 금지 구분) (2)
- [ ] **자율 실행 등급** (L1~L5 또는 권한 매트릭스) (2)
- [ ] **에스컬레이션 규칙** (CTO/CEO 승인 분기) (2)

### 3. 디자인 (6점, 웹 프로젝트만)
- [ ] **60-30-10 팔레트** 명시 또는 DESIGN.md 참조 (2)
- [ ] **5중 방어** (DESIGN.md + Semantic Token + design-lint + MOBILE-UX.md + CLAUDE.md) (2)
- [ ] **DESIGN.md 경로 참조** 또는 디자인 시스템 위치 명시 (2)

### 4. 기술 (6점)
- [ ] **스택 상세** (Next.js 버전, Tailwind 버전, DB 등) (2)
- [ ] **배포 URL + GitHub 링크 + Vercel/PM2 프로젝트명** (2)
- [ ] **환경변수·시크릿 보관 위치** 명시 (1)
- [ ] **CI/CD 트리거** (Vercel 자동 배포 / GitHub Actions 등) (1)

### 5. CS / 유지보수 (3점)
- [ ] **CS 운영 매뉴얼** 또는 유지보수 절차 (2)
- [ ] **자주 묻는 수정 패턴** (1)

### 6. AI 협업 (3점)
- [ ] **Codex / Claude 역할 분담** 명시 (1)
- [ ] **HANDOFF.md** 또는 **AGENTS.md** 참조 (1)
- [ ] **메모리 시스템** 연결 (MEMORY.md / SESSION_*.md) (1)

## 적용 컨텍스트별 만점

| 프로젝트 유형 | 디자인(6점) | 만점 | A급 임계 | B급 임계 |
|---|---|---|---|---|
| 웹 고객사 (Next.js 등) | 적용 | **30점** | 24+ | 18~23 |
| 비웹 (SORI, AI 도구, CLI) | 제외 | **24점** | 19+ | 14~18 |
| 글로벌/메타 (`.claude/CLAUDE.md`) | 제외 | **24점** | 19+ | 14~18 |

## 출력 형식

```
=== CLAUDE.md 감사 보고서 ===
파일: <path>
유형: 웹 / 비웹 / 글로벌
Score: X/30 (또는 X/24)
등급: 🟢 A / 🟡 B / 🔴 보강 필수

[정체성: X/6]
✅ Identity Anchor (2/2)
✅ 타깃 사용자 (2/2)
❌ Brand Pillar 누락 (0/1)
❌ 비협상 선언 누락 (0/1)

[운영: X/6]
... (반복)

누락 섹션:
- ...

오래된 정보 (의심):
- ...

권장 조치 (우선순위):
1. ...
2. ...
```

## 휴리스틱 (자동 탐지)

- **Identity Anchor**: `> "..."` 인용 블록 + 1~3문장 정체성 선언 패턴
- **60-30-10**: 문구 "60-30-10" 또는 `design-lint.config` 참조
- **5중 방어**: "5중 방어" 또는 DESIGN.md + design-lint 동시 언급
- **L1~L5**: "L1", "L2", "자율 실행" 키워드
- **의사결정 원칙**: "즉시 실행", "선보고", "절대 금지" 3개 키워드 동시 매칭
- **Codex/Claude 분담**: "Codex" + ("역할 분담" 또는 "AGENTS.md")
- **메모리 시스템**: "MEMORY.md" 또는 "SESSION_" 또는 "~/.claude/memory" 참조

## 관련 커맨드

- `/audit-claude-md <path>` — 단일 파일 감리
- `/audit-claude-md --all` — 25개+ CLAUDE.md 일괄 감리
- `/init-claude-md` — TEDONG 표준 CLAUDE.md 신규 생성
- `/update-claude-md` — 세션 학습을 CLAUDE.md에 반영 (dry-run 기본)

## 베스트프랙티스 참조

- **A+급 샘플**: `~/Projects/seolin-website/CLAUDE.md` (v7 Identity Anchor)
- **A급 샘플**: `~/Projects/sungbyuk/CLAUDE.md` (CS 운영 매뉴얼)
- **표준 템플릿**: `tedong-web-template` 스킬 참조

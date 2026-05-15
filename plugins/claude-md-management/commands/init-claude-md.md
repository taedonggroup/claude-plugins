---
name: init-claude-md
description: 신규 프로젝트에 TEDONG 표준 CLAUDE.md를 생성합니다. 프로젝트 유형(웹/비웹) 자동 판별.
---

# /init-claude-md — TEDONG 표준 CLAUDE.md 생성

신규 프로젝트에 TEDONG 표준 CLAUDE.md를 생성한다. `tedong-web-template` 스킬과 연동.

## 사용법

```
/init-claude-md                                  # 현재 디렉터리에 생성
/init-claude-md --type web                       # 강제로 웹 템플릿
/init-claude-md --type non-web                   # 강제로 비웹 템플릿
/init-claude-md --client "비타민 클리닉"          # 고객사 이름 사전 입력
```

## 워크플로우

### 1. 자동 탐지

- `package.json`에 `next` → 웹 (Next.js)
- `package.json`에 `react` → 웹 (React)
- `requirements.txt` / `pyproject.toml` → 비웹 (Python)
- 위 어떤 것도 없으면 → 묻기

### 2. 기존 CLAUDE.md 확인

- 이미 존재하면 `--force` 없이는 덮어쓰기 거부
- 백업: `CLAUDE.md.bak.<timestamp>`

### 3. 템플릿 선택

#### 웹 고객사 템플릿 (30점 만점 대응)

```markdown
# <고객사명> — AI 운영 가이드

## Identity Anchor (v7 — 비협상 선언)
> "<1~3문장 정체성 선언>"

이 문장이 모든 디자인/기술 결정의 앵커. AI가 평균으로 회귀할 때 여기로 돌아온다.

## 프로젝트 정보
- **고객사**: <회사명>
- **사이트**: <URL>
- **관리자**: <admin URL>
- **GitHub**: <repo>
- **호스팅**: <Vercel/PM2>
- **저장소**: <DB/Blob>

## 기술 스택
- Next.js <ver> (App Router)
- Tailwind CSS <ver>
- <DB / ORM>
- <기타>

## 디자인 시스템 (5중 방어)
1. `DESIGN.md` — 60-30-10 팔레트, 타이포, 컴포넌트 명세
2. `tokens/semantic.ts` — Semantic Token 2-layer
3. `design-lint.config.mjs` — 색상/타이포 강제
4. `MOBILE-UX.md` — 모바일 검증 절차
5. 본 파일(CLAUDE.md) — 운영 원칙

## 운영 원칙
| 구분 | 범위 | 승인 |
|---|---|---|
| 즉시 실행 | <범위> | 불필요 |
| 선보고 | <범위> | CTO/CEO |
| 절대 금지 | <범위> | - |

## 자율 실행 등급
- L1 (읽기) / L2 (자사 3파일) — 자율
- L3 (자사 4+) — CTO
- L4 (고객사) / L5 (인프라) — CEO

## CS 운영 매뉴얼
- 자주 묻는 수정 패턴: <링크>
- 유지보수 절차: <링크>

## AI 협업
- **Codex CLI**: 풀스택 개발 (코드 작성)
- **Claude Code**: 기획·감리·배포·CS 대응
- 인계 방식: `HANDOFF.md` 또는 `AGENTS.md`

## 메모리 시스템
- `~/.claude/memory/<client>.md` 에 본 프로젝트 컨텍스트 보관
- 세션 학습은 `~/.claude/notes/SESSION_<날짜>.md`

## 환경 변수
- 위치: `.env.local` (로컬), Vercel 프로젝트 설정 (프로덕션)
- 시크릿 키: <간단 목록>

## CI/CD
- Vercel 자동 배포: main 푸시 시
- GitHub Actions: <있다면>

---
최종 업데이트: <날짜>
```

#### 비웹 템플릿 (24점 만점 대응)

웹 템플릿에서 "디자인 시스템 (5중 방어)" 섹션 제외 + 백엔드/CLI/AI 도구 항목 추가.

### 4. 변수 치환

- `<고객사명>`, `<URL>` 등은 사용자에게 묻거나 git remote에서 추론
- 빈 칸은 `TODO:` 마커로 명시

### 5. 생성 후 자동 감리

`/audit-claude-md` 실행 → 점수 확인 → 18점 미만이면 누락 항목 표시

## 출력 예시

```
✅ CLAUDE.md 생성 완료
📍 /Users/seungmin/Projects/<client>/CLAUDE.md
📊 초기 점수: 22/30 🟡 B급

채워야 할 TODO:
- Identity Anchor (현재 자리표시자)
- Brand Pillar 톤 가이드
- CS 운영 매뉴얼 작성
```

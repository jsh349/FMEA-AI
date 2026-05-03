# CLAUDE.md - FMEA Ai Project

## Project Identity
- **Name:** FMEA Ai
- **Domain:** wisangai.com
- **GitHub:** https://github.com/jsh349/FMEA-AI
- **Local Dev:** http://localhost:3000
- **Founder:** ALD 반도체 장비 시스템 설계 12년 경력

---

## Mission (한 줄 정체성)

> FMEA Ai는 12년 반도체 장비(ALD) 설계 경험을 코드로 옮긴, 인간과 함께 설계 위험을 추론하는 Physical AI다.

단순한 문서 자동화가 아닌, rule engine 기반의 도메인 특화 **Design Risk Intelligence Engine**을 지향한다.

---

## Core Philosophy

> "AI는 모든 변수를 볼 수 있지만 판단할 수 없다.
> 인간은 판단할 수 있지만 모든 변수를 볼 수 없다.
> FMEA Ai는 이 둘을 연결한다."

- **Rule engine이 main, LLM은 보조**
- Rules가 `failure_mode` / `severity` / `occurrence` / `detection`을 결정
- LLM은 자연어 설명만 추가 (점수 변경 금지)
- 모든 FMEA row는 `sourceRuleId`로 추적 가능
- Human approval 없이 final 결과 아님

---

## Tech Stack (확정)

| 영역 | 기술 | 도입 시점 |
|---|---|---|
| Frontend | Next.js 16 (App Router) + TypeScript + Tailwind CSS | 즉시 |
| Rules | YAML files in `/data/rules/` | Phase 1 |
| Local State | React state + JSON | Phase 2~7 |
| Database | Supabase | Phase 5+ |
| LLM | Anthropic Claude API | Phase 8+ |
| Deployment | Vercel → wisangai.com | 준비 완료 시 |

---

## File Structure

```
src/
  app/                  - Next.js routes (App Router)
  components/           - React components
    forms/              - Input forms (PartInput, etc.)
    tables/             - FMEA table, BOM table
    ui/                 - Reusable UI primitives
  lib/
    rules/              - Rule loader, matcher engine
    types/              - TypeScript types (Rule, FmeaRow, PartInput)
    utils/              - Helper functions
data/
  rules/                - YAML rule files (★ FOUNDER IP - DO NOT MODIFY)
  samples/              - Synthetic demo data only
public/                 - Static assets
```

---

## Hard Rules for AI Coding (Claude Code/Cursor 등)

1. **NEVER modify `data/rules/*.yaml`** unless the user explicitly asks
   - 이 파일들은 founder의 12년 ALD 경험이 담긴 핵심 자산
2. **Maximum 5 files per task** — 5개 넘으면 STOP하고 보고
3. **package.json 변경 전 반드시 묻기** (새 dependency 포함)
4. **NEVER commit `.env` files or API keys**
5. **Korean UI 지원 필수** (한국어 사용자가 주 타겟)
6. **Preserve existing working code** — refactor는 명시적 요청 시에만
7. **After every task, run `npm run build`** to verify
8. **Small reviewable changes** — one feature per commit
9. **Source traceability** — 모든 FMEA row는 어떤 rule에서 왔는지 `sourceRuleId` 필드로 추적
10. **No autonomous final judgment** — AI는 추천, 인간이 승인

---

## Current Phase: Phase 0 — Foundation Setup

- [x] GitHub repo created (https://github.com/jsh349/FMEA-AI)
- [x] Next.js 16 project initialized
- [x] CLAUDE.md created
- [ ] First push to GitHub
- [ ] First ALD rule in YAML
- [ ] Rule type definitions

---

## Development Phases

| Phase | 목표 | LLM 사용 |
|---|---|---|
| **Phase 0** | Foundation: Next.js + CLAUDE.md + GitHub setup | ❌ |
| **Phase 1** | First 5 ALD rules in YAML schema | ❌ |
| **Phase 2** | TypeScript types: `Rule`, `FmeaRow`, `PartInput` | ❌ |
| **Phase 3** | Rule loader (YAML → memory) | ❌ |
| **Phase 4** | Rule matcher engine (input → matched rules) | ❌ |
| **Phase 5** | Part input form + FMEA table UI (mock) | ❌ |
| **Phase 6** | Rule → FMEA row conversion + Excel export | ❌ |
| **Phase 7** | First demo with 5 ALD colleagues | ❌ |
| **Phase 8** | LLM enrichment layer (Claude API for explanations) | ✅ |
| **Phase 9+** | BOM upload, drawing PDF, STEP parsing (long-term) | ✅ |

**핵심:** Phase 7까지는 LLM API 없이 작동. Rule engine만으로 차별화된 demo 가능.

---

## Out of Scope (V1)

- ❌ STEP file 3D parsing (Phase 9+)
- ❌ PDF drawing OCR auto-extraction (Phase 9+)
- ❌ CAD plugin development (long-term)
- ❌ PLM integration (long-term)
- ❌ Real company data (synthetic only — IP risk)
- ❌ User authentication (V1은 single user 가정)
- ❌ Multi-language UI (Korean + English만)

---

## Sample Equipment for Demo

**Mini ALD Chamber Mock Assembly** (synthetic, no real company data)

| No. | Part Name | Function |
|---|---|---|
| 1 | Chamber Body | 진공 공간 형성 |
| 2 | Lid Plate | 상부 밀폐 |
| 3 | Showerhead Plate | 가스 분사 |
| 4 | Wafer Support Plate | 웨이퍼 지지 |
| 5 | Shaft | 회전/높이 전달 |
| 6 | Bearing Housing | Shaft 정렬/지지 ← **첫 분석 대상** |
| 7 | O-ring Seal | 진공 sealing |
| 8 | Heater Block | 열전달 |
| 9 | Bracket | 보조 지지 |
| 10 | Cover | 보호 및 오염 방지 |

---

## How to Run Locally

```bash
npm run dev          # Development server (port 3000)
npm run build        # Production build (★ run before commit)
npm run lint         # Lint check
```

---

## Git Workflow

```bash
# 작업 시작
git checkout main
git checkout -b feat/<feature-name>

# 작업 후 검증
npm run build        # ★ 필수

# Commit
git add .
git commit -m "feat: <description>"
git push origin feat/<feature-name>

# Merge (혼자 개발이므로 PR self-merge 또는 직접)
git checkout main
git merge feat/<feature-name>
git push
```

### Commit Convention
- `feat:` 새 기능
- `fix:` 버그 수정
- `refactor:` 코드 재구성
- `docs:` 문서만
- `chore:` 도구/설정

---

## Long-term Vision

**Stage 1 (현재 0~3년):** Vertical AI for Semiconductor Equipment DFMEA
- 반도체 장비 도메인에서 깊이 lock-in
- ALD → CVD → Etch → Litho 장비로 확장

**Stage 2 (3~7년):** Industrial Design Risk Intelligence Platform
- 자동차/항공/의료기기로 horizontal 확장
- DFMEA → DVP&R → ECO → Field failure 연결

**Stage 3 (7~15년):** Physical AI Hardware Design Operating System
- NVIDIA Omniverse / OpenUSD 통합
- Digital Twin 기반 risk simulation
- AI가 설계 개선안 제안 → 인간이 최종 판단

---

## Notes for Future AI Sessions

각 새 Claude Code/Cursor session 시작 시:

```
@CLAUDE.md 읽고 시작해줘. 
현재 Phase는 [X]이고, 다음 작업은 [task name]이야.
완료 기준: [3줄로 명확히]
```

이 패턴이 토론 9번의 정수를 매번 자동 주입하는 방식이다.

### Founder Background Context
- ALD 반도체 장비 시스템 설계, 12년
- 진공/열/모션/씰링/조립/재료 도메인 깊이 보유
- Rules 작성은 founder만 가능 (AI가 만들지 마)
- 일반 LLM이 흉내낼 수 없는 도메인 깊이가 핵심 moat

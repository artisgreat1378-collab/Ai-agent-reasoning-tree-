# AI 에이전트 통합 사고트리 & 멀티 AI 자동화 생태계 (v2)

**언어 선택:** [English](README.md) | **한국어** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

> **Stage 0~4 사고트리 게이트**, **Jev(구조적 할루시네이션 0% 판단 전용 모델) × Z3/SymPy 결정적 수학 검증**, **절제된 구현(`lean-coding`) + 체스터턴의 울타리**, **규칙 0% 순정 일일 감사**, **셋톡(Settok) 직접 멀티 AI 브릿지**, **12종 2단 분업 예약 작업 & 안전 연쇄 보관 최적화**를 하나로 묶은 100% 비식별 공개 레퍼런스 설계입니다.

---

## 빠른 탐색: 언어별 파일 분리형 3종 구성

4개 국어 모두 동일한 **파일 분리형 3종 포맷**으로 제공합니다.

| 문서 | 용도 | 한국어 | English | 简体中文 | 日本語 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **01. 원본 규칙 템플릿** | `AGENTS.md`·전역 규칙에 바로 복붙(실행 규칙·스위치·차단선만 압축) | [KO](docs/ko/01_원본_규칙_템플릿_v2.md) | [EN](docs/en/01_raw_rules_template_v2.md) | [ZH](docs/zh-CN/01_raw_rules_template_v2.md) | [JA](docs/ja/01_raw_rules_template_v2.md) |
| **02. 전문가용 설계서** | Stage 0→4 전체 Mermaid 사고트리, 검증 우선순위, 아키텍처 트레이드오프 | [KO](docs/ko/02_전문가용_통합_사고트리_설계서_v2.md) | [EN](docs/en/02_expert_reasoning_tree_v2.md) | [ZH](docs/zh-CN/02_expert_reasoning_tree_v2.md) | [JA](docs/ja/02_expert_reasoning_tree_v2.md) |
| **03. 비전문가용 완전풀이** | 생략 0% 완전 해설판(전문가용 대비 약 2배 분량, 모든 도구·규칙·예외 풀이) | [KO](docs/ko/03_비전문가용_완전풀이_통합_사고트리_v2.md) | [EN](docs/en/03_easy_deep_reasoning_tree_v2.md) | [ZH](docs/zh-CN/03_easy_deep_reasoning_tree_v2.md) | [JA](docs/ja/03_easy_deep_reasoning_tree_v2.md) |

---

## 핵심 구성 (Stage 0 → Stage 4)

1. **Stage 0 — 최우선 안전 경계 & 목적 4분류**: 금지 폴더 격리, 고위험 작업 사전 승인, OS 보안 유지, 외부 텍스트 `<UNTRUSTED>` 격리, `interview-me`/`/grill-me` 분리.
2. **Stage 1 — Jev 초반 맥락 압축 & MCP 라우팅**: 자유 문장을 쓰지 않아 **구조적 할루시네이션 0%**(TypeSafe 공식 벤치마크 최대 **193.6배 빠름·444.6배 저렴**, 독립 실측 통상 **2~10배 빠름·25~75배 저렴**)인 Jev로 모호한 다수 파일(`jev_map_score`)과 비정형 로그(`jev_triage_logs`)를 초반 압축.
3. **Stage 2 — Jev × Z3/SymPy 합성 검증 (`formal > Jev`)**:
   - **합성 B**: 자연어 → Z3/SymPy 번역 → Jev 3축 번역 감사(`z3_translation_audit`) → 로컬 결정적 증명/반례 확정.
   - **합성 A**: 승인 직전 계획서 5축 린트(`plan_audit`) + 편향 격리 대안 비교(`jev_compare` + 탈출 선택지).
4. **Stage 3 — 절제된 구현(`lean-coding`) & 백업**: 로컬 Git `pre`/`post` 스냅샷, 7단계 결정 사다리, 체스터턴의 울타리, 종료 코드 0 게이트, 1회 전체 재읽기.
5. **Stage 4 — 12종 예약 2단 분업 · 안전 보관 최적화 · 0% 순정 감사 · 셋톡 멀티 AI**:
   - **12종 예약 작업**: 로컬 전담 3종 + 2단 분업 6종(외부 AI 선행 1차 수집 → 로컬 AI 실기기/증빙 대조) + 확장 3종(신규 IT 발굴 레이더 3중 거름망 · 주간 블라인드 비교 · 외부 공개/피드백 연계, 기본 비활성).
   - **보관 최적화**: 민감 금융/환불 감시 프로젝트 자동 보관 제외(`ALLOWED_ARCHIVE_SIDECAR_IDS`), 수동 `'0'` 구대화 일괄 보관, 검토 종료 시 상류 조사 프로젝트 연쇄 보관(`cascade_upstream`).
   - **셋톡 직접 브릿지**: 60초 폴링, 3모드(`explicit`/`follow_up`/`proactive` 경량 `flash`→`NO_REPLY`), 25턴/24h/일자 자동 로테이션, `work-op` 진행 표시, `brain.on` 방별 메모리 격리, DPAPI 열쇠, AI 3회 캡, PC·모바일 에이전트 앱 검수 출력 고정.

---

## 채널별 게시 초안
- [Dev.to 영어 글 — 공개됨(12/07)](https://dev.to/artisgreat1378collab/beyond-prompting-a-5-stage-ai-agent-reasoning-tree-with-jev-z3sympy-proofs-0-rule-audits--20hg) (게시 원고: [posts/devto_en_draft.md](posts/devto_en_draft.md))
- [GeekNews Show GN 한국어 초안](posts/geeknews_ko_draft.md)

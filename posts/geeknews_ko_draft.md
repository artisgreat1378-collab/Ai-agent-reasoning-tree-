# [Show GN 초안] 프롬프트 깎기를 넘어서: Jev(구조적 할루시네이션 0%) × Z3/SymPy 형식 검증 · 규칙 0% 순정 감사 · 셋톡 멀티 AI · 12종 예약 2단 분업 통합 사고트리 (v2, 4개 국어 공개)

## 확정 제목 (1안)
**Show GN: Jev(구조적 환각 0%) × Z3/SymPy 형식 검증 + 규칙 0% 순정 감사 + 멀티 AI 12종 예약 통합 사고트리 (한/영/중/일 공개)**

## 게시 URL
`https://github.com/artisgreat1378-collab/Ai-agent-reasoning-tree-`

**그림 원본(PNG):** [Stage 0→4 전체 사고트리](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/ko/assets/reasoning-tree-ko-doc02-mermaid.png) · [7단계 결정 사다리](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/ko/assets/reasoning-tree-ko-doc01-decision-ladder.png) · [비전문가용 완전풀이 포스터](https://raw.githubusercontent.com/artisgreat1378-collab/Ai-agent-reasoning-tree-/main/docs/ko/assets/reasoning-tree-ko-doc03-easy-guide.png)

---

## 본문 초안

개인용 AI 코딩·리서치 에이전트를 매일 실전 운영하면서, 모델이 아무리 좋아져도 반복되는 **8가지 구조적 한계**(경계값·다중 규칙 환각, 형식 검증 번역 누락, 초중반 맥락 폭발, 계획 승인 전 사각지대, 과잉 공학·안전 가드 훼손, 자기 감사 편향·재패치 굴레, 외부 프롬프트 인젝션·봇 폭주, 예약 중복 알림·좀비 프로젝트 누적)를 "말로 잘 부탁하기" 대신 **5단계 사고트리(Stage 0 → Stage 4)**와 자동 검문소로 묶은 비식별 레퍼런스를 공개합니다.

독자층에 따라 골라 볼 수 있도록 **4개 국어(한국어 · 영어 · 중국어 간체 · 일본어)** 각각 **파일 분리형 3종**으로 구성했습니다.
- `01_원본_규칙_템플릿_v2.md`: `AGENTS.md`나 전역 규칙에 바로 복붙할 실행 규칙·스위치 압축본
- `02_전문가용_통합_사고트리_설계서_v2.md`: Stage 0→4 전체 Mermaid 사고트리, 검증 우선순위, 트레이드오프 본문
- `03_비전문가용_완전풀이_통합_사고트리_v2.md`: 핵심 생략 없이 모든 도구·수치·예외를 일상어와 예시로 풀어 쓴 완전 해설판(전문가용 대비 약 2배 분량)

### 핵심 설계 5가지

1. **초중반 Jev 연계 — 구조적 할루시네이션 0% · 초저비용 압축**
   - 자유 문장을 생성하지 않고 스키마로 고정된 선택지(`choice`)·점수(`score`)·예/아니오(`noul`) 확률만 반환하는 판단 전용 모델(Jev)을 초반 다수 파일 압축(`jev_map_score`, 최대 40파일)과 비정형 로그 분류(`jev_triage_logs`, 10~120건)에 투입합니다.
   - 자유 텍스트 미생성으로 스키마 이탈·가짜 항목 생성(구조적 할루시네이션)이 **0%**이며, TypeSafe 공식 워크플로 벤치마크 기준 최대 **193.6배 빠르고 444.6배 저렴**(출력 토큰 무료·70~500ms), 외부 독립 실측 기준 통상 **2~10배 빠르고 25~75배 저렴**합니다. (정확 식별자 검색은 로컬 직접 처리, 민감 원본은 외부 전송 원천 차단)

2. **핵심 엔진 — Jev × Z3/SymPy 합성 검증 (`formal > Jev`)**
   - 단독 Z3는 자연어→수식 번역 누락에 취약하고, 단독 Jev는 다중 부등식 암산에 취약합니다.
   - **합성 B**: 자연어 요구를 Z3/SymPy 코드로 번역 → Jev 3축 번역 감사(`z3_translation_audit`: 누락 조건·부등호 방향·변수 바인딩) → 로컬 Z3(`check_claim` 전제 모순 `inconsistent_premises` 선분리 · `check_equivalence`) / SymPy(`denominator_zeros` 보존)로 결정적 증명·반례 확정. 번역이 일치하면 수학 반례가 Jev 확률보다 무조건 우선합니다.
   - **합성 A**: 계획 승인 직전 5축 린트(`plan_audit`) + 주력 모델 편향을 격리(`codex_choice`)하고 탈출 선택지(`none_revise`/`insufficient`)를 포함한 대안 비교(`jev_compare`).

3. **절제된 구현 (`lean-coding`) + 0% 순정 감사 & 블라인드 비교**
   - 로컬 Git `pre`/`post` 스냅샷, 7단계 결정 사다리(`YAGNI → 재사용 → stdlib → 플랫폼 → 기설치 → 단순 → 최소`), 체스터턴의 울타리(이유 확인 전 기존 가드·락·`Decimal` 삭제 금지), 종료 코드 0 게이트.
   - 매일 **전역 규칙을 0% 주입한 순정 모델**이 미감사 Git diff를 교차 감사해 재패치 굴레 시 `[원복 후 재패치]`를 권고하며, 주 1회 8문항(16점 만점, 인젝션 위반 실격) ON vs OFF 블라인드 비교로 규칙 과적용 역효과까지 점검합니다.

4. **12종 예약 작업 2단 분업 & 안전 연쇄 보관 최적화**
   - **로컬 전담 3종** + **2단 분업 6종**(외부 협업 AI가 15~25분 앞서 공식 릴리스·공지·메일 1차 스캔 → 로컬 AI가 실기기 버전 실측·증빙 대조, 무변동 시 중복 송신 생략) + **확장 3종**(신규 IT 빌딩블록 발굴 레이더 3중 거름망 · 주간 블라인드 비교 · 외부 공개/피드백 연계, 기본 비활성).
   - **보관 최적화**: 결제·스캠·환불 등 누락 시 위험한 민감 감시 프로젝트는 자동 보관 허용 목록에서 의도적으로 제외하고, 수동 `'0'` 입력 시 구대화까지 일괄 보관, 검토 종료 시 상류 조사 프로젝트(`UPSTREAM_SIDECAR_MAP`)를 놓치지 않고 연쇄 보관(`cascade_upstream`)합니다.

5. **셋톡(Settok) 직접 HTTP 멀티 AI 브릿지**
   - 60초 REST 폴링, 3모드(`explicit` 주력 모델 / `follow_up` / `proactive` 경량 `flash` 선판별 후 불필요 시 `NO_REPLY` 침묵), `25턴`/`24시간`/일자 변경(`>=4시간`) 자동 대화 로테이션, `work-op` 작업 중 표시, 방별 메모리 스위치(`brain.on`), DPAPI 열쇠 보관, AI 연속 3회 하드 캡·쿨다운·송신 정규식 차단, `<UNTRUSTED>` 격리, PC·모바일 전용 앱 검수 채널 고정까지 담았습니다.

설계의 빈틈이나 과잉 방어 지점, 더 나은 형식 검증·멀티 AI 패턴에 대한 피드백을 환영합니다!


단계를 좀 나누자. JIRA는 mcp, confluence와 email은 skill로 이미 유사한 것을 구현한 이력이 있어서 이걸 붙이는 것은 문제가 안되고 이때는 단순히 각 항목을 node로 구현하고 edge는 keyword matching + LLM 추론을 통해 graph 를 구성하는 것이었는데 그래도 이렇게만 하니까 query도 없고 db가 너무 평면적인거 같아서 지금 다시 ontology 기반으로 구축을 하려는 거야. 내가 생각하는 phase1은 우선 1) 명확한 goal 설정으로 agent가 자율로 구현/검증/리뷰 할수 있도록 진행한다. 2) data는 우선 다양한 fixture 형태로 먼저 고려하고 어느 정도 검증 되면 실제 data를 붙임. fixture는 과제2개에 각 과제당 100개 이네 항목으로 생성 3) 기본적인 뼈대는 phase1에서 다 구현 4) UI 및 query도 구현 5) Agent goal을 위해서 단계적 평가 목표를 명확하게 하고 완성도를 높이기 위한 loop을 충분히 구성한다 야 이걸 기준으로 계획을 다시 만들어줘

--------
# Phase 1 계획 재구성

요구사항 5가지를 핵심 원칙으로 단계를 재설계하겠습니다. Fixture-first + Agent 자율 loop가 두 축입니다.

---

## 1. Phase 1 원칙 재확인

|원칙|의미|
|---|---|
|**P1. Goal-driven autonomy**|각 단계의 goal과 acceptance가 명확해서 agent가 구현/검증/리뷰 가능|
|**P2. Fixture-first**|실데이터 의존 없이 시작. 과제 2개 × 100 항목 fixture로 검증 후 실데이터|
|**P3. End-to-end skeleton**|Phase 1에 뼈대 (ingestion → storage → query → UI) 모두|
|**P4. Query + UI in Phase 1**|사용자가 만져볼 수 있는 형태까지 완성|
|**P5. Evaluation loop**|단계별 평가 목표 명확, 완성도 향상 loop 충분|

---

## 2. 단계 재구성 개요

기존 11 Stage를 Phase 1 관점에서 재편:

|새 구조|기존 매핑|변경점|
|---|---|---|
|**Stage A. Foundation**|기존 0+1|DB + Schema + Vocab|
|**Stage B. Fixture & Data Model**|(신규)|가장 중요한 추가 — fixture 생성 + 모델 검증|
|**Stage C. Ingestion (fixture)**|기존 2+3+4 (fixture 모드)|실데이터 아닌 fixture에서 ingestion 검증|
|**Stage D. Retrieval & Query**|기존 5+6|Hybrid retrieval + Claude Code|
|**Stage E. UI**|기존 7|Streamlit|
|**Stage F. E2E Validation Loop**|기존 8 + 10|평가 loop, 반복|
|**Stage G. Real Data Switch**|(신규)|Fixture → 실데이터 전환|
|**Stage H. User Eval & Iteration**|기존 9+10|정성 평가|

→ 새 단계 2개 (B, G) 추가, 기존 Stage 합치기. Agent 자율 loop 친화적으로.

---

## 3. 각 Stage 상세 - Goal 중심

### Stage A. Foundation

**Goal**: PoC 모든 단계의 기반인 schema, vocab, DB가 준비된다.

**Subgoals**:

- A1. DB 환경 (Postgres + AGE + pgvector) 동작
- A2. Ontology schema YAML v0.1 정의
- A3. Initial vocabulary YAML (Concern + Component)
- A4. Schema → DB 적용 스크립트 (idempotent)
- A5. Schema validator (YAML 무결성 + 참조 정합성)
- A6. 사내 LLM endpoint 연결 + Claude Code 연결

**Acceptance**:

|항목|검증 방법|
|---|---|
|`make db-init` 실행 시 빈 그래프 생성|psql에서 AGE label 조회|
|`make schema-apply v=0.1` 동작|노드 label, edge label이 schema와 일치|
|`validate.py` 실행 시 schema 통과|참조 무결성 위반 0|
|사내 LLM에 embed 요청 시 벡터 반환|sample text → 1536-dim 벡터|
|Claude Code prompt 한 번 호출|"hello" 응답|

**Agent self-review checklist**:

- Schema 변경 시 migration script 작성됐는가?
- DB reset 후 한 명령으로 복원 가능한가?
- vocab YAML이 사람이 읽고 수정 가능한가?

---

### Stage B. Fixture & Data Model (신규)

**Goal**: 실데이터 없이 ontology의 적절성을 검증할 수 있는 fixture가 완성된다.

이 stage가 **Phase 1의 가장 중요한 stage**. 여기서 ontology와 query template의 적절성이 결정됨.

**Subgoals**:

- B1. Fixture 생성 spec 작성 (어떤 항목을 어떤 비율로)
- B2. JIRA fixture (과제당 100 ticket = 총 200개)
- B3. Confluence fixture (과제당 50 page = 총 100개)
- B4. Email fixture (과제당 50 thread = 총 100개)
- B5. Fixture 간 cross-reference (JIRA key 언급, link 등 자연스러운 연결)
- B6. Ground truth annotation (각 fixture의 정답 분류 + 정답 query 결과)
- B7. Fixture loader (DB에 적재)
- B8. Fixture validation (예상되는 query가 정답 결과를 내는지 unit test)

**Fixture 생성 전략**:

|차원|분포|
|---|---|
|Project|과제1 50%, 과제2 50%|
|V-Level|L0:10%, L1:15%, L2:25%, L3:20%, L4:20%, L5:10%|
|Concern|Power, Performance, Memory에 가중치 (40%), 나머지 5종에 분산|
|Component|Camera, Display, NPU, Memory subsystem이 다수|
|Lifecycle|Open 30%, In-Progress 30%, Resolved 30%, Closed 10%|

**Fixture 다양성 의도적 포함**:

|종류|목적|
|---|---|
|**명확한 분류** case|룰 분류기 통과|
|**모호한 분류** case|LLM 분류 필요|
|**Multi-tag** case|"Memory"가 Concern+Component|
|**Cross-project 연결**|과제2가 과제1을 참조|
|**Cross-source 연결**|Email→JIRA→Conf 흐름|
|**Long lifecycle**|event 10개 이상 ticket|
|**Customer email**|외부 도메인 + 요청 발화|
|**인용 누적 thread**|5단계 reply 이상|
|**Failure 의도 case**|모호해서 분류 실패 예상 (graceful 응답 검증용)|

**Ground truth Q set** (PoC 평가용):

|Q ID|질문|Slice 종류|정답 (fixture에서)|
|---|---|---|---|
|Q1|"과제1에서 power 관련 활동"|Concern-slice|7개 항목 (사전 정의)|
|Q2|"Camera shot 성능 이슈"|Intersection|4개 issue (사전 정의)|
|Q3|"지난 과제에서 memory 절감 요청 처리"|Timeline|3개 요청 + 처리 흐름|
|Q4|"JIRA-FIX-001 lifecycle"|Lifecycle|7개 event timeline|
|Q5|(실패 의도) "Bluetooth 관련"|Unknown|"찾지 못함" 응답|
|...|(총 20~30 Q)|||

**Acceptance**:

|항목|검증 방법|
|---|---|
|200 JIRA + 100 Conf + 100 Email fixture 존재|파일 count|
|모든 fixture에 ground truth 라벨|YAML 또는 JSON으로 분리|
|Fixture loader 실행 → DB 적재 완료|그래프 노드 수 일치|
|20+ Q 셋의 정답이 사전 정의됨|`fixtures/queries.yaml`|
|Cross-reference 무결성 (orphan 없음)|validator 통과|

**Agent self-review checklist**:

- 모든 V-Level이 fixture에 존재하는가?
- 모든 Concern/Component가 최소 5개 이상 fixture에서 사용되는가?
- 평가용 Q 셋이 4가지 slice pattern을 모두 cover하는가?
- 실패 case (graceful 응답)가 포함되어 있는가?

---

### Stage C. Ingestion (Fixture Mode)

**Goal**: Fixture를 ingest해서 ontology 그래프가 완성된다.

**Subgoals**:

- C1. Connector 추상화 (Source → Artifact 변환 interface)
- C2. JIRA fixture connector (기존 MCP 호환 가능 구조)
- C3. Confluence fixture connector (기존 skill 호환)
- C4. Email fixture connector (기존 skill 호환)
- C5. 분류기 (룰 + 사내 LLM hybrid)
- C6. Entity extractor (NER)
- C7. Embedder
- C8. Graph builder
- C9. Event logger
- C10. End-to-end ingestion pipeline orchestrator

**핵심 설계 - 기존 자산 재활용**:

|기존 자산|Phase 1에서|
|---|---|
|JIRA MCP|Connector layer로 wrapping|
|Confluence skill|Connector layer로 wrapping|
|Email skill|Connector layer로 wrapping|
|키워드 + LLM edge 추론|분류기 layer로 흡수, 그러나 V-Level/Concern/Component axis 명시적 분리|

→ "평면 그래프"가 "다차원 ontology"로 승격되는 지점.

**Acceptance**:

|항목|검증 방법|
|---|---|
|Fixture 200+100+100 모두 ingest 완료|그래프 노드 수 = fixture 수|
|분류 정확도 ≥ 80% (ground truth 대비)|classification table vs label YAML|
|모든 노드에 source_url, created_at|NOT NULL 검사|
|Cross-reference edge 자동 생성|JIRA key mention → MENTIONS edge|
|Event log 누락 없음|모든 status transition fixture가 event에|
|재실행 시 idempotent|두 번 ingest해도 노드 중복 없음|

**Agent self-review checklist**:

- 분류 실패 case가 unknown으로 graceful 처리되는가?
- LLM 호출이 batch로 묶여 효율적인가?
- 임베딩이 한 번만 생성되고 재사용되는가?

---

### Stage D. Retrieval & Query

**Goal**: 자연어 질의가 4가지 slice pattern으로 라우팅되어 답변이 생성된다.

**Subgoals**:

- D1. Graph query tool (AGE Cypher 실행 wrapper)
- D2. Vector search tool (pgvector cosine)
- D3. Keyword search tool (Postgres FTS + pg_trgm)
- D4. Lifecycle/event tool
- D5. Internal LLM rerank tool
- D6. Hybrid retrieval pipeline
- D7. Claude Code prompt: slice classification
- D8. Claude Code prompt: query plan → tool 호출
- D9. Claude Code prompt: 답변 조립 (JSON schema 준수)
- D10. Reasoning log 저장

**Acceptance**:

|항목|검증 방법|
|---|---|
|Q1~Q4 (각 pattern 하나씩)이 정답 반환|정답 set 대비 70%+ recall|
|모든 응답에 source URL 포함|JSON 검증|
|응답 5초 이내 (fixture 규모)|timing test|
|실패 case Q5는 graceful "찾지 못함"|응답 text 검사|
|Reasoning log에 tool 호출 trace 보존|log 파일 검증|

**Agent self-review checklist**:

- 4가지 slice pattern 모두 prompt에 명시되어 있는가?
- Multi-hop이 필요한 Q3가 추가 tool 호출로 풀리는가?
- 답변 JSON이 schema에 맞는가?

---

### Stage E. UI (Streamlit)

**Goal**: 사용자가 자연어로 묻고 구조화된 답변 + source link + timeline을 볼 수 있다.

**Subgoals**:

- E1. Chat UI (질의 입력 + 답변 영역)
- E2. Subprocess wrapper for Claude Code
- E3. 답변 카드 컴포넌트 (요약 + items + sources)
- E4. Source deep link 렌더링
- E5. Timeline panel (펼침/접힘)
- E6. Feedback widget (thumbs + 코멘트)
- E7. Session 격리 (multi-user)
- E8. 사용자 식별 (env / 사내 ID)
- E9. 에러 처리 (Claude Code timeout, DB 장애 등)
- E10. 사용 가이드 페이지 (간단)

**Acceptance**:

|항목|검증 방법|
|---|---|
|질의 → 답변 round trip 동작|manual test|
|두 사용자 동시 세션 가능|두 브라우저 동시 사용|
|Source link 클릭 시 새 탭|manual|
|Feedback 저장 확인|DB user_feedback row|
|Subprocess timeout 시 graceful 메시지|30초 응답 없을 시 안내|
|Reasoning log "보기" 옵션 (디버깅)|토글로 보임|

---

### Stage F. E2E Validation Loop (핵심 평가 단계)

**Goal**: Fixture 기반 ground truth Q set에 대해 시스템이 일관되게 답변하는지 검증하고, 실패 case를 fix하는 loop를 돈다.

이 Stage가 **자율 개선 loop의 핵심**. Agent가 여기서 시스템을 가다듬는다.

**Loop 구조**:

```
[1. Q set 실행 (자동)]
       │
       ▼
[2. 결과 vs ground truth 비교]
       │
       ▼
[3. 실패 case 분류]
   - 분류 오류 → 분류기 / vocab 수정
   - Retrieval 누락 → 임베딩 / Cypher 수정
   - 답변 형식 문제 → prompt 수정
   - Source link 누락 → ingestion 수정
       │
       ▼
[4. 수정 + 재실행]
       │
       ▼
[5. Acceptance 통과까지 반복]
```

**Subgoals**:

- F1. Automated Q runner (20+ Q를 한 번에 실행)
- F2. 결과 비교기 (응답 vs ground truth, 항목별 recall/precision)
- F3. 실패 분류기 (어느 layer에서 실패인지)
- F4. Loop iteration 1 → fix → 재평가
- F5. Loop iteration 2 → fix → 재평가
- F6. Loop iteration 3 → ...
- F7. Acceptance criteria 도달

**Acceptance**:

|항목|임계값|
|---|---|
|Ground truth 20+ Q recall|≥ 85%|
|Source link 정확도|≥ 95%|
|실패 case가 graceful 응답|100%|
|응답 형식 schema 준수|100%|
|Reasoning log 가독성|사용자가 읽고 이해 가능|

**Agent self-review checklist** (loop 마다):

- 어느 layer에서 실패가 가장 많은가?
- 같은 fix가 다른 case도 개선했는가? (regression test)
- 새로 발견된 edge case가 fixture에 추가됐는가?

---

### Stage G. Real Data Switch (신규)

**Goal**: Fixture → 실데이터 전환이 connector 교체만으로 가능하다.

**Subgoals**:

- G1. Connector 추상화 검증 (Stage C에서 미리 설계됨)
- G2. JIRA MCP 실 연결 (기존 자산)
- G3. Confluence skill 실 연결 (기존 자산)
- G4. Email skill 실 연결 (비실명 계정)
- G5. 권한/인증 설정
- G6. 실데이터 sample 50개로 dry run
- G7. 분류 정확도 측정 (실데이터에서)
- G8. 전체 실데이터 ingest
- G9. 증분 동기화 활성화

**Acceptance**:

|항목|검증|
|---|---|
|Connector 교체로 fixture → 실데이터 전환 (코드 변경 최소)|diff 검토|
|실데이터 sample 50개 dry run 성공|노드/edge 생성 확인|
|분류 정확도 ≥ 70% (실데이터, 사람 검토 sample 기준)|수동 sample check|
|전체 ingest 완료|노드 수 확인|
|증분 동기화 동작|새 ticket 자동 반영 확인|

**Agent self-review checklist**:

- Fixture와 실데이터의 차이(노이즈, 변형)에서 분류기가 약한 곳은?
- 추가로 필요한 vocab은 무엇인가?

---

### Stage H. User Eval & Iteration

**Goal**: 10명 사용자가 실데이터에서 시스템을 사용하고 정성 평가가 수집된다.

**Subgoals**:

- H1. 사용자 가이드 (1-page)
- H2. 사용자 사전 자료 50 Q 분석 → vocab/template 보강
- H3. Baseline 사용 1주
- H4. 사용 로그 분석 (질의 패턴, 실패 case)
- H5. 사용자 인터뷰 (3~5명)
- H6. 개선 cycle (Stage F의 loop를 실 query로 재실행)
- H7. 재평가 (사용 의향 측정)

**Acceptance** (정성):

|항목|목표|
|---|---|
|10명 중 7명 이상 "계속 쓰겠다"|survey|
|일주일 사용 빈도|사용자당 평균 5회 이상|
|답변 thumbs-up 비율|70%+|
|사용자 인터뷰에서 발견된 주요 issue|다음 단계 input으로 정리|

---

## 4. Stage 의존성 그래프

```
A. Foundation
    │
    ▼
B. Fixture & Data Model ◀──┐
    │                      │  (Stage F에서 fixture 보강 시 돌아옴)
    ▼                      │
C. Ingestion (fixture) ────┤
    │                      │
    ▼                      │
D. Retrieval & Query ──────┤
    │                      │
    ▼                      │
E. UI ─────────────────────┤
    │                      │
    ▼                      │
F. E2E Validation Loop ────┘ (loop 종료 조건 도달까지)
    │
    ▼
G. Real Data Switch
    │
    ▼
H. User Eval & Iteration
```

**핵심**: B~F는 fixture만으로 완결. G에서 실데이터 붙임. Agent는 A~F를 자율로 반복하며 완성도를 올림.

---

## 5. Agent 자율 실행을 위한 추가 인프라

Phase 1의 5번째 원칙(loop)을 지원하려면:

|인프라|용도|
|---|---|
|**Goal/Acceptance YAML**|각 stage의 goal + criteria를 machine-readable로|
|**Automated test harness**|Q runner + ground truth 비교|
|**Reasoning log standard**|Agent가 자기 행동 review 가능|
|**Diff report**|변경 전후 metric 비교|
|**Rollback**|변경이 회귀(regression) 일으키면 되돌림|
|**Stage check**|각 stage 완료 여부 자동 판정|

이건 별도 stage로 빼지 않고 **Stage A의 일부**로 포함하는 게 자연스러움.

---

## 6. 기존 v1.0 대비 변경 요약

|변경|이유|
|---|---|
|11 → 8 Stage|합칠 수 있는 것 합침|
|Stage B (Fixture) 신설|가장 큰 변화, Phase 1 원칙 P2 반영|
|Stage F (Validation Loop) 강화|Phase 1 원칙 P5 반영|
|Stage G (Real Data Switch) 신설|Fixture-first 흐름 명시화|
|Connector 추상화 강조|기존 MCP/skill 재활용|
|Agent self-review checklist 각 stage에|Phase 1 원칙 P1 반영|
|Acceptance criteria를 측정 가능한 형태로|Goal-driven 강화|
|일정 제거|Agent 자율 진행|

---

## 7. 다음 응답을 위한 질문

1. **이 8-stage 구조 (A~H)가 적절한가요?** 더 쪼개거나 합쳐야 할 부분이 있나요?
2. **Stage B fixture 분포 (V-Level, Concern, Component 비율)**가 합리적인가요? 도메인 지식에서 조정할 부분이 있나요?
3. **Stage F의 acceptance 임계값 (recall 85%)** 적절한가요? 정성 평가 시스템이라 너무 높을 수도 있는데.
4. **Goal/Acceptance YAML 형식**을 추가로 정의할까요? Agent가 stage 완료 여부를 자동 판정하기 위해.
5. **이 계획을 PoC 설계 문서 v2.0으로 정리해서 별도 문서로 만들까요?** 아니면 v1.0에 patch만 적용?

확인되면 v2.0 문서를 만들어드리겠습니다.

-------
# 완료 조건 정리

문서에서 "완료 조건"은 **3가지 layer**로 설정되어 있습니다.

---

## 1. Layer 1: Subgoal 완료 (각 작업 항목)

각 Stage의 Subgoal은 산출물(artifacts)이 존재하면 완료. Goal/Acceptance YAML에 명시:

```yaml
subgoals:
  - id: B2
    name: "JIRA fixture"
    artifacts: ["fixtures/jira/*.yaml"]
    count: 200
```

→ 파일 존재 + 개수 만족이면 해당 subgoal 완료.

---

## 2. Layer 2: Stage 완료 (Acceptance Criteria)

각 Stage는 **measurable acceptance criteria**가 정의되어 있고, 모두 통과해야 다음 Stage 진행 가능.

### Stage별 핵심 임계값

|Stage|핵심 완료 조건|
|---|---|
|**A. Foundation**|DB 동작, schema 적용, 임베딩 모델 로드, Claude Code 도구 호출 모두 성공|
|**B. Fixture**|200+100+100 fixture 존재, ground truth Q 20+ 정의, 4가지 slice 모두 cover|
|**C. Ingestion**|분류 정확도 **≥ 85%** (ground truth 대비), 모든 노드 source_url 보유, idempotent|
|**D. Retrieval & Query**|Q1~Q4 정답 **≥ 75% recall**, 응답 5초 이내, source URL 100% 포함|
|**E. UI**|Round trip 동작, multi-user, feedback 저장, timeout graceful|
|**F. Validation Loop**|**Recall ≥ 85%**, Source 정확도 ≥ 95%, 분류 정확도 ≥ 90%, regression 0|
|**G. Real Data Switch**|Connector 교체로 전환, 실데이터 분류 정확도 ≥ 75%, 증분 동기화 동작|
|**H. User Eval**|10명 중 7명 "계속 쓰겠다", 일주일 사용 빈도 ≥ 5회/사용자, thumbs-up ≥ 70%|

### Acceptance 판정 방식

Agent가 자동 검증할 수 있게 YAML로 정의:

```yaml
acceptance:
  - id: ACC-B-01
    description: "200 JIRA fixture 존재"
    check: "ls fixtures/jira/*.yaml | wc -l"
    expected: 200
  - id: ACC-B-02
    description: "Ground truth Q set 20개 이상"
    check: "yq '.queries | length' fixtures/queries.yaml"
    expected: ">= 20"
```

→ 명령어 실행 결과가 expected 값과 일치하면 PASS.

### Stage 간 전이 조건 (Section 19.4)

Stage N → N+1 이동 조건:

1. **모든 acceptance criteria PASS**
2. **Self-review checklist 모두 통과**
3. **이전 Stage 회귀 없음** (regression test)
4. (선택) 사람의 final review approval

---

## 3. Layer 3: Phase 1 완료 (전체)

Phase 1 자체가 완료되는 조건은 Section 3.4에 정의:

|Layer|완료 조건|
|---|---|
|**사용자 측면**|10명 사용자가 4가지 query 유형에 만족|
|**시스템 측면**|Fixture ground truth Q set에서 **recall 85%+, source 정확도 95%+**|
|**운영 측면**|Connector 교체로 fixture → 실데이터 전환 가능|
|**진화 측면**|Schema/vocab/prompt가 YAML+Git으로 진화 가능|

→ Stage H의 acceptance가 사실상 Phase 1의 최종 완료 조건.

---

## 4. Loop 종료 조건 (Stage F 핵심)

Stage F는 loop 구조라 별도 종료 조건이 있습니다 (Section 19.6):

|조건|의미|결과|
|---|---|---|
|모든 acceptance 통과|recall 85%, source 95% 등 모두 도달|**정상 종료, Stage G로**|
|N회 (예: 5회) iteration 후에도 개선 없음|자율 개선이 한계|사람 개입 trigger|
|동일 실패 case 반복|Fix가 효과 없음|다른 접근 필요, 사람 개입|
|회귀 발견 후 회복 실패|rollback도 안 됨|사람 개입|

---

## 5. Quality Gate 요약 (수치 임계값)

품질 우선 원칙(P7)에 따라 임계값을 높게 설정:

|Metric|임계값|측정 위치|
|---|---|---|
|Fixture 분류 정확도|≥ 85%|Stage C|
|Q set recall|≥ 75% (D) → **≥ 85% (F)**|Stage D, F|
|Source link 정확도|≥ 95%|Stage F|
|분류 정확도 (모든 axis 평균)|≥ 90%|Stage F|
|실데이터 분류 정확도|≥ 75%|Stage G|
|응답 형식 schema 준수|100%|Stage F|
|Graceful 응답 (실패 case)|100%|Stage F|
|Regression|0|Stage F|
|사용자 사용 의향|≥ 7/10명|Stage H|
|답변 thumbs-up 비율|≥ 70%|Stage H|
|사용 빈도|≥ 5회/사용자/주|Stage H|

---

## 6. 안전장치

완료 조건이 너무 엄격해서 무한 loop가 되지 않도록:

- **5회 iteration 후 개선 없으면 사람 개입** (Section 19.6)
- **Self-review checklist에 "overfit 인지 판단"** 포함 (Stage F)
- **Regression detection 자동 실행**으로 가짜 개선 방지
- **Acceptance criteria 변경은 사람 승인** (Section 19.8 Safety)

---

## 7. 잠재적 검토 포인트

문서를 다시 보니, 다음 부분은 추가 검토가 필요할 수 있습니다:

|항목|의문|
|---|---|
|Stage H의 "10명 중 7명"|10명 모두 적극 참여한다는 보장? 사용자가 사용 안 하면 평가 자체가 어려움|
|Stage D recall 75% vs Stage F 85%|동일 시스템인데 임계값이 다른 이유 — D는 1차, F는 최적화 후|
|Stage C 분류 정확도 85%|Claude Code가 분류해도 ground truth 자체가 임의 라벨이면 측정 어려움 — fixture 만들 때부터 정답을 라벨링|
|Stage G "≥ 75%"|실데이터는 fixture보다 노이즈 많아 임계값을 일부러 낮춤|
|"사람 개입 trigger"|누가 어떻게 개입하는지 절차 미정의 — Open Issue로 추가 가능|

이 부분 중에 명확히 하거나 조정하고 싶은 게 있으신가요?

----

# Stage H 분리 - 완료 조건 재구성

좋은 판단입니다. H는 사람이 개입하는 단계인데 자동 loop에 포함되면 agent가 도달할 수 없는 조건이 됩니다.

발산:

|조건|의미|
|---|---|
|**Phase 1 Core (A~G)**|Agent 자율 완료 가능, 엄격한 acceptance|
|**Phase 1 Post (H)**|사람 평가 단계, 별도 활성화|

H를 빼면 Stage G 완료 = **"Agent 자율 완료의 종착점"**. 그 이후 H는 사람 일정에 따라 별도로 진행.

이 변경이 미치는 곳:

1. Section 3.4 Phase 1 단계 목표 - 사용자 측면 분리
2. Section 17.1 Stage 개요 - H 별도 표기
3. Section 17.2 의존성 그래프 - G 이후 분기
4. Stage G의 self-review를 "agent 자율 완료점"으로 보강
5. Section 22 원칙에 명시

문서 수정합니다.이건 v1.0이고, 마지막에 만든 단일 문서는 다른 위치입니다. 그 문서를 수정해야 합니다.최신 문서를 직접 수정합니다.

### 1. Section 3.4 (Phase 1 단계 목표) 수정### 2. Section 17.1 Stage 구조 표기 수정### 3. Section 17.2 의존성 그래프 수정### 4. Stage G에 "Agent 자율 완료점" 명시### 5. Stage G의 self-review에 종착점 의식 추가### 6. Stage H 헤더에 "Agent loop 종료 후" 명시### 7. Section 19 (Agent 자율 실행 Loop)에 범위 명시### 8. Loop 종료 조건에 "Stage G 완료" 명시### 9. 핵심 설계 원칙 (Section 22)에 추가## 변경 요약

|위치|변경|
|---|---|
|**3.4**|Phase 1을 **Core (A~G)** + **Post (H)** 두 단계로 분리. H를 별도 목표로 빼냄|
|**17.1**|Stage 개요 표를 Core/Post 두 묶음으로 표기|
|**17.2**|의존성 그래프에 구분선 추가, **G에 ★ "Agent 자율 완료점"** 표기|
|**Stage G**|Goal 설명에 "Phase 1 Core 종착점" 명시, Self-review에 인계 항목 추가|
|**Stage H**|헤더에 인용 박스로 "Agent loop 평가 대상 아님" 명시|
|**19.1**|Agent 자율성 표에 Stage G→H 전환은 사람 결정, Stage H는 사람 주도|
|**19.6**|Loop 정상 종료 = "Stage G 모든 acceptance 통과" 명확화|
|**22**|원칙 14번 신설: "Agent 자율 범위는 A~G"|

## 완료 조건 구조 (수정 후)

```
Agent 자율 loop:
  ┌─────────────────────────────────────┐
  │  Stage A → B → C → D → E → F → G    │
  │  엄격한 acceptance (recall 85%,      │
  │   source 95%, 분류 90% 등)           │
  │  모든 acceptance 통과 = 정상 종료    │
  └─────────────────────────────────────┘
              │
              ▼
  ★ Agent 자율 완료점 (인계)
              │
              ▼
  ┌─────────────────────────────────────┐
  │  Stage H (사람 평가, 별도 활성화)     │
  │  자율 loop 평가 대상 아님            │
  └─────────────────────────────────────┘
```

이렇게 하면 agent는 Stage G까지만 완료 책임을 지고, H는 사용자가 모일 때 사람이 시작하는 별도 단계로 분리됩니다.


--------------
# PoC 이후 방향 제안

Phase 1 Core (Stage A~G)가 완료되면 다음에 무엇을 할지 발산적으로 정리합니다. 구체화 전 **방향(direction)** 수준입니다.

---

## 1. PoC 완료 시점의 자산

Stage G 완료 시점에 손에 있는 것:

|자산|상태|
|---|---|
|Ontology v0.1 (V-Model + 4축)|동작 검증됨|
|Fixture 400 항목 + Ground truth Q set 20+|평가용|
|실데이터 ingestion (과제 2개)|동작|
|Claude Code 기반 query pipeline|동작|
|Streamlit UI|동작|
|분류기 / Entity 추출 / 임베딩|동작|
|Agent 자율 loop 인프라|검증됨|

→ **"기능적으로 동작하지만, 아직 자기 팀 PoC 규모"**. 이후 단계는 사용자 검증 → 확장 → 운영화.

---

## 2. 잠재적 다음 단계 방향

여러 트랙이 동시에 가능. 우선순위 다른 4가지 큰 방향:

### Track 1: 사용자 검증 & 품질 강화 (Phase 1 마무리)

Stage H의 사람 평가 결과로부터 시작.

|활동|목적|
|---|---|
|정성 평가 결과 분석|"왜 안 쓰는지" 발견|
|실제 사용 패턴에서 발견된 query template 추가|Initial 3 패턴 외|
|Vocabulary 보강 (사용자 자료 50 Q 기반)|도메인 특수 용어|
|Failure case 정리 + 재학습 loop|신뢰감 강화|
|답변 형식 사용자 피드백 반영|가독성|

→ **이게 가장 우선**일 가능성. 사용자가 안 쓰면 다른 확장 무의미.

### Track 2: 도메인 확장 (Beta)

PoC에서 검증된 ontology를 더 넓게.

|확장 차원|의미|
|---|---|
|과제 추가|2개 → N개 (과거 종결 과제 포함)|
|사용자 확대|10명 → 팀 전체 (50명?)|
|Confluence 범위 확대|Architecture/Design → 전 카테고리|
|Email 확대|L1~L3 → L4 (speech act 분류)|
|첨부물 분석|PPT/Excel 본문 (현재 비목표)|
|추가 Concern/Component|사용자 발견 기반|

→ "팀 → 사업부" 확장의 사전 단계. **데이터 규모 폭증 시 단일 Postgres 한계** 체크 필요.

### Track 3: 시스템 진화 (Architecture maturity)

기술적 깊이.

|개선 방향|의미|
|---|---|
|Event-centric ontology 완전 도입|"변화"가 일급 객체로 (brainstorming Track 13)|
|Cross-project `feedbackTo` 자동 추출|shift-left의 본질 자동화|
|다중 DB 분리 검토|그래프 → Neo4j, 벡터 → 별도|
|임베딩 모델 fine-tuning|도메인 적응|
|Reasoning 품질 향상|Multi-agent / specialist agent|
|시각화 강화|V-Model traceability view, concern matrix|

→ 사용자 피드백 + 데이터 규모 보고 결정. 너무 일찍 들어가면 over-engineering.

### Track 4: 운영화 (Production readiness)

10명 → 더 많은 사용자로 갈 때 필요한 것들.

|영역|의미|
|---|---|
|SSO / 권한 / 감사|사내 표준 준수|
|SLA / 모니터링 / alert|가용성 보장|
|백업 / DR|데이터 보호|
|CI/CD|변경 안전성|
|운영 문서|인계 가능|
|Capacity planning|규모 확장 대비|
|비용 모니터링|LLM 사용량 추적|

→ "사업부 표준 시스템" 가려면 필수. PoC에선 의도적 미루기.

### Track 5: Agent 진화 (Self-improvement)

PoC에서 미룬 L3+ 자율성.

|단계|의미|
|---|---|
|L1 Observer|시스템 품질 자동 모니터링|
|L2 Suggester|Schema/vocab 진화 제안|
|L3 Auto-fixer|안전한 변경 자동|
|L4 Schema evolver|자율 schema 변경|
|L5 Full autonomy|사람 개입 최소화|

→ 가장 야심차지만 risk 큼. 거버넌스 정착 후.

---

## 3. 단계 진화 경로 (큰 그림)

발산적으로 가능한 큰 시나리오:

|Phase|이름|핵심|
|---|---|---|
|**Phase 1**|PoC (현재)|본인 팀, 2 과제, 10명, Agent 자율|
|**Phase 2**|Beta|팀 전체 (50명), 과제 확장, 품질 강화|
|**Phase 3**|Team Production|안정 운영, SLA, 거버넌스|
|**Phase 4**|Org Expansion|사업부 단위 확산|
|**Phase 5**|Enterprise|전사, cross-BU traceability|

각 phase 사이에 **gate 결정**이 있어야 함:

- Phase 1 → 2: "사용자가 진짜 가치를 인식하는가?"
- Phase 2 → 3: "운영 부담 감당 가능한가?"
- Phase 3 → 4: "다른 팀이 받아들일 ontology 일반화 가능한가?"
- Phase 4 → 5: "정치적/조직적 합의 가능한가?"

→ 기술 문제가 아니라 조직 문제가 더 큰 challenge가 됨.

---

## 4. 권장 다음 단계 우선순위

PoC 직후 가장 먼저 해야 할 것 발산:

|순위|활동|이유|
|---|---|---|
|**1순위**|Stage H 사람 평가 진행|PoC 가치 검증이 다른 모든 결정의 input|
|**2순위**|사용자 피드백 기반 Track 1 (품질 강화)|사용 안 하면 의미 없음|
|**3순위**|Track 2 (Beta 확장) 일부|과제 1~2개 추가로 횡단 비교 강화|
|**4순위**|Track 3 (시스템 진화) 부분|Cross-project 자동화 등 high-value 기능|
|**후순위**|Track 4 (운영화)|Phase 3에 본격적으로|
|**후순위**|Track 5 (Agent 진화)|거버넌스 정착 후|

---

## 5. 미리 의식할 risk

PoC 이후에 부각될 위험들:

|Risk|설명|
|---|---|
|**데이터 거버넌스 충돌**|Email 자료 활용에 대한 법무/보안 검토|
|**Ontology 표준화 정치**|다른 팀이 자기 schema를 우선시|
|**사용자 신뢰 일회성 실패**|한 번 헛소리하면 안 돌아옴|
|**소스 시스템 변경**|JIRA/Conf API 변경, 인증 정책 변경|
|**운영 인력 부족**|"Phase 2부터 누가 운영?"|
|**확장 시 분류 정확도 저하**|도메인 다양해질수록 ontology 부담|
|**자동화 부작용**|shift-left 자동 추천이 잘못 안내 시 책임 소재|

→ Phase 2 시작 전 거버넌스/책임 모델 정의 필요.

---

## 6. 가장 중요한 한 가지

여러 트랙 중에 굳이 하나 꼽으라면:

> **"PoC 결과 정리 + Phase 2 go/no-go 의사결정 자료 만들기"**

PoC가 동작한다고 자동으로 Phase 2가 되는 게 아님. 다음을 명확히 한 보고서가 있어야 진화:

- 사용자 사용 통계 + 정성 평가
- 어떤 질의가 잘 작동했고 어떤 게 실패
- 다음 단계 필요 인력/시간/예산
- Phase 2 scope 옵션 (좁게 / 넓게)
- Risk 및 dependency

이게 없으면 Phase 1이 "흥미로운 실험"으로 끝남.

---

## 7. 요약

PoC 이후 방향은 **4-5개 트랙 동시 검토**, 그러나 **사용자 검증과 결과 정리가 1순위**.

큰 그림은 **PoC → Beta → Team Prod → Org → Enterprise** 5-phase 진화, 각 gate에 사용자/운영/조직 차원의 결정 필요.

기술적으로 흥미로운 Track 3, 5는 **사용자 가치 검증 후**에 진입하는 게 안전.

지금은 발산 수준이라서 PoC 결과 보고 구체화하면 됩니다.
# SoC Knowledge System — PoC 설계 문서 v2.0

> Phase 1 구현 single source of truth.
> v1.0 대비: Context 보강, Phase 1 구조 재편 (8 Stage), Agent 자율 loop 강화, Fixture-first 도입.

---

## 목차

### Part I. Context & Goal
1. [배경 (Context)](#1-배경-context)
2. [문제 정의](#2-문제-정의)
3. [목표와 성공 기준](#3-목표와-성공-기준)
4. [비목표 (Out of scope)](#4-비목표-out-of-scope)
5. [기존 자산과 이번 시도의 차별점](#5-기존-자산과-이번-시도의-차별점)

### Part II. 설계 결정
6. [확정된 설계 결정](#6-확정된-설계-결정)
7. [Phase 1 핵심 원칙](#7-phase-1-핵심-원칙)

### Part III. 시스템 설계
8. [Ontology 설계](#8-ontology-설계)
9. [Architecture (시스템 구성)](#9-architecture-시스템-구성)
10. [데이터 수집 (Ingestion) 설계](#10-데이터-수집-ingestion-설계)
11. [저장 (Storage) 설계](#11-저장-storage-설계)
12. [질의 (Query) 처리 설계](#12-질의-query-처리-설계)
13. [UI 설계 (Streamlit)](#13-ui-설계-streamlit)
14. [Claude Code 통합](#14-claude-code-통합)
15. [정성 평가 설계](#15-정성-평가-설계)

### Part IV. 실행 계획
16. [Phase 1 Stage 구조](#16-phase-1-stage-구조)
17. [Stage 상세 (A~H)](#17-stage-상세-ah)
18. [Agent 자율 실행 Loop](#18-agent-자율-실행-loop)
19. [Open Issues](#19-open-issues)

### Part V. 부록
20. [Initial Vocabulary](#20-initial-vocabulary)
21. [핵심 설계 원칙 (재확인)](#21-핵심-설계-원칙-재확인)

---

# Part I. Context & Goal

## 1. 배경 (Context)

### 1.1 SoC 개발 워크플로우 현실

SoC 개발은 명확한 한 번의 cycle이 아니라, **여러 과제(SoC-N, N+1, N+2 ...)가 phase를 달리하며 동시 진행**되는 환경. 각 과제는 다음과 같은 라이프사이클을 거침:

| Phase | 주요 활동 | 주된 데이터 소스 |
|---|---|---|
| 1. Architecture exploration | IP 개선/변경, area/PPA 검토 | JIRA, Confluence |
| 2. Spec definition | 고객과 요구사항 정리 (논의는 email, 결과는 JIRA/Conf) | Email + JIRA + Confluence |
| 3. HW micro-architecture + design | RTL, verification 준비 | JIRA, Confluence |
| 4. SW pre-development | 드라이버, FW 선개발 (design 완료 전 시작) | JIRA, Confluence |
| 5. Chip-out + SW development | 브링업, 본격 SW 개발 | JIRA (heavy) |
| 6. Milestone testing | 성능/파워 측정, SW 검증 이슈 | JIRA + 메트릭 |
| 7. Customer mass-production | 필드 이슈, 추가 요청 | Email (heavy) |
| 8. Pre-launch reviews | 최종 요청, RCA, 출시 전 논의 | Email primary |

### 1.2 Shift-left의 의미와 어려움

차기 SoC 과제(N+1)의 **architecture 단계에서 이전 과제(N, N-1...)의 학습을 환류**하는 것이 shift-left.

원하는 형태의 질문:
- "이전 과제에서 파워 관련된 활동은 무엇이 있었는지?"
- "이전 과제에서 camera의 shot 성능 이슈가 있었는지?"
- "지난 3과제에서 memory 절감 요청이 어떻게 처리 되었는지?"
- "이 이슈는 언제 생겨서 언제 처리되었는지 + 연관 JIRA/Conf link"

**현재의 문제**:

| 측면 | 현재 |
|---|---|
| 자료 위치 | JIRA + Confluence + Email에 산재 |
| Email 자료 | 정리 누락 多, 외부 도메인(고객) 혼재 |
| Confluence 자료 | 누적량 방대, 신호 대 잡음비 낮음 |
| 연결성 | 도구 간 silo, 사람 머릿속에만 연결 존재 |
| 검색 | 도구별 분리, 키워드 기반 |
| 회상 | architect 암묵지에 의존, 누락 빈번 |

### 1.3 이번 시도의 motivation

이전에 다음과 같은 시도를 한 적 있음:
- JIRA는 MCP로 접근
- Confluence와 Email은 skill로 접근
- 각 항목을 node로 구현, edge는 keyword matching + LLM 추론으로 graph 구성

→ 결과적으로 **DB가 너무 평면적**. Query 다양성이 부족했고 차원(axis)이 없어 의미 있는 slice 질의가 어려웠음.

이번 시도는 **Ontology 기반 다차원 모델**로 평면 그래프를 승격하는 것.

---

## 2. 문제 정의

| 측면 | 현재 상태 | 목표 상태 |
|---|---|---|
| 데이터 위치 | JIRA / Confluence / Email 산재 | 동일 (원본 유지) |
| 연결성 | 단절 (silo) | 의미 기반 연결 (Ontology) |
| Graph 구조 | 평면, edge가 keyword/LLM 추론 | V-Model + Concern + Component 다차원 axis |
| 검색 | 도구별 분리, 키워드 기반 | 의도 기반 자연어 질의 + slice 라우팅 |
| 시간축 | 과제별 단절 | 과제 간 연속성 (longitudinal) |
| Shift-left 활용 | 수동 회상, 누락 빈번 | 자연어 질의로 자동 소환 |

**핵심 통찰**: 데이터를 옮기는 것이 아니라 **연결 + 차원(axis)**을 만드는 문제. 평면 그래프 → 다차원 ontology.

---

## 3. 목표와 성공 기준

### 3.1 최상위 목표

JIRA / Confluence / Email에 산재된 SoC 개발 지식을 V-Model 기반 ontology로 통합하여, architect가 차기 과제의 shift-left 검토를 자연어 질의로 수행할 수 있게 한다.

### 3.2 성공 기준 (정성 - 사용자 사용 의향)

사용자가 다음 4가지 query 유형에 대해 만족스러운 답변을 받고, **계속 사용하고 싶다고 응답**.

| Query 유형 | 대표 예시 | Slice |
|---|---|---|
| Concern-slice | "이전 과제 power 관련 활동" | Project × Concern |
| Topic intersection | "Camera shot 성능 이슈" | Component × Concern |
| Timeline-slice | "지난 3과제 memory 절감 요청 처리" | Projects × Concern × Lifecycle |
| Lifecycle trace | "JIRA-XXXX 언제 생겨서 처리?" | Single artifact × Event log |

### 3.3 부가 요구

- 모든 응답에 **원본 link 첨부** (JIRA/Conf/Email URL)
- **Lifecycle timeline** 제공
- 신뢰도 표시 (낮음/중간/높음)
- 모를 때 "찾지 못함" graceful 응답

### 3.4 PoC 단계 목표

| Layer | Phase 1 목표 |
|---|---|
| 사용자 측면 | 10명 사용자가 위 4가지 query에 만족 |
| 시스템 측면 | Fixture 기반 ground truth Q set에서 recall 85% |
| 운영 측면 | Connector 교체로 fixture → 실데이터 전환 가능 |
| 진화 측면 | Schema/vocab/prompt가 YAML+Git으로 진화 가능 |

---

## 4. 비목표 (Out of scope)

| 비목표 | 이유 |
|---|---|
| 사용자 사전 학습 필요한 UI | 자연어 질의로 충분해야 |
| 정량적 정답률 metric 최적화 | 정성 평가 우선 |
| 다중 팀 / 다중 사업부 확장 | 본인 팀 PoC |
| Self-improving agent (L3+ 자율성) | L1 Observer / L2 Suggester까지만 |
| 첨부물(PPT/Excel) 본문 분석 | Email 본문까지만 |
| Email speech act 분류 (L4+) | L1~L3 처리만 |
| 권한별 사용자 필터링 | 망 보안으로 단일 수준 |
| Production SLA | PoC 수준 안정성 |

---

## 5. 기존 자산과 이번 시도의 차별점

### 5.1 기존 자산 (재활용)

| 자산 | 상태 | Phase 1에서 |
|---|---|---|
| JIRA MCP | 구현됨 | Connector layer로 wrapping |
| Confluence skill | 구현됨 | Connector layer로 wrapping |
| Email skill | 구현됨 | Connector layer로 wrapping |
| 키워드 + LLM edge 추론 경험 | 보유 | 분류기 layer로 흡수 |

### 5.2 이전 시도와의 차이

| 측면 | 이전 시도 | 이번 시도 |
|---|---|---|
| Graph 구조 | 평면 (모든 항목 = node) | 다차원 (Project × V-Level × Concern × Component) |
| Edge 종류 | 키워드/LLM 추론 단일 종류 | Typed relations (addresses, involves, tracesTo, verifies, ...) |
| Query 패턴 | ad-hoc 검색 | 4가지 slice pattern으로 라우팅 |
| Ontology 정의 | 없음 (스키마 free) | YAML 명시적 정의 |
| 데이터 검증 | 실데이터 직접 | **Fixture-first**, 검증 후 실데이터 |
| 평가 | 없음 | Ground truth Q set + loop |
| 사용자 인터페이스 | (없거나 ad-hoc) | Streamlit multi-user |

---

# Part II. 설계 결정

## 6. 확정된 설계 결정

| 영역 | 결정 |
|---|---|
| 범위 | 본인 팀 PoC |
| Target 과제 | 2개 (과제1: SW 선개발+Rev HW / 과제2: Spec 정의) |
| 사용자 | 10명 이내 |
| 데이터 소스 | JIRA + Confluence + Email |
| Confluence 범위 | Architecture, Design 관련 페이지 (~50/과제) |
| JIRA 범위 | 전체 그룹 (algorithm, arch, HW, SW 등) |
| Email 범위 | 비실명 수신 계정 |
| Ontology base | V-Model (L0~L5) |
| 다차원 axis | V-Level × Concern × Component × Project (4축) |
| Topic 모델 | Concern과 Component 분리, 경계 모호는 multi-tag |
| Group axis | 미도입 (JIRA ID로 식별) |
| DB | Postgres + Apache AGE + pgvector (단일) |
| Email 처리 깊이 | L1~L3 (헤더 + 인용 제거 + Entity 추출) |
| Offline 처리 | 사내 LLM (임베딩, 분류, Reranking) |
| Online 처리 | Claude Code (질의 응답, multi-hop reasoning) |
| UI | Streamlit |
| Claude Code 호출 | Subprocess 방식 |
| 보안 | 사내 망 보안 (SSO는 옵션) |
| 평가 | 정성 (10명 사용 의향) + Fixture ground truth |
| 데이터 검증 방식 | **Fixture-first** (과제당 100 항목 × 2 과제) |

---

## 7. Phase 1 핵심 원칙

| 원칙 | 의미 | 시스템에 미치는 영향 |
|---|---|---|
| **P1. Goal-driven autonomy** | 각 단계의 goal과 acceptance가 명확해서 agent가 구현/검증/리뷰 가능 | Stage마다 measurable acceptance + self-review checklist |
| **P2. Fixture-first** | 실데이터 의존 없이 시작. Fixture로 검증 후 실데이터 | Stage B (Fixture & Data Model) 신설, Connector 추상화 강제 |
| **P3. End-to-end skeleton** | Phase 1에 ingestion → storage → query → UI 모두 | Phase 1에서 사용자가 만질 수 있는 형태까지 |
| **P4. Query + UI in Phase 1** | 사용자가 즉시 만져볼 수 있어야 | Streamlit UI도 Phase 1 범위 |
| **P5. Evaluation loop** | 단계별 평가 목표 명확, 완성도 향상 loop 충분 | Stage F (E2E Validation Loop) 강화, automated Q runner |

---

# Part III. 시스템 설계

## 8. Ontology 설계

### 8.1 4축 모델

```
Project axis      : SoC 과제 (과제1, 과제2)
V-Level axis      : L0~L5
Concern axis      : Power, Performance, Memory, Area, Thermal, ...
Component axis    : Camera, Display, NPU, GPU, ...
```

질의 = 큐브의 단면(slice). 사용자는 자연어로 묻고, 시스템이 slice로 변환.

**다차원 모델, 1차원 인터페이스** 원칙. 사용자는 큐브 인지 불필요.

### 8.2 V-Model Level 정의

| Level | 좌측 (정의/설계) | 우측 (검증/확인) | 주요 소스 |
|---|---|---|---|
| L0 | Customer needs | Field validation | Email, Conf |
| L1 | System requirements | System validation | Conf, JIRA |
| L2 | SoC architecture | Integration test | Conf, JIRA |
| L3 | Subsystem / IP architecture | Subsystem integration | JIRA, Conf |
| L4 | IP / Block design (μArch) | IP verification | JIRA |
| L5 | RTL / SW implementation | Unit test | JIRA, code |

### 8.3 Entity 정의

| Entity | 설명 | 주요 속성 |
|---|---|---|
| `Project` | SoC 과제 | id, name, phase, start_date, end_date |
| `Artifact` | 모든 정보 노드의 super-class | id, source_type, source_url, created_at, last_synced_at |
| `Issue` (Artifact) | JIRA ticket | jira_key, status, assignee, reporter, type |
| `Page` (Artifact) | Confluence page | conf_page_id, space, title, version |
| `EmailThread` (Artifact) | 이메일 스레드 | thread_id, subject, participants |
| `EmailMessage` (Artifact) | 개별 메시지 | message_id, from, to, cc, sent_at, in_reply_to |
| `Concern` | 횡단 관심사 | name, definition, unit |
| `Component` | IP/기능 모듈 | name, definition, parent_component |
| `Decision` | 결정 사항 | description, decided_by, decided_at |
| `Requirement` | 요구사항 | description, source_type (customer/internal) |
| `Person` | 사람 | name, email, role |
| `Metric` | PPA 수치 | type (mW/fps/area), value, unit, measured_at |
| `Event` | 상태 변화 이벤트 | entity_id, change_type, from, to, timestamp |

### 8.4 Relation 정의

| Relation | From → To | 설명 |
|---|---|---|
| `belongsToProject` | Artifact → Project | 어느 과제 소속인가 |
| `atLevel` | Artifact → V-Level | V-Model에서의 위치 |
| `addresses` | Artifact → Concern | 어떤 Concern에 관한가 (multi) |
| `involves` | Artifact → Component | 어떤 Component에 관한가 (multi) |
| `tracesTo` | Artifact → Artifact | 상위 요구사항으로의 추적 |
| `verifies` | Artifact → Artifact | 좌측 산출물 검증 |
| `derivedFrom` | Artifact → Artifact | 상위에서 도출 |
| `resolvedBy` | Issue → Decision/Artifact | 어떻게 해결됐는가 |
| `discussedIn` | Decision → EmailThread/Page | 어디서 논의되었나 |
| `mentions` | Artifact → Entity | NER 결과로 언급된 entity |
| `replyTo` | EmailMessage → EmailMessage | 이메일 reply 관계 |
| `partOf` | EmailMessage → EmailThread | 메시지 ↔ 스레드 |
| `authoredBy` | Artifact → Person | 작성자 |
| `assignedTo` | Issue → Person | 담당자 |
| `hasLifecycleEvent` | Artifact → Event | 상태 변화 추적 |
| `feedbackTo` | Artifact → Artifact | 과제 간 환류 (cross-project) |

### 8.5 Schema 표현 방식

YAML 파일로 정의하여 Git으로 버전 관리.

```yaml
# ontology/schema/v0.1/entities.yaml
entities:
  - name: Issue
    parent: Artifact
    properties:
      - {name: jira_key, type: string, required: true, unique: true}
      - {name: status, type: enum, values: [Open, InProgress, Resolved, Closed]}
      - {name: assignee, type: ref, target: Person}
    indexes:
      - {field: jira_key, type: btree}
      - {field: status, type: btree}

# ontology/schema/v0.1/relations.yaml
relations:
  - name: addresses
    from: Artifact
    to: Concern
    cardinality: many-to-many
    properties:
      - {name: confidence, type: float, range: [0,1]}
      - {name: source, type: enum, values: [rule, llm, manual]}
```

---

## 9. Architecture (시스템 구성)

### 9.1 Layered View

```
┌──────────────────────────────────────────────────────────────┐
│                   USER (10명 architect)                       │
└────────────────────────┬─────────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────────┐
│              UI Layer (Streamlit)                            │
│  - 자연어 질의 입력                                            │
│  - 답변 + source link 표시                                    │
│  - Timeline view                                             │
│  - Feedback 수집 (정성 평가용)                                  │
└────────────────────────┬─────────────────────────────────────┘
                         │ subprocess
┌────────────────────────▼─────────────────────────────────────┐
│              Query Processing (Claude Code)                   │
│  - 자연어 → slice/query 변환                                   │
│  - Hybrid retrieval (vector + graph + keyword)               │
│  - Multi-hop reasoning                                       │
│  - 답변 생성 + provenance 첨부                                  │
└──┬────────────────────┬────────────────────┬─────────────────┘
   │                    │                    │
┌──▼──────────────┐ ┌───▼──────────┐ ┌──────▼──────────────┐
│  Vector Search  │ │ Graph Query  │ │ Keyword Search       │
│  (pgvector)     │ │ (AGE Cypher) │ │ (Postgres FTS)       │
└──┬──────────────┘ └───┬──────────┘ └──────┬──────────────┘
   │                    │                    │
┌──▼────────────────────▼────────────────────▼─────────────────┐
│            Postgres + Apache AGE + pgvector                  │
│  - Ontology data (entities, relations as graph)              │
│  - Embeddings (vector)                                       │
│  - Event log (relational)                                    │
│  - Metadata + raw text cache                                 │
└──────────────────────────────────────────────────────────────┘
                         ▲
                         │
┌────────────────────────┴─────────────────────────────────────┐
│              Ingestion Pipeline (Offline)                     │
│  - Connector abstraction layer (fixture | real)              │
│  - 분류 (룰 + 사내 LLM hybrid)                                 │
│  - Entity 추출 (NER)                                          │
│  - 임베딩 생성 (사내 모델)                                       │
│  - Graph 적재                                                 │
└──┬────────────────┬────────────────┬─────────────────────────┘
   │                │                │
┌──▼─────────┐ ┌────▼──────────┐ ┌──▼────────────┐
│ Fixture    │ │ JIRA MCP /    │ │ Conf + Email  │
│ files      │ │ Real Source   │ │ skill / Real  │
└────────────┘ └───────────────┘ └───────────────┘
```

### 9.2 컴포넌트 책임

| 컴포넌트 | 책임 |
|---|---|
| **Connector** | 각 소스의 raw data 획득. **Fixture mode와 Real mode 동일 인터페이스** |
| **Classifier** | Artifact의 V-Level / Concern / Component 부여 |
| **Entity Extractor** | NER, 사람/IP/JIRA key 등 추출 |
| **Embedder** | 본문/요약을 vector로 변환 |
| **Graph Builder** | Entity와 Relation을 AGE에 적재 |
| **Event Logger** | 변경 사항을 event table에 기록 |
| **Query Planner** | 자연어 → slice/retrieval plan |
| **Retriever** | Hybrid (vector + graph + keyword) |
| **Reasoner** | 결과를 종합하여 답변 생성 (Claude Code) |
| **UI** | Streamlit, 사용자 대면 |
| **Eval Harness** | Ground truth Q set 자동 실행 + 비교 |

### 9.3 LLM 역할 분담

| 작업 | 실행 모델 | 이유 |
|---|---|---|
| 임베딩 생성 | 사내 모델 | offline batch |
| Reranking | 사내 모델 | offline batch |
| Ingestion 분류 | 룰 + 사내 LLM | batch, 속도 무관 |
| Entity 추출 (NER) | 룰 + 사내 LLM | hybrid |
| Email 인용 제거 | 룰 우선 (talon) + 사내 LLM fallback | 단순 작업 |
| 자연어 → 쿼리 변환 | **Claude Code** | reasoning 품질 중요 |
| 사용자 응답 | **Claude Code** | UX 핵심 |
| Multi-hop reasoning | **Claude Code** | 사내 LLM 약점 |

원칙: **Offline은 사내, Online은 Claude Code**.

---

## 10. 데이터 수집 (Ingestion) 설계

### 10.1 공통 흐름

```
Source → Fetch → Normalize → Classify → Extract Entities → 
Embed → Persist (Graph + Vector) → Log Event
```

### 10.2 Connector 추상화

**Fixture mode와 Real mode가 동일 interface**. 이게 Phase 1의 핵심.

```python
class Connector(ABC):
    @abstractmethod
    def fetch(self, since: datetime) -> Iterator[RawArtifact]: ...
    
    @abstractmethod
    def normalize(self, raw: RawArtifact) -> NormalizedArtifact: ...

class JiraFixtureConnector(Connector): ...
class JiraMCPConnector(Connector): ...   # 기존 자산 활용
class ConfluenceFixtureConnector(Connector): ...
class ConfluenceSkillConnector(Connector): ...
class EmailFixtureConnector(Connector): ...
class EmailSkillConnector(Connector): ...
```

→ Stage G에서 fixture → real 전환이 connector 교체만으로 가능.

### 10.3 소스별 ingestion 세부

#### JIRA Ingestion

| 단계 | 작업 |
|---|---|
| Fetch | MCP 호출 (real) / fixture file 로딩 |
| Normalize | Issue + Comments + History를 표준 schema로 |
| Classify | (a) Project: JIRA project key → Project mapping (b) V-Level: project + label + LLM (c) Concern/Component: label + LLM |
| Extract | assignee, reporter, link 관계, comment에서 JIRA key 언급 |
| Embed | title + description + comment의 의미 요약 |
| Persist | Issue node + 관계 edge (assignedTo, addresses, involves) |
| Event | status transition, assignee 변경 모두 event log에 |

#### Confluence Ingestion

| 단계 | 작업 |
|---|---|
| Fetch | skill 호출 (real) / fixture file 로딩 |
| Normalize | Page body (storage format) → cleaned text |
| Classify | (a) V-Level: parent page hierarchy + LLM (b) Concern/Component: label + 본문 LLM 분류 |
| Extract | 본문에서 JIRA key 언급, 관련 페이지 link, 사람 mention |
| Embed | 본문 chunking (500~1000 token) + 임베딩 |
| Persist | Page node + chunk node + 관계 |
| Event | page version 변경 시 새 version event |

**Whitelist 정책**: Architecture/Design space + label `decision/rca/spec/architecture` 우선. Meeting note는 제외.

#### Email Ingestion (L1~L3)

| 단계 | 작업 |
|---|---|
| Fetch (L1) | skill 호출 (real) / fixture file 로딩 |
| Thread reconstruction (L1) | In-Reply-To, References 헤더로 thread 재구성 |
| Quote removal (L2) | `talon` 라이브러리로 인용 제거, fallback으로 규칙 |
| Body normalize (L2) | 인사말, 서명, disclaimer 제거 |
| Entity extraction (L3) | 사람, JIRA key, Component/Concern, 날짜, 첨부 메타 |
| Classify (L3) | (a) Project: 참여자 + JIRA 언급 + 시기로 추정 (b) V-Level: LLM 분류 (c) Concern/Component: LLM 분류 |
| Embed | 정제된 본문 임베딩 |
| Persist | EmailThread node + EmailMessage node + replyTo 관계 + mentions 관계 |
| Event | 새 메시지 도착이 event |

### 10.4 분류 (Classification) 세부

각 Artifact마다 4가지 분류 적용 (Project, V-Level, Concern, Component).

| 분류 | 1차 신호 | 2차 보강 | Fallback |
|---|---|---|---|
| Project | JIRA project key, Conf space, Email 참여자+시기 | LLM | Unknown |
| V-Level | JIRA project, label, Conf parent page | LLM | 빈도 최다 level |
| Concern | Label/tag + vocab alias 매칭 | LLM zero-shot | Multi-tag |
| Component | Label/tag + vocab alias 매칭 | LLM zero-shot | Multi-tag |

**모든 분류는 `confidence ∈ [0,1]` 보유**. 낮으면 응답 시 "추정" 표시.

---

## 11. 저장 (Storage) 설계

### 11.1 단일 Postgres 인스턴스

| Extension | 용도 |
|---|---|
| Apache AGE | Graph (entity, relation) |
| pgvector | Embedding |
| pg_trgm | Fuzzy text search |
| 기본 Postgres | Event log, metadata, raw cache |

### 11.2 주요 테이블/그래프 구조

#### Graph (AGE)

| Node label | 의미 |
|---|---|
| Project, Artifact, Issue, Page, EmailThread, EmailMessage, Concern, Component, Person, Decision, Requirement, Metric | (entity 섹션 참조) |

| Edge label | 의미 |
|---|---|
| BELONGS_TO_PROJECT, AT_LEVEL, ADDRESSES, INVOLVES, TRACES_TO, VERIFIES, MENTIONS, REPLY_TO, AUTHORED_BY, ASSIGNED_TO, RESOLVED_BY, DISCUSSED_IN | (relation 섹션 참조) |

#### Relational tables

| Table | 용도 |
|---|---|
| `artifact_meta` | id, source_type, source_url, last_synced_at, raw_hash |
| `event_log` | entity_id, ts, change_type, before, after, source |
| `embedding` | entity_id, chunk_idx, vector (pgvector) |
| `classification` | entity_id, axis (level/concern/component), value, confidence, source |
| `sync_state` | source_type, last_cursor, last_run_at |
| `user_feedback` | user, query, response_id, thumbs, comment, ts |
| `eval_run` | run_id, q_id, expected, actual, pass, ts |

### 11.3 데이터 흐름 원칙

- 원본 본문은 **캐시 (선택적)**: 본문이 길면 metadata + URL만, 짧으면 raw text도 저장
- 모든 노드는 `source_url` 보유 → 응답에 항상 첨부 가능
- `event_log`는 append-only
- Migration script로 schema 진화

---

## 12. 질의 (Query) 처리 설계

### 12.1 처리 흐름

```
[사용자 자연어 질의]
       │
       ▼
[1. 의도 파악 + Slice 결정]  ← Claude Code
       │  (Concern? Level? Project? Component? Lifecycle?)
       ▼
[2. Hybrid Retrieval]
   ├─ Graph query (AGE Cypher): slice 조건으로 후보 노드
   ├─ Vector search (pgvector): 의미 유사 chunk
   └─ Keyword search (FTS): exact match
       │
       ▼
[3. Reranking]  ← 사내 reranker
       │
       ▼
[4. Context 조립]
       │
       ▼
[5. 답변 생성]  ← Claude Code
   - 구조화된 답변
   - source link 모두 첨부
   - Timeline 생성
   - 신뢰도 표시
       │
       ▼
[6. UI 렌더링]
```

### 12.2 Slice 패턴별 query template

#### Pattern A: Concern-slice

> "이전 과제 power 관련 활동"

```cypher
MATCH (a:Artifact)-[:BELONGS_TO_PROJECT]->(p:Project {name:'SoC-N-1'}),
      (a)-[:ADDRESSES]->(c:Concern {name:'Power'})
RETURN a, c
ORDER BY a.created_at
```

#### Pattern B: Topic intersection

> "Camera shot 성능 이슈"

```cypher
MATCH (a:Issue)-[:INVOLVES]->(:Component {name:'Camera'}),
      (a)-[:ADDRESSES]->(:Concern {name:'Performance'})
WHERE a.text CONTAINS 'shot' OR a.embedding ~ 'shot'
RETURN a
```

#### Pattern C: Timeline-slice

> "지난 3과제 memory 절감 요청 처리"

```cypher
MATCH (req:Requirement)-[:ADDRESSES]->(:Concern {name:'Memory'}),
      (req)-[:BELONGS_TO_PROJECT]->(p:Project)
WHERE p.name IN ['SoC-N-3', 'SoC-N-2', 'SoC-N-1']
OPTIONAL MATCH (req)-[:RESOLVED_BY]->(d:Decision)
RETURN req, d, p
ORDER BY p.start_date
```

#### Pattern D: Lifecycle trace

```sql
SELECT * FROM event_log
WHERE entity_id = 'jira:JIRA-1234'
ORDER BY ts ASC
```

### 12.3 답변 형식 (표준 JSON)

```json
{
  "summary": "...",
  "items": [
    {
      "title": "...",
      "summary": "...",
      "sources": [{"type": "jira", "key": "...", "url": "..."}],
      "level": "L2",
      "concern": ["Power"],
      "component": ["Camera"]
    }
  ],
  "timeline": [...],
  "confidence": "medium",
  "reasoning_log": "..."
}
```

### 12.4 답변 품질 신호

| 신호 | 표시 |
|---|---|
| 후보 노드 수 0 | "해당 자료를 찾지 못함" |
| 후보 노드 수 적음 (≤2) | "제한적 자료 기반" |
| 분류 confidence 낮음 | "추정 분류로 검색" |
| Source 직접 quote 없음 | "요약 기반" |
| Cross-project 비교 | "과제별 데이터 양 다름" 주의 |

---

## 13. UI 설계 (Streamlit)

### 13.1 화면 구성

| 영역 | 내용 |
|---|---|
| Sidebar | 사용자명, 사용 가이드 link, feedback 버튼 |
| Main: Chat area | 질의 입력 + 답변 표시 |
| 답변 카드 | 요약 + items + source links |
| Timeline panel | event_log 기반 |
| Filter panel (옵션) | Project / Level / Concern / Component 수동 필터 |
| Feedback widget | thumbs up/down + 코멘트 |
| Debug toggle | Reasoning log 표시 (개발/디버깅용) |

### 13.2 사용자 흐름

1. 사용자 질의 입력
2. "검색 중..." 표시 (Claude Code subprocess 실행)
3. 답변 카드 렌더링
4. Timeline 펼치기 가능
5. 각 link 클릭 → 새 탭에서 원본
6. Feedback 버튼 → 정성 평가 데이터 수집
7. Follow-up 질의 가능

### 13.3 Multi-user 처리

- Streamlit session_state로 사용자별 대화 격리
- DB의 `user_feedback`에 user 식별자 기록
- 동시 subprocess 호출은 process pool로 직렬화

### 13.4 보안

- 사내 망 한정 deploy
- 사용자 식별은 환경 변수 또는 사내 SSO 토큰 (옵션)
- Source link는 JIRA/Conf 자체 권한으로 보호

---

## 14. Claude Code 통합

### 14.1 호출 방식: Subprocess

```
Streamlit (Python)
  └─ subprocess.run(['claude-code', '--prompt', ..., '--input-json', ...])
       │
       └─ Claude Code
            ├─ Tool: graph_query, vector_search, keyword_search, event_log, internal_llm_rerank, get_artifact
            └─ stdout: 구조화된 JSON 응답
       ▲
       │
  ◀────┘
```

### 14.2 입력/출력 schema

**입력**:
```json
{
  "user_query": "이전 과제에서 power 관련 활동은?",
  "user_id": "architect_01",
  "session_id": "...",
  "context": {
    "current_project": "SoC-N",
    "conversation_history": [...]
  }
}
```

**출력**: 12.3 답변 형식 참조.

### 14.3 Claude Code Tool 정의

| Tool | 용도 |
|---|---|
| `graph_query(cypher)` | AGE Cypher 실행 |
| `vector_search(query, top_k)` | pgvector 의미 검색 |
| `keyword_search(query)` | FTS |
| `event_log(entity_id)` | Lifecycle 조회 |
| `internal_llm_rerank(candidates, query)` | 사내 LLM reranking |
| `get_artifact(id)` | 단일 artifact 전체 정보 |

### 14.4 Claude Code 수행 단계

1. 자연어 query → slice 의도 파악
2. AGE Cypher 또는 SQL 쿼리 생성 및 실행
3. Vector search 호출
4. 결과 reranking 요청
5. Multi-hop이 필요하면 추가 query
6. 답변 조립 (위 출력 형식)
7. Reasoning log 보존

---

## 15. 정성 평가 설계

### 15.1 평가 데이터 수집

| 데이터 | 수집 방식 |
|---|---|
| 모든 질의 로그 | UI에서 자동 |
| 답변 thumbs | 답변 직후 widget |
| 코멘트 | thumbs와 함께 옵션 |
| 사용 빈도 | 사용자별 일/주 단위 |
| 재사용률 | 같은 사용자의 후속 질의 패턴 |
| "찾고자 했던 답이었나" 자기 평가 | 주간 짧은 설문 |

### 15.2 평가 기준

| 차원 | 기준 |
|---|---|
| 유용성 | "이걸 안 썼으면 얼마나 걸렸을지" 자기 추정 |
| 신뢰감 | source link 확인 후 만족도 |
| 속도 인지 | 응답까지 체감 시간 |
| 재방문 의향 | "내일 또 쓰겠는가" |
| 권유 의향 | "동료에게 권하겠는가" |

### 15.3 사용자 사전 자료 (차주 수집)

각 사용자에게 5개 질문씩 수집 (총 50개). 양식:

```
[질문 N]
질문 원문: 
배경 (1-2줄): 
실제 검색 방식 (JIRA/Conf/Email/사람/못 찾음): 
소요 시간 (분): 
원하는 답의 형태 (단답/리스트/링크 모음/비교 표/모름):
기대하는 항목:
```

(예시는 v1.0 문서 또는 별도 양식 참조)

---

# Part IV. 실행 계획

## 16. Phase 1 Stage 구조

### 16.1 8-Stage 개요

| Stage | 이름 | Goal |
|---|---|---|
| **A** | Foundation | 기반 인프라 (DB, Schema, Vocab, Agent 도구) |
| **B** | Fixture & Data Model | Fixture 생성 + Ground truth 정의 |
| **C** | Ingestion (Fixture) | Fixture → 그래프 적재 |
| **D** | Retrieval & Query | Hybrid retrieval + Claude Code |
| **E** | UI | Streamlit |
| **F** | E2E Validation Loop | Ground truth Q set 검증 + 개선 loop |
| **G** | Real Data Switch | Connector 교체로 실데이터 |
| **H** | User Eval & Iteration | 10명 정성 평가 + 개선 |

### 16.2 의존성 그래프

```
A. Foundation
    │
    ▼
B. Fixture & Data Model ◀──┐
    │                      │  (Stage F에서 fixture 보강 시 회귀)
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

## 17. Stage 상세 (A~H)

각 Stage는 다음 구조로 정의:
- **Goal**
- **Subgoals**
- **Acceptance Criteria** (measurable)
- **Agent self-review checklist**

---

### Stage A. Foundation

**Goal**: PoC 모든 단계의 기반인 schema, vocab, DB, agent 도구가 준비된다.

**Subgoals**:
- A1. DB 환경 (Postgres + AGE + pgvector) 동작
- A2. Ontology schema YAML v0.1 정의 (entities, relations)
- A3. Initial vocabulary YAML (Concern + Component)
- A4. Schema → DB 적용 스크립트 (idempotent)
- A5. Schema validator (YAML 무결성 + 참조 정합성)
- A6. 사내 LLM endpoint 연결 + Claude Code 연결 검증
- A7. Agent goal/acceptance YAML 형식 정의
- A8. Automated test harness 기반 (Q runner skeleton)
- A9. 프로젝트 폴더 구조 (`ingestion/`, `ontology/`, `query/`, `ui/`, `tools/`, `fixtures/`, `eval/`)

**Acceptance Criteria**:
| 항목 | 검증 방법 |
|---|---|
| `make db-init` 실행 시 빈 그래프 생성 | psql에서 AGE label 조회 |
| `make schema-apply v=0.1` 동작 | 노드 label, edge label이 schema와 일치 |
| `validate.py` 실행 시 schema 통과 | 참조 무결성 위반 0 |
| 사내 LLM에 embed 요청 시 벡터 반환 | sample text → N-dim 벡터 |
| Claude Code prompt 한 번 호출 | "hello" 응답 |
| Goal/Acceptance YAML 파일 존재 | `eval/stages/A.yaml` 등 |

**Agent self-review checklist**:
- Schema 변경 시 migration script 작성됐는가?
- DB reset 후 한 명령으로 복원 가능한가?
- vocab YAML이 사람이 읽고 수정 가능한가?
- 다음 Stage의 입력 (schema, vocab)이 명확히 준비됐는가?

---

### Stage B. Fixture & Data Model

**Goal**: 실데이터 없이 ontology의 적절성을 검증할 수 있는 fixture가 완성된다.

**이 Stage가 Phase 1의 가장 중요한 stage**. Ontology와 query template의 적절성이 여기서 결정됨.

**Subgoals**:
- B1. Fixture 생성 spec 작성 (어떤 항목을 어떤 비율로)
- B2. JIRA fixture (과제당 100 ticket = 총 200개)
- B3. Confluence fixture (과제당 50 page = 총 100개)
- B4. Email fixture (과제당 50 thread = 총 100개)
- B5. Fixture 간 cross-reference (JIRA key 언급, link 등 자연스러운 연결)
- B6. Ground truth annotation (각 fixture의 정답 분류 + 정답 query 결과)
- B7. Fixture loader (DB에 적재)
- B8. Fixture validation (예상 query가 정답 결과 내는지 unit test)
- B9. Ground truth Q set 작성 (20~30 Q, 4가지 slice 모두 cover)

**Fixture 분포 spec**:

| 차원 | 분포 |
|---|---|
| Project | 과제1 50%, 과제2 50% |
| V-Level | L0:10%, L1:15%, L2:25%, L3:20%, L4:20%, L5:10% |
| Concern | Power, Performance, Memory에 가중치 (40%), 나머지 5종에 분산 |
| Component | Camera, Display, NPU, Memory subsystem이 다수 |
| Lifecycle | Open 30%, In-Progress 30%, Resolved 30%, Closed 10% |

**Fixture 다양성 의도적 포함**:

| 종류 | 목적 |
|---|---|
| 명확한 분류 case | 룰 분류기 통과 |
| 모호한 분류 case | LLM 분류 필요 |
| Multi-tag case | "Memory"가 Concern+Component |
| Cross-project 연결 | 과제2가 과제1을 참조 |
| Cross-source 연결 | Email→JIRA→Conf 흐름 |
| Long lifecycle | event 10개 이상 ticket |
| Customer email | 외부 도메인 + 요청 발화 |
| 인용 누적 thread | 5단계 reply 이상 |
| Failure 의도 case | 모호해서 분류 실패 예상 (graceful 응답 검증용) |

**Ground truth Q set 예시**:

| Q ID | 질문 | Slice | 정답 |
|---|---|---|---|
| Q1 | "과제1에서 power 관련 활동" | Concern-slice | 7개 항목 (사전 정의) |
| Q2 | "Camera shot 성능 이슈" | Intersection | 4개 issue |
| Q3 | "지난 과제에서 memory 절감 요청 처리" | Timeline | 3개 요청 + 처리 흐름 |
| Q4 | "JIRA-FIX-001 lifecycle" | Lifecycle | 7개 event |
| Q5 | (실패 의도) "Bluetooth 관련" | Unknown | "찾지 못함" |
| ... | (총 20~30 Q) | | |

**Acceptance Criteria**:
| 항목 | 검증 방법 |
|---|---|
| 200 JIRA + 100 Conf + 100 Email fixture 존재 | 파일 count |
| 모든 fixture에 ground truth 라벨 | YAML/JSON으로 분리 |
| Fixture loader 실행 → DB 적재 완료 | 그래프 노드 수 일치 |
| 20+ Q set의 정답이 사전 정의됨 | `fixtures/queries.yaml` |
| Cross-reference 무결성 (orphan 없음) | validator 통과 |
| 4가지 slice pattern 모두 cover | Q ID별 slice tag 확인 |

**Agent self-review checklist**:
- 모든 V-Level이 fixture에 존재하는가?
- 모든 Concern/Component가 최소 5개 이상 fixture에서 사용되는가?
- 평가용 Q 셋이 4가지 slice pattern을 모두 cover하는가?
- 실패 case (graceful 응답)가 포함되어 있는가?
- Fixture가 실제 SoC 도메인의 자연스러운 표현인가? (architect가 읽어도 위화감 없음)

---

### Stage C. Ingestion (Fixture Mode)

**Goal**: Fixture를 ingest해서 ontology 그래프가 완성된다.

**Subgoals**:
- C1. Connector 추상화 (Source → Artifact 변환 interface)
- C2. JIRA fixture connector
- C3. Confluence fixture connector
- C4. Email fixture connector
- C5. 분류기 (룰 + 사내 LLM hybrid)
- C6. Entity extractor (NER)
- C7. Embedder
- C8. Graph builder
- C9. Event logger
- C10. End-to-end ingestion pipeline orchestrator

**기존 자산 흡수 전략**:

| 기존 자산 | Phase 1에서 |
|---|---|
| JIRA MCP | Connector layer 인터페이스 정의, Stage G에서 연결 |
| Confluence skill | 동일 |
| Email skill | 동일 |
| 키워드 + LLM edge 추론 | 분류기 layer로 흡수, V-Level/Concern/Component axis 명시적 분리 |

**Acceptance Criteria**:
| 항목 | 검증 방법 |
|---|---|
| Fixture 200+100+100 모두 ingest 완료 | 그래프 노드 수 = fixture 수 |
| 분류 정확도 ≥ 80% (ground truth 대비) | classification table vs label YAML |
| 모든 노드에 source_url, created_at | NOT NULL 검사 |
| Cross-reference edge 자동 생성 | JIRA key mention → MENTIONS edge |
| Event log 누락 없음 | 모든 status transition fixture가 event에 |
| 재실행 시 idempotent | 두 번 ingest해도 노드 중복 없음 |

**Agent self-review checklist**:
- 분류 실패 case가 unknown으로 graceful 처리되는가?
- LLM 호출이 batch로 묶여 효율적인가?
- 임베딩이 한 번만 생성되고 재사용되는가?
- Connector interface가 fixture/real 양쪽에서 동일하게 동작하는가?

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

**Acceptance Criteria**:
| 항목 | 검증 방법 |
|---|---|
| Q1~Q4 (각 pattern 하나씩) 정답 반환 | 정답 set 대비 70%+ recall |
| 모든 응답에 source URL 포함 | JSON 검증 |
| 응답 5초 이내 (fixture 규모) | timing test |
| 실패 case Q5 graceful "찾지 못함" | 응답 text 검사 |
| Reasoning log에 tool 호출 trace 보존 | log 파일 검증 |

**Agent self-review checklist**:
- 4가지 slice pattern 모두 prompt에 명시되어 있는가?
- Multi-hop이 필요한 Q3가 추가 tool 호출로 풀리는가?
- 답변 JSON이 schema에 맞는가?
- Reasoning log가 사람이 읽고 디버깅 가능한가?

---

### Stage E. UI (Streamlit)

**Goal**: 사용자가 자연어로 묻고 구조화된 답변 + source link + timeline을 볼 수 있다.

**Subgoals**:
- E1. Chat UI (질의 입력 + 답변 영역)
- E2. Subprocess wrapper for Claude Code
- E3. 답변 카드 컴포넌트
- E4. Source deep link 렌더링
- E5. Timeline panel (펼침/접힘)
- E6. Feedback widget (thumbs + 코멘트)
- E7. Session 격리 (multi-user)
- E8. 사용자 식별 (env / 사내 ID)
- E9. 에러 처리 (Claude Code timeout, DB 장애)
- E10. 사용 가이드 페이지 (간단)
- E11. Reasoning log toggle (디버깅용)

**Acceptance Criteria**:
| 항목 | 검증 방법 |
|---|---|
| 질의 → 답변 round trip 동작 | manual test |
| 두 사용자 동시 세션 가능 | 두 브라우저 동시 사용 |
| Source link 클릭 시 새 탭 | manual |
| Feedback 저장 확인 | DB user_feedback row |
| Subprocess timeout 시 graceful 메시지 | 30초 응답 없을 시 안내 |
| Reasoning log "보기" 옵션 | 토글로 보임 |

**Agent self-review checklist**:
- 첫 답변이 30초 이내에 나오는가?
- 답변 형식이 가독성 있는가? (architect가 한눈에 파악)
- 에러 시 사용자가 다음 행동을 알 수 있는가?

---

### Stage F. E2E Validation Loop (핵심 평가 단계)

**Goal**: Fixture 기반 ground truth Q set에 대해 시스템이 일관되게 답변하는지 검증하고, 실패 case를 fix하는 loop를 돈다.

**이 Stage가 자율 개선 loop의 핵심**.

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
- F3. 실패 분류기 (어느 layer에서 실패인지 자동 진단)
- F4. Diff report 생성 (변경 전후 metric 비교)
- F5. Regression detection (이전에 통과한 Q가 다시 실패하면 알림)
- F6. Loop iteration 1 → fix → 재평가
- F7. Loop iteration 2 → fix → 재평가
- F8. Loop iteration 3+ → ...
- F9. Acceptance criteria 도달

**Acceptance Criteria**:
| 항목 | 임계값 |
|---|---|
| Ground truth 20+ Q recall | ≥ 85% |
| Source link 정확도 | ≥ 95% |
| 실패 case graceful 응답 | 100% |
| 응답 형식 schema 준수 | 100% |
| Reasoning log 가독성 | 사용자가 읽고 이해 가능 |
| Regression 0 | 이전 통과 Q가 모두 통과 |

**Agent self-review checklist** (loop마다):
- 어느 layer에서 실패가 가장 많은가?
- 같은 fix가 다른 case도 개선했는가?
- 새로 발견된 edge case가 fixture에 추가됐는가?
- 임계값 도달이 진정한 개선인지, overfit인지?

---

### Stage G. Real Data Switch

**Goal**: Fixture → 실데이터 전환이 connector 교체만으로 가능하다.

**Subgoals**:
- G1. Connector 추상화 검증 (Stage C에서 미리 설계됨)
- G2. JIRA MCP 실 연결
- G3. Confluence skill 실 연결
- G4. Email skill 실 연결 (비실명 계정)
- G5. 권한/인증 설정
- G6. 실데이터 sample 50개로 dry run
- G7. 분류 정확도 측정 (실데이터 sample 사람 검토)
- G8. 전체 실데이터 ingest
- G9. 증분 동기화 활성화 (webhook 또는 polling)

**Acceptance Criteria**:
| 항목 | 검증 |
|---|---|
| Connector 교체로 fixture → real 전환 | diff 검토 (코드 변경 최소) |
| 실데이터 sample 50개 dry run 성공 | 노드/edge 생성 확인 |
| 분류 정확도 ≥ 70% (실데이터 sample) | 수동 sample check |
| 전체 ingest 완료 | 노드 수 확인 |
| 증분 동기화 동작 | 새 ticket 자동 반영 |

**Agent self-review checklist**:
- Fixture와 실데이터의 차이(노이즈, 변형)에서 분류기가 약한 곳은?
- 추가 vocab은 무엇이 필요한가?
- 실데이터에서 발견된 edge case가 fixture에 반영됐는가?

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

**Acceptance Criteria** (정성):
| 항목 | 목표 |
|---|---|
| 10명 중 7명 이상 "계속 쓰겠다" | survey |
| 일주일 사용 빈도 | 사용자당 평균 5회 이상 |
| 답변 thumbs-up 비율 | 70%+ |
| 사용자 인터뷰 주요 issue | 다음 단계 input으로 정리 |

**Agent self-review checklist**:
- 사용자 피드백이 시스템 개선으로 이어졌는가?
- 정성 평가가 정량 metric과 일치하는가?
- 발견된 한계가 다음 phase의 input으로 정리되어 있는가?

---

## 18. Agent 자율 실행 Loop

Phase 1 원칙 P1 (Goal-driven autonomy)과 P5 (Evaluation loop)를 충실히 수행하기 위한 메커니즘.

### 18.1 Agent의 자율성 정의

| Layer | 자율성 |
|---|---|
| Goal 정의 | 사람이 (이 문서로) |
| Stage 진행 | Agent 자율 |
| Acceptance 판정 | Agent 자동 검증 |
| 실패 시 fix | Agent 자율 |
| Schema/vocab 변경 | Agent 제안, 사람 승인 (L2) |
| 다음 Stage 진행 결정 | 모든 acceptance 통과 시 자동 |

### 18.2 Agent 작업 단위 (Iteration)

각 iteration은 다음을 수행:

```
[1. 현재 Stage의 goal/acceptance 읽기]
       │
       ▼
[2. 부족한 항목 식별]
       │
       ▼
[3. 구현 (code, config, fixture 등)]
       │
       ▼
[4. 자동 검증 실행]
   - Unit test
   - Acceptance criteria check
   - Self-review checklist
       │
       ▼
[5. 결과 보고서 작성]
       │
       ▼
[6. 통과 → 다음 항목 / 실패 → 분석 + 재시도]
```

### 18.3 Goal/Acceptance YAML 형식

Agent가 stage 완료 여부를 자동 판정할 수 있는 machine-readable 형식.

```yaml
# eval/stages/B.yaml
stage: B
name: "Fixture & Data Model"
goal: "실데이터 없이 ontology의 적절성을 검증할 수 있는 fixture가 완성된다"

subgoals:
  - id: B1
    name: "Fixture 생성 spec 작성"
    artifacts: ["fixtures/spec.md"]
  - id: B2
    name: "JIRA fixture"
    artifacts: ["fixtures/jira/*.yaml"]
    count: 200
  # ...

acceptance:
  - id: ACC-B-01
    description: "200 JIRA fixture 존재"
    check: "ls fixtures/jira/*.yaml | wc -l"
    expected: 200
  - id: ACC-B-02
    description: "Ground truth Q set 20개 이상"
    check: "yq '.queries | length' fixtures/queries.yaml"
    expected: ">= 20"
  - id: ACC-B-03
    description: "4가지 slice pattern 모두 cover"
    check: "python eval/check_slice_coverage.py"
    expected: "all 4 patterns present"
  # ...

self_review:
  - "모든 V-Level이 fixture에 존재하는가?"
  - "모든 Concern/Component가 최소 5개 fixture에서 사용?"
  - "실패 case 포함?"
```

### 18.4 Stage 간 전이 조건

Stage N에서 N+1로 가는 조건:
1. 모든 acceptance criteria PASS
2. Self-review checklist 모두 통과 (agent가 답변)
3. 이전 Stage의 회귀 없음 (regression test)
4. (선택) 사람의 final review approval

### 18.5 회귀(Regression) 방지

- Stage F에서 통과한 Q는 이후 Stage에서도 통과해야 함
- 매 iteration마다 regression test 자동 실행
- 회귀 발견 시 해당 iteration의 변경 사항 rollback 후 분석

### 18.6 Loop 종료 조건

| 조건 | 의미 |
|---|---|
| 모든 acceptance 통과 | 정상 종료 |
| N회 (예: 5회) iteration 후에도 개선 없음 | 사람 개입 trigger |
| 동일 실패 case 반복 | Fix가 효과 없음, 다른 접근 필요 |
| 회귀 발견 후 회복 실패 | 사람 개입 |

### 18.7 Reasoning Log 표준

Agent의 모든 결정이 추적 가능해야 함:

```yaml
# logs/iteration_<n>.yaml
iteration: 42
stage: F
timestamp: 2024-XX-XX
goal: "Q3 (Timeline-slice) recall 향상"
hypothesis: "Cypher의 ORDER BY가 누락되어 결과가 단편적"
change:
  file: query/templates/timeline.cypher
  diff: "..."
test_before:
  q3_recall: 0.6
test_after:
  q3_recall: 0.85
regression: none
self_review: "통과. 다음 iteration으로."
```

### 18.8 Agent 개입 한계 (Safety)

| 영역 | Agent 자율 | 사람 승인 필요 |
|---|---|---|
| Code 작성/수정 | ✓ | |
| Fixture 추가 | ✓ | |
| Vocab 추가 | ✓ | |
| Schema 변경 | 제안 | 승인 |
| Prompt 변경 | ✓ | (큰 변경은 승인) |
| Acceptance criteria 변경 | 제안 | 승인 |
| Real data 접근 | | 승인 |
| Production deploy | | 승인 |

---

## 19. Open Issues / 구현 단계에서 결정할 항목

| # | 항목 | 결정 시점 |
|---|---|---|
| O1 | Schema versioning 도구 (Alembic vs sqlx vs custom) | Stage A |
| O2 | 임베딩 모델 선택 (사내 모델 중) | Stage A |
| O3 | Fixture format (YAML / JSON / SQL dump) | Stage B |
| O4 | Chunking 전략 (token 크기, overlap) | Stage C |
| O5 | Email 첨부 메타 처리 깊이 | Stage C |
| O6 | Multi-language (한/영 혼재) 처리 | Stage C |
| O7 | Cross-project `feedbackTo` 자동 추출 여부 | Stage F 이후 |
| O8 | Confidence threshold | Stage D |
| O9 | Streamlit session 동시성 (process pool 크기) | Stage E |
| O10 | Reasoning log 보존 기간 | Stage E |
| O11 | Acceptance 임계값 조정 (실데이터 후) | Stage G |
| O12 | 사용자 vocab 반영 시점 | Stage H |

---

# Part V. 부록

## 20. Initial Vocabulary

### 20.1 Concerns (PoC 시작 set, 8개)

| Name | Aliases (한/영) | Units |
|---|---|---|
| Power | 전력, 파워, 소비전력, consumption | mW, mA, W |
| Performance | 성능, perf, throughput | fps, MHz, MOPS |
| Memory | 메모리, 메모리 사용량, footprint | MB, GB, KB |
| Area | 면적, die size | mm², gate count |
| Thermal | 발열, 온도 | °C, junction temp |
| Latency | 지연, 응답시간 | ms, μs, ns |
| Bandwidth | BW, 대역폭 | GB/s |
| Reliability | 신뢰성 | FIT |

### 20.2 Components (PoC 시작 set, Stage B에서 보강)

- **Multimedia**: Camera, ISP, Display, Codec (Video/Image), GPU
- **AI/Compute**: NPU, DSP, CPU cluster
- **Memory**: MemorySubsystem, DRAM controller, Cache
- **Interconnect**: NoC, AXI bus
- **Power**: PMIC, PMU, Power domain
- **Sensor**: Touch, Sensor hub

### 20.3 V-Level 분류 룰 (초기)

| Source | 신호 → Level |
|---|---|
| JIRA `Architecture` project | L2 |
| JIRA `IP design` project | L4 |
| JIRA `SW` project | L4-L5 |
| JIRA label `level/L1` 등 명시 | 직접 |
| Confluence parent page `System Requirements` 하위 | L1 |
| Confluence parent page `Architecture` 하위 | L2 |
| Email subject에 customer 도메인 | L0 |
| Default | LLM 분류 결과 |

---

## 21. 핵심 설계 원칙 (재확인)

1. **다차원 모델, 1차원 인터페이스** — 사용자는 자연어, 시스템은 큐브
2. **단면(slice) 사고법** — 한 질의는 한 단면
3. **Fixture-first** — 실데이터 의존 없이 검증
4. **Offline은 사내, Online은 Claude Code** — LLM 비용/품질 분리
5. **Source 보존 우선** — 모든 응답에 원본 link
6. **Schema as YAML + Git** — 진화 가능
7. **Goal-driven autonomy** — Agent 자율, acceptance로 판정
8. **Evaluation loop** — 완성도는 loop로 올림
9. **Connector 추상화** — Fixture ↔ Real 전환 가능
10. **확장은 점진적** — PoC → Beta → Production 진화 경로 보존
11. **정성 평가 친화** — 사용 의향이 정답률보다 중요
12. **실패에 graceful** — 모를 때 모른다고 답

---

## 22. v1.0 대비 변경 요약

| 변경 | 이유 |
|---|---|
| **Part I (Context) 추가** | 배경, 문제, motivation 명시 |
| **Phase 1 핵심 원칙 5개 정의** | Agent 자율 실행 기반 |
| **Stage 수 11 → 8** | 합칠 수 있는 것 합침 |
| **Stage B (Fixture) 신설** | Fixture-first 원칙 (P2) |
| **Stage F (Validation Loop) 강화** | Evaluation loop 원칙 (P5) |
| **Stage G (Real Data Switch) 신설** | Fixture → Real 흐름 명시 |
| **Connector 추상화 강조** | 기존 자산 재활용 + 전환 용이 |
| **Agent self-review checklist** | Stage마다 추가 |
| **Goal/Acceptance YAML 형식** | Machine-readable, 자동 판정 |
| **Agent 자율 실행 Loop 섹션 신설** | Loop 메커니즘 구체화 |
| **Safety / 사람 승인 한계** | Agent 자율성의 boundary |

---

*PoC 설계 문서 v2.0 완료. Agent 자율 실행 기반 Phase 1 구현 시작 준비.*

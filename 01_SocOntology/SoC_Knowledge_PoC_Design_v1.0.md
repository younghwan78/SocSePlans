# SoC Knowledge System — PoC 설계 문서 v1.0

> Brainstorming 단계 종료. 이 문서는 PoC 구현의 single source of truth.
> Agent 기반 구현을 전제로, 단계별로 세분화하여 작성됨.

---

## 목차

1. [PoC 목표와 성공 기준](#1-poc-목표와-성공-기준)
2. [확정된 설계 결정](#2-확정된-설계-결정)
3. [Ontology 설계](#3-ontology-설계)
4. [Architecture (시스템 구성)](#4-architecture-시스템-구성)
5. [데이터 수집 (Ingestion) 설계](#5-데이터-수집-ingestion-설계)
6. [저장 (Storage) 설계](#6-저장-storage-설계)
7. [질의 (Query) 처리 설계](#7-질의-query-처리-설계)
8. [UI 설계 (Streamlit)](#8-ui-설계-streamlit)
9. [Claude Code 통합](#9-claude-code-통합)
10. [정성 평가 설계](#10-정성-평가-설계)
11. [구현 단계 세분화](#11-구현-단계-세분화)
12. [Open Issues / 구현 단계에서 결정할 항목](#12-open-issues--구현-단계에서-결정할-항목)
13. [부록: Initial Vocabulary](#13-부록-initial-vocabulary)

---

## 1. PoC 목표와 성공 기준

### 1.1 목표

JIRA / Confluence / Email에 산재된 SoC 개발 지식을 V-Model 기반 ontology로 통합하여, architect가 차기 과제의 shift-left 검토를 자연어 질의로 수행할 수 있게 한다.

### 1.2 성공 기준 (정성)

사용자가 다음 3가지 query 유형에 대해 만족스러운 답변을 받고, **계속 사용하고 싶다고 응답**.

| Query 유형 | 예시 |
|---|---|
| Concern-slice | "이전 과제 power 관련 활동" |
| Topic intersection | "Camera shot 성능 이슈" |
| Timeline-slice | "지난 3과제 memory 절감 요청 처리" |

**+ 부가**: 모든 응답에 원본 link 첨부, lifecycle timeline 제공.

### 1.3 비목표 (Out of scope)

- 사용자 사전 학습 필요한 UI
- 정량적 정답률 측정
- 다중 팀 / 다중 사업부 확장
- Self-improving agent (L3 이상 자율성)
- 첨부물(PPT/Excel) 본문 분석
- Email speech act 분류 (L4 이상)

---

## 2. 확정된 설계 결정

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
| 평가 | 정성 (10명 사용 의향) |

---

## 3. Ontology 설계

### 3.1 4축 모델

```
Project axis      : SoC 과제 (과제1, 과제2)
V-Level axis      : L0~L5
Concern axis      : Power, Performance, Memory, Area, Thermal, ...
Component axis    : Camera, Display, NPU, GPU, ...
```

질의 = 큐브의 단면(slice). 사용자는 자연어로 묻고, 시스템이 slice로 변환.

### 3.2 V-Model Level 정의

| Level | 좌측 (정의/설계) | 우측 (검증/확인) | 주요 소스 |
|---|---|---|---|
| L0 | Customer needs | Field validation | Email, Conf |
| L1 | System requirements | System validation | Conf, JIRA |
| L2 | SoC architecture | Integration test | Conf, JIRA |
| L3 | Subsystem / IP architecture | Subsystem integration | JIRA, Conf |
| L4 | IP / Block design (μArch) | IP verification | JIRA |
| L5 | RTL / SW implementation | Unit test | JIRA, code |

### 3.3 Entity 정의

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

### 3.4 Relation 정의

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

### 3.5 Schema 표현 방식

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

### 3.6 Initial Vocabulary

별도 YAML로 분리, 사용자 자료 수집 후 확장.

```yaml
# ontology/vocab/concerns.yaml
concerns:
  - {name: Power, units: [mW, mA, W], aliases: [전력, 파워, 소비전력]}
  - {name: Performance, units: [fps, MHz, latency], aliases: [성능, perf]}
  - {name: Memory, units: [MB, GB, KB], aliases: [메모리, 메모리 사용량]}
  - {name: Area, units: [mm2, gate count], aliases: [면적]}
  - {name: Thermal, units: [degC], aliases: [발열, 온도]}
  - {name: Latency, units: [ms, us, ns], aliases: [지연]}
  - {name: Bandwidth, units: [GB/s], aliases: [BW, 대역폭]}
  - {name: Reliability, units: [FIT], aliases: [신뢰성]}

# ontology/vocab/components.yaml
components:
  - {name: Camera, parent: null, aliases: [카메라, cam]}
  - {name: ISP, parent: Camera, aliases: [Image Signal Processor]}
  - {name: Display, parent: null, aliases: [디스플레이]}
  - {name: NPU, parent: null, aliases: [Neural Processing Unit]}
  - {name: GPU, parent: null, aliases: []}
  - {name: MemorySubsystem, parent: null, aliases: [DRAM controller, 메모리]}
  # ...
```

---

## 4. Architecture (시스템 구성)

### 4.1 Layered View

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
│  - JIRA / Confluence / Email connectors                      │
│  - 분류 (룰 + 사내 LLM hybrid)                                 │
│  - Entity 추출 (NER)                                          │
│  - 임베딩 생성 (사내 모델)                                       │
│  - Graph 적재                                                 │
└──┬──────────────┬──────────────┬───────────────────────────┘
   │              │              │
┌──▼─────────┐ ┌──▼──────────┐ ┌▼──────────────┐
│ JIRA API   │ │ Conf API    │ │ Email (IMAP)  │
└────────────┘ └─────────────┘ └───────────────┘
```

### 4.2 컴포넌트 책임

| 컴포넌트 | 책임 |
|---|---|
| **Connector** | 각 소스의 API 호출, raw data 수집, 증분 동기화 |
| **Classifier** | Artifact의 V-Level / Concern / Component 부여 |
| **Entity Extractor** | NER, 사람/IP/JIRA key 등 추출 |
| **Embedder** | 본문/요약을 vector로 변환 |
| **Graph Builder** | Entity와 Relation을 AGE에 적재 |
| **Event Logger** | 변경 사항을 event table에 기록 |
| **Query Planner** | 자연어 → slice/retrieval plan |
| **Retriever** | Hybrid (vector + graph + keyword) |
| **Reasoner** | 결과를 종합하여 답변 생성 (Claude Code) |
| **UI** | Streamlit, 사용자 대면 |

### 4.3 LLM 역할 분담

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

## 5. 데이터 수집 (Ingestion) 설계

### 5.1 공통 흐름

```
Source → Fetch → Normalize → Classify → Extract Entities → 
Embed → Persist (Graph + Vector) → Log Event
```

### 5.2 JIRA Ingestion

| 단계 | 작업 |
|---|---|
| Fetch | REST API, JQL로 target project filter |
| Normalize | Issue + Comments + History를 표준 schema로 |
| Classify | (a) Project: JIRA project key → Project mapping (b) V-Level: project + label + LLM (c) Concern/Component: label + LLM |
| Extract | assignee, reporter, link 관계, comment에서 JIRA key 언급 |
| Embed | title + description + comment의 의미 요약 |
| Persist | Issue node + 관계 edge (assignedTo, addresses, involves) |
| Event | status transition, assignee 변경 모두 event log에 |

**증분 동기화**: webhook 가능하면 webhook, 아니면 `updated > last_sync` polling (15분 주기).

### 5.3 Confluence Ingestion

| 단계 | 작업 |
|---|---|
| Fetch | REST API, target space + label filter |
| Normalize | Page body (storage format) → cleaned text |
| Classify | (a) V-Level: parent page hierarchy + LLM (b) Concern/Component: label + 본문 LLM 분류 |
| Extract | 본문에서 JIRA key 언급, 관련 페이지 link, 사람 mention |
| Embed | 본문 chunking (500~1000 token) + 임베딩 |
| Persist | Page node + chunk node + 관계 |
| Event | page version 변경 시 새 version event |

**Whitelist 정책**: Architecture/Design space + label `decision/rca/spec/architecture` 우선. Meeting note는 제외.

### 5.4 Email Ingestion (L1~L3)

| 단계 | 작업 |
|---|---|
| Fetch (L1) | IMAP으로 비실명 계정에서 받기 |
| Thread reconstruction (L1) | In-Reply-To, References 헤더로 thread 재구성 |
| Quote removal (L2) | `talon` 라이브러리로 인용 제거, fallback으로 규칙 |
| Body normalize (L2) | 인사말, 서명, disclaimer 제거 |
| Entity extraction (L3) | 사람, JIRA key, Component/Concern, 날짜, 첨부 메타 |
| Classify (L3) | (a) Project: 참여자 + JIRA 언급 + 시기로 추정 (b) V-Level: LLM 분류 (c) Concern/Component: LLM 분류 |
| Embed | 정제된 본문 임베딩 |
| Persist | EmailThread node + EmailMessage node + replyTo 관계 + mentions 관계 |
| Event | 새 메시지 도착이 event |

**비실명 계정 정책**: 사용자들이 시스템에 cc 하기 시작한 시점부터 수집. 과거 email은 대상 외.

### 5.5 분류 (Classification) 세부

각 Artifact마다 4가지 분류 적용.

#### A. Project 분류

| 신호 | 처리 |
|---|---|
| JIRA project key | 직접 매핑 |
| Conf space + label | 매핑 표 |
| Email: 참여자 + 시기 + JIRA 언급 | 룰 + LLM |
| 불명확 case | Unknown 태깅, 사용자 검토 |

#### B. V-Level 분류

| 신호 | 처리 |
|---|---|
| JIRA project (예: arch project → L2) | 매핑 표 |
| JIRA label (예: `level/L2`) | 직접 매핑 |
| Confluence parent page | 매핑 표 |
| 본문 + LLM 분류 | 매핑 안 되는 case |
| 폴백 | `Unknown` 또는 가장 빈도 높은 level |

#### C. Concern 분류

| 신호 | 처리 |
|---|---|
| Label/tag에 vocab 매칭 | 직접 |
| 본문에서 키워드 + alias 매칭 | 룰 |
| 매칭 약하면 사내 LLM zero-shot | 보강 |
| 신뢰도 낮으면 multi-concern으로 표시 | |

#### D. Component 분류

위와 동일 패턴.

### 5.6 분류 신뢰도

모든 분류는 `confidence ∈ [0,1]` 보유. 낮으면 응답 시 "추정" 표시.

---

## 6. 저장 (Storage) 설계

### 6.1 단일 Postgres 인스턴스

| Extension | 용도 |
|---|---|
| Apache AGE | Graph (entity, relation) |
| pgvector | Embedding |
| pg_trgm | Fuzzy text search |
| 기본 Postgres | Event log, metadata, raw cache |

### 6.2 주요 테이블/그래프 구조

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

### 6.3 데이터 흐름 원칙

- 원본 본문은 **캐시 (선택적)**: 본문이 길면 metadata + URL만, 짧으면 raw text도 저장 → 검색 reranking 시 활용
- 모든 노드는 `source_url` 보유 → 응답에 항상 첨부 가능
- `event_log`는 append-only
- Migration script로 schema 진화 (sqlx/alembic)

---

## 7. 질의 (Query) 처리 설계

### 7.1 처리 흐름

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
   - 후보 artifact 메타 + 본문 chunk + 관계 정보
       │
       ▼
[5. 답변 생성]  ← Claude Code
   - 구조화된 답변
   - source link 모두 첨부
   - Timeline 생성 (event_log 기반)
   - 신뢰도 표시
       │
       ▼
[6. UI 렌더링]
```

### 7.2 Slice 패턴별 query template

#### Pattern A: Concern-slice

> "이전 과제 power 관련 활동"

```cypher
MATCH (a:Artifact)-[:BELONGS_TO_PROJECT]->(p:Project {name:'SoC-N-1'}),
      (a)-[:ADDRESSES]->(c:Concern {name:'Power'})
RETURN a, c
ORDER BY a.created_at
```

→ + vector search로 본문 의미 보강.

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

> "JIRA-1234 언제 생겨서 언제 처리?"

```sql
SELECT * FROM event_log
WHERE entity_id = 'jira:JIRA-1234'
ORDER BY ts ASC
```

+ 관련 artifact link:

```cypher
MATCH (i:Issue {jira_key:'JIRA-1234'})-[r]-(linked)
RETURN i, r, linked
```

### 7.3 답변 형식 (표준)

모든 응답은 다음 구조:

```
[요약 1-3 문장]

[발견된 항목]
- Item 1
  - 제목 / 시기 / 담당
  - 요약 (1-2 문장)
  - Source: [JIRA-1234](url), [Conf 페이지](url)
- Item 2
  ...

[Timeline] (해당 시)
- 2024-XX-XX  생성 (출처)
- 2024-XX-XX  status 변경
- 2024-XX-XX  종결

[관련 항목] (선택)
- 비슷한 이슈, 연관 결정 등

[신뢰도]
- 낮음/중간/높음 + 이유
```

### 7.4 답변 품질 신호

| 신호 | 표시 |
|---|---|
| 후보 노드 수 0 | "해당 자료를 찾지 못함" |
| 후보 노드 수 적음 (≤2) | "제한적 자료 기반" |
| 분류 confidence 낮음 | "추정 분류로 검색" |
| Source 직접 quote 없음 | "요약 기반" |
| Cross-project 비교 | "과제별 데이터 양 다름" 주의 |

---

## 8. UI 설계 (Streamlit)

### 8.1 화면 구성

| 영역 | 내용 |
|---|---|
| **Sidebar** | 사용자명, 사용 가이드 link, feedback 버튼 |
| **Main: Chat area** | 질의 입력 + 답변 표시 (스크롤) |
| **답변 카드** | 위 7.3 답변 형식, source link는 deep link |
| **Timeline panel** | 우측 또는 답변 하단, 클릭 시 펼침 |
| **Filter panel** (옵션) | Project / Level / Concern / Component 수동 필터 |
| **Feedback widget** | thumbs up/down + 코멘트 |

### 8.2 사용자 흐름

```
1. 사용자 질의 입력
2. "검색 중..." 표시 (Claude Code subprocess 실행)
3. 답변 카드 렌더링 (요약 + 항목 + link)
4. Timeline 펼치기 가능
5. 각 link 클릭 → 새 탭에서 원본 (JIRA/Conf/Email URL)
6. Feedback 버튼 → 정성 평가 데이터 수집
7. Follow-up 질의 가능 (대화 컨텍스트 유지)
```

### 8.3 Multi-user 처리

- Streamlit session_state로 사용자별 대화 격리
- DB의 `user_feedback`에 user 식별자 (사내 로그인 ID) 기록
- 동시 subprocess 호출은 process pool로 직렬화 (PoC 규모면 충분)

### 8.4 보안

- 사내 망 한정 deploy
- 사용자 식별은 환경 변수 또는 사내 SSO 토큰 (옵션)
- Source link는 JIRA/Conf 자체 권한으로 보호됨

---

## 9. Claude Code 통합

### 9.1 호출 방식

**Subprocess 방식 확정.**

```
Streamlit (Python)
  └─ subprocess.run(['claude-code', '--prompt', user_query, ...])
       │
       └─ Claude Code
            ├─ DB 접근 (psql, AGE)
            ├─ 임베딩 호출 (사내 LLM)
            ├─ Reranking (사내 LLM)
            └─ 응답 생성
       ▲
       │ stdout (구조화된 JSON)
  ◀────┘
응답 파싱 후 렌더링
```

### 9.2 Claude Code의 입력/출력

**입력 (Streamlit → Claude Code)**:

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

**출력 (Claude Code → Streamlit)**:

```json
{
  "summary": "...",
  "items": [
    {
      "title": "...",
      "summary": "...",
      "sources": [{"type": "jira", "key": "...", "url": "..."}],
      "level": "L2",
      "concern": "Power",
      "component": ["..."]
    }
  ],
  "timeline": [...],
  "confidence": "medium",
  "reasoning_log": "..."
}
```

### 9.3 Claude Code가 수행할 작업

1. 자연어 query → slice 의도 파악
2. AGE Cypher 또는 SQL 쿼리 생성 및 실행
3. Vector search 호출
4. 결과 reranking 요청 (사내 LLM)
5. Multi-hop이 필요하면 추가 query
6. 답변 조립 (위 출력 형식)
7. Reasoning log 보존 (디버깅용)

### 9.4 Tool 정의

Claude Code가 호출할 수 있는 도구들:

| Tool | 용도 |
|---|---|
| `graph_query(cypher)` | AGE Cypher 실행 |
| `vector_search(query, top_k)` | pgvector 의미 검색 |
| `keyword_search(query)` | FTS |
| `event_log(entity_id)` | Lifecycle 조회 |
| `internal_llm_rerank(candidates, query)` | 사내 LLM reranking |
| `get_artifact(id)` | 단일 artifact 전체 정보 |

---

## 10. 정성 평가 설계

### 10.1 평가 데이터 수집

| 데이터 | 수집 방식 |
|---|---|
| 모든 질의 로그 | UI에서 자동 |
| 답변 thumbs | 답변 직후 widget |
| 코멘트 | thumbs와 함께 옵션 |
| 사용 빈도 | 사용자별 일/주 단위 |
| 재사용률 | 같은 사용자의 후속 질의 패턴 |
| "찾고자 했던 답이었나" 자기 평가 | 주간 짧은 설문 |

### 10.2 평가 기준

| 차원 | 기준 |
|---|---|
| **유용성** | "이걸 안 썼으면 얼마나 걸렸을지" 자기 추정 |
| **신뢰감** | source link 확인 후 만족도 |
| **속도 인지** | 응답까지 체감 시간 |
| **재방문 의향** | "내일 또 쓰겠는가" |
| **권유 의향** | "동료에게 권하겠는가" (NPS 유사) |

### 10.3 개선 cycle

1. 사용 1주차 — baseline 수집
2. 사용 패턴 분석 — 자주 실패한 query, 자주 본 source
3. 개선 (분류 룰, prompt, vocab) — 1 cycle
4. 재평가

### 10.4 사용자 사전 자료 (차주 수집)

이미 정해진 양식 (이전 응답 참조). 50개 질문 수집 후 분석으로 PoC vocab과 query template 보강.

---

## 11. 구현 단계 세분화

> 일정은 기재하지 않음. Agent로 구현 진행.
> 각 단계는 acceptance criteria와 함께 정의.

### Stage 0. Bootstrap

| Task | Acceptance |
|---|---|
| Postgres + AGE + pgvector 환경 구축 | 빈 그래프에 CREATE/MATCH 동작 |
| Schema YAML 초안 (entities.yaml, relations.yaml) | Schema validator 통과 |
| Initial vocab YAML (concerns, components) | 8 concerns + 10 components |
| 프로젝트 폴더 구조 | `ingestion/`, `ontology/`, `query/`, `ui/`, `tools/` |
| 사내 LLM endpoint 연결 확인 | embedding/rerank API call 성공 |
| Claude Code 설치 및 첫 도구 호출 검증 | "hello world" prompt 응답 |

### Stage 1. Schema → DB

| Task | Acceptance |
|---|---|
| YAML schema → AGE label/edge 생성 스크립트 | Schema 적용 후 metadata 조회 |
| Relational table 생성 (artifact_meta, event_log, embedding, classification, sync_state, user_feedback) | psql \d 확인 |
| Vocab 적재 (Concern, Component, V-Level 노드) | 그래프에서 vocab 노드 조회 |
| Schema migration 스크립트 | v0.1 → v0.2 가상 migration 통과 |

### Stage 2. JIRA Connector

| Task | Acceptance |
|---|---|
| JIRA REST API 인증 + 기본 조회 | 한 ticket 가져옴 |
| Project mapping (JIRA project → SoC 과제) | 2 과제 매핑 완성 |
| Issue normalize (title/body/comment/transition history) | 표준 JSON 출력 |
| 룰 기반 분류 (Project, Level, Concern, Component) | 일부 ticket이 분류됨 |
| 사내 LLM 보강 분류 | 룰로 분류 안 된 ticket의 80%+ 분류 |
| Embedding 생성 | embedding table에 vector 적재 |
| Graph 적재 (Issue node + ADDRESSES, INVOLVES, ASSIGNED_TO 등) | Cypher로 조회 가능 |
| Event log (status transition) | event_log에 row |
| 증분 동기화 (polling 또는 webhook) | 새 ticket 자동 반영 |

### Stage 3. Confluence Connector

| Task | Acceptance |
|---|---|
| REST API 인증 + page 조회 | Architecture/Design space page 가져옴 |
| Page body → cleaned text (storage format 파싱) | HTML 노이즈 제거됨 |
| Whitelist 적용 (label, parent page) | 대상 ~100 page로 한정 |
| 분류 (룰 + LLM) | Level/Concern/Component 부여 |
| Chunking + embedding | 500-1000 토큰 chunk, vector 적재 |
| 본문에서 JIRA key / 사람 / Conf 페이지 link 추출 | MENTIONS edge 생성 |
| Graph 적재 (Page node + 관계) | Cypher 조회 가능 |
| 증분 동기화 | page 수정 시 새 version event |

### Stage 4. Email Connector (L1~L3)

| Task | Acceptance |
|---|---|
| IMAP 연결 + 비실명 계정 mailbox 조회 | 메시지 가져옴 |
| Thread 재구성 (In-Reply-To, References) | EmailThread + EmailMessage 노드, REPLY_TO edge |
| Quote removal (talon) | 본문이 인용 없이 정제됨 |
| 인사/서명 제거 | 정제 통과 |
| Entity 추출 (사람, JIRA key, Component/Concern, 날짜) | MENTIONS edge |
| 분류 (Project, Level, Concern, Component) | LLM 기반 부여 |
| Embedding | vector 적재 |
| 증분 동기화 (IDLE 또는 polling) | 새 메일 자동 반영 |

### Stage 5. Hybrid Retrieval

| Task | Acceptance |
|---|---|
| Graph query 도구 (AGE Cypher 실행) | 임의 Cypher 결과 반환 |
| Vector search 도구 (pgvector cosine) | top-k 후보 반환 |
| Keyword search 도구 (FTS + pg_trgm) | 매칭 결과 반환 |
| 사내 LLM rerank 도구 | candidates → 점수 |
| Hybrid pipeline (3 retriever + rerank) | 통합 호출 가능 |

### Stage 6. Query Processing (Claude Code 통합)

| Task | Acceptance |
|---|---|
| Tool 정의 등록 (graph_query, vector_search, keyword_search, internal_llm_rerank, event_log, get_artifact) | Claude Code가 모두 호출 가능 |
| Slice 분류 prompt (자연어 → A/B/C/D pattern) | 위 4 pattern 모두 인식 |
| Query template 매핑 (pattern → 기본 Cypher/SQL) | 3가지 핵심 query 동작 |
| Multi-hop 처리 (필요 시 추가 호출) | Pattern C/D 동작 |
| 답변 조립 prompt (구조화된 JSON 출력) | 출력 schema 준수 |
| Reasoning log 저장 | 디버깅용 trace 보존 |

### Stage 7. Streamlit UI

| Task | Acceptance |
|---|---|
| 기본 chat UI | 질의 입력/응답 표시 |
| Subprocess 호출 (Claude Code) | 응답 받아 렌더링 |
| 답변 카드 (요약 + items + sources) | 표준 형식 표시 |
| Source deep link (JIRA/Conf/Email URL) | 새 탭 열림 |
| Timeline panel | event_log 기반 표시 |
| Feedback widget (thumbs + comment) | user_feedback 저장 |
| Session 격리 (multi-user) | 두 사용자 동시 사용 가능 |
| 사용자 식별 (env 또는 사내 ID) | 로그에 user 기록 |

### Stage 8. End-to-End 검증

| Task | Acceptance |
|---|---|
| Q1 시나리오 (Concern-slice) | "이전 과제 power 활동" 질의에 항목 리스트 + link 응답 |
| Q2 시나리오 (Topic intersection) | "Camera shot 성능" 질의에 issue 리스트 응답 |
| Q3 시나리오 (Timeline-slice) | "지난 3과제 memory 절감 요청" 질의에 과제별 흐름 응답 |
| Q4 시나리오 (Lifecycle) | "JIRA-XXXX 언제 생겨서 처리?" 질의에 timeline 응답 |
| Provenance 검증 | 모든 응답에 클릭 가능한 source link |
| 실패 케이스 | 데이터 없을 때 graceful 응답 |

### Stage 9. 정성 평가

| Task | Acceptance |
|---|---|
| 10명 사용자 안내 | 사용 가이드 배포 |
| Baseline 사용 1주 | 사용 로그 수집 |
| Feedback 집계 | thumbs / comment / 사용 빈도 |
| 실패 case 분석 | thumbs down + 사용자 인터뷰 |
| 사용자 자료 분석 (사전 수집된 50개 질문) | vocab/template 보강 |

### Stage 10. 개선 Cycle 1

| Task | Acceptance |
|---|---|
| 분류 룰 보강 (실패 case 기반) | 재분류 후 정확도 개선 |
| Vocab 추가 (사용자 자료에서) | concerns/components 확장 |
| Prompt tuning (답변 형식 개선) | 가독성 개선 |
| Query template 추가 (새 pattern 발견 시) | 새 pattern 동작 |
| 재평가 | 사용자 만족도 재측정 |

### Stage 11. PoC 결과 정리

| Task | Acceptance |
|---|---|
| 사용 통계 보고서 | 일/주 활성 사용자, 질의 수, 만족도 |
| 사용자 인터뷰 정리 | 정성 피드백 종합 |
| 발견된 한계 정리 | 다음 단계 input |
| 확장 (Stage 2 Beta) 권고안 | 단계 진화 계획 |

---

## 12. Open Issues / 구현 단계에서 결정할 항목

| # | 항목 | 결정 시점 |
|---|---|---|
| O1 | Schema versioning 도구 (Alembic vs sqlx vs custom) | Stage 0 |
| O2 | 임베딩 모델 선택 (사내 모델 중 어느 것) | Stage 0 |
| O3 | Chunking 전략 (token 크기, overlap) | Stage 3 |
| O4 | Email 첨부 메타 처리 (이름/타입만 / 본문 안 봄) | Stage 4 |
| O5 | Multi-language (한/영 혼재) 처리 (분리 모델 / 공통) | Stage 4 |
| O6 | Cross-project `feedbackTo` 자동 추출 여부 | Stage 5 이후 |
| O7 | Confidence threshold (응답에 표시할 기준) | Stage 6 |
| O8 | Streamlit session 동시성 (process pool 크기) | Stage 7 |
| O9 | Reasoning log 보존 기간 | Stage 7 |
| O10 | 사용자 자료 vocab 반영 시점 | Stage 10 |

---

## 13. 부록: Initial Vocabulary

### 13.1 Concerns (PoC 시작 set, 8개)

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

### 13.2 Components (PoC 시작 set, 사용자 자료로 보강)

- **Multimedia**: Camera, ISP, Display, Codec (Video/Image), GPU
- **AI/Compute**: NPU, DSP, CPU cluster
- **Memory**: MemorySubsystem, DRAM controller, Cache
- **Interconnect**: NoC, AXI bus
- **Power**: PMIC, PMU, Power domain
- **Sensor**: Touch, Sensor hub

(과제 1, 2 실제 IP 목록은 Stage 0에서 사용자가 직접 확정)

### 13.3 V-Level 분류 룰 (초기)

| Source | 신호 → Level |
|---|---|
| JIRA `Architecture` project | L2 |
| JIRA `IP design` project | L4 |
| JIRA `SW` project | L4-L5 |
| JIRA label `level/L1` 등 명시 | 직접 |
| Confluence parent page `System Requirements` 하위 | L1 |
| Confluence parent page `Architecture` 하위 | L2 |
| Email subject에 customer 도메인 | L0 |
| Default (LLM 분류) | LLM 결과 |

---

## 부록 B: 핵심 설계 원칙 (재확인)

1. **다차원 모델, 1차원 인터페이스** — 사용자는 자연어, 시스템은 큐브
2. **단면(slice) 사고법** — 한 질의는 한 단면
3. **Offline은 사내, Online은 Claude Code** — LLM 비용/품질 분리
4. **Source 보존 우선** — 모든 응답에 원본 link
5. **Schema as YAML + Git** — 진화 가능
6. **확장은 점진적** — PoC → Beta → Production 진화 경로 보존
7. **정성 평가 친화** — 사용 의향이 정답률보다 중요
8. **실패에 graceful** — 모를 때 모른다고 답

---

*PoC 설계 문서 v1.0 완료. Agent 기반 구현 시작 준비.*

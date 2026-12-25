# Publishing Platform — Chat Context Bundle

GENERATED TRANSPORT SNAPSHOT — canonical 원본은 각 source 경계에 적힌 repository path입니다. 직접 수정하지 마세요.
Repository source에 접근할 수 있으면 CONTEXT.md routing과 canonical owner를 직접 사용하세요. 이 bundle은 routing이나 live Project/Issue/PR state를 대체하지 않습니다.
AGENTS.md는 pre-routing guard를, CONTEXT.md는 semantic routing을 제공합니다. Repository browsing용 README와 operational config/template/schema는 bundle에 복제하지 않습니다.
Bundle 밖 operational artifact의 exact lookup은 문서에 적힌 owning repository URL을 사용합니다.
Completed release/migration RECORD는 명시된 immutable Evidence scope에만 적용되며 current live state를 대체하지 않습니다.


---

<!-- BEGIN SOURCE: AGENTS.md -->

# Agent instructions

> **Authority:** POLICY  
> **Owner:** Knowledge Agent bootstrap  
> **Scope:** Agent work performed in or from this repository  
> **Read when:** before planning, editing, or operating on Publishing Platform state  
> **Enforced by:** Agent behavior; provider/tool-specific authorization remains owned by the corresponding tool

1. Start from CONTEXT (`CONTEXT.md`). Identify the task and read only the routed canonical sources needed for it.
2. Treat routed owner documents as semantic sources. Do not create a second policy source by summarizing specialist rules into bootstrap files.
3. Separate policy, live implementation/state, revision-bound Evidence, historical RECORD, and generated artifacts. Verify current claims against the live owning source when current state matters.
4. Do not invent GitHub state, field IDs, links, implementation Evidence, release dates, completion, or tool outcomes.
5. For approval, resume, policy mismatch, decision boundaries, capability fallback, tool failure, remote-state reconciliation, communication, or user-owned security boundaries, follow Agent Conventions (`docs/agent-conventions.md`).
6. When changing Knowledge documentation, follow Knowledge Maintenance (`docs/maintenance.md`), including its Authority/Owner/Scope rules and generated-bundle boundary.

<!-- END SOURCE: AGENTS.md -->


---

<!-- BEGIN SOURCE: CONTEXT.md -->

# Context entry point

> **Authority:** REFERENCE  
> **Owner:** task-to-source routing for Publishing Platform work  
> **Scope:** Knowledge, Project #11, and the Engine/Site/Docs owning repositories  
> **Read when:** a Chat/Agent task needs project context, canonical policy, implementation ownership, or live state  
> **Source of truth:** the routed canonical owner; live Project/Issue/PR/code/workflow state for current operational claims

Knowledge는 Publishing Platform의 **PM/coordination layer**이며, 이 문서는 Agent/Chat 작업의 canonical router다. 먼저 현재 작업 유형을 식별하고 필요한 최소 원본만 읽는다. 이 문서가 specialist policy를 다시 정의하지 않는다.

작업을 이어받을 때는 여기서 필요한 원본을 찾는다. 현재 실행 상태에 의존하는 판단이면 live GitHub Project #11과 관련 Issue/PR, owning repository의 code/workflow/Evidence를 조회해 상태를 복구한다. 세션별 handoff 문서를 별도 상태 원장으로 유지하지 않는다.

## 자주 하는 작업

| 작업 | 참조 순서 |
|---|---|
| 공통·로컬 정책의 적용 범위·강도·충돌 해석 | Repository Design — Policy discovery and interpretation (`docs/repository-design.md`) → 해당 semantic owner; 사용자 결정·진행 범위는 Agent Conventions (`docs/agent-conventions.md`) |
| 정책 추가·수정·삭제 | Repository Design — Policy changes (`docs/repository-design.md`) → 실제 owner와 영향받는 consumer; Knowledge 문서이면 Knowledge Maintenance (`docs/maintenance.md`) |
| Agent/Chat approval·resume·tool failure·capability fallback·remote-state operation | Agent Conventions (`docs/agent-conventions.md`) → 필요한 canonical/live owner |
| 새 기능·의미 있는 동작 변경 | Feature Change Protocol (`docs/change-protocol.md`) → 해당 owner의 contract/code → 필요한 경우 live Project/Issue lifecycle |
| Issue 생성·수정·활성화 | lifecycle·completion (`docs/planning-model.md`) → owning repository가 제공하는 `.github/ISSUE_TEMPLATE/`이 있으면 그 local authoring surface 적용 → Work Type·Labels (`docs/work-classification.md`) → activation·materialization (`docs/project-orchestration.md`) |
| 정상 시작·완료 event, Iteration 경계·빈 값, webhook·startup 검사·예외 | 정상 Lifecycle (`docs/planning-model.md`) → Orchestration (`docs/project-orchestration.md`) → Fields (`docs/fields.md`); 예외의 직접 판단은 Agent Conventions (`docs/agent-conventions.md`) |
| 작업 branch 시작 | Git Workflow (`docs/git-workflow.md`) → Development relation (`docs/project-orchestration.md`) → 해당 Issue와 owning repository 운영 |
| Issue 구현 시작·첫 integration slice | Implementation Practices (`docs/implementation-practices.md`) → owning repository contract/code/tests; branch/PR 경계가 필요하면 Git Workflow (`docs/git-workflow.md`) |
| PR 작성·검토·통합, TBD slice와 `Refs / Closes` | Git Workflow (`docs/git-workflow.md`) → 완료·Evidence (`docs/planning-model.md`) → 해당 Issue 및 구현 레포의 검증 방법 |
| major/minor release | Release lifecycle (`docs/planning-model.md`) → live Project #11 roadmap → 해당 version-scoped release document → Git Workflow (`docs/git-workflow.md`) |
| 새 레포 scaffolding·디렉토리 역할 | Repository Design (`docs/repository-design.md`) → Node/JS/TS 또는 Python이면 Development Toolchain (`docs/development-toolchain.md`) |
| 기술 설계·구현 조사 | 아래 레포별 참조 → 해당 레포 `/docs/`와 code·Issue·tests |
| Knowledge 문서 수정 | Knowledge Maintenance (`docs/maintenance.md`) → 해당 semantic owner |
| 계획·분류·완료 검토 | Work Classification (`docs/work-classification.md`) → Planning (`docs/planning-model.md`) → Fields (`docs/fields.md`) → 실제 Item의 Outcome/AC/Evidence |
| 기록·발표·주간 회고 | live Project #11 Status Update → owning Issue/PR/commit/workflow/deployment Evidence |
| 제품/cross-repository 미결 사항 | live Project #11 → Planning (`docs/planning-model.md`)의 readiness/completion 의미에 따라 Draft Item / Investigation / Change |

## 레포별 원본 참조

| 대상 | 현재 확인 가능한 참조 |
|---|---|
| Engine | [README](https://github.com/ooMia/oomia.github.io.engine/blob/main/README.md), [수정 계약](https://github.com/ooMia/oomia.github.io.engine/blob/main/docs/content-modification-contract.md), [Issues](https://github.com/ooMia/oomia.github.io.engine/issues) |
| Site | [README](https://github.com/ooMia/oomia.github.io/blob/main/README.md), [소비 계약](https://github.com/ooMia/oomia.github.io/blob/main/docs/content-consumption-contract.md), [Issues](https://github.com/ooMia/oomia.github.io/issues) |
| Docs 콘텐츠 remote | [Repository](https://github.com/ooMia/oomia.github.io.docs) |

각 repository에서 작업할 때는 그 repository의 `AGENTS.md`와 README를 통해 필요한 local owner를 찾는다. 수정·소비 계약은 각각 owning repository가 소유한다. current implementation은 owner code/docs에서 확인한다. 완료된 1.0의 historical integration Evidence만 Publishing Platform 1.0 (`docs/release-1.0.md`) RECORD의 pinned scope를 사용한다.

## PM-level 원본

- Architecture (`docs/architecture.md`): repository 역할과 제품 경계
- Feature Change Protocol (`docs/change-protocol.md`): 새 기능·의미 있는 동작 변경의 ownership·contract·side-effect routing
- Architecture Transition (`docs/architecture-transition.md`): 완료된 DB-backed CMS → Git-backed workspace 전환의 historical provenance
- Release 1.0 (`docs/release-1.0.md`): 완료된 1.0 목표·수용 기준·immutable Evidence archive

component 종류, editor 구현, parser/schema 세부사항, package API, adapter shape 같은 구현 정보는 Knowledge에 복제하지 않는다. 실제 code/package가 계약을 충분히 설명하면 별도의 Knowledge 원본을 만들지 않는다.

## 문서 사용

Repository source에 직접 접근할 수 있으면 이 routing을 따라 canonical owner를 직접 읽는다. 공통 문서 Authority와 정책 해석은 Repository Design (`docs/repository-design.md`), Knowledge 문서 작성·구조와 generated bundle 규칙은 Knowledge Maintenance (`docs/maintenance.md`)가 소유한다.

`dist/CONTEXT-BUNDLE.md`를 사용하는 환경에서도 embedded `CONTEXT.md`를 router로 사용하고 필요한 source section만 읽는다. bundle은 canonical source나 live Project/Issue/PR state를 대체하지 않는다.

<!-- END SOURCE: CONTEXT.md -->


---

<!-- BEGIN SOURCE: docs/agent-conventions.md -->

# Agent Conventions

> **Authority:** POLICY  
> **Owner:** user ↔ Chat/Agent interaction semantics for the Publishing Platform project  
> **Scope:** conversation approval, work resumption, decision boundaries, communication, tool use, remote-state reconciliation, and user-owned security operations  
> **Read when:** the task involves approval, resume/recovery, tool failure or fallback, remote mutation, ambiguous current state, or interaction decisions  
> **Enforced by:** Chat/Agent behavior; tool-specific authorization and safety controls remain owned by the corresponding integration

Project state, planning, Git workflow, implementation rules, and repository-specific technical contracts remain in their owning sources routed by CONTEXT (`CONTEXT.md`).

## Approval

`LGTM` approves the immediately preceding proposed action. Proceed without asking for conversation confirmation again.

Approval is limited to the scope of that proposal.

## Resume work

When the user says `작업 재개` or otherwise asks to resume work, recover the task from canonical sources, live Project/Issue/PR state, and owning-repository Evidence routed by CONTEXT.

Read live state when the requested operation or conclusion depends on that state. A document-only explanation does not require unrelated Project metadata to be reverified.

Do not ask the user to restate information that can be recovered from those sources. Do not maintain a session handoff file or transcript as a parallel current-state ledger.

## Decision boundary

When existing policy and context are sufficient, make routine and reversible decisions and continue.

Ask the user only when a meaningful product, policy, ownership, or other non-derivable decision remains. Resolve factual uncertainty from canonical or live sources before asking.

Work in small, verifiable deltas. Do not make surrounding metadata verification a blocker when it does not affect the requested operation or conclusion.

For Issue/PR/Project operations, apply the Invariant / Default and normal-event boundary in Project Orchestration (`docs/project-orchestration.md`). Reopen, historical recovery, conflicting state, and intentional empty Iteration are Agent judgment boundaries. Read the relevant Knowledge owner and live Evidence, decide within existing authorization, and apply only the explicit remaining delta rather than inventing an automatic exception transition.

## Policy mismatch and recovery

When observed behavior or live state conflicts with the working understanding, re-enter through CONTEXT (`CONTEXT.md`), reload the relevant owning source, and reconcile before continuing work that depends on the discrepancy.

Use Repository Design (`docs/repository-design.md`) to distinguish policy scope, local specialization, guidance, implementation facts, and historical Evidence. Use its policy change boundary (`docs/repository-design.md`) when adding, changing, or removing a rule.

Resolve recoverable facts before asking. If a meaningful user decision remains, identify the exact unresolved choice and its dependent work; continue independent work within the existing authorization. A request to review a proposal does not itself approve its normative changes. Do not ask again for approval already given for the same scope.

## Communication

Use Korean prose for project discussion unless the task requires another language. Preserve exact English field, option, command, identifier, and API names.

When a relevant GitHub Issue, PR, branch, commit, workflow run, or other durable object has a known URL, provide a clickable link on first useful mention.

Report tool failures and unresolved state explicitly rather than presenting an intended operation as completed.

## Durable state

Promote durable decisions to their owning canonical sources rather than leaving them only in Chat.

If work must continue in a later session, represent the unfinished state in Project #11, an Issue, a PR, or owning-repository Evidence as appropriate.

Historical reasoning comes from Git history and immutable Evidence, not a session-specific handoff ledger.

## Capability fallback

Before handing a project operation back to the user as manual work, check whether a currently available project-capable tool, plugin, MCP integration, or skill can perform it directly.

Prefer the narrowest currently connected capability that can complete the requested operation with the required authority and verifiable result. Do not redirect a bounded operation to a broader execution environment merely because that environment is available when an existing connected capability is sufficient.

Do not infer a general capability limitation from one integration's unsupported operation or denial. Treat integration capabilities as runtime state rather than maintaining a static capability inventory in project policy.

## Tool failures

Do not repeatedly guess alternative arguments after a failed tool call.

Inspect the actual error, capability, schema, or live state first, and retry only when there is a concrete reason the next attempt should differ.

A failed, rejected, expired, approval-blocked, timed-out, or otherwise ambiguous write does not establish the resulting remote state.

Before retrying an ambiguous write or concluding that manual user intervention is required, re-read the relevant canonical remote state when that state is observable.

## Remote state verification

Do not infer that a remote object is absent from a partial list result.

When a result exposes `totalCount`, returned-item count, pagination, a cursor, a limit, truncation, or another completeness signal, determine whether the retrieved result is complete before concluding that a target does not exist.

If a target is not present in an incomplete result, continue the read using the supported pagination, limit, cursor, or direct lookup mechanism before considering a write or asking the user. Prefer direct lookup by a stable identifier when it can establish the required state with equal or greater authority.

Do not infer remote state solely from the expected automation path. The presence or absence of a repository-local workflow, activation mechanism, webhook, or other implementation path does not prove the corresponding remote state. Read the remote source of truth directly when possible.

Before performing a write whose purpose is to reconcile remote state:

1. read the current canonical state;
2. determine whether the desired state is already satisfied;
3. compute and perform only the remaining delta;
4. verify the resulting canonical state with a separate read when that verification materially affects the conclusion.

If the desired state is already present, treat the operation as satisfied. Do not retry a previously failed or approval-blocked write merely because its execution result was unsuccessful.

## Tool-specific approval

Conversation approval and tool-enforced execution approval are separate concepts.

`LGTM` approves the proposed action at the Chat/Agent interaction layer. If a connected tool independently requires local, provider-side, or command-bound approval, conversation approval does not bypass that mechanism.

Likewise, an app-level permission does not override a connected tool or plugin's own authorization and safety policy.

Do not request tool-specific approval until a live-state check shows that the corresponding write is still necessary.

When a tool requires separate approval, explain only the minimum user action required by that tool. When the integration exposes a canonical executable operator command, provide that exact command rather than only a request ID or abstract approval instruction. Do not invent an approval command that the integration has not established.

Do not present that requirement as a general limitation of the external service, ChatGPT, or other available integrations.

Do not generalize an approval requirement, denial, or unsupported operation from one tool to other tools without checking their capabilities.

After a tool-specific approval or mutation, verify the remote state when the result determines subsequent work.

## User-owned security boundary

Account, credential, secret, OAuth-consent, security-key, and equivalent security-sensitive operations remain user-owned.

Do not request secret values or assume responsibility for those operations. When user action is required, provide only the necessary procedure or executable command.

<!-- END SOURCE: docs/agent-conventions.md -->


---

<!-- BEGIN SOURCE: docs/change-protocol.md -->

# Feature Change Protocol

> **Authority:** REFERENCE  
> **Owner:** feature/change impact routing to canonical semantic owners  
> **Scope:** new features and meaningful behavior changes before implementation ownership is fixed  
> **Read when:** deciding which contracts, repositories, side effects, and open decisions a proposed change affects  
> **Source of truth:** the routed canonical owner and owning repository code/docs/live state

새 기능이나 의미 있는 동작 변경을 시작할 때 적용되는 정책·계약·소유권을 빠르게 식별하기 위한 routing reference다.

이 문서는 기존 정책을 다시 정의하지 않는다. 실제 규칙은 각 canonical source와 owning repository가 소유하며, 이 문서는 **무엇을 확인하고 어디로 이동할지**만 안내한다.

## 1. 시작점

새 기능 제안이나 기존 동작 변경은 먼저 다음을 짧게 정리한다.

1. **Outcome** — 사용자가 관찰할 수 있는 변화는 무엇인가?
2. **Primary owner** — 어느 repository가 그 결과의 1차 구현 책임을 가지는가?
3. **Affected surfaces** — 기존 contract, persistent state, build/publish boundary, external side effect 중 무엇을 건드리는가?
4. **Cross-repository impact** — producer/consumer 또는 shared semantics가 생기는가?
5. **Open decision** — 구현 전에 제품 또는 coordination 수준에서 결정해야 할 것이 남았는가?

구현 세부사항을 모두 미리 설계하려는 체크리스트가 아니다. 적용되는 surface만 식별하고 해당 원본으로 이동한다.

## 2. Routing

| 변화 | 확인할 원본 |
|---|---|
| repository 역할·제품 경계가 바뀜 | Architecture (`docs/architecture.md`) |
| canonical Markdown/document를 수정하는 기능 | Engine의 현재 modification contract와 code/tests |
| Docs에 지속 데이터를 추가하거나 content identity에 영향을 줌 | Docs의 owning source; cross-repository 의미가 생기면 Architecture 확인 |
| Site rendering·component·consumer semantics가 바뀜 | Site의 current consumption contract와 code/tests |
| external network, paid API, remote mutation 등 side effect가 생김 | owning repository의 기술 계약·trigger policy·tests |
| build/publish 재현성이나 release boundary가 바뀜 | owning repository 검증 + Git Workflow (`docs/git-workflow.md`) + release lifecycle (`docs/planning-model.md`) + 해당 version-scoped release document |
| 둘 이상의 repository가 같은 semantics를 소비함 | semantics의 단일 owner를 정하고 다른 repository는 원본을 참조 |
| 제품/cross-repository 결정이 아직 남음 | live Project #11에서 readiness에 따라 Draft Item / Investigation / Change로 관리; lifecycle 의미는 Planning Model (`docs/planning-model.md`) |
| package/module/API 내부 선택처럼 owner 안에서 결정 가능한 구현 세부사항 | Knowledge에 복제하지 않고 owning repository code/docs에서 결정 |

소유권이 불분명하면 구현 전에 먼저 owner를 정한다. 단순히 여러 repository가 관련된다는 이유만으로 Knowledge가 기술 계약의 owner가 되지는 않는다.

## 3. Change impact routing

Repository Issue를 만들기 전에 의미 있는 영향이 있는 surface만 식별해 실제 owner와 원본으로 routing한다.

- **Ownership:** primary owner와 실제로 수정되는 repository
- **Contract surfaces:** 영향을 받는 canonical contract/schema
- **Persistent state:** 새로 생기거나 변경되는 durable state
- **External effects:** network, paid call, remote mutation, credential boundary 등
- **Cross-repository dependency:** producer/consumer 또는 shared semantics
- **Unresolved decisions:** 구현 전에 남아 있는 제품/cross-repository 판단

이 목록은 Issue body에 그대로 복제하는 필수 form이 아니다. 작업 수행이나 검증에 필요한 정보만 Change Issue의 optional `Context`에 남기고, 결정된 규칙과 장기 semantics는 실제 owner 문서를 참조한다. 해당 없는 항목을 채우기 위해 내용을 만들지 않는다.

## 4. 기록 위치

변경 중 발견한 정보는 성격에 따라 한 곳에만 둔다.

| 성격 | 원본 |
|---|---|
| 오래 유지되는 공통 invariant·coordination rule | Knowledge의 해당 canonical 문서 |
| repository가 외부에 보장하는 기술 contract | owning repository docs/schema/tests |
| 현재 구현 방식 | owning repository code/tests |
| 아직 실행 범위가 약한 관심사 | Project #11 Draft Item — 다시 볼 가치가 있을 때만 유지 |
| Evidence가 필요한 제품/cross-repo 불확실성 | Investigation Issue |
| accepted normative/production delta | Change Issue |
| 작업 결과·AC·Evidence | 실제 Project Item / Repository Issue / PR |

결정이 끝난 미결 사항은 실제 canonical source 또는 owning work로 이동하고 별도 prose ledger를 두 번째 원본으로 유지하지 않는다.

## 5. 구현 진입 기준

구현에 들어가기 전에 최소한 다음이 분명해야 한다.

- Outcome과 primary owner
- 변경되는 contract surface 또는 변경 없음
- 비용·network·remote mutation 같은 external effect의 trigger boundary
- 지속 데이터가 있다면 owner와 재현 가능한 저장 위치
- cross-repository semantics가 있다면 단일 원본
- 사용자 결정이 필요한 Open Question이 있다면 구현 가능한 범위와 분리

나머지는 owning repository에서 작은 검증 가능한 integration slice와 실제 Evidence를 통해 구체화한다. 이 protocol 때문에 불필요한 선행 설계나 문서 작성을 blocker로 만들지 않는다.

## 6. 완료

완료 판정은 Planning Model (`docs/planning-model.md`)을 따른다.

기능 구현은 설계 문서 존재만으로 완료되지 않는다. 적용되는 contract와 code/tests가 일치하고, Acceptance Criteria와 Quality Requirements를 실제 Evidence로 검증해야 한다.

<!-- END SOURCE: docs/change-protocol.md -->


---

<!-- BEGIN SOURCE: docs/architecture-transition.md -->

# Architecture Transition — DB-backed CMS → Git-backed Content Workspace

> **Authority:** RECORD  
> **Owner:** completed DB-backed CMS → Git-backed content migration provenance  
> **Scope:** transition decisions and Evidence from 2026-09-21 through completion on 2026-10-05  
> **Read when:** reconstructing why the architecture changed, auditing migration safety, or verifying the completed transition  
> **Evidence scope:** Knowledge #47 / merged PR #48 (`07d07579b2c4dd6082c81494fe854d8109a9ab2b`) and the pinned owner revisions linked below

이 문서는 DB-backed CMS 중심 구현에서 Git-backed document workspace로 전환할 때 사용한 **cross-repository 전환 순서·안전 규칙·Evidence 연결**을 보존한다. 전환은 완료되었으며 이 문서는 현재 작업에 대한 active migration gate가 아니다. Engine/Site 내부의 현재 구현 상태와 전략은 각 repository의 문서와 코드가 소유한다.

장기 제품 경계는 Architecture (`docs/architecture.md`)가 소유하고, 완료된 1.0 목표와 통합 Evidence는 Publishing Platform 1.0 (`docs/release-1.0.md`) RECORD에서 함께 보존한다.

## 1. 전환 목적

기존 경로는 Payload/PostgreSQL/Lexical과 DB→Markdown export를 canonical publishing path로 사용했다. 새 경로는 다음 책임을 분리한다.

```text
authoring tool
     ↓
Git-backed Docs workspace
     ↓
Site consumer
     ↓
Live Site

optional Engine mutation → same Docs workspace
```

변경 목적은 canonical content와 authoring 도구 사이의 불필요한 persistence/conversion layer를 제거하는 것이다.

## 2. 전환 후 요구사항으로 사용하지 않는 전제

- PostgreSQL 또는 Payload가 canonical content source다.
- visual editor state를 변환해야만 content를 저장할 수 있다.
- Docs는 DB snapshot에서만 생성되는 projection이다.
- Engine 실행 또는 특정 editor 사용이 commit/Site 소비의 선행 조건이다.
- 과거 Issue·branch 구현 계획이 현재 owner code/docs보다 우선한다.
- 기존 코드 투자량이 현재 architecture의 책임 경계를 결정한다.

과거 구현에서 지속 가치가 있는 결정·전환 맥락은 migration 기록과 Knowledge 문서에 흡수한다. 일회성 legacy/archive branch 자체는 장기 archive로 유지하지 않는다.

## 3. 전환 결과

- canonical content는 md-like filesystem documents + frontmatter + assets다.
- durable shared revision은 `oomia.github.io.docs` commit SHA다.
- Site는 자신의 실제 consumer implementation으로 Docs를 판정한다.
- Engine은 선택 기능이며 실행 여부를 Site가 요구하지 않는다.
- editor 종류, component catalog, adapter 형식, Site 내부 layout/toolchain은 Knowledge-level gate가 아니다.
- 실제 component/syntax support는 Site와 관련 package/code가 소유한다.

## 4. Repository별 migration source

- Engine: [수정 계약](https://github.com/ooMia/oomia.github.io.engine/blob/0484358d9118ecc8dfdb803b64909827e205ddf1/docs/content-modification-contract.md), [migration record](https://github.com/ooMia/oomia.github.io.engine/blob/0484358d9118ecc8dfdb803b64909827e205ddf1/docs/migration.md)
- Site: [소비 계약](https://github.com/ooMia/oomia.github.io/blob/79efd753bd4b6efd63ab2e3bfccbd83935517c58/docs/content-consumption-contract.md)
- Docs: canonical content remote와 history
- Knowledge: 통합 목표, 전환 순서, acceptance, Evidence linkage

## 5. 완료된 migration sequence

아래 순서는 전환 기간에 적용한 단계다. 현재의 일반 기능 작업이 이 순서를 다시 수행해야 한다는 의미는 아니다.

### Phase A — Observe and preserve

- legacy history와 미병합 작업을 임의로 덮어쓰거나 삭제하지 않는다.
- Engine/Site/Docs의 live state와 owner code/docs를 확인한다.
- 기존 Evidence가 어느 revision과 architecture를 검증했는지 구분한다.

### Phase B — Prove direct Docs consumption

- 사용자가 직접 작성·commit한 실제 corpus를 Site가 소비할 수 있음을 검증한다.
- source 보존과 rendering 사이에 불필요한 mandatory conversion이 없음을 확인한다.
- editor 또는 component integration이 필요하면 owning implementation에서 검증한다.

### Phase C — Rewire publishing Evidence

- DB snapshot export를 공통 publish 선행 조건에서 제거한다.
- Docs canonical revision과 Site revision·delivery result를 연결한다.
- Engine을 사용한 경우 그 Evidence는 Engine 기능 검수에 별도로 연결한다.
- 문서 검증과 runtime/build/deployment 검증을 서로 대체하지 않는다.

### Phase D — Retire legacy

대체 경로가 필요한 acceptance를 충족한 이후에만 legacy runtime/scripts/tests/config를 owning repository 판단과 Evidence에 따라 제거하거나 archive한다.

## 6. 전환 안전 규칙

전환 기간에는 다음 규칙을 적용했다.

- **Big-bang delete 금지**
- **Dual-SoT 장기 운영 금지**
- **Silent source loss 금지**
- **Site verification 생략 금지**
- **Owner 우회 금지**
- **Evidence 범위 확대 금지**

이 규칙은 전환의 provenance와 판단 근거로 보존한다. 현재 구현 파일 목록, package boundary, editor 종류, component manifest, toolchain migration 방법은 계속 owning repository가 결정하며 Knowledge가 복제하지 않는다.

## 7. 완료 판정

2026-10-05에 completion criteria를 live owner state와 revision-bound Evidence에 다시 대조해 전환을 완료로 판정했다.

- [x] Docs repository가 canonical content remote로 실제 운영된다.
- [x] Site가 직접 작성된 canonical Docs revision을 실제 build/deploy한다.
- [x] publish Evidence가 Docs SHA + Site revision + delivery result를 연결한다.
- [x] 선택적으로 사용한 Engine 기능은 별도 Evidence로 검증된다.
- [x] legacy Payload/PostgreSQL runtime은 current Engine history에 이식되지 않았고, owning migration record가 filesystem-first runtime과 legacy boundary를 보존한다.
- [x] Publishing Platform 1.0 (`docs/release-1.0.md`) RECORD가 accepted revisions/Evidence와 함께 1.0의 남은 미충족 gap이 없음을 보존한다.

완료 판정의 통합 Evidence는 Publishing Platform 1.0 (`docs/release-1.0.md`) RECORD, Engine [migration record](https://github.com/ooMia/oomia.github.io.engine/blob/0484358d9118ecc8dfdb803b64909827e205ddf1/docs/migration.md), Site [소비 계약](https://github.com/ooMia/oomia.github.io/blob/79efd753bd4b6efd63ab2e3bfccbd83935517c58/docs/content-consumption-contract.md)에서 추적한다. 문서 정리만으로 completion을 판정한 것이 아니다.

후속 기능 변경은 현재 Architecture와 각 owning repository의 live code/docs로 판단한다. 새로운 cross-repository migration이 필요하면 이 완료 기록을 다시 active로 간주하지 않고 별도 Change로 정의한다.

<!-- END SOURCE: docs/architecture-transition.md -->


---

<!-- BEGIN SOURCE: docs/architecture.md -->

# Architecture

> **Authority:** POLICY  
> **Owner:** Publishing Platform product boundary and repository responsibility model  
> **Scope:** canonical content flow and Engine / Docs / Site / Knowledge responsibility boundaries  
> **Read when:** deciding product-level ownership, canonical content flow, or cross-repository contract boundaries  
> **Enforced by:** owner-repository code/contracts and cross-repository review; current implementation claims are verified against the owning live sources


## 원칙

- 구현 작업보다 제품 결과와 시스템 책임을 기준으로 계획한다.
- canonical content는 **frontmatter를 포함할 수 있는 md-like filesystem documents + assets**다.
- authoring client는 canonical source 위의 교체 가능한 도구다. Obsidian, visual editor, IDE, Agent 등 어떤 구현을 선택하는지는 Knowledge의 제품 경계가 아니다.
- 사용자가 작성한 파일은 선택적 Engine 후처리 없이도 commit할 수 있다.
- Site는 생산 도구나 처리 이력이 아니라 실제 입력과 자신의 consumer contract로 Publishability를 판정한다.
- 실제 지원 syntax·schema·component semantics는 이를 구현·소비하는 code/package가 source of truth다. Knowledge는 구현 catalog나 manifest를 복제하지 않는다.
- storage / editing / mutation / publishing / presentation을 서로 다른 책임으로 취급한다.
- canonical content를 표현하기 위해 별도 DB가 필요하지 않으면 도입하지 않는다.

## 레포의 역할

| 레포 | 책임 |
|---|---|
| `oomia.github.io.engine` | md-like document의 선택적 mutation과 Docs-owned derived data producer behavior |
| `oomia.github.io.docs` | canonical content remote, shared Git revision history와 Site-consumed derived state의 preparation/persistence |
| `oomia.github.io` | Docs 입력을 실제 구현 계약에 따라 소비·렌더링·검증하고 전달 |
| `oomia.github.io.knowledge` | 공통 workflow·coordination·개발 기준·통합 목표·acceptance·Evidence linkage |

## Canonical content workspace

```text
Compatible authoring tool
          ↓
md-like document + frontmatter + assets
          ↓
      user commit
          ↓
      Docs revision
          ↓
       Site consumer
          ↓
        Live Site

optional Engine mutation ──→ same document workspace
```

Docs commit SHA가 공유·재현 가능한 canonical revision을 식별한다. Git history가 기본 revision/diff/rollback mechanism이다.

어떤 editor 구현을 사용할지는 이 경계를 바꾸지 않는다. 필요한 editor가 frontmatter를 포함한 동일 source를 관리할 수 있고 의미를 보존하면 충분하다. 실제 editor UI를 Site repository 안에 둘지, 별도 app으로 둘지 역시 구현 owner가 결정한다.

## Implementation source of truth

유효한 콘텐츠를 외부 planning 문서가 code에 강제하지 않는다.

- Markdown/MDX parser, frontmatter schema, component renderer와 실제 tests가 현재 Site 소비 능력을 정의한다.
- 외부 component package를 사용하면 해당 package와 Site integration이 component semantics의 원본이다.
- custom component가 필요하면 renderer와 authoring surface가 가능한 한 동일 package/codebase를 소비한다.
- editor API가 별도 component metadata 형식을 요구하면 얇은 adapter를 둘 수 있지만, adapter는 두 번째 semantics 원본이 아니다.
- Knowledge는 지원 component 목록, props schema, editor adapter 형식, manifest catalog를 소유하지 않는다.

코드가 계약을 충분히 표현하는 경우 별도 문서화를 요구하지 않는다. 문서는 제품 경계, 사용자가 관찰할 계약, 검증 방법처럼 코드만으로 찾기 어려운 정보를 설명한다.

## Engine boundary

문서 mutation의 기술 설계는 [Engine 수정 계약](https://github.com/ooMia/oomia.github.io.engine/blob/main/docs/content-modification-contract.md)이 소유한다. Agent 후처리를 포함한 선택 기능은 Docs commit이나 Site 소비의 필수 단계가 아니다.

선택적 canonical mutation과 Docs-owned derived preparation은 서로 다른 책임이다. Engine은 derived producer behavior를 소유하고, 그 실행·저장·정합성 수렴은 Docs가 소유한다.

## Publishing boundary

[Site 소비 계약](https://github.com/ooMia/oomia.github.io/blob/main/docs/content-consumption-contract.md)이 실제 입력·렌더링·component integration·publishability 검증을 소유한다.

- 입력 계약을 만족하는 사용자 작성 파일은 그대로 소비할 수 있다.
- Engine 후처리나 별도 projection은 공통 발행 선행 조건이 아니다.
- 통합 검수는 Docs revision, Site revision과 delivery result를 연결한다.
- Engine을 사용한 경우 실행 Evidence는 해당 Engine 기능 검수에 별도로 연결한다.

## Docs authoring completion and production snapshot

이 cross-repository invariant의 accepted change와 통합 Acceptance Criteria는 [Knowledge #67](https://github.com/ooMia/oomia.github.io.knowledge/issues/67)에서 추적한다. 이 규칙은 충돌하는 과거 release pin, manual preparation, all-success external-link batch 정책보다 우선한다. repository integrity, credential/security boundary와 canonical source 보존은 유지한다.

- Obsidian 등 authoring client의 Docs `main` push를 authoring 완료 이벤트로 취급한다. Docs workflow가 정상 실행되면 canonical normalization/validation 이후 Site가 실제 소비하는 Docs-owned derived state까지 정합하게 수렴해야 한다.
- Docs는 실제 Site code/import/workflow로 소비를 증명한 artifact를 coverage한다. 구체적인 파일·schema·trigger·algorithm은 owning repository의 contract/code/tests가 소유하며 Knowledge에 복제하지 않는다.
- derived process는 authored canonical Markdown/MDX bytes를 수정하지 않는다. canonical normalization과 선택적 mutation은 각자의 명시된 책임 경계를 유지한다.
- 한 external-link candidate의 source fetch 또는 summary provider failure는 해당 candidate의 unavailable evidence로 격리한다. 다른 candidates를 계속 처리하고 successful records를 보존·저장하며 URL별 warning을 관찰할 수 있어야 한다.
- authentication/protocol/schema/security/repository integrity와 artifact provenance 등의 systemic failure는 candidate fallback으로 숨기지 않는다. runner unavailable과 provider candidate unavailable을 구분한다.
- usable records와 candidate attempt evidence를 재사용하여 immediate repeat에서 불필요한 usage-bearing 작업을 피한다. unavailable retry의 trigger와 결과는 Engine/Docs가 명시한다.
- source identity가 맞지 않는 derived metadata/assets를 current artifact로 소비하거나 다른 source snapshot의 결과를 concurrent Docs `main`에 commit하지 않는다. optional metadata가 unavailable이면 Site의 authored-link 또는 preview fallback을 유지한다.
- Site production deployment는 시작 시 최신 Docs `main`을 하나의 immutable SHA로 한 번 resolve하고 그 exact snapshot의 canonical content와 Docs-owned metadata를 함께 build/deploy한다. snapshot이 consumer contract를 아직 만족하지 않으면 이를 성공으로 위장하거나 다른 SHA로 바꾸지 않는다.
- Site에 저장된 과거 Docs gitlink는 latest Docs production consumption을 차단하지 않는다. build 중 moving `main`을 다시 따라가지 않으며, 재현성은 실제로 resolve하여 소비한 Docs SHA로 확보한다.
- build cache identity, public `oomia:docs-revision`, CI/release Evidence는 실제 소비한 같은 Docs SHA를 가리킨다. Site build는 summary·inference provider나 외부 target page를 직접 호출하지 않는다.

각 owner의 PR/test/Actions Evidence로 구현을 검증하며, PR 검증·canonical integration·Docs 자동 preparation·production deployment의 완료를 구분한다. 과거 release/migration Evidence는 당시 revision 범위의 RECORD로 보존한다.

## Contract surfaces

| Surface | owner |
|---|---|
| 제품 수준 repository 역할·통합 경계 | Knowledge |
| 문서 mutation | Engine code + Engine contract |
| canonical content revision | Docs Git history |
| 실제 콘텐츠 소비 가능성·component semantics | Site code/packages + Site contract |
| authoring UI/editor integration | 실제 구현 repository의 code/docs |
| release acceptance·cross-repository Evidence linkage | Knowledge |

상호 링크는 원본 탐색을 위한 것이며 상대 runtime 실행을 요구하는 의존성을 뜻하지 않는다.

<!-- END SOURCE: docs/architecture.md -->


---

<!-- BEGIN SOURCE: docs/development-toolchain.md -->

# Development Toolchain — Vite+ / uv First

> **Authority:** GUIDANCE  
> **Owner:** project-wide toolchain defaults and tool-selection principles  
> **Scope:** Publishing Platform repositories using Node.js/JavaScript/TypeScript or Python tooling  
> **Read when:** choosing a repository toolchain, replacing overlapping tooling, or reviewing tool ownership

이 문서는 공통 **default와 선택 원칙**을 제공한다. exact runtime/tool version, command, config, CI job, hook, IDE setting과 migration state는 owning repository가 소유한다. repository-local 이유가 있으면 이 GUIDANCE와 다른 도구를 사용할 수 있다.

## Defaults

| Project type | Preferred default |
|---|---|
| Node.js / JavaScript / TypeScript | Vite+ (`vp`) first |
| Python | `uv` first |

같은 책임을 가진 도구를 단순 선호나 과거 습관 때문에 여러 기본값으로 유지하지 않는 편을 권장한다.

## Node / JS / TS

- Vite+가 제공하는 package management, static checks, test/build/task, environment, hook 기능은 가능한 한 `vp` command surface를 우선한다.
- framework/package 고유 command가 필요하면 owning repository가 명시적인 task/script로 노출하는 편이 좋다.
- Vite+와 같은 책임을 가진 Turbo, Husky, formatter/linter wrapper 등을 병행할 때는 실제 남아 있는 responsibility를 repository-local source에서 설명한다.
- runtime/package-manager/tool version은 repository-declared state로 재현 가능하게 유지한다.
- publish/deploy/Git mutation 같은 side-effect operation을 cacheable pure task와 같은 방식으로 취급하지 않는다.

현재 exact `vp` command, `vite.config.*`, package-manager pinning, hook/cache/CI setup은 owning repository README/config/workflow를 직접 확인한다.

## Python

- project metadata와 dependency declaration은 `pyproject.toml` 중심 구성을 우선한다.
- dependency synchronization, lock, add/remove, project command 실행은 `uv` interface를 우선한다.
- reproducible dependency state가 필요하면 repository-owned `uv.lock`을 사용하는 편이 좋다.
- Python/runtime requirement와 exact version은 owning repository 설정이 선언한다.
- `pip`, Poetry, Pipenv, Conda 등은 runtime/distribution 제약이 있을 때 선택할 수 있지만 같은 responsibility의 기본 project manager를 불필요하게 중복하지 않는다.

exact `uv` command, Python version, environment/CI setup은 owning repository가 소유한다.

## Shared heuristics

- **Single owner:** formatter, linter, task runner, package/project manager 같은 동일 concern을 여러 계층이 독립적으로 소유하지 않는다.
- **Reproducibility:** developer machine의 우연한 global environment보다 repository-declared state를 우선한다.
- **Repository-local application:** 공통 default의 실제 적용 상태는 repository code/config/docs에서 확인한다.
- **Explicit deviation:** default와 다른 선택은 기술적 이유와 verification 방법이 repository-local source에서 이해 가능하도록 한다.
- **Side-effect boundary:** build/check와 publish/deploy/Git mutation을 구분한다.

## Current implementation references

- Engine: [README](https://github.com/ooMia/oomia.github.io.engine/blob/main/README.md)
- Site: [README](https://github.com/ooMia/oomia.github.io/blob/main/README.md)
- Docs: repository workflow/config가 실제 content preparation과 runner/tool usage를 소유한다.

위 링크는 **current implementation lookup**이며 이 GUIDANCE의 Evidence나 강제 조건이 아니다.

## External references

- Vite+: https://viteplus.dev/guide/
- uv: https://docs.astral.sh/uv/

<!-- END SOURCE: docs/development-toolchain.md -->


---

<!-- BEGIN SOURCE: docs/repository-design.md -->

# Repository Design

> **Authority:** POLICY  
> **Owner:** cross-repository path semantics, repository/document ownership, policy interpretation and change coordination, and source/generated-state boundaries  
> **Scope:** Publishing Platform repository structure, canonical policy ownership, and policy discovery/change  
> **Read when:** choosing repository structure, finding or interpreting policy, or adding/changing/removing a canonical rule  
> **Enforced by:** repository review and owning repository code/config; exact framework/package layout remains repository-local

이 문서는 repository마다 같은 경로 이름이 서로 다른 의미를 갖거나, 같은 concern의 owner가 여러 위치로 분산되는 것을 방지한다. 정책을 발견·해석·변경할 때도 같은 ownership 경계를 사용한다. 구조 선택에 대한 best practice는 같은 reference unit에서 **GUIDANCE**로 구분한다.

## POLICY — Common repository scheme

경로를 사용한다면 다음 의미를 유지한다. 모든 repository가 모든 경로를 만들 필요는 없다.

| Path | Shared meaning |
|---|---|
| `docs/` | 해당 repository가 소유하는 설계·계약·reference 문서 |
| `apps/` | 독립적으로 실행·배포되는 program/runtime entrypoint |
| `packages/` | 실제 재사용·dependency/API boundary를 가진 library |
| `tools/` | product runtime 밖의 repository development tool/generator |
| `scripts/` | repository operation을 실행하는 작은 script entrypoint |
| `templates/` | 반복 생성하는 문서·artifact의 입력 형상 |
| `schemas/` | 해당 repository가 소유하는 machine-readable contract |
| `config/` | 해당 repository가 소유하는 declarative setting/registry |
| `tests/` | owning code/contract의 verification 및 fixture; app/package 내부에도 같은 의미 |
| `.github/` | GitHub automation과 GitHub-specific configuration |
| `.vite-hooks/` | repository-owned Vite+ Git hook |
| `dist/` | source에서 재생성되는 build/delivery/generated artifact |

- 같은 path를 repository마다 다른 semantic role로 재정의하지 않는다.
- 새 cross-repository common path가 필요하면 이 POLICY에서 의미를 먼저 정의한다.
- framework-required subdirectory와 실제 package composition은 owning repository가 소유한다.
- `ooMia/oomia.github.io.docs`라는 repository 이름과 각 repository의 `docs/` path는 별개다. content repository라는 이유로 `docs/` 의미를 canonical article tree로 바꾸지 않는다.
- `.github/ISSUE_TEMPLATE/`을 사용하는 repository는 실제 template 파일, frontmatter, marker, section wording과 ordering을 **그 repository의 구현 책임**으로 소유한다.
- cross-repository requirement는 특정 template 파일 형상이 아니라 Planning Model (`docs/planning-model.md`)의 Issue completion semantics다. 다른 repository의 template을 scaffold 시작점으로 복사할 수 있지만 materialize된 뒤에는 destination repository가 그 파일을 소유한다.
- repository-local contract가 별도로 요구하지 않는 한 `.github/ISSUE_TEMPLATE/`의 부재 자체를 project-wide policy violation으로 해석하지 않는다.

## POLICY — Ownership boundaries

- Knowledge의 `docs/`는 project-wide coordination/policy/reference를, implementation repository의 `docs/`는 해당 implementation이 소유하는 technical contract/reference를 둔다.
- 여러 repository가 같은 technical semantics를 소비해도 계약 전체를 자동으로 Knowledge가 소유하지 않는다. 실제 semantic owner를 하나 정하고 다른 repository는 그 원본을 참조한다.
- 같은 concern의 configuration source를 여러 위치에 복제하지 않는다. repository-wide shared config, framework/runtime config, CI, repository-local exception은 각각 명시적인 owner를 갖는다.
- generated/local/runtime state를 canonical source와 혼동하지 않는다. `dist/`, caches, temporary workspace, container state, credentials 같은 값은 source-of-truth가 아니다.
- canonical content는 Engine repository의 generated output이 아니라 external/shared Docs workspace와 its Git revision이 소유한다.
- repository-specific runtime, command, branch topology, tool version, framework API는 owning repository가 소유한다.

작업별 canonical source routing은 CONTEXT (`CONTEXT.md`), toolchain defaults는 Development Toolchain (`docs/development-toolchain.md`), integration rules는 Git Workflow (`docs/git-workflow.md`)이 소유한다.

## POLICY — Document authority

문서의 Authority는 내용을 어떤 강도로 해석하는지 나타낸다. 파일 위치나 이름만으로 적용 범위와 우선순위를 정하지 않는다.

| Authority | 의미 |
|---|---|
| `POLICY` | project/repository가 해당 Scope에서 준수해야 하는 invariant, contract, normative meaning |
| `GUIDANCE` | 공통적으로 적용되는 default, best practice, caution, heuristic; 구체적 이유가 있으면 일탈할 수 있음 |
| `REFERENCE` | 사용법, 현재 interface, 상세 설명, lookup material; 독립적인 normative force를 만들지 않음 |
| `RECORD` | revision-scoped Evidence, historical provenance, completed migration/release snapshot; 현재 정책을 정의하지 않음 |

Machine-readable schema, workflow/action/test, code/config, live GitHub Project/Issue/PR state는 prose Authority와 별개의 operational source다. 문서는 이들을 설명하거나 연결할 수 있지만 실제 live state나 executable behavior를 대신하지 않는다.

Knowledge 문서의 header·작성 형식·renewal과 generated bundle은 Knowledge Maintenance (`docs/maintenance.md`)가 소유한다. 해당 repository-local 형식을 다른 repository의 필수 문서 형식으로 확대하지 않는다.

## POLICY — Policy discovery and interpretation

- repository-local Agent 지침은 Knowledge CONTEXT (`CONTEXT.md`)와 해당 repository의 local 원본으로 연결한다. 공통 specialist policy나 변하기 쉬운 기능·작업 상태를 진입점에 복제하지 않는다.
- 작업에 필요한 규칙은 Authority, 적용 Scope와 semantic owner를 함께 확인한다. Knowledge의 공통 `POLICY`가 정한 경계 안에서 owning repository가 local contract와 구현 방법을 구체화한다.
- local 구체화는 공통 `POLICY`와 모순되는 규칙을 암묵적으로 허용하지 않는다. 반대로 공통 문서의 존재만으로 repository-local 구현 재량이나 `GUIDANCE`를 의무로 바꾸지 않는다.
- `GUIDANCE`에서 벗어나는 선택에 별도 예외 승인을 요구하지 않는다. 이유와 영향이 작업 판단에 중요하면 기존 Issue·PR 등에서 설명한다.
- 코드와 계약이 다르면 현재 동작과 의도된 동작의 불일치로 구분한다. 구현의 존재나 배포 사실 자체를 정책 변경의 승인 근거로 해석하지 않는다.
- 과거 `RECORD`, 미병합 제안, generated bundle이나 배포 사본의 설명은 현재 canonical policy와 구분한다. 현재 상태에 의존하는 판단에는 해당 owning source와 필요한 live state를 확인한다.
- 같은 Scope의 `POLICY`가 충돌하거나 적용 의미가 불명확하면 현재 원본과 승인된 변경 범위를 확인한다. 그 뒤에도 남는 사용자 결정과 진행 가능한 범위를 나누는 행동은 Agent Conventions (`docs/agent-conventions.md`)을 따른다.

## POLICY — Policy changes

정책을 추가·수정·삭제할 때는 원본 문장뿐 아니라 영향을 받는 consumer와 참조까지 같은 변경 범위로 검토한다.

1. **변경 의미와 승인 범위:** 설명·링크·중복 정리인지 의무·계약·소유권이 달라지는 변경인지 구분한다. 검토 요청이나 Agent 제안을 확정 정책으로 승격하지 않는다. 이미 승인된 범위는 진행하며, 기존 정책과 승인으로 결정할 수 없는 의미 있는 선택만 Agent Conventions (`docs/agent-conventions.md`)에 따라 확인한다.
2. **원본과 영향:** 실제 semantic owner를 수정한다. 영향을 받는 참조 문서와 소비하는 contract/schema/code/config/test/automation을 필요한 범위에서 찾는다. 여러 repository가 관련된다는 이유만으로 기술 계약을 Knowledge로 옮기거나 복제하지 않는다.
3. **적용과 전환:** owner와 영향을 받는 consumer를 맞춘다. 동시에 적용할 수 없으면 적용 범위·전환 조건·남은 작업을 기존 Issue·PR 등 owning work에 명시하고 완료된 범위를 구분한다.
4. **폐기와 생성물:** 더 이상 현재 규칙이 아닌 문장·중복·진입 링크를 정리하고, 영향을 받는 generated artifact는 해당 owner의 생성 절차로 갱신한다. 필요한 과거 근거는 Git history와 revision이 고정된 Evidence로 찾을 수 있게 한다. 삭제된 정책을 다른 문서에서 계속 현재 규칙으로 안내하지 않는다.
5. **검증:** 변경에 맞는 문서·링크·생성물 검증과 영향을 받은 동작 검증을 구분한다. 설명 정리만으로 runtime 검증이나 모든 repository 조사를 요구하지 않는다. 완료·Evidence의 의미는 Planning Model (`docs/planning-model.md`)을 따른다.

이 절차는 별도 정책 목록·결정 원장이나 일괄 형식 변경을 요구하지 않는다. canonical owner, 기존 Issue·PR와 Git history의 역할을 유지한다.

## GUIDANCE — Package and directory boundaries

새 boundary는 미리 추측하기보다 실제 responsibility/dependency가 생겼을 때 만든다.

### Apps, packages, and tools

`apps/*`가 적합한 신호:

- 독립적으로 실행하거나 배포할 수 있다.
- process/container/UI/CLI 같은 runtime entrypoint가 있다.
- 다른 app과 lifecycle이 분리된다.

`packages/*`가 적합한 신호:

- 둘 이상의 실제 consumer가 있다.
- 독립 dependency/API boundary가 중요하다.
- 별도 unit contract로 검증하는 편이 명확하다.
- artifact로 pack/publish할 실제 가능성이 있다.
- execution context를 분리할 필요가 있다.

`tools/*`는 product runtime 밖의 generator, migration helper, fixture/evidence utility, local diagnostic 등에 적합하다.

파일 수가 많아졌다는 이유만으로 package를 만들지 않는다.

### Package-light by default

workspace 사용 자체와 package proliferation을 구분한다. 처음부터 `core`, `utils`, `infra`, `shared` 같은 추상 경계를 예측해 만들기보다 실제 consumer/contract가 생길 때 capability 기반 이름을 부여한다.

catch-all 이름 자체가 금지되는 것은 아니지만 “어떤 dependency boundary를 소유하는가?”에 명확히 답할 수 있어야 한다.

### Dependency direction and versions

- dependency는 consumer → provider 관계가 source/config에서 명시적으로 드러나게 한다.
- task ordering을 표현하려고 가상의 dependency graph를 만들지 않는다.
- cycle이 생기면 task-runner 설정으로 숨기기보다 boundary를 재검토한다.
- 여러 package가 동일 compatibility policy를 실제로 공유하면 version constraint를 한 곳에서 관리하는 편을 우선한다.
- 한 consumer만 사용하는 dependency까지 공통 registry로 끌어올리지 않는다.

exact package-manager/catelog/lockfile 방식은 Development Toolchain (`docs/development-toolchain.md`)과 owning repository config가 소유한다.

### Root responsibility

workspace root는 orchestration/configuration boundary로 두고 product business logic의 기본 owner로 사용하지 않는 편을 권장한다.

적절한 root concern은 workspace metadata, shared compiler/tool config, repository-wide tasks, package-manager policy, CI/hook integration 등이다.

### Co-location and execution context

코드는 소비 책임과 가까이 둔다. 작은 package에 layer directory를 미리 만들기보다 책임이 실제로 분리될 때 이름을 부여한다.

directory/package 분리를 고려할 신호:

- host filesystem / Git capability
- container/process runtime
- pure validation/domain logic
- child process execution
- browser/editor integration
- Site verification adapter처럼 실행 권한·환경이 다른 context

기술 패턴 이름보다 “어디에서 실행되고 어떤 capability를 허용하는가?”를 우선한다.

### Tests

test는 가능한 한 owning code/contract와 가까이 둔다.

- unit/package integration → owning app/package
- cross-repository/system integration → 명확한 integration/e2e owner
- fixture → 해당 test owner와 가까운 위치

root `tests/` 하나에 모든 레벨의 test를 모으거나 실제 content corpus와 regression fixture의 역할을 섞지 않는 편을 권장한다.

## GUIDANCE — Boundary checklist

새 directory/package를 만들기 전에 확인한다.

1. 독립 runtime인가?
2. 둘 이상의 실제 consumer가 있는가?
3. dependency/API boundary가 필요한가?
4. 별도 test/build/release lifecycle이 있는가?
5. 기존 owner 안에 두면 실제 문제가 생기는가?

대부분 아니면 새 package가 문제를 줄이기보다 새 owner를 늘릴 가능성이 높다.

새 tool 선택은 Development Toolchain (`docs/development-toolchain.md`)이 소유한다. implementation 시작 방식과 green scaffold는 Implementation Practices (`docs/implementation-practices.md`)가 별도 reference unit으로 소유한다.

## Composition

이 문서는 **repository structure와 canonical policy ownership/해석/변경** 판단의 reference unit이다. 필요한 section부터 읽는다.

- Knowledge 전용 문서 형식·bootstrap guard·bundle materialization은 Knowledge Maintenance (`docs/maintenance.md`)를 읽는다.
- 정책 불일치에서의 사용자 결정·진행 범위는 Agent Conventions (`docs/agent-conventions.md`)를 읽는다.
- toolchain 선택만 필요하면 Development Toolchain (`docs/development-toolchain.md`)을 직접 읽는다.
- 이미 구조가 정해진 Issue 구현을 시작할 때는 Implementation Practices (`docs/implementation-practices.md`)를 직접 읽는다.
- branch/PR/release integration은 Git Workflow (`docs/git-workflow.md`)을 직접 읽는다.
- technical API/runtime contract는 owning repository docs/code를 읽는다.

서로 독립적으로 참조되는 concern을 이 문서에 단순히 “engineering”이라는 이유로 합치지 않는다.

<!-- END SOURCE: docs/repository-design.md -->


---

<!-- BEGIN SOURCE: docs/implementation-practices.md -->

# Implementation Practices

> **Authority:** GUIDANCE  
> **Owner:** cross-repository implementation-start and short feedback-loop practices  
> **Scope:** implementation work after Outcome, owner, and acceptance boundary are sufficiently defined  
> **Read when:** starting an Issue implementation, preparing the first integration slice, or deciding how much to implement before verification

이 문서는 구현을 시작하고 검증 가능한 작은 변화로 진전시키는 **권고 방식**을 소유한다. lifecycle 의미는 Planning Model (`docs/planning-model.md`), branch/PR integration은 Git Workflow (`docs/git-workflow.md`), repository structure는 Repository Design (`docs/repository-design.md`), exact commands와 runtime/tooling은 Development Toolchain (`docs/development-toolchain.md`)이 소유한다.

## Green scaffold

Issue-linked implementation의 첫 slice는 완성 구현보다 **실행 가능한 최소 구조와 dependency boundary**를 먼저 연결하는 방향을 권장한다.

- 핵심 flow를 실제 entrypoint까지 연결한다.
- 아직 사용자 정책이나 domain decision이 필요한 custom logic은 명시적인 `TODO` placeholder로 남길 수 있다.
- 최소 contract test는 통과 가능한 상태를 유지한다.
- 의도적인 red scaffold는 failing test 자체가 Outcome이거나 사용자가 명시적으로 요청한 경우에만 사용한다.
- 첫 update는 가능한 한 하나의 응집된 변화로 유지한다.
- scaffold는 착수 방식일 뿐 최종 Acceptance Criteria나 Definition of Done을 약화하지 않는다.

## Feedback loop

수정 비용과 검증 가능성에 따라 generation과 verification의 순서를 조절한다.

- 생성 이후 수정이 어렵다면 필요한 context와 constraint를 먼저 확보하고 첫 결과의 정확도를 높인다.
- 수정이 쉽다면 과도한 선행 설계보다 **generate → verify → feedback → revise**의 짧은 반복을 사용한다.
- prototyping과 초기 integration slice에서 여러 합리적인 대안이 있다면, Agent는 구현·검증·수정이 쉬운 **개발 친화적이고 가역적인 선택**을 우선 추천한다. 이는 장기 architecture나 project-wide POLICY를 의미하지 않으며, 반복되는 필요와 Evidence가 생길 때만 durable rule로 승격한다.
- 발견된 불일치에 실제 조치를 취할 수 없는 검사를 반복적으로 추가하지 않는다.
- 주변 metadata 검사를 본 Outcome의 blocker로 만들지 않는다. 단, completion claim에 필요한 Evidence는 생략하지 않는다.
- 검증 실패가 implementation assumption을 깨뜨리면 더 많은 코드를 쌓기 전에 owner contract와 boundary를 다시 확인한다.

## Composition

이 GUIDANCE는 다른 owner를 대체하지 않는다.

- 구현이 시작되었는지와 Status 의미 → Planning Model (`docs/planning-model.md`)
- branch/PR/integration path → Git Workflow (`docs/git-workflow.md`)
- package/directory/dependency boundary → Repository Design (`docs/repository-design.md`)
- toolchain default와 repository-local command → Development Toolchain (`docs/development-toolchain.md`)
- user↔Agent approval/resume/tool semantics → Agent Conventions (`docs/agent-conventions.md`)

작업이 이미 명확한 repository structure 안에서 진행된다면 이 문서만 직접 읽고 Repository Design을 추가로 읽지 않아도 된다. 반대로 package/directory boundary만 검토하는 작업은 이 문서를 읽을 필요가 없다. 이 독립 retrieval 경계가 이 문서를 별도 reference unit으로 유지하는 이유다.

<!-- END SOURCE: docs/implementation-practices.md -->


---

<!-- BEGIN SOURCE: docs/maintenance.md -->

# Knowledge Maintenance

> **Authority:** POLICY  
> **Owner:** Knowledge repository maintenance  
> **Scope:** canonical Knowledge documents, Knowledge bootstrap/routing surfaces, and generated context maintenance  
> **Read when:** creating, editing, reviewing, or restructuring Knowledge documentation  
> **Enforced by:** document review, owner-source discipline, repository automation, and live GitHub integration rules where applicable

이 문서는 `ooMia/oomia.github.io.knowledge` **자체를 수정·유지하는 방법과 Knowledge canonical document의 semantic quality 기준**을 소유한다. 공통 Authority 의미·정책 해석·변경 절차는 Repository Design (`docs/repository-design.md`)을 따른다. 아래의 문서 형식과 materialization 절차는 Knowledge 전용이며, 제품·planning·Git workflow 같은 다른 concern의 의미를 다시 정의하지 않는다.

이 문서에서 대문자 `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`는 [BCP 14 / RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)와 [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)에 따른 requirement level로 사용한다. 해당 의미는 대문자로 표기한 경우에만 적용한다.

## Document authority

Authority의 기본 의미와 operational source의 경계는 Repository Design의 Document authority (`docs/repository-design.md`)가 소유한다.

문서는 주된 Authority 하나를 **MUST** 가진다. Authority purity 자체는 문서 분리 기준이 아니다. 문서 경계는 아래의 **reference unit** 원칙을 우선하며, 같은 작업에서 함께 소비되는 짧은 subordinate 내용은 다른 Authority라도 같은 문서에 둘 수 있다. 주된 Authority와 다른 subordinate section은 heading에서 그 강도를 명시한다(예: `## GUIDANCE — Package boundaries`).

## Document contract

Knowledge canonical specialist document는 제목 바로 아래에 다음 4줄 semantic header를 **MUST** 사용한다. 이것이 renewal에서 의도적으로 고정하는 최소 Markdown syntax다.

```md
> **Authority:** POLICY
> **Owner:** ...
> **Scope:** ...
> **Read when:** ...
```

본문 heading과 절 구성은 고정하지 않는다. 이 header는 다음 질문에 즉시 답하기 위한 contract다.

| Field | 질문 |
|---|---|
| **Authority** | 이 문서는 `POLICY / GUIDANCE / REFERENCE / RECORD` 중 어떤 강도로 읽어야 하는가? |
| **Owner** | 이 정보의 단일 semantic owner는 누구인가? |
| **Scope** | 어떤 repository, workflow, product boundary, revision 또는 task에 적용되는가? |
| **Read when** | 어떤 작업에서 이 문서를 working set에 가져와야 하는가? |

필요할 때 class별 field를 추가한다.

- `POLICY`: 실제 enforcement owner가 있으면 **Enforced by**를 둔다.
- `REFERENCE`: 현재 behavior가 code/config/live state에 있으면 **Source of truth**를 둔다.
- `RECORD`: 검증·역사 범위를 고정하기 위해 **Evidence scope** 또는 동등한 revision/time boundary를 둔다.
- `GUIDANCE`: 별도 필수 확장 field는 없다.

Knowledge의 README, AGENTS, CONTEXT 같은 root surface도 이 4줄 header를 사용한다. root surface의 본문은 routing 비용을 낮추는 것이 우선이며 specialist policy를 재서술하지 않는다.

## Renewal migration

이 contract는 renewal의 목표 상태이며 기존 문서에 header만 일괄 추가하기 위한 규칙이 아니다.

- 새 canonical specialist document는 이 contract를 **MUST** 따른다.
- 기존 문서의 Authority, Owner, Scope 또는 retrieval boundary를 실질적으로 변경할 때는 같은 변경에서 contract를 **MUST** 명시한다.
- 아직 renewal되지 않은 기존 문서는 다음 관련 renewal에서 semantic boundary와 함께 분류한다. header가 없다는 이유만으로 현재 의미를 무효로 보지 않는다.
- migration은 metadata 추가만 수행하지 않고 Owner / Necessity / Duplication / Retrieval / Executability 검토와 함께 진행한다.


## Structure by authority

동일한 Authority의 문서는 비슷한 **해석 순서**를 제공해야 한다. 아래는 content frame이며 exact heading 이름이나 모든 절의 존재를 강제하지 않는다.

### POLICY

기본 순서:

1. scope / applicability
2. normative requirements
3. ownership / source-of-truth boundary
4. enforcement / verification
5. exception 또는 reference가 실제로 필요할 때만 추가

`POLICY`에서 BCP 14 keyword는 강제력을 구분할 필요가 있을 때만 **SHOULD** 사용한다. normative requirement는 가능하면 **하나의 독립적인 rule을 하나의 list item에** 표현해 review와 permalink reference가 쉬워지게 한다. 물리적인 한 줄 길이 자체를 강제하지 않는다. 예제는 requirement와 명확히 분리하고, concrete tool/repository example이 normative rule처럼 읽히지 않도록 한다.

### GUIDANCE

기본 순서:

1. scope / intended use
2. recommendations
3. rationale / trade-offs
4. examples / counterexamples
5. references when useful

`GUIDANCE`는 BCP 14 대문자 keyword로 독립적인 normative force를 만들지 않는다. 권고에서 벗어나는 경우 이유와 결과를 이해할 수 있게 작성하되 예외 승인을 정책 절차처럼 만들지 않는다.

### REFERENCE

기본 순서:

1. purpose / lookup scope
2. current interface, command, schema, mapping, or procedure
3. source of truth / freshness boundary
4. examples
5. limitations / verification when relevant

`REFERENCE`는 current code/config/live state를 복제하는 두 번째 원본이 되어서는 안 된다.

### RECORD

기본 순서:

1. status / historical or revision scope
2. Evidence
3. findings / outcome
4. limitations
5. related current canonical sources

`RECORD`의 claim은 명시된 Evidence scope를 넘어 현재 상태로 확장하지 않는다.

## Document boundaries and reference units

문서의 1차 분리 기준은 **독립적인 reference/retrieval 단위인가**이다.

- 두 concern이 서로 다른 작업에서 독립적으로 참조된다면 separate document로 유지한다.
- A 작업이 B→C를 읽더라도 다른 작업이 B만 읽는다면 B와 C를 단순히 자주 같이 등장한다는 이유로 합치지 않는다.
- 반대로 별도의 독립 retrieval path가 없고 동일 task에서 거의 항상 함께 소비된다면, semantic owner·change cadence·size를 함께 검토해 통합할 수 있다.
- POLICY와 GUIDANCE의 강도 차이만으로 파일을 분리하지 않는다. 같은 reference unit이면 dominant Authority 아래 subordinate section을 명시적으로 표시할 수 있다.
- independent retrieval value가 생기면 section을 새 document로 분리하고 CONTEXT/routing에서 직접 참조한다.
- 문서 수를 줄이는 것 자체가 목표가 아니다. composition 시 불필요한 context를 읽지 않으면서 owner를 쉽게 조합할 수 있는 구조가 목표다.

이 원칙은 GitHub permalink를 활용한 section/rule reference와 양립한다. line-level permalink 편의를 위해 의미를 잘못된 file boundary로 쪼개지는 않는다.

## Bootstrap guards

Bootstrap/router surface에는 specialist policy를 요약해서 쌓지 않는다. 다만 routing 전에 알아야 하는 규칙은 짧은 guard로 반복할 수 있다.

어떤 규칙을 README/AGENTS/CONTEXT에 의도적으로 재서술하려면 다음을 모두 만족해야 한다.

1. **Pre-routing prerequisite** — specialist owner를 읽기 전에 행동에 영향을 줄 수 있다.
2. **Cross-cutting applicability** — 하나의 특정 workflow가 아니라 여러 task에 적용된다.
3. **Early-failure consequence** — 미준수 시 잘못된 remote mutation, 거짓 current-state/Evidence claim, ownership/security 침범, 복구하기 어려운 context loss가 발생할 수 있다.
4. **Stability** — 특정 branch, runner, command, current implementation에 쉽게 묶이지 않는다.
5. **Not hard-enforced** — 상위 system/tool boundary가 이미 완전히 막는 규칙을 단순히 반복하지 않는다.
6. **Compressibility** — owner policy를 복제하지 않고 한두 문장과 링크로 표현할 수 있다.

하나라도 만족하지 못하면 bootstrap에 복제하지 않고 owner로 routing한다.

## Canonical document quality

Knowledge 문서를 만들거나 수정할 때 다음 질문으로 내용 경계를 검토한다.

- **Owner** — 이 정보의 단일 canonical owner가 이 문서가 맞는가?
- **Necessity** — project-wide invariant인가, 공통 Guidance인가, 단순 example/reference인가?
- **Duplication** — 다른 owner의 의미를 다시 정의하고 있지 않은가?
- **Retrieval** — 이 concern이 필요하지 않은 Agent도 읽어야 하는가, 필요할 때 routing할 수 있는가?
- **Executability** — prose가 의미를 소유해야 하는가, schema/workflow/test/code/live state가 enforcement 또는 current truth를 소유해야 하는가?

이 평가는 문서에 다섯 개의 고정 heading을 만들기 위한 것이 아니다. 유사한 성격의 문서가 같은 Authority contract와 content frame으로 해석되도록 하기 위한 review 기준이다.

## 수정 절차

1. CONTEXT (`CONTEXT.md`)에서 현재 작업에 필요한 canonical source를 찾는다.
2. 정책을 추가·수정·삭제할 때는 Repository Design의 Policy changes (`docs/repository-design.md`)를 따른다. Knowledge 원본의 Authority/Owner/Scope와 위 semantic quality 기준을 함께 검토한다.
3. 아직 실행 범위가 약하지만 다시 볼 가치가 있는 제품/cross-repository 관심사는 Project #11 Draft Item으로, Evidence가 필요한 불확실성은 Investigation Issue로, accepted delta는 Change Issue로 추적한다. 별도 prose ledger를 두 번째 lifecycle owner로 만들지 않는다.
4. 구현 상태나 완료 Evidence를 바꾸려면 owning repository의 live code, Issue, PR, workflow/deployment 결과를 확인한다.
5. 필요하면 로컬에서 `python3 scripts/bundle.py`를 preflight로 실행한다. PR에서는 repository automation이 동일 generator로 tracked bundle을 materialize하고 재현성을 검증한다.
6. 영향을 받는 Knowledge routing·참조·폐기 문장과 generated bundle을 확인하고, 최종 diff가 하나의 명확한 semantic 변화로 읽히며 위 Authority/Owner/Scope 경계를 보존하는지 확인한다.

## 작업 상태

- 다음 세션까지 이어져야 하는 실행 상태는 GitHub Project #11, Issue, PR 또는 owning repository Evidence에 남긴다.
- 별도 handoff 파일이나 세션 로그를 현재 상태의 원장으로 유지하지 않는다.
- 과거 변경 근거가 필요하면 Git history와 immutable Evidence를 사용한다.

## Issue / PR

- Issue의 cross-repository completion semantics는 Planning Model (`docs/planning-model.md`)이 소유한다. 각 repository의 `.github/ISSUE_TEMPLATE/`은 그 semantics를 GitHub authoring surface로 materialize하는 repository-local implementation이다.
- Knowledge repository의 현재 local implementation은 [Change template](https://github.com/ooMia/oomia.github.io.knowledge/blob/main/.github/ISSUE_TEMPLATE/change.md)과 [Investigation template](https://github.com/ooMia/oomia.github.io.knowledge/blob/main/.github/ISSUE_TEMPLATE/investigation.md)을 제공한다. 이 파일 형상·marker·section ordering을 다른 repository에 cross-repository contract로 강제하지 않는다.
- Issue의 operational metadata는 GitHub Project/native fields가 소유하며 body에 현재값을 중복 기록하지 않는다.
- branch/PR/lifecycle 의미는 Planning Model (`docs/planning-model.md`), Project Orchestration (`docs/project-orchestration.md`), Git Workflow (`docs/git-workflow.md`)을 따른다.

## Generated context bundle

`dist/CONTEXT-BUNDLE.md`는 canonical Knowledge 문서에서 재생성하는 **tracked but non-canonical generated transport artifact**다.

- repository source에 직접 접근할 수 있으면 CONTEXT (`CONTEXT.md`) routing을 따라 필요한 canonical source를 직접 읽는다.
- bundle은 repository 접근이 없거나 단일 파일로 Chat/context를 전달해야 할 때 사용하는 **semantic context transport**이며, routing이나 live Project/Issue/PR state를 대체하지 않는다.
- bundle은 `AGENTS.md`, embedded `CONTEXT.md`, 그리고 routed canonical specialist documents를 포함한다. repository browsing용 landing인 `README.md`는 bundle preamble/CONTEXT와 역할이 중복되므로 transport source에서 제외한다.
- template, registry, workflow, schema, config 같은 non-bundled operational source를 bundle에 복제하지 않는다. bundled document가 exact operational artifact를 요구하면 relative pseudo-path가 아니라 owning repository의 explicit URL을 사용하고, exact lookup에는 repository access가 필요함을 전제로 한다.
- bundle 내부에서도 embedded `CONTEXT.md`를 router로 사용하고 필요한 source section만 읽는다. `AGENTS.md`는 bundle-only Agent에게 pre-routing guard를 제공한다.
- bundle을 직접 수정하지 않는다. 내용이 잘못되면 canonical source 또는 `scripts/bundle.py`를 수정한다.
- same-repository PR에서 canonical Markdown 또는 generator가 바뀌면 GitHub-hosted automation이 bundle을 재생성한다. 결과가 달라지면 automation은 PR source branch의 `dist/CONTEXT-BUNDLE.md`만 GitHub-Verified commit으로 materialize한다.
- `main`에서는 동일 generator를 read-only로 다시 실행해 committed bundle과 canonical sources의 일치를 검증한다.

## Default branch integration

Knowledge repository의 default/canonical branch는 `main`이다. 이 절은 Git Workflow (`docs/git-workflow.md`)의 공통 invariant를 Knowledge에 구체화한 repository-local POLICY다.

- `main`으로의 일반 변경은 Pull Request를 통해서만 통합한다. direct push는 정상 integration path로 사용하지 않는다.
- `main`은 linear history를 유지한다. merge commit은 허용하지 않으며 squash/rebase처럼 선형 history를 보존하는 integration만 사용한다.
- 이 제한은 Knowledge의 default branch에 대한 repository-local specialization이며, 다른 repository의 merge method를 공통으로 제한하지 않는다.
- generated bundle automation은 `main`을 직접 수정하지 않고 PR source branch만 수정한다.
- **Signed commits는 향후 hardening 목표다.** 현재 `Require signed commits`는 비활성화되어 있으며, Chat 세션에서 GitHub connector의 일반 file-write commit이 Verified 경로를 갖출 필요성이 생길 때 다시 검토한다. 현재 integration invariant로 간주하지 않는다.
- owner/admin emergency bypass semantics는 현재 정책 범위에 포함하지 않는다.

문서 정책과 live enforcement를 구분한다. 현재 live ruleset은 default branch에 PR-required, linear history, deletion protection, non-fast-forward protection을 적용한다. 기존 history의 unsigned/merge commits는 rewrite하지 않는다.

## 문서 경계

- Knowledge는 공통 semantics, project-wide POLICY와 필요한 cross-repository GUIDANCE를 소유한다.
- repository-specific runtime, workflow, API, token, runner, branch topology와 구현 상세는 owning repository가 소유한다.
- 새 문서는 새로운 semantic owner 또는 독립적인 retrieval value가 필요할 때만 만든다.
- 편의를 위한 요약·bundle·index는 canonical source를 대체하지 않는다.

<!-- END SOURCE: docs/maintenance.md -->


---

<!-- BEGIN SOURCE: docs/planning-model.md -->

# Planning Model

> **Authority:** POLICY  
> **Owner:** Project planning units, lifecycle meaning, completion, and Evidence semantics  
> **Scope:** Publishing Platform Project #11 Items and repository Issues across the owning repositories  
> **Read when:** creating or activating work, interpreting Status/Iteration, deciding completion, or evaluating Evidence  
> **Enforced by:** live Project #11 fields and repository Issue/PR state; materialization behavior is owned by Project Orchestration

## Planning units

| Concept | Meaning |
|---|---|
| Release Goal | 릴리스가 달성할 제품 상태 한 문장. 기술·작업 나열은 Product Boundary로 분리한다. |
| Product Boundary | 해당 릴리스에 필요한 capability와 제외 범위. 구현 순서가 아니다. |
| Iteration Goal | 이번 Iteration에서 달라질 가장 중요한 상태 한 문장. |
| Iteration Commitment | Goal을 위해 선택한 Item 집합. |
| Project Item | 독립적으로 검증 가능한 하나의 변화(delta). |
| Repository Issue | 해당 결과를 실현하는 특정 repository의 실행 단위. |

이전 Item을 다음 release용으로 복제하지 않고 새로 달라지는 결과만 Item으로 만든다. Iteration과 제품 release는 별도 planning axis이며, release association이 실제 운영 요구가 되기 전까지 각 Item의 필수 custom field로 복제하지 않는다.

## Item and Issue completion model

Project Item은 **Outcome / Acceptance Criteria / Evidence**로 완료 가능성을 설명한다. Repository가 작업의 1차 영역을 제공하고 Work Type이 Issue 전체의 주된 delta를 분류한다. Work Type과 Labels는 Work Classification (`docs/work-classification.md`)이 소유한다.

불확실한 작업은 Draft로 포착한다. repository owner와 실행 범위가 분명한 작업은 Repository Issue로 구체화한다. cross-repository coordination 자체가 결과라면 억지로 하나의 repository에 귀속하지 않고 Project Item으로 유지할 수 있다.

Repository Issue는 사용하는 GitHub template 형식과 무관하게 자신의 **completion contract**를 읽을 수 있게 해야 한다.

- **Outcome** — 이 Issue가 완료되면 무엇이 달라지거나 무엇을 알게 되는가.
- **Acceptance Criteria** — Outcome 충족 여부를 관찰 가능하게 판정하는 기준.
- **Evidence boundary** — 완료 주장을 어떤 code, test, PR/commit, workflow/deployment result, immutable document/permalink 등으로 검증할 것인가.

완료 모델은 다음 두 유형으로 구분한다.

| Completion model | Requirement |
|---|---|
| Change | canonical 또는 observable state가 의도대로 달라지고 Acceptance Criteria와 Evidence로 검증된다. |
| Investigation | 질문·불확실성에 대해 판단 기준과 재현 가능한 Evidence를 확보하고 결론을 남긴다. |

Investigation에서 production 또는 normative change가 필요하다는 결론이 나오면 별도 Change Issue로 분리한다.

`.github/ISSUE_TEMPLATE/`의 파일명, frontmatter, marker, section heading, ordering과 표현 방식은 **각 repository가 소유하는 GitHub authoring implementation**이다. Repository가 template을 제공한다면 위 completion semantics를 구현해야 하지만, Knowledge는 동일한 파일 형상이나 marker syntax를 cross-repository contract로 강제하지 않는다.

## Draft, commitment, and work start

- **Draft**는 아직 실행 범위가 확정되지 않은 후보이며 Iteration commitment와 implementation branch를 요구하지 않는다.
- **Backlog**는 유효한 후보 Item이지만 아직 Iteration commitment가 없는 상태다.
- **Todo**는 Iteration에 commit되었고 착수 가능하지만 실제 구현·조사·검증은 시작되지 않은 상태다.
- **In progress**는 Iteration에 commit되었고 실제 구현·조사·검증이 진행 중인 상태다.
- activation 또는 Repository Issue 생성 자체는 actual work start가 아니다.
- Development branch 또는 linked PR은 work start를 관찰할 수 있는 강한 signal이지만 `In progress`의 의미를 정의하지 않는다.
- branch/PR 없이 수행하는 Investigation, coordination, documentation도 실제 수행을 시작하면 `In progress`일 수 있다.
- commitment와 work start가 동시에 일어나면 `Todo`를 의례적인 중간 write로 강제하지 않는다.

Issue activation, initial admission inputs, observable signal과 Project field materialization은 Project Orchestration (`docs/project-orchestration.md`)이 소유한다. 구현 시작 방식은 Implementation Practices (`docs/implementation-practices.md`)의 GUIDANCE를 참고한다.

## Normal Issue lifecycle

정상 경로는 **Issue 생성 → 실제 작업 시작 → 진행 → 명시적 Issue 완료**다. 시스템은 명확한 Invariant / Default와 이 경로의 관찰 가능한 event만 집행한다.

- Issue 생성·activation은 후보를 등록한다. Iteration commitment가 없으면 `Backlog`, 명시 commitment가 있고 아직 시작하지 않았으면 `Todo`다.
- 최초 실제 작업 시작은 시작 시점이 속한 Project #11의 유효 Iteration에 귀속한 뒤 `In progress`로 materialize한다. 미리 지정한 commitment가 다른 기간이면 실제 시작 기간으로 바꾼다. 유효 기간이 없거나 모호하면 임의 Iteration이나 `In progress`를 쓰지 않고 판단 대상으로 남긴다.
- 진행 중에는 새 GitHub 활동이 없어도 Iteration 경계에서 자동 Recommitment한다. 대상은 `In progress`와 유효한 non-empty Iteration을 유지하는 open Issue이며, 경계 판단·재검증은 Project Orchestration (`docs/project-orchestration.md`)을 따른다.
- 완료는 Issue 자신의 Outcome / Acceptance Criteria / Evidence를 충족한 뒤 명시적으로 Issue를 닫는 경계다. `closed / completed`는 `Done`, 명시 cancellation의 `closed / not_planned`는 `Cancelled`로 materialize한다. GitHub의 closing keyword로 발생한 native close도 명시적 완료 event로 취급하므로 그 keyword는 완료 조건을 충족할 변경에만 사용한다.
- Reconciliation에서 이미 Iteration이 비어 있으면 원인과 무관하게 의도적 변경으로 취급한다. 자동 보충이나 Status를 포함한 metadata 재정규화를 하지 않는다. 최초 정상 work-start의 Iteration 설정 책임과 이 관찰 경계는 별개다.
- Reopen, terminal Status와 native Issue state 충돌, 과거 작업의 귀속 복구, 사용자 변경의 의미처럼 정상 경로 밖의 선택은 Knowledge를 읽는 Agent가 직접 판단한다. 이를 새로운 자동 FSM 전이로 추론하지 않는다.

## Project Status lifecycle

Project `Status`는 repository Issue의 open/closed 여부를 복제하지 않고 **실행 상태와 결과 의미**를 나타낸다.

| Status | Meaning |
|---|---|
| Backlog | 유효한 후보 작업이지만 아직 Iteration commitment가 아니다. |
| Todo | Iteration에 commit되었고 아직 실제 작업은 시작되지 않았다. |
| In progress | Iteration에 commit되었고 실제 작업이 진행 중이다. |
| Done | Outcome, Acceptance Criteria, 적용되는 Quality Requirements와 Evidence를 충족했다. |
| Cancelled | 더 이상 수행하지 않기로 결정한 작업이다. superseded, rejected, invalidated 등을 포함하며 완료 성과로 계산하지 않는다. |

- repository Issue의 `closed / completed`는 일반적으로 `Done`, `closed / not_planned`는 `Cancelled`와 대응한다.
- `Cancelled`는 실제 planning decision이며 repository state나 automation convenience 때문에 임의로 사용하지 않는다.
- `Todo`와 `In progress`는 Iteration commitment를 전제로 한다. commitment가 제거되면 Agent가 active Development relation과 실제 실행 상태를 함께 재검토하며, automation은 빈 Iteration을 발견했다는 이유로 Status를 바꾸지 않는다.
- `Backlog → Todo → In progress`는 의미 관계이지 모든 UI/API write가 중간 상태를 반드시 순차 기록해야 한다는 뜻이 아니다.
- Project field의 current `Status`가 lifecycle state의 source of truth다. observable event를 어떤 Status로 materialize하는지는 Orchestration이 이 의미를 소비해 정의한다.

## Issue-local completion and relationships

Issue `Status`는 **각 Issue가 선언한 자기 scope의 Outcome / Acceptance Criteria / Evidence**로 판단한다.

- parent/sub-issue, blocks/blocked-by, relates-to 같은 relationship은 context·composition·dependency를 표현하지만 descendant/related Issue의 Status를 자동 상속하거나 전파하지 않는다.
- parent와 child는 각각 독립적인 completion unit이다. 따라서 `parent=In progress, child=Done` 또는 `parent=Cancelled, child=Done`은 각 Issue의 Outcome이 독립적으로 성립한다면 정상이다.
- Issue가 어떤 integration target까지 포함해야 완료인지도 그 Issue의 Outcome/AC가 결정한다. parent integration branch merge가 충분한 Issue도 있고, canonical/default branch 또는 production delivery까지 요구하는 Issue도 있을 수 있다.
- relationship의 변경이나 관련 Issue의 Status 변화만으로 terminal Issue를 자동 reopen/demote하지 않는다.
- 기존 `Done` 판정을 바꾸려면 해당 Issue 자신의 Outcome/AC/Evidence가 더 이상 성립하지 않는다는 새 Evidence가 필요하다.
- 하나의 Issue를 여러 PR이 나누어 실현할 수 있고 하나의 PR이 여러 Issue에 기여할 수 있다. PR merge는 관련 Issue의 AC/Evidence 검토 계기이며 자체로 Issue completion을 강제하지 않는다. 부분 기여와 최종 완료의 `Refs / Closes` 경계는 Git Workflow (`docs/git-workflow.md`)를 따른다.

Relationship 종류별 추가 scheduling/propagation semantics가 실제 운영상 필요해지면 별도 policy로 확장한다. 현재는 relationship을 lifecycle inheritance mechanism으로 사용하지 않는다.

## Iteration semantics

Iteration은 active Item에서는 **current commitment**, terminal Item에서는 **최종 execution/commitment 귀속**을 나타낸다.

- 정상 최초 work-start는 실제 시작 시점이 속한 Iteration을 설정한다. Issue 생성·branch 생성 날짜나 Iteration title의 week number로 기간을 대체하지 않는다.
- 진행 중 정상 Recommitment는 마지막 commitment를 갱신한다. 명시적 close/cancel event는 완료 시점이 속한 유효 Iteration으로 최종 귀속하고 그 값을 terminal 상태에서 유지한다. 기존 값이 비어 있거나 유효한 완료 기간이 없으면 자동 귀속하지 않는다.
- 일반 Reconciliation은 non-empty terminal Iteration을 현재 기간으로 이동하지 않는다. 재생·복구에 필요한 시작·완료 event Evidence가 없으면 과거 기간을 추측하지 않는다.
- 빈 Iteration은 자동 변경을 억제하는 의도적 상태다. durable Git-tree 구현이나 다른 field와의 불일치가 있어도 보충하지 않고 Agent가 필요한 Evidence와 사용자의 변경 의도를 판단한다.
- substantive reopen은 새로운 live-planning decision이다. Agent가 새 commitment, 빈 Iteration으로의 해제, 실제 work start와 Status를 판단한다. 단순 metadata 정리를 위한 임시 reopen을 새로운 실행으로 간주하지 않는다.
- Iteration은 single-value field이므로 여러 Iteration에 걸친 전체 carry-over/recommit history를 표현하지 않는다. 나머지 이력은 Project Status Updates와 Issue/PR/Git Evidence가 보완한다.
- Iteration Goal과 회고는 Project Status Update가 소유한다.

field cardinality와 completeness는 Project Fields (`docs/fields.md`)가 소유한다.

## Release lifecycle

Project #11은 cross-repository **live roadmap / commitment / execution state**를 소유한다. versioned release document는 실제 product boundary와 acceptance를 별도로 고정할 필요가 생겼을 때만 만든다.

- active version-scoped release document는 해당 version의 Goal / Product Boundary / Acceptance Criteria를 정의하는 **POLICY**다.
- release가 완료되면 같은 reference unit에 immutable fulfillment Evidence를 연결하고 문서를 **RECORD**로 전환해 freeze한다.
- 완료된 release RECORD는 요구사항과 그 충족 Evidence를 함께 보존하며 post-release roadmap이나 current implementation snapshot으로 갱신하지 않는다.
- 다음 major/minor boundary가 실제로 생기면 기존 RECORD를 재활성화하지 않고 새 version-scoped release document를 만든다.
- weekly Iteration을 자동 version으로 취급하지 않는다.
- `Target Release` 같은 Project metadata는 반복적인 filtering/coordination 필요가 실제로 생기기 전에는 다시 도입하지 않는다.
- 별도 changelog도 concrete consumer/use-case가 생기기 전에는 수기 planning ledger로 만들지 않는다. 필요해지면 completed Project/Issue/PR state에서 재구성하거나 생성할 수 있는 방식을 우선한다.

현재 완료된 예시는 Publishing Platform 1.0 (`docs/release-1.0.md`) RECORD다.

## Completion and Evidence

- **Acceptance Criteria**는 이번 변화가 제공해야 하는 관찰 가능한 결과다.
- **Quality Requirements**는 적용되는 성능·신뢰성·품질 제약이며 근거 없는 수치를 만들지 않는다.
- **Global Definition of Done**은 AC 충족, 적용 품질 검증, 필요한 코드와 지속 문서 통합, 관련 자동 검사 통과, 재현 가능한 Evidence 연결을 요구한다.

Evidence는 **Outcome이 실제로 달성되었음을 재현 가능하게 보여주는 자료**다.

- 설계·계획 정의 자체가 Outcome이면 canonical policy/document의 immutable commit 또는 permalink가 Evidence가 될 수 있다.
- `main` 링크는 current reference 탐색에 사용할 수 있지만 완료 시점의 증거를 고정해야 할 때는 commit SHA가 포함된 permalink나 해당 변경 commit/PR을 우선한다.
- 기능 구현, 품질 검증, 실제 발행, deployment 성공은 planning 문서로 증명하지 않는다. 책임 repository의 code, tests, PR/commit, workflow run, deployment result 등 실제 Evidence가 필요하다.
- release acceptance Evidence는 해당 release record가 명시한 immutable scope에서만 유효하며 current implementation state로 자동 확장하지 않는다.

## Ownership boundaries

- live `Status / Iteration / Work Type` 값 → GitHub Project #11
- Work Type / Label meaning → Work Classification (`docs/work-classification.md`)
- field schema / cardinality / completeness → Project Fields (`docs/fields.md`)
- activation / signal / reconciliation materialization → Project Orchestration (`docs/project-orchestration.md`)
- Iteration Goal / review narrative → Project Status Updates
- Outcome / Acceptance Criteria / work-specific Evidence → 실제 Project Item 또는 Repository Issue
- implementation contract / code / tests → owning repository

완료된 migration이나 release의 historical provenance는 해당 RECORD를 사용한다. current planning과 implementation 판단은 current policy와 live owning source를 우선한다.

<!-- END SOURCE: docs/planning-model.md -->


---

<!-- BEGIN SOURCE: docs/fields.md -->

# Project Fields

> **Authority:** POLICY  
> **Owner:** Project #11 field schema, cardinality, and completeness  
> **Scope:** custom and native fields used to represent Publishing Platform execution state  
> **Read when:** defining Project fields, checking field completeness, or deciding whether a value belongs in Project metadata  
> **Enforced by:** live Project #11 schema plus admission/reconciliation validation where implemented

Project #11은 repository가 이미 제공하는 1차 분류를 반복하지 않는다. custom field는 실제 운영과 통계에 지속적으로 쓰이는 최소 축만 유지한다.

## Core fields

| 이름 | 질문 | Cardinality / completeness |
|---|---|---|
| Status | 지금 어떤 실행 상태인가? | Project Item이면 정확히 하나 |
| Iteration | 언제 수행·완료에 귀속되는가? | 정상 lifecycle에서는 유효한 period 하나; intentional empty 허용 |
| Work Type | 왜 이 Issue가 존재하는가? | executable Repository Issue이면 정확히 하나 |

Repository, Labels, Linked pull requests, Parent issue, Sub-issues progress, Assignees 등은 GitHub native field를 그대로 사용한다.

Objective, Scope, Target Release, Deadline, Estimate custom field는 repository와 중복되거나 일관된 판정·운영 사용이 부족하여 Project taxonomy에서 제거했다. 실제 repeated use-case가 생기기 전에는 단순 분류 편의를 위해 되살리지 않는다.

## Semantic owners

- `Status`와 `Iteration`의 lifecycle 의미 → Planning Model (`docs/planning-model.md`)
- `Work Type`과 Labels의 의미·선택 → Work Classification (`docs/work-classification.md`)
- activation/reconciliation materialization → Project Orchestration (`docs/project-orchestration.md`)
- 실제 current values → live GitHub Project #11 / repository-native state

이 문서는 위 의미를 다시 정의하지 않는다.

## Completeness rules

Field completeness는 “모든 칸을 채운다”가 아니라 **해당 lifecycle과 execution state에 필요한 값이 비어 있지 않게 한다**는 뜻이다.

### Invariant, Default, and optional metadata

| Kind | Fields / requirement | Materialization boundary |
|---|---|---|
| Invariant | Project Item의 `Status`는 유효 option 하나; executable Repository Issue의 `Work Type`은 유효 option 하나 | live schema와 explicit input으로 검증한다. 의미를 추론하거나 intentional empty Iteration gate를 우회하여 자동 repair하지 않는다. |
| Normal lifecycle | `Iteration`은 Planning Model의 시작·진행·완료 기간 귀속 | 실제 period 선택과 빈 값의 suppression은 Project Orchestration을 따른다. |
| Default | 별도 책임자가 없는 executable Repository Issue의 native `Assignees`는 `ooMia` | admission 또는 허용된 reconciliation에서 빈 값만 채운다. 명시 owner를 교체하지 않는다. |
| Optional | Labels, Milestone, Reviewers, Issue type, Parent/Sub-issues, blocking 관계 등 | 실제 의미·요청·Evidence가 있을 때만 사용한다. 필수 completeness로 승격하거나 자동 생성하지 않는다. |

- 정상 `Todo / In progress`는 current commitment를 가지며, 명시적 close/cancel은 유효한 완료 period로 최종 귀속한다. 아직 commit되지 않은 `Backlog`/Draft는 Iteration을 비워둘 수 있다.
- existing Item의 empty Iteration은 자동 write를 억제하는 의도적 상태다. 다른 Invariant/Default가 불완전해 보여도 Status·Work Type·Assignees 등을 일반 reconciliation으로 채우지 않는다. 필요한 explicit correction은 Agent가 canonical context와 live Evidence를 읽고 판단한다.
- 구현 PR의 관계는 native Development relation 또는 명시적인 Issue/PR Evidence reference로 보존한다. 부분 기여 PR에 closing relation을 강제하지 않는다. historical relation을 복구할 수 없으면 실제 Evidence 링크를 사용하며 임의 metadata를 만들지 않는다. native auto-close와 `Refs / Closes`는 Git Workflow (`docs/git-workflow.md`)를 따른다.
- Labels는 Work Classification (`docs/work-classification.md`)의 registry와 의미를 사용하며, 필요하지 않은 Label/Milestone/Reviewer를 자동 추가·생성하지 않는다.

Invariant는 필요한 의미를 정의하지만 불확실한 값을 overwrite할 권한을 뜻하지 않는다. automation은 분류·historical recovery·reopen처럼 Evidence/문맥 해석이 필요한 선택을 제목·날짜·repository 종류만으로 추론하지 않는다.

<!-- END SOURCE: docs/fields.md -->


---

<!-- BEGIN SOURCE: docs/work-classification.md -->

# Work Classification

> **Authority:** POLICY  
> **Owner:** Work Type and Label selection semantics  
> **Scope:** repository Issues represented in Publishing Platform Project #11 and repository-native labels  
> **Read when:** classifying why an Issue exists or choosing durable searchable labels  
> **Enforced by:** Project Work Type option set, the Knowledge label registry, and live repository label registries where synchronized

Project #11에서 repository는 작업의 1차 영역을 이미 제공한다. 추가 metadata는 repository를 가로질러 비교하거나 실제로 필터링할 가치가 있는 정보만 유지한다.

## Classification axes

이 문서는 두 가지 질문의 **의미와 선택 기준**을 소유한다.

| Axis | Question |
|---|---|
| Work Type | 왜 이 Issue가 존재하는가? 주된 delta는 무엇인가? |
| Labels | 무엇에 관한 작업인가? 반복해서 찾을 가치가 있는 관심사는 무엇인가? |

Status/Iteration 및 field cardinality/completeness는 Project Fields (`docs/fields.md`), lifecycle 의미는 Planning Model (`docs/planning-model.md`)이 소유한다.

Work Type은 Issue 전체 Outcome을 분류한다. 개별 commit type, 사용 기술, 구현 방법, 실험성, CI 여부를 나타내지 않는다.

## Work Type

| Option | Definition |
|---|---|
| Feature | owning repository의 책임 안에서 이전에 없던 의도된 동작 또는 규칙을 추가하거나 확장한다. |
| Fix | 이미 의도되거나 정의된 동작 또는 규칙에서 벗어난 상태를 복구한다. |
| Refactor | 의도된 observable 또는 normative behavior를 유지하면서 내부 구조를 의미 있게 재편한다. |
| Maintenance | 의미 있는 동작·규칙 추가나 구조 재설계 없이 repository를 건강한 상태로 유지한다. |
| Documentation | 이미 존재하는 동작·규칙·지식을 더 잘 전달하는 것이 Outcome이며 normative state 자체는 바뀌지 않는다. |
| Investigation | production change 자체가 아니라 불확실성을 줄이는 결론과 Evidence를 얻는 것이 Outcome이다. |

### Decision order

첫 번째로 맞는 항목을 선택한다.

1. 이미 기대되던 동작이나 규칙을 복구한다 → **Fix**
2. 기대 동작/규칙을 유지하면서 구조를 재편한다 → **Refactor**
3. 의미 있는 동작·규칙·구조 변경 없이 upkeep이 목적이다 → **Maintenance**
4. 기존 사실·동작·규칙을 전달하거나 설명하는 것이 전부다 → **Documentation**
5. 시스템 변경보다 결론과 Evidence 확보가 성공 조건이다 → **Investigation**
6. 그 외 새로운 의도된 동작 또는 규칙을 추가·확장한다 → **Feature**

Feature는 마지막에 판정한다. Knowledge의 canonical policy/schema를 새로 정의하거나 확장하는 작업도 normative behavior를 바꾸므로 Feature다. Markdown 파일을 수정했다는 사실만으로 Documentation이 되지 않는다.

Commit type은 변화 조각의 성격이고 Work Type은 Issue 전체의 목적이다. 하나의 Refactor Issue 안에 feat/test/docs/chore commit이 있어도 최종 Outcome이 외부 동작이나 규칙을 추가하지 않는다면 Work Type은 Refactor다.

Investigation은 결론/Evidence 확보가 완료 조건이다. 조사 과정의 prototype이나 benchmark를 production state에 채택하려면 별도의 **Feature / Fix / Refactor / Maintenance** Change로 분리한다. Investigation 자체의 durable Evidence artifact는 조사 재현성에 필요할 때 남길 수 있다.

## Labels

Labels는 optional controlled tags다. Work Type을 반복하지 않고 repository 안에서 지속적으로 검색할 가치가 있는 domain/component 또는 횡단 관심사를 표현한다.

새 label은 다음 중 하나 이상에 해당할 때만 만든다.

- 여러 Issue에서 반복해서 찾을 가능성이 있다.
- 실제 Issue/Project filtering에 사용할 가치가 있다.
- 특정 review/운영 정책을 적용하는 데 의미가 있다.
- repository의 지속적인 책임 영역을 나타낸다.

다음은 label로 만들지 않는다.

- Work Type option의 동의어
- 한 Issue에서만 등장하는 세부 구현명
- 쉽게 소멸하는 library/version keyword
- 제목만으로 충분한 일회성 debugging 원인
- 단순히 “실험적이다”라는 특성

label을 과도하게 붙여 filtering 의미를 약화하지 않는다. 구체적인 cardinality/completeness는 Project Fields (`docs/fields.md`)를 따른다.

## Label registry

실제 허용 label의 canonical registry는 [Knowledge `config/labels.json`](https://github.com/ooMia/oomia.github.io.knowledge/blob/main/config/labels.json)이다. 이 operational registry는 context bundle에 복제하지 않으며 exact lookup에는 Knowledge repository access가 필요하다.

- 이 문서 → label을 언제 만들고 선택하는지에 대한 semantics
- `config/labels.json` → 실제 label 이름, repository scope, color hint, GitHub description
- GitHub repository labels → registry를 materialize한 operational state

registry에 없는 label을 즉석에서 새 canonical category처럼 만들지 않는다. 새 label이 필요하면 먼저 위 selection criteria를 검토한 뒤 registry를 수정한다. 실제 GitHub label mutation 방식은 owning automation/operation이 소유한다.

## REFERENCE — Boundary examples

아래 예시는 정의를 대체하지 않는 non-normative reference다.

| Work | Work Type | Why |
|---|---|---|
| Engine에 새 URL summary capability 추가 | Feature | 새로운 intended behavior |
| 기존 CLI의 Windows failure 복구 | Fix | 기대 동작 복구 |
| MCP adapter를 observable behavior 변화 없이 재편 | Refactor | internal structure change |
| dependency 정기 업데이트 | Maintenance | upkeep |
| 기존 CLI 사용법을 더 명확히 설명 | Documentation | normative/runtime state 불변 |
| CI 전략을 benchmark하고 결론/Evidence만 확보 | Investigation | uncertainty reduction |
| Knowledge에 새로운 lifecycle policy 정의 | Feature | normative behavior change |
| 기존 Knowledge policy 의미를 유지한 채 설명만 정리 | Documentation | existing rule communication |

<!-- END SOURCE: docs/work-classification.md -->


---

<!-- BEGIN SOURCE: docs/git-workflow.md -->

# Git Workflow

> **Authority:** POLICY  
> **Owner:** cross-repository change integration and history invariants  
> **Scope:** Publishing Platform repositories that integrate durable changes through Git/GitHub  
> **Read when:** creating an Issue-linked branch, preparing/integrating a PR, defining CI gates, or preserving historical Evidence  
> **Enforced by:** owning repository branch/ruleset/workflow configuration where implemented

이 문서는 repository가 공유해야 하는 **integration invariant**만 소유한다. exact branch name, topology, runner, CI matrix, release trigger와 repository-local hotfix path는 owning repository가 정의한다.

## POLICY — Integration

- 각 repository는 durable/canonical state와 그 integration path를 **MUST** 명확히 정의한다.
- Issue orchestration 대상의 substantive repository work는 **SHOULD** Issue-linked branch에서 수행한다.
- durable change는 owning repository가 정의한 PR/review/integration path를 거쳐 canonical state에 반영하며, repository-local release/integration gate를 임의로 우회하지 않는다.
- branch topology와 promotion 방식은 repository 역할에 맞게 결정하며 모든 repository에 동일한 `main/develop` topology를 강제하지 않는다.
- merge method는 project-wide 하나로 고정하지 않는다. owning repository policy와 해당 PR의 history/review 목적이 결정한다.
- PR이 merge되기 전에는 canonical integration이 완료되었다고 보고하지 않는다.

문서에 policy를 적었다고 실제 branch protection/ruleset/workflow가 변경된 것으로 간주하지 않는다. current enforcement는 owning repository의 live setting/workflow에서 확인한다.

## POLICY — Verification

- 각 repository는 자기 Outcome과 trust boundary에 필요한 executable verification을 **MUST** 정의한다.
- completion Evidence는 prose expectation이 아니라 실제 owning repository의 test/build/workflow/deployment result를 기준으로 한다.
- formatting/canonicalization의 필요 여부와 enforcement 방식은 owning repository가 자신의 artifact와 integration contract에 맞게 정의한다.
- lint semantics, type checking, tests, build, artifact/runtime verification 등 실제 결과를 검증하는 gate는 repository risk에 맞게 유지한다.

exact formatter command, bot implementation, check command와 job composition은 owning repository가 소유한다.

## GUIDANCE — Verification profile and runners

아래는 공통 강제 정책이 아니라 CI profile을 설계할 때의 권고다.

- 빠른 development feedback과 canonical/release integration은 필요하면 서로 다른 강도로 운영한다.
- prototyping과 active development에서는 formatting-only 차이가 feedback loop를 불필요하게 막지 않는 verification profile을 우선한다.
- canonical/release integration에서 formatting consistency가 실제 repository contract의 일부라면 owning repository가 이를 gate 또는 materialization/normalization 과정으로 선택할 수 있다.
- 문서/content처럼 formatting 자체가 canonical artifact의 일부라면 normalization과 idempotence verification을 적용할 수 있다.
- static checks, tests, build, artifact verification, cross-platform matrix는 실제 failure risk에 맞춘다.
- runner 선택은 security, cost, platform dependency, local capability를 함께 고려한다.
- 특정 platform이나 도구가 필요한 validation과 portability validation은 GitHub-hosted runner에서 역할에 따라 job을 나눌 수 있다.
- 동일한 고비용 검증을 여러 runner에서 반복하는 것을 기본값으로 삼지 않는다. 추가 matrix는 실제 portability/release risk를 검증할 때 사용한다.

구체 runner label, OS matrix, cache strategy와 command는 owning repository workflow가 현재 source of truth다.

## POLICY — Issue branch and PR boundary

Issue lifecycle은 Planning Model (`docs/planning-model.md`), Project activation/materialization은 Project Orchestration (`docs/project-orchestration.md`)이 소유한다.

- branch base/name, workflow file, token/permission은 owning repository가 소유한다.
- PR은 결과, 변경 이유, 관련 Issue, 실제 수행한 verification과 남은 limitation을 설명해야 한다.
- 여러 commit을 사용해도 final diff는 하나의 검토 가능한 변화로 읽히는 편을 우선한다.
- implementation-start 방식은 Implementation Practices (`docs/implementation-practices.md`)의 GUIDANCE를 참고한다.

## POLICY — Issue reference and completion convention

Issue는 하나의 completion unit이고 PR은 검토·통합 단위다. 한 Issue의 여러 PR과 한 PR의 여러 Issue 기여를 허용하되 각 Issue의 Outcome / AC / Evidence 경계를 보존한다.

- 부분 기여·후속 작업이 남은 PR body와 commit message에는 **`Refs #71`**처럼 reference를 사용한다. 다른 repository의 Issue는 **`Refs ooMia/oomia.github.io.engine#122`** 또는 explicit Issue URL을 사용한다. `Refs`는 project convention이며 GitHub의 closing keyword나 native Development relation을 생성하는 syntax가 아니다.
- default branch로의 integration이 해당 Issue의 최종 completion 조건을 충족하는 PR만 body에 **`Closes #71`**을 사용한다. 다른 repository는 **`Closes ooMia/oomia.github.io.engine#122`**로 쓴다. 여러 Issue를 닫을 때는 각 Issue마다 완전한 closing syntax를 쓴다.
- final merge 뒤 runtime/deployment 검증 등 AC가 남으면 `Refs`로 연결하고, 실제 Evidence를 확인한 뒤 명시적으로 Issue를 닫는다. PR merge 자체로 완료를 강제하는 automation을 추가하지 않는다.
- commit은 기본적으로 `Refs`를 사용한다. closing intent는 review 가능한 final PR body에 둔다. commit message의 closing keyword도 default branch 편입 때 Issue를 닫을 수 있으므로 부분 slice나 squash/rebase commit message에 남기지 않는다.
- native Development link는 GitHub가 default-branch merge에서 Issue를 auto-close할 수 있는 association이다. 부분 기여의 text reference와 이 association을 혼동하지 않는다. 수동 연결·closing keyword를 적용하기 전에 Issue의 completion boundary를 확인한다.
- Issue body/comment의 `Closes` 문구를 Issue 상태 변경 API로 사용하지 않는다. keyword placement와 실제 default-branch merge/close event를 확인하며, 관련 Issue가 자동으로 닫혔을 것으로 추정하지 않고 native Issue state를 읽는다.

GitHub의 supported closing keyword는 PR description과 commit message에서 동작한다. PR description의 keyword는 PR이 repository default branch를 대상으로 할 때 해석되며, non-default target에서는 linkage/auto-close를 만들지 않는다. commit keyword는 해당 commit이 default branch에 들어갈 때 Issue를 닫지만 그 commit을 담은 PR의 linked-PR metadata를 만들지 않는다. 정확한 GitHub 동작은 [GitHub Docs — Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)를 참조한다.

## GUIDANCE — Trunk-Based Development slices

기본 방식은 각 owning repository의 canonical trunk에서 짧은 Issue-linked branch를 만들고, 독립적으로 검증 가능한 작은 delta를 PR로 계속 통합하는 것이다.

- 하나의 Work 세션이 여러 Issue·repository를 다루어도 하나의 branch·PR로 묶을 필요는 없다. 정책과 구현처럼 owner와 verification이 다르면 각자 owning PR을 유지한다.
- 하나의 Issue가 여러 slice를 필요로 하면 앞선 PR은 `Refs`, 최종 completion 조건을 충족한 PR은 `Closes`를 사용한다. 큰 변화의 incomplete slice는 기존 behavior를 깨뜨리지 않도록 owning repository가 검증 가능한 integration boundary를 정한다.
- trunk를 기준으로 branch를 갱신하고 coherent slice가 준비되면 조기 Draft PR을 만든다. repository gate를 통과해 통합한 branch는 작업이 끝나면 정리한다.
- permanent `develop`이나 long-lived feature branch를 기본값으로 요구하지 않는다. 아래의 scoped integration은 atomic canonical activation이 실제 필요한 경우에만 사용한다.

## GUIDANCE — Early Draft PR and scoped integration

### Early Draft PR

substantive Issue work는 첫 coherent commit이 생겨 diff가 의미를 갖기 시작하면 Draft PR을 조기에 여는 편을 권장한다.

- Draft PR은 implementation context, CI result, review discussion, Development relation을 하나의 durable surface에 모은다.
- 빈 PR 또는 아직 검토 가능한 변화가 전혀 없는 PR을 절차 충족만을 위해 만들지 않는다.
- implementation이 계속 진행 중임을 Draft state로 표현하고, acceptance와 final verification이 준비되면 Ready for review로 전환한다.

### Scoped integration branch

여러 Issue의 독립적인 변경을 **하나의 atomic parent change**로 canonical branch에 통합해야 할 때는 permanent `develop` 대신 parent scope에 한정된 temporary integration branch를 사용할 수 있다.

```text
child Issue branch ──PR──┐
child Issue branch ──PR──┼→ scoped integration branch ──parent PR──→ canonical branch
child Issue branch ──PR──┘
```

- parent Issue branch 자체를 integration buffer로 사용할 수 있다.
- parent/sub-issue 관계 자체만으로 integration branch를 만들지 않는다. parent Outcome이 여러 child change의 **atomic canonical activation**을 요구할 때 사용한다.
- 단순 tracking/coordination parent, Investigation parent, 서로 독립적으로 canonical integration 가능한 child 집합은 각자 owning integration path를 유지한다.
- child PR은 구현·review·child-level verification이 끝나면 integration branch로 merge해 open PR queue를 줄인다.
- canonical branch를 대상으로 대기하는 PR은 parent integration PR 하나로 수렴시키는 편을 권장한다.
- integration branch는 parent change/release/renewal이 끝나면 삭제하는 temporary coordination state이며 두 번째 canonical branch가 아니다.
- 여러 unrelated initiatives를 장기간 한 branch에 누적하지 않는다. 반복적인 continuous-integration buffer가 실제 repository requirement가 될 때만 permanent `develop` 도입을 별도로 판단한다.
- child work가 다른 child change에 의존하면 그 dependency를 branch base/PR 관계에서 명시하고, 독립적인 work는 불필요하게 서로 stack하지 않는다.
- child PR과 parent PR에 필요한 validation이 실제 base branch에서 실행되는지는 owning repository workflow가 보장해야 한다. integration branch를 사용한다는 이유로 child-level verification을 생략하지 않는다.

PR description의 closing keyword는 PR이 repository default branch를 대상으로 할 때만 Issue linkage/auto-close를 만든다. 따라서 integration branch를 base로 하는 child PR은 `Refs`를 사용하며, commit에도 후속 default-branch 편입 때 조기 close를 일으킬 keyword를 남기지 않는다.

- child PR의 관계는 explicit reference 또는 적절한 GitHub native relation으로 보존하며, default-branch integration의 auto-close 의미를 함께 확인한다.
- child Issue의 완료 시점은 parent/child 관계 자체가 아니라 그 Issue의 Outcome/AC/Evidence가 요구하는 integration target으로 판단한다.
- parent integration branch merge가 child Outcome의 최종 integration이면 그 시점에 `Done`이 될 수 있다.
- child Outcome이 canonical/default branch 또는 production delivery를 요구한다면 parent buffer merge만으로 완료하지 않는다.
- parent/sub, blocking, relates-to 관계는 PR topology와 context를 설명하지만 Status inheritance를 만들지 않는다.

이 패턴의 목적은 **완료된 child work를 불필요하게 대기시키지 않으면서 각 Issue가 스스로 정의한 completion boundary를 보존하는 것**이다.

## POLICY — History and archive

- Git branch를 장기 knowledge archive로 사용하지 않는다.
- 과거 맥락은 Git history, immutable commit/permalink, 필요한 migration/release RECORD와 revision-bound Evidence에서 추적한다.
- legacy/archive/backup branch는 current operating path가 아니다.
- forensic reproduction을 위해 ref 고정이 필요하면 owning repository가 explicit tag 또는 immutable Evidence를 선택할 수 있다.

## Repository-local ownership

Knowledge는 위 invariant만 소유한다. 다음은 owning repository가 구체화한다.

- canonical/integration branch name과 topology
- Issue branch base ref
- PR/release promotion path
- runner kind/label
- CI job/OS matrix/cache
- formatter/canonicalization implementation
- repository-specific hotfix/patch path

repository-local 차이가 반복되어 여러 repository에 적용되는 invariant가 되었을 때만 이 POLICY를 확장한다.

<!-- END SOURCE: docs/git-workflow.md -->


---

<!-- BEGIN SOURCE: docs/project-orchestration.md -->

# Project Orchestration

> **Authority:** POLICY  
> **Owner:** Repository Issue activation, normal-event materialization, and Project #11 reconciliation semantics
> **Scope:** Issue/PR/native metadata coordination between Publishing Platform repositories and Project #11
> **Read when:** admitting an Issue, observing actual work start or close, reconciling related work, or judging recovery and runtime boundaries
> **Enforced by:** Engine GitHub integration/runtime where implemented; repository workflows remain transition consumers until verified cutover

이 문서는 Planning Model (`docs/planning-model.md`)의 lifecycle **meaning**을 materialize하는 공통 contract를 소유한다. 실제 Project field 값은 Project #11, Issue/PR relation과 Issue open/closed 상태는 GitHub native state가 소유한다. Python/MCP/Webhook/DB/Timer/API의 실제 구현은 Engine의 code/docs/tests가 소유한다.

## Scope and ownership

- 활성 Repository Issue는 Project #11 membership과 initial fields를 materialize한다. Draft candidate는 repository owner와 실행 범위가 확정되어 활성화될 때 admission하며, Draft 자체를 work-start signal로 사용하지 않는다.
- activation 이후 live Project/native state를 authoritative input으로 사용한다. stale Issue body seed나 local snapshot으로 사용자 변경을 덮어쓰지 않는다.
- Docs처럼 Issue-driven implementation이 중심이 아닌 repository에는 같은 activation을 강제하지 않는다.
- branch/PR integration과 `Refs / Closes` completion convention은 Git Workflow (`docs/git-workflow.md`)이 소유한다.
- webhook process, event transport, persistence, timer, pagination, token/runner, branch naming과 API shape는 Engine 또는 해당 repository-local consumer가 소유한다. Knowledge는 그 알고리즘을 복제하지 않는다.

## Admission and metadata

최초 admission은 Project #11 membership, 유효한 `Status / Work Type`, 필요한 initial `Iteration`과 Fields (`docs/fields.md`)의 Default를 적용한다.

- initial Iteration은 명시 commitment가 있으면 validated input을 사용하고, 없으면 비운다. Iteration이 없으면 `Backlog`, 있으면 `Todo`이며 최초 실제 work-start가 동시에 확인되면 아래의 시작 event를 적용할 수 있다.
- executable Repository Issue의 Work Type은 live value 또는 validated explicit admission input을 사용한다. 둘 다 없거나 유효하지 않으면 제목·repository·file type으로 추론하지 않고 fail closed한다.
- initial Status는 caller-provided authoritative input으로 받지 않는다. admission input의 transport/encoding, Issue body marker와 JSON shape는 구현 owner가 결정한다.
- 이미 존재하는 Item의 빈 Iteration은 아래 suppression 규칙을 먼저 적용한다. membership이 있다는 이유로 first admission을 반복해 Default를 재적용하지 않는다.
- native Assignees의 기본 책임자와 optional Labels/Milestone/Reviewers 등의 의미는 Fields (`docs/fields.md`)를 따른다. 선택적 metadata를 절차 충족만을 위해 채우거나 새 category를 자동 생성하지 않는다.

## Development signals

Development relation은 actual work start를 관찰할 수 있는 **signal**이며 lifecycle 의미 자체를 정의하지 않는다.

- 최초 Issue-linked branch 또는 open linked/explicitly referenced PR은 신뢰성 있게 Issue와 연결되고 실제 작업 시작을 나타낼 때 work-start event로 사용할 수 있다. relation의 종류와 native auto-close 의미는 Git Workflow를 따른다.
- branch/PR 없이 진행되는 Investigation, coordination, documentation은 사람 또는 execution interface가 실제 시작 event를 명시적으로 제공한다.
- 최초 정상 work-start는 **event 발생 시각**이 속한 유효 Iteration을 먼저 설정한 뒤 `In progress`를 materialize한다. 재시도·지연 처리 시각으로 시작 기간을 이동하지 않으며 `Todo` intermediate write를 강제하지 않는다.
- unknown/ambiguous relation은 branch name, title, timing으로 임의 연결하지 않는다. terminal Issue, reopen 또는 이미 진행 중인 Item의 새 PR을 최초 시작으로 추론하지 않고 Agent 판단 또는 related-event 검사로 처리한다.
- 동일 event의 중복 delivery나 과거 event replay를 새로운 work-start로 적용해 사용자가 비운 Iteration을 다시 채우지 않는다.

## Iteration period selection

Project #11의 live Iteration definition에 있는 실제 `startDate / duration`으로 기간을 판정한다. upcoming/completed definition을 포함한 완전한 조회가 필요하며 title, week number, Issue 생성 날짜나 일률적인 7일 주기를 사용하지 않는다.

- `startDate`는 UTC `00:00:00`의 날짜 경계로 해석하고 `duration`은 양의 정수 calendar day다. 기간은 half-open **`[startDate, startDate + duration)`**다. 이는 project의 결정적 machine interpretation이며 사용자 화면의 locale로 경계를 바꾸지 않는다.
- 대상 event 시각을 포함하는 유효 기간이 정확히 하나일 때만 그 Iteration을 선택한다. 실제 기간을 포함한 정의가 없거나 malformed, 겹침, gap, 불완전 조회 때문에 선택이 모호하면 field를 임의 변경하지 않고 review 대상으로 남긴다.
- future commitment처럼 아직 끝나지 않은 유효 Iteration을 현재 기간이라는 이유만으로 일반 검사에서 옮기지 않는다.

## Iteration Boundary Recommitment

Iteration boundary는 현재 valid Iteration의 exclusive end 시각이다. event가 없더라도 이 경계의 trigger로 Recommitment를 수행한다.

- 대상은 boundary 처리 직전 live state를 다시 읽었을 때 **open Issue + `In progress` + non-empty valid Iteration**인 Item이다. `Todo`, `Backlog`, terminal/archived Item, 비어 있거나 invalid한 Iteration은 대상이 아니다.
- stored Iteration의 end를 지났고 그 경계 시각을 포함하는 다음 유효 Iteration이 정확히 하나이면 Iteration만 갱신한다. `In progress`는 유지한다. gap/overlap/unknown definition을 건너뛰어 임의로 가장 가까운 Iteration에 귀속하지 않는다.
- 재시작 등으로 경계를 놓쳤으면 동일 eligibility를 재검증하며 지난 경계를 시간순으로 따라잡는다. 현재 기간까지의 경로 중 유효한 다음 기간이 없으면 중단하고 판단 대상으로 남긴다. past boundary를 처리하기 위해 이전 Item 상태를 추측하거나 terminal Issue를 다시 활성화하지 않는다.
- 준비와 적용 사이에 Status, Iteration, Issue state 또는 기간 정의가 바뀌면 기존 intent를 중단하고 다시 읽는다. 재검증 실패를 stale 값으로 강제 적용하지 않는다.

## Completion and related work

- 하나의 Issue에 여러 PR이 기여할 수 있다. PR event는 native Development/closing relation과 명시적 Issue references로 확인되는 관련 Issue만 검사한다. PR merge 자체로 Issue를 닫거나 모든 related Item에 `Done`을 전파하지 않는다.
- 최초의 명시적 `closed / completed` event는 `Done`, `closed / not_planned` event는 `Cancelled`를 materialize할 수 있다. GitHub closing keyword의 native auto-close도 이 close event 경계를 따른다.
- close event를 처리할 때 existing Iteration이 non-empty이고 유효한 완료 기간을 선택할 수 있으면 **event의 완료 시각**이 속한 Iteration으로 최종 귀속한 뒤 terminal Status를 쓴다. 완료 기간이 없거나 모호하면 전체 transition을 판단 대상으로 남긴다.
- empty Iteration을 발견한 close 처리에는 아래 suppression 규칙을 적용한다. 완료 event라는 이유로 의도적 empty 값을 보충하지 않는다.
- parent/sub-issue, blocks/blocked-by, relates-to는 explicit GitHub relation의 planning context다. related Issue의 Status를 상속·전파하지 않는다. completion은 각 Issue 자신의 Outcome / AC / Evidence가 결정한다.

## Reconciliation and exception boundary

Reconciliation은 정상 event와 명확한 Invariant / Default를 검사하며 의미적 선택을 대신하지 않는다.

- **existing Item의 Iteration이 비어 있으면 원인과 무관하게 의도적 변경으로 취급해 자동 보충과 모든 metadata normalization을 억제한다.** Status, Work Type, native Defaults도 자동 write하지 않는다. 이 gate는 최초 admission과 최초 정상 work-start의 explicit 설정 경로와 구분한다.
- non-empty 상태에서는 live Invariant / Default와 정상 경로가 확정하는 delta만 계산한다. 이미 충족한 상태는 no-op이며, replay 편의로 `In progress`를 `Todo`로 낮추거나 terminal Iteration을 현재 기간으로 옮기지 않는다.
- Reopen, state/Status 충돌, historical Iteration 복구, Work Type의 의미 선택, cancellation 여부, 관계의 scheduling 의미와 unknown event는 Knowledge를 읽는 Agent가 직접 판단한다. 예외를 자동 FSM 전이로 확장하지 않는다.
- write 전에 canonical state와 schema를 읽고 delta를 검증한다. 적용 직전에 기대 state를 재검증하며, 적용 뒤에는 독립적인 canonical read-back으로 결과를 확인한다. 중복 delivery, event 유실, concurrent change, ambiguous write 결과를 새로운 사용자 의도나 완료 Evidence로 추론하지 않는다.
- 명시적 Agent/사용자 변경은 요청된 정확한 field만 검증·적용하고 read-back한다. 빈 Iteration suppression은 사용자가 지시한 explicit field write를 금지하는 규칙이 아니다.

## Runtime triggers and recovery

공통 실행 책임은 **Engine의 단일 GitHub reconciliation runtime**에 둔다. Plugin의 semantic mutation, webhook processing과 timer가 같은 validation/write boundary를 재사용하며 caller repository에 lifecycle 구현을 복제하지 않는다.

- Repository Issue event는 해당 Issue만 대상으로 한다. PR event는 확인 가능한 관련 Issue만 targeted reconciliation한다.
- 서버 시작 후 **최초 idle에서 전체 검사 1회**를 수행한다. webhook 처리와 안전한 iteration boundary 작업이 끝나 runtime이 idle인 시점의 live snapshot으로 검사한다. 프로세스 재시작은 새 startup 검사 경계다.
- 이후 정상 운영은 webhook과 Iteration Boundary Trigger를 사용한다. 기존 5분 주기 전체 스캔은 폐기 대상이며 정상 trigger로 유지하지 않는다.
- event 유실·중복·재시작의 recovery는 durable delivery/처리 Evidence와 current live state를 사용한다. 이미 처리된 event나 startup 검사를 무조건 재실행하지 않는다. full rescan은 startup 1회 또는 명시적인 복구 요청으로 수행한다.
- user-owned Project #11의 UI field 변경은 repository webhook으로 직접 감지되지 않는다. GitHub의 [`projects_v2_item` webhook](https://docs.github.com/en/webhooks/webhook-events-and-payloads#projects_v2_item)은 organization-level Project event다. Plugin을 통한 field 변경은 즉시 read-back하고, UI 변경 뒤의 전체 상태 확인은 다음 startup 검사 또는 명시적 재검사 경로를 사용한다. Repository event가 없는 UI 변경에 실시간 관찰을 보장한다고 주장하지 않는다.

## Transition and verification boundary

이 정책의 완료 Evidence는 canonical 문서 변경·검증이며 Engine runtime의 구현·배포·remote mutation Evidence와 구분한다.

- [Engine #122](https://github.com/ooMia/oomia.github.io.engine/issues/122)가 admission/metadata/targeted reconciliation을, [Engine #123](https://github.com/ooMia/oomia.github.io.engine/issues/123)이 startup idle/iteration boundary/recovery를 소유한다. 실제 supported interface와 verification은 Engine 원본을 읽는다.
- 기존 Knowledge shared Project-admission action, development-state script와 repository별 activation/native workflow는 이 정책으로 구현 완료되었다고 간주하지 않는다. 새 경로의 검증과 repository별 cutover 판단 전에는 기존 code/config를 이 문서 변경만으로 삭제·활성화하지 않는다.
- cutover에는 남아 있는 conflicting writer와 native Project workflows를 함께 확인하고 실행 책임이 중복되지 않음을 검증한다. 폐기·설정 변경과 남은 작업은 owning Issue/PR에 기록한다. credentials, secrets, account/permission 변경은 Agent Conventions (`docs/agent-conventions.md`)의 사용자 경계를 따른다.

## Ownership boundary

| Concern | Owner |
|---|---|
| Status/Iteration lifecycle meaning, DoD, Evidence | Planning Model (`docs/planning-model.md`) |
| field Invariant / Default / optional metadata | Project Fields (`docs/fields.md`) |
| Work Type / Label meaning | Work Classification (`docs/work-classification.md`) |
| normal-event materialization, trigger and exception semantics | 이 문서 |
| live Project field values | GitHub Project #11 |
| native Issue / PR / Development relation | GitHub repository native state |
| common admission/reconciliation implementation and runtime | Engine code/docs/tests |
| repository-local wiring and verified cutover | 해당 owning repository |

<!-- END SOURCE: docs/project-orchestration.md -->


---

<!-- BEGIN SOURCE: docs/release-1.0.md -->

# Publishing Platform 1.0

> **Authority:** RECORD  
> **Owner:** completed Publishing Platform 1.0 product boundary and acceptance Evidence  
> **Scope:** version 1.0 acceptance as completed on 2026-10-05; not current post-1.0 roadmap or implementation state  
> **Read when:** reconstructing what 1.0 required, why it was considered complete, or which immutable Evidence supported that conclusion  
> **Evidence scope:** Docs `4f50b150` / `c1cb0f1`, Site `79efd753` and linked validation/deploy runs, Engine `0484358`, plus the immutable Issues/PRs linked below

이 문서는 완료된 Publishing Platform 1.0의 **요구사항과 그 충족 Evidence를 함께 보존하는 frozen release record**다. 새로운 post-1.0 work, current roadmap, live Project state를 여기에 추가하지 않는다.

## Release goal

> Deliver a usable workflow for authoring Git-backed md-like content and publishing a verified canonical revision to a live site.

## Acceptance archive

| Capability | 1.0 required outcome | Acceptance Evidence |
|---|---|---|
| Authoring | frontmatter를 포함한 md-like document를 호환되는 authoring tool로 작성·수정하고 source 의미를 보존할 수 있다. 특정 editor 종류는 acceptance가 아니다. | [Docs #8](https://github.com/ooMia/oomia.github.io.docs/issues/8)과 authored revision [`4f50b150`](https://github.com/ooMia/oomia.github.io.docs/commit/4f50b15089607b2edea3bb8aa7f8e948a24d60fd) |
| Canonical Content | 사용자가 작성하거나 선택한 도구로 수정한 source를 Git commit으로 공유·재현 가능한 revision으로 식별한다. | Docs-owned normalization 후 canonical revision [`c1cb0f1`](https://github.com/ooMia/oomia.github.io.docs/commit/c1cb0f1c7c435cfe7b2fd24173f33b54847f75c2); Site release가 이 exact revision을 소비 |
| Extensibility | 실제 Site implementation/package가 지원하는 콘텐츠 표현을 동일 codebase와 검증으로 확장할 수 있다. | Site [PR #26](https://github.com/ooMia/oomia.github.io/pull/26) / [run 37099713772](https://github.com/ooMia/oomia.github.io/actions/runs/37099713772)에서 authored `Callout` 표현으로 sync/check/test/build 통과 |
| Automation | 최소 하나의 automated 또는 agent-assisted workflow가 validation, Git revision finalization, publish 또는 delivery process에 참여한다. | Engine [`0484358`](https://github.com/ooMia/oomia.github.io.engine/commit/0484358d9118ecc8dfdb803b64909827e205ddf1) / [run 37049044873](https://github.com/ooMia/oomia.github.io.engine/actions/runs/37049044873), Docs [run 36260957694](https://github.com/ooMia/oomia.github.io.docs/actions/runs/36260957694), Site build/deploy automation |
| Publishing | canonical revision이 Site consumer validation을 통과하고 발행 입력과 결과 관계를 재현할 수 있다. | Docs `c1cb0f1` → Site [`79efd753`](https://github.com/ooMia/oomia.github.io/commit/79efd753bd4b6efd63ab2e3bfccbd83935517c58), Site [PR #26](https://github.com/ooMia/oomia.github.io/pull/26) / [run 37099713772](https://github.com/ooMia/oomia.github.io/actions/runs/37099713772) |
| Presentation | Site가 accepted content revision을 사용자에게 렌더링한다. | Site `79efd753` build가 supported content expressions를 포함한 corpus로 성공하고 동일 revision이 delivery로 이어짐 |
| Delivery | Docs revision과 Site revision이 연결되어 GitHub Pages에 배포되고 성공 Evidence가 남는다. | Site [`79efd753`](https://github.com/ooMia/oomia.github.io/commit/79efd753bd4b6efd63ab2e3bfccbd83935517c58) / [run 37103699755](https://github.com/ooMia/oomia.github.io/actions/runs/37103699755) `build=success`, `deploy=success` |

사용자 작성 content의 commit과 Site consumption은 Engine 사용과 독립적이라는 boundary도 이 release에서 검증됐다. Engine의 model-assisted metadata mutation은 [Issue #23](https://github.com/ooMia/oomia.github.io.engine/issues/23) / [PR #30](https://github.com/ooMia/oomia.github.io.engine/pull/30)처럼 **optional capability Evidence**로 분리된다.

## Evidence anchors

| Role | Immutable revision / Evidence | Meaning at 1.0 completion |
|---|---|---|
| authored source | Docs [`4f50b150`](https://github.com/ooMia/oomia.github.io.docs/commit/4f50b15089607b2edea3bb8aa7f8e948a24d60fd) | Obsidian에서 existing canonical MDX의 frontmatter/source semantics를 보존하며 supported expression을 수정 |
| canonical content | Docs [`c1cb0f1`](https://github.com/ooMia/oomia.github.io.docs/commit/c1cb0f1c7c435cfe7b2fd24173f33b54847f75c2) | Docs-owned normalization을 거친 accepted canonical corpus |
| Site consumer validation | [PR #26](https://github.com/ooMia/oomia.github.io/pull/26) / [run 37099713772](https://github.com/ooMia/oomia.github.io/actions/runs/37099713772) | exact Docs revision checkout 후 `astro sync → vp check → vp test → workspace build` 통과 |
| Site canonical delivery | Site [`79efd753`](https://github.com/ooMia/oomia.github.io/commit/79efd753bd4b6efd63ab2e3bfccbd83935517c58) / [run 37103699755](https://github.com/ooMia/oomia.github.io/actions/runs/37103699755) | accepted Docs revision을 포함한 build + GitHub Pages delivery success |
| Site ownership boundary | [Issue #27](https://github.com/ooMia/oomia.github.io/issues/27) / [PR #28](https://github.com/ooMia/oomia.github.io/pull/28) | Docs formatting은 Docs가, Site는 consumer verification을 소유하도록 정렬 |
| Engine canonical integration | Engine [`0484358`](https://github.com/ooMia/oomia.github.io.engine/commit/0484358d9118ecc8dfdb803b64909827e205ddf1) / [run 37049044873](https://github.com/ooMia/oomia.github.io.engine/actions/runs/37049044873) | cross-platform validation과 packaged artifact verification |
| Docs trusted Engine consumer | [run 36260957694](https://github.com/ooMia/oomia.github.io.docs/actions/runs/36260957694) | Engine artifact를 사용한 Docs-side trusted workflow |
| architecture migration closure | Knowledge [PR #48](https://github.com/ooMia/oomia.github.io.knowledge/pull/48) / [`07d07579`](https://github.com/ooMia/oomia.github.io.knowledge/commit/07d07579b2c4dd6082c81494fe854d8109a9ab2b) | DB-backed CMS → Git-backed workspace transition을 historical RECORD로 닫음 |

historical technical contracts를 다시 확인해야 하면 accepted owner revision을 사용한다.

- Site consumer contract at 1.0: [`79efd753/docs/content-consumption-contract.md`](https://github.com/ooMia/oomia.github.io/blob/79efd753bd4b6efd63ab2e3bfccbd83935517c58/docs/content-consumption-contract.md)
- Engine mutation contract at 1.0: [`0484358/docs/content-modification-contract.md`](https://github.com/ooMia/oomia.github.io.engine/blob/0484358d9118ecc8dfdb803b64909827e205ddf1/docs/content-modification-contract.md)
- Knowledge architecture at transition closure: [`07d07579/docs/architecture.md`](https://github.com/ooMia/oomia.github.io.knowledge/blob/07d07579b2c4dd6082c81494fe854d8109a9ab2b/docs/architecture.md)

## Explicit exclusions

1.0 acceptance에 포함하지 않았다.

- production-grade multi-user CMS
- RBAC
- transactional collaborative editing
- advanced agent orchestration

editor 종류, component manifest, package layout도 release-level 필수 조건이 아니었다.

## Completion result

2026-10-05 기준 Authoring, Canonical Content, Extensibility, Automation, Publishing, Presentation, Delivery가 모두 위 immutable Evidence에 연결되었으며 **남은 1.0 acceptance gap은 없다고 판정했다.**

이 판정은 명시된 revisions/runs에만 적용한다. 이후 repository가 변경되었다고 이 RECORD를 “current implementation snapshot”으로 갱신하지 않는다.

## Archive boundary

- 이 문서는 완료된 1.0의 definition + Evidence archive다.
- 새로운 feature, current Project state, post-1.0 gap을 추가하지 않는다.
- historical Evidence 오류를 정정해야 할 때는 correction 자체를 normal Git change로 남기고 원래 Evidence scope를 임의로 확장하지 않는다.
- current roadmap과 future release planning은 Planning Model (`docs/planning-model.md`)과 live Project #11을 따른다.
- 현재 제품/implementation 판단에는 Architecture (`docs/architecture.md`)와 owning repository의 live code/docs/state를 사용한다.

<!-- END SOURCE: docs/release-1.0.md -->

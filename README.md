# Human-Machine Protocol (HMP)

## The problem

**We commit the code, but often leave the reasoning in the chat.**

It’s like writing a novel: in the first chapter, you establish that John is married. A few chapters later, you forget that detail and write that he’s never been married.

When the reasons behind a software decision live only in a chat, the next developer or AI agent may unknowingly contradict that decision or spend time rediscovering why it was made.

## Role and objective

The **Human-Machine Protocol (HMP)** defines how developers and AI agents use and maintain project knowledge as they build software. It specifies who makes decisions, what evidence an agent must consult, what it may change and what counts as complete.

**Project documentation is both an input to a change and part of its deliverable.** The goal is for the next developer or agent to understand what the software should do, why it works that way and what remains uncertain without needing the original conversation.

## Audience

HMP is most useful when reviewing a code change requires context beyond the diff.

- **Software subject to audit.** In banking or healthcare, reviewers may need to reconstruct which rule applied, who approved an exception and how the team verified the result.
- **Systems that span several components.** When an operation crosses an API, a background worker and an external service, a workflow shows which component makes each decision and where it stores the result.
- **Products with interdependent workflows.** Changing how an order is cancelled can affect inventory, refunds and shipping. Linked workflows help developers identify what else to test before releasing the change.

## How HMP works

Development under HMP is a continuous, living process. Each request draws on what the team learned from earlier work. The agent checks that knowledge against current evidence and records what changed and why.

```text
Human intent and rules
  │
  ▼
Development request
  │
  ▼
Retrieve relevant knowledge ◄─────┐
  │                               │
  ▼                               │
Decide what to check              │
  │                               │
  ▼                               │
Perform authorized work           │
  │                               │ Next request
  ▼                               │
Verify results                    │
  │                               │
  ▼                               │
Update project knowledge ─────────┘
  │
  ▼
Human review
```

A reviewed workflow tells the agent **what should happen**. A past investigation shows **what went wrong before**. The agent uses both to decide what to test and records the results for the next request.

## Principles

1. **Human authority.** Humans define the operating rules and approve exceptions. Permission to maintain project knowledge does not let an agent expand its own authority.
2. **Process awareness.** Start with the affected workflow, not just the file named in the request. Follow its dependencies across components and repositories.
3. **Knowledge signals.** Use reviewed workflows as reward signals to reinforce expected behavior and documented failures as penalty signals to prevent recurrence. Keep unresolved questions and exploratory findings distinct from established knowledge.
4. **Evidence over assumptions.** Distinguish what the product should do from what it does. If they disagree, investigate the discrepancy rather than rewriting the requirement to match the code.
5. **Explicit uncertainty.** Record questions that could change a decision, who can resolve them and what evidence would settle them.
6. **Traceability.** Give every record a stable identity. A reader should be able to tell what it describes, when it changed and which evidence supports it.
7. **Assignment completeness.** Verification and documentation are part of the original assignment. They do not require a follow-up prompt.

## Member responsibilities

| Member | Responsibility |
| --- | --- |
| **HMP designer** | Define the operating manual, record structure, permissions, approval points and completion checks. |
| **Developer or product owner** | Specify the outcome and constraints, resolve product questions and authorize exceptions. |
| **AI agent** | Retrieve relevant knowledge, perform authorized work, verify results and maintain the affected records. |
| **Reviewer** | Compare the request, code, tests and documentation. Identify unsupported claims and decide whether remaining risks are acceptable. |

One developer can fill all human roles.

## Request types

Classify requests by the outcome the user wants. Consider an online print shop that still shows **Checking artwork** an hour after the printer rejected a customer’s poster. The same incident can prompt four different requests.

| Type | Expected outcome | Example request |
| --- | --- | --- |
| **Assignment** | Add, update or fix a workflow. Verify the change and update the affected documentation. | “When the printer rejects a file, stop checking it and show the customer what to correct.” |
| **Investigation** | Trace an incident. Document the evidence, any confirmed cause and what remains unexplained. | “The printer rejected this poster an hour ago. Is the worker still checking it, or is the page showing an old status?” |
| **Research** | Evaluate a hypothesis and how it would fit the system. Write a dated study with evidence, trade-offs and a recommendation. | “Could webhooks replace polling? How would we recover if a notification never arrived?” |
| **Discover** | Reverse-engineer an undocumented workflow from code, tests and observations. Document and index current behavior without treating it as approved by default. | “Trace what happens when a customer replaces a rejected file. Which parts of the order do we reuse?” |

“Find out why this order is stuck and fix it” combines an investigation and an assignment. Only the assignment authorizes code changes, and only within its stated scope.

## Expected documentation structure

Start with an **operating manual** and a **workflow index**. The manual tells agents what to read, write and verify for each request type. The index maps stable workflow IDs to versioned descriptions and ordered steps. Link related records by workflow ID.

An instruction file such as `AGENTS.md` can direct agents to both. HMP does not prescribe a file format, directory layout or AI tool.

| Category | What to document | Print shop example |
| --- | --- | --- |
| **Workflows** | Triggers, steps, state changes, side effects, expected results and exceptions. | Each upload starts a new check. The worker polls while the printer is reviewing the file. Rejection ends that check and prompts the customer to upload a replacement. |
| **Investigations** | What went wrong, which assumptions or fixes to avoid and how to test for recurrence. | The worker treated every response except approval as a reason to poll again. Changing the page alone would hide the retries. |
| **Unknowns** | Unanswered questions that could affect a decision and what evidence would settle them. | Can we distinguish a late rejection of the original poster from a rejection of its replacement? Check whether the printer guarantees a distinct ID per upload in every webhook. |
| **Research** | Findings, trade-offs and recommendations that may lead to an approved code change. | In a trial, webhooks reduced status requests but one missed notification left an order waiting. The study recommends a fallback check for overdue orders. |
| **Product-specific rules** | Constraints the product must satisfy regardless of implementation. | Rejecting a file must not cancel the order. Only the latest approved artwork may go to print. |

## Knowledge signals

In HMP, **reward** and **penalty** describe how agents use project knowledge to choose checks. They do not refer to model training or numerical scores.

- **Reward signals** come from the expected outcomes in reviewed *workflows*. Documenting a behavior during a *Discover* request does not make it a requirement. In the print shop, the acceptance check verifies that the order stays open for a replacement after a rejection.
- **Penalty signals** come from *investigations*. They flag past failures, unsafe assumptions and unsuccessful fixes. In the print shop, the regression test advances the clock past the next scheduled check and verifies that the worker does not poll the rejected file again.

A resolved incident remains a penalty signal. It tells the agent what to test for, not what to assume is broken.

Unknowns identify missing evidence. Research explores options. Neither is a reward or penalty signal. Product-specific rules set constraints that every solution must respect.

## Traceability

Give each document and each independently tracked entry, such as a question in a shared register, the following metadata:

| Field | Rule |
| --- | --- |
| **ID** | Assign a unique, permanent ID. Keep it when the record moves, changes title or gains a new version. Never reuse it. |
| **Title and labels** | Use a descriptive title and consistent labels for the record type, affected area and status where applicable. |
| **Timestamps** | Record creation and last update in UTC. Record verification separately, only when performed. Editing a document does not renew its evidence. |
| **References** | Link related records by ID. When a conclusion depends on a particular revision, cite that version and the supporting evidence, such as a test run or product decision. |

**Example:** `INV-017` — “Worker keeps polling rejected artwork” — links to workflow `WF-004` version `3`. Its labels are `investigation`, `artwork-check` and `fixed`. Regression run `RUN-082` verified the fix at `2026-11-14T14:30:00Z`. Linking the December incident changes the update timestamp, not the verification timestamp.

## How an agent handles a request

HMP defines the rules for collaboration. **Process-aware retrieval-augmented generation (PA-RAG)** is one way to supply context: use the request type and workflow ID to select relevant records, even when they share no keywords with the request.

1. **Establish scope.** Identify the outcome, permitted actions and deliverables. If the user selects a project-defined operating mode, apply its instructions first.
2. **Find the relevant records.** Read matching workflows, then linked investigations. For changes that could affect behavior, stored data or external contracts, review related unknowns. Check applicable product rules. Consult research only when requested or referenced. Research alone produces a study without reading or updating the unknowns register.
3. **Derive checks.** Use reward signals to define acceptance checks and penalty signals to select regression cases. Trace the code from entry point through stored state, external calls and responses. Refer unresolved product decisions to a human.
4. **Perform and verify the work.** For code changes, add or update tests as needed and run the affected suites. For a fix, repeat the original failure scenario. For documentation, check claims against evidence and verify links.
5. **Synchronize records.** Document what changed and why. Update labels, timestamps, evidence links and affected indexes. Advance workflow versions for material behavior changes. Preserve the history of verified fixes. Review each relevant unknown and close it only if the evidence meets its resolution condition.
6. **Report the result.** Cite changed records by ID. List the checks run, their results and any remaining gaps. If a required check failed or could not run, state what remains incomplete.

**Make the checks repeatable.** A script can detect a stale index. It cannot prove that a fix works. The protocol makes the work reviewable without assuming that two agents will reach the same conclusion.

## Practical example: same symptom, different fixes

**November (`INV-017`).** The printer rejected a poster at 10:02. The worker asked about the same upload again at 10:03 and 10:04. It treated every response except approval as a reason to keep polling. The team fixed the worker and linked a regression test to the investigation. The test advances the clock past the next poll: a pending file gets another check, a rejected file gets none and the order stays open for a replacement.

**December (`INV-018`).** Another customer sees **Checking artwork** after a rejection. The agent follows the artwork workflow (`WF-004`) to `INV-017`, reruns the test and checks the new order’s logs. This time the worker stopped and the API returned **Replacement needed**. The page was displaying both the past and current steps as active.

The fix belongs in the page, not the worker. A second test checks that **Checking artwork** remains visible in the history while only **Replacement needed** is current. Both investigations link to `WF-004`, each with its own test.

**The earlier investigation supplied a test, not a diagnosis.**

## How the protocol evolves

An agent can record a new failure as part of a fix. It cannot decide that every future assignment must run a new check. If a review reveals a recurring gap, the HMP designer can revise the operating manual, record why the rule changed and define how to verify it.

## Adoption and trade-offs

**Start with one workflow.** Pick a process where a recent change required someone to reconstruct a decision or rediscover an old failure.

1. Give the workflow a stable ID. Document its steps, expected outcomes and product constraints. Flag differences between expected and observed behavior.
2. Link a past incident, its regression test and any open questions that could affect the next change.
3. Tell the agent where to start, what it may change and which checks and record updates the assignment requires.
4. Use the next real assignment as a trial. Review the code, tests and records together.
5. Start a fresh session. Can another developer or agent explain the decision, find the relevant test and identify what remains unverified without reading the original chat?

Retrieving records consumes context. Verifying and maintaining them takes time. Compare that cost with the time spent reconstructing decisions, reviewing changes and correcting repeat failures. Expand to other workflows where the benefit justifies the work.

## Implementations and demo

- [**Nabu HMP**](https://github.com/george-i/nabu-hmp) is a file-based framework for coding agents. It provides an operating manual, a map of project records and a CLI that checks their consistency. It does not run application tests or judge the evidence.
- [**Nabu Agent HMP**](https://github.com/george-i/nabu-agent-hmp) is a Node.js framework for application agents. The backend selects a workflow for each request, and Nabu supplies the relevant records to the AI provider. Backend actions and record updates require separate permissions.
- [**Nabu Rover**](https://github.com/george-i/nabu-hmp-rover) is a hands-on simulator that demonstrates HMP-style workflows and investigations. You build and drive a rover; Agent Nabu uses saved run logs to help explain failures without operating the simulator.

None of these tools is required to adopt HMP. You can use existing project documentation, issue trackers and test suites instead. What matters is whether the next assignment can build on what the last one established.


# 🏗️ Enterprise AI Infrastructure Architecture

**Design for access, reliability, accountability, and support.**

Explore how an enterprise AI knowledge assistant could retrieve approved
information while respecting user permissions and operational boundaries.

Practice architecture decisions involving identity, networks,
retrieval, security, monitoring, cost, and workforce readiness.

> 🧪 **Educational reference:** Documentation and synthetic exercises.
> Deployment-ready infrastructure, validated production controls,
> and independently verified client outcomes are not supplied.

---

## ⚡ Try It: Which Retrieval Design Would You Choose?

**Time:** 5–10 minutes  
**Prerequisites:** None; key terms are explained below  
**Your output:** A short architecture recommendation

### The Fictional Scenario

A fictional organization wants an AI assistant to answer questions
from technical standards and support procedures.

Some documents are available to all employees.
Others are restricted to specific support teams.

Two designs are proposed:

| Design | Proposed approach |
|---|---|
| **A — Broad retrieval** | A shared service identity retrieves from all indexed documents. The model is instructed not to reveal restricted information. |
| **B — Permission-aware retrieval** | The application verifies the user and enforces that user's document permissions before information reaches the model. |

Both designs can generate answers with source links.

**Retrieval** means finding information to supply to the model.
A **service identity** is an account used by software to access resources.

### Your Task

Write four short answers:

1. **Decision:** Which design would you select, and why?
2. **Risk:** What could fail even with your selected design?
3. **Verification:** What two tests would you require?
4. **Tradeoff:** What additional complexity does your choice introduce?

A source link does not prove that the user was authorized
to receive the information.

### What Done Looks Like

Your recommendation:

- Explains where authorization is enforced.
- Identifies at least one remaining exposure path.
- Describes expected results for an allowed and a denied request.
- Addresses permission changes or access revocation.
- Distinguishes a proposed design from a tested implementation.

<details>
<summary>🔎 Compare your reasoning with an example recommendation</summary>

### Example: Select Design B, Subject to Verification

**Recommendation:** Select permission-aware retrieval.

**Reason:** Authorization must be enforced by the application
and data-access controls. A model instruction alone should not decide
whether restricted information may be disclosed.

**Remaining risks:**

- Permissions become stale in the index.
- Shared caches expose another user's response.
- Source titles or citations reveal restricted information.
- Conversation history retains information after access changes.
- An overprivileged service identity bypasses intended restrictions.

**Two representative tests:**

1. An authorized fictional user retrieves permitted information,
   with a source reference supporting the response.
2. An unauthorized fictional user cannot retrieve the restricted content,
   including through summaries, citations, or cached responses.

Also test access revocation and document updates.

**Tradeoff:** Permission-aware retrieval requires identity integration,
permission synchronization, appropriate indexing, and additional testing.

These requirements add complexity, but they address the actual
authorization boundary.

**Conclusion:** Design B is the stronger proposal.
It is not accepted for production until the required controls
and operational behavior are verified.

</details>

### Continue Learning

Review the
[Architecture Overview](02-reference-architecture/architecture-overview.md)
and [Retrieval Security](05-rag-knowledge-architecture/retrieval-security.md).

Then complete the extended architecture exercise below.

---

## 🎯 What You Will Learn

- Define the business problem and accountable owners.
- Identify authoritative sources and integration boundaries.
- Design identity-aware access and permission-preserving retrieval.
- Examine segmentation and permitted communication paths.
- Evaluate model, tool, and prompt-injection risks.
- Plan monitoring, incidents, recovery, and costs.
- Prepare users and support staff.
- Explain technical tradeoffs to executive audiences.

**The emphasis is what should be built, why, under which constraints,
and how it would be verified.**

---

## 🗺️ Explore the Reference Material

No deployment is required to read the documentation.

| Your goal | Starting point |
|---|---|
| Understand the business problem | [Executive Summary](01-executive-brief/executive-summary.md) |
| Explore the design | [Architecture Overview](02-reference-architecture/architecture-overview.md) |
| Examine tradeoffs | [Architecture Decision Records](02-reference-architecture/architecture-decision-records/) |
| Practice with fictional material | [Demo Lab](07-demo-lab/README.md) |
| Understand implementation boundaries | [Infrastructure-as-Code Roadmap](04-infrastructure-as-code/README.md) |
| Examine operational support | [AI Operations Runbook](06-operations-observability/ai-ops-runbook.md) |

---

## 👥 Who This Is For

| Audience | Practical value |
|---|---|
| **Technology leaders** | Connect design choices to needs, risk, investment, and accountability |
| **Infrastructure and communications professionals** | Examine identity, networks, platforms, knowledge, and service dependencies |
| **Architects and practitioners** | Practice decisions, integration planning, and verification |
| **Security professionals** | Evaluate trust boundaries, threats, controls, and response plans |
| **Service-management teams** | Define support, escalation, measures, and lifecycle ownership |
| **Educators and learners** | Develop reasoning through synthetic exercises and peer review |

---

## 📘 Reference Scenario

### Enterprise Knowledge Assistant

The primary scenario uses **retrieval-augmented generation (RAG)**:
retrieving relevant information and supplying it as context
to a generative model.

Authorized users ask about approved standards, policies,
procedures, and support knowledge.

### Proposed Workflow

1. Authenticate the user.
2. Determine the user's authorized information scope.
3. Retrieve permitted material.
4. Supply appropriate context to an approved model.
5. Generate a response with supporting references.
6. Indicate uncertainty or escalate unsupported requests.
7. Record necessary operational and security events.

RAG does not guarantee accurate, complete, current,
or authorized responses. These properties require controls and evaluation.

### Intended Boundary

The scenario supports knowledge discovery and human-reviewed assistance.

It does not authorize production changes, access changes,
clinical decisions, emergency-service actions, or other
consequential activity.

Action-taking capabilities require separate design,
risk assessment, authorization, and acceptance.

---

## 🧭 Architecture Principles

### Begin with the Mission

Define users, outcomes, constraints, and ownership before selecting products.

Compare AI with improved documentation, search, reporting,
and conventional automation.

### Preserve Authoritative Sources

Approved business platforms remain the systems of record.

Distinguish generated responses from approved policy and accepted decisions.
Provide sources and make uncertainty visible.

### Apply Zero Trust

Evaluate identity, authorization, resource access, and permitted actions.

Document workload identities and delegated user access.
Apply least privilege and enforce controls outside the model.

### Preserve Permissions Throughout Retrieval

Protect information across ingestion, indexing, retrieval,
generation, caching, and conversation history.

Recheck access where necessary.
Indexing a document does not authorize every user to retrieve it.

### Treat Content as Untrusted

Documents, prompts, retrieved passages, and tool responses
may contain misleading or malicious instructions.

Separate information from governing instructions.
Prompt wording alone does not enforce security boundaries.

### Protect Derived Information

Indexes, embeddings, metadata, caches, logs, and evaluation records
may contain or expose sensitive information.

Define access, retention, deletion, and recovery requirements.
Do not assume embeddings are anonymous.

### Maintain Human Accountability

Define verification and approval responsibilities.

Reviewers need sufficient evidence, context, and authority.
An approval button alone does not establish meaningful oversight.

### Design for Operation and Recovery

Establish support, monitoring, escalation, safe failure,
disablement, and recovery before deployment.

Retain a usable manual alternative where required.

---

## 🔗 Proposed Trust Boundaries

| Boundary | Design question | Proposed verification |
|---|---|---|
| **User → application** | Who is requesting access? | Authentication, session, and role tests |
| **Application → retrieval** | Which information may this user receive? | Allowed and denied retrieval tests |
| **Ingestion → storage** | Is content approved, classified, current, and traceable? | Provenance, update, permission, and deletion tests |
| **Orchestration → model** | What information may reach the model service? | Data-flow, endpoint, and handling review |
| **Application → tools** | Which operations are permitted? | Server-side authorization and parameter tests |
| **Services → network** | Which connections are necessary? | Allowed-path and blocked-path tests |
| **Operations → logs** | What evidence is necessary and appropriate? | Access, redaction, retention, and audit tests |
| **Administrators → management** | Who may alter access or configuration? | Privileged-access and change-control tests |

These are design and verification proposals,
not evidence of implemented or effective controls.

---

## 📂 Repository Navigation

| Section | Focus |
|---|---|
| [Executive Brief](01-executive-brief/) | Business problem, ownership, value, and investment |
| [Reference Architecture](02-reference-architecture/) | Components, connectivity, segmentation, and decisions |
| [Security & Governance](03-security-governance/) | Risk, classification, access, and control planning |
| [Infrastructure as Code](04-infrastructure-as-code/) | Implementation roadmap and requirements |
| [RAG Knowledge Architecture](05-rag-knowledge-architecture/) | Ingestion, retrieval, storage, and permissions |
| [Operations & Observability](06-operations-observability/) | Monitoring, incidents, service levels, and costs |
| [Demo Lab](07-demo-lab/) | Synthetic documents, prompts, and test cases |
| [Diagrams](08-diagrams/) | Architecture relationships |
| [Portfolio Communication](09-portfolio-story/) | Explaining decisions and personal contributions |
| [Development Plan](30-day-build-plan.md) | Organizing portfolio development |

The development plan is a learning aid,
not a promise of production readiness within 30 days.

---

## 🧩 Extended Architecture Exercise

### Assignment

Adapt one reference decision to a fictional organization
with different constraints.

### Tasks

1. Select an
   [Architecture Decision Record](02-reference-architecture/architecture-decision-records/).
2. Explain the problem and constraints.
3. Compare at least two reasonable alternatives.
4. Identify identity, information, network, and operational boundaries.
5. Select an approach and explain tradeoffs.
6. Define verification tests and acceptance criteria.
7. Obtain peer feedback and revise the decision.

### Rules

- Use independently created fictional information.
- Separate assumptions from observations.
- Identify your contribution, references, and relevant AI assistance.
- Distinguish designs, implementations, and executed tests.
- Do not claim production experience from completing the exercise.

### What Done Looks Like

Submit:

- An architecture decision record.
- A component or data-flow diagram.
- A trust-boundary explanation.
- A risk and control summary.
- A verification plan with expected results.
- Open questions and residual risks.
- A short executive recommendation.

> 💡 Show how you evaluated alternatives and determined
> what evidence would be needed.

---

## 🧪 Evaluation & Acceptance

| Category | Example checks |
|---|---|
| **Response quality** | Accuracy, source support, uncertainty, and conflicting information |
| **Authorization** | Restricted content, revoked access, caches, and history |
| **Prompt injection** | Malicious instructions in documents and tool responses |
| **Information lifecycle** | Updates, deletion, permissions, and index refresh |
| **Integration** | Timeouts, unavailable services, invalid responses, and safe retries |
| **Resilience** | Dependency failure, disablement, recovery, and manual fallback |
| **Cost and performance** | Latency, limits, concurrency, and abnormal usage |
| **Support handoff** | Runbooks, escalation, ownership, and staff demonstrations |

For executed tests, record conditions, expected and observed results,
evidence, reviewers, defects, corrective actions, and retest status.

Do not describe proposed tests as completed.
Bounded test success does not guarantee future behavior.

---

## 📊 Operational Value & Cost

Establish a baseline before claiming improvement.

Possible measures include:

- Time to find approved information.
- Accuracy and source support.
- Rework, repeat contacts, and escalation quality.
- Appropriate adoption and support effort.
- Availability and response latency.
- Access violations and handling failures.
- Cost per completed task.

Include implementation, licensing, consumption, storage,
monitoring, human review, support, and maintenance.

Distinguish forecasts from observations.
Time released for other work is not automatically cash savings.

---

## 🎓 Workforce Readiness

Prepare users, support staff, administrators, and leaders
for their responsibilities.

Include:

- Purpose, limitations, and prohibited uses.
- Source checking and uncertainty recognition.
- Error reporting and escalation.
- Approval requirements.
- Manual alternatives.
- Operation, troubleshooting, and documentation.

Before handoff, have an authorized staff member perform
an agreed task using the reviewed runbook.

---

## 🚧 Implementation Status

This repository primarily contains architecture and educational material.

The Infrastructure-as-Code section describes a roadmap and requirements.
Do not assume deployment-ready modules, pipelines,
or container configurations are supplied.

A diagram or test-case document does not demonstrate a running service.

### Potential Future Work

Subject to scope, capacity, and validation:

- Isolated synthetic deployments.
- Infrastructure-as-Code examples.
- Automated configuration and security checks.
- Policy-as-Code examples.
- Cost estimation and consumption controls.
- Deployment, verification, recovery, and teardown procedures.

Items remain planned until implementation and appropriate evidence exist.

Product-specific examples should identify versions, dependencies,
licensing, costs, limitations, and support boundaries.

---

## 🔐 Privacy & Deployment Boundaries

Do not contribute:

- Confidential employer or client information.
- Patient, student, customer, or personnel records.
- Real operational inventories or proprietary metrics.
- Internal diagrams, addresses, or configurations.
- Credentials, tokens, private keys, or confidential agreements.
- Identifiable incidents or restricted vendor materials.

Future labs should use fictional identities, synthetic documents,
isolated environments, approved credential management,
least privilege, cost limits, and teardown procedures.

Before deployment, review authorization, environment,
permissions, network exposure, data flows, licensing,
costs, monitoring, recovery, and deletion.

Public availability does not establish production suitability.

---

## 📚 Framework References

Supporting material discusses concepts associated with AI risk management,
cybersecurity governance, Zero Trust, secure development,
and operational resilience.

Where NIST, OWASP, CIS, ISO/IEC, or other sources are referenced:

- Identify the source and edition.
- Explain the specific concept applied.
- Distinguish conceptual mapping from implementation.
- Review applicability and source updates.
- Retain appropriate verification evidence.

References do not establish complete coverage, certification,
endorsement, compliance, or control effectiveness.

Healthcare-administrative examples do not authorize clinical use
or patient-care decisions.

---

## 🛠️ Repository Maintenance

Maintainers should:

- Verify links and file descriptions.
- Review assumptions and source dates.
- Keep maturity claims consistent with actual contents.
- Separate planned and completed work.
- Review information-sharing permissions.
- Record validation methods, results, and limitations.

README edits do not implement controls,
update linked documents, or validate the architecture.

---

## ♻️ Reuse & Permissions

Check the repository for an applicable license
and review any file-specific or third-party notices.

If no applicable license or permission is provided,
do not assume public access grants permission to copy,
adapt, redistribute, or commercially reuse the materials.

Request appropriate permission where needed.
Preserve required attribution and notices.

---

## 👤 About the Author

**James D. McClain, MBA**

Enterprise infrastructure and communications, service operations,
cybersecurity governance, practical AI, and technology education.

This portfolio demonstrates architecture reasoning and learning methods.
It does not establish production experience for every pattern discussed.

Materials do not represent an employer, client, educational institution,
technology provider, or certification body.

---

## 🌐 Continue Learning & Connect

Part of the
[James D. McClain Technology & Learning Lab](https://github.com/jdmc-services):
enterprise infrastructure, communications, cybersecurity,
practical AI, and workforce development.

- 📚 [Open Technology Learning Lab](https://github.com/jdmc-services/open-technology-learning-lab)
- 🧰 [GitHub Portfolio & Skill-Validation Guide](https://github.com/jdmc-services/open-technology-learning-lab/blob/main/guides/github-portfolio-guide.md)
- 🤝 [Connect on LinkedIn](https://www.linkedin.com/in/jdmcclain/)

For professional opportunities, workshops, mentoring,
or educational collaboration, connect through LinkedIn.

Keep public contributions and inquiries free of confidential
or sensitive information.

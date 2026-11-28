# Enterprise AI Infrastructure Architecture

### Designing Secure, Governed, Observable, and Supportable AI Infrastructure

This portfolio presents a vendor-aware but architecture-led reference model for deploying enterprise AI capabilities in regulated and mission-critical environments.

The primary use case is a **Secure Enterprise Retrieval-Augmented Generation Assistant** that retrieves approved standards, policies, procedures, and knowledge resources through identity-aware access controls.

The repository connects executive strategy, Zero-Trust architecture, network segmentation, secure retrieval, AI governance, operational readiness, incident response, cost management, and workforce implementation.

> **Scope and integrity statement:** This is an independently developed reference architecture and educational portfolio. All examples are synthetic, generalized, or fictional. No confidential employer information, protected data, proprietary operational metrics, production credentials, real network addresses, or internal architecture from any organization is included.


## Start here

**Status:** Reference architecture and educational documentation. Deployment-ready infrastructure and validated production controls are not supplied.

| Your goal | Starting point |
|---|---|
| Understand the business decision | [Executive summary](01-executive-brief/executive-summary.md) |
| Inspect design reasoning | [Architecture decisions](02-reference-architecture/architecture-decision-records/) |
| Explore the technical model | [Architecture overview](02-reference-architecture/architecture-overview.md) |
| Practice with fictional material | [Demo lab](07-demo-lab/README.md) |

No infrastructure deployment is required to read the documents.

## Suggested portfolio exercise

Select one architecture decision. Explain the business problem, two alternatives, and the tradeoff behind the selected approach. Identify identity and data boundaries and how you would verify them. Write a revised decision for a fictional organization with different constraints.

**Deliverable:** An architecture decision record, trust-boundary explanation, and proposed verification plan. Identify your own contribution and distinguish design work from implementation and executed tests.

## Reuse

No repository-wide license file is currently present. Obtain appropriate permission before redistributing or commercially reusing materials; public access alone is not a reuse license.


## Portfolio Purpose

Enterprise AI requires more than a model and user interface. A supportable implementation must address:

* Business ownership
* Identity and access
* Data classification
* Network segmentation
* Secure retrieval
* Model and tool controls
* Prompt-injection risk
* Logging and observability
* Incident response
* Service-level expectations
* Cost governance
* Workforce readiness
* Human accountability

This repository demonstrates how those responsibilities can be organized into one governed architecture.

## Reference Use Case

### Secure Enterprise RAG Assistant for Architecture Standards

Authorized users query a governed AI assistant to retrieve approved architecture standards, policies, procedures, and operational knowledge.

The reference design assumes:

* Approved documents are classified before ingestion
* Retrieval respects the requesting user’s permissions
* Source systems remain authoritative
* Vector storage is protected as sensitive derived data
* Prompts and retrieved content are treated as potentially untrusted
* Model and tool access is explicitly authorized
* Consequential actions require human approval
* Queries, retrieval events, model activity, and outputs are logged
* Retention and deletion requirements are defined
* Incident-response and rollback paths exist before deployment

## What This Portfolio Demonstrates

* Executive and business-case framing
* Enterprise AI reference architecture
* Zero-Trust AI access design
* Hybrid-cloud connectivity considerations
* Network segmentation for AI workloads
* Architecture Decision Records
* NIST AI RMF governance mapping
* AI risk and control documentation
* Secure RAG and knowledge architecture
* Data-ingestion and retrieval-security patterns
* Operations, observability, and service management
* AI incident-response planning
* Cost-management considerations
* Synthetic demonstrations and test cases
* Architecture diagrams
* Interview and professional-positioning resources
* Infrastructure-as-Code planning and security requirements

## Current Implementation Boundary

This repository primarily documents architecture, governance, operations, and synthetic demonstration patterns.

The Infrastructure-as-Code section currently provides an implementation roadmap and control requirements. It does not yet contain deployment-ready Terraform modules, automated deployment pipelines, or validated container configurations.

No component should be represented as production-ready until it has completed security review, automated validation, deployment testing, cost analysis, failure testing, rollback testing, and documentation verification.

## Target Audiences

| Audience                             | Primary Value                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| CIOs and technology executives       | Business alignment, governance, risk, cost, and implementation oversight             |
| Enterprise infrastructure architects | Architecture patterns, connectivity, segmentation, and operational ownership         |
| AI infrastructure architects         | Secure RAG, model access, retrieval, observability, and AI operations                |
| Network and Zero-Trust architects    | Identity-aware access, segmentation, traffic control, and hybrid connectivity        |
| Cybersecurity leaders                | Risk registers, threat controls, logging, incident response, and governance          |
| Cloud and solutions architects       | Reference designs, decision records, service boundaries, and implementation planning |
| Service-management leaders           | Ownership, service levels, support models, escalation, and lifecycle management      |
| Educators and workforce leaders      | Applied architecture, governance, lab, and professional-development resources        |

## Repository Structure

```text
enterprise-ai-infrastructure-architecture/
├── README.md
├── 30-day-build-plan.md
├── 01-executive-brief/
│   └── executive-summary.md
├── 02-reference-architecture/
│   ├── architecture-overview.md
│   ├── hybrid-cloud-connectivity.md
│   ├── logical-architecture.md
│   ├── network-segmentation-model.md
│   ├── zero-trust-ai-access-model.md
│   └── architecture-decision-records/
│       ├── ADR-001-rag-vs-fine-tuning.md
│       ├── ADR-002-private-vs-public-llm.md
│       ├── ADR-003-vector-database-selection.md
│       └── ADR-004-ai-gateway-pattern.md
├── 03-security-governance/
│   ├── ai-risk-register.md
│   ├── data-classification-policy.md
│   ├── model-access-governance.md
│   ├── nist-ai-rmf-mapping.md
│   ├── owasp-llm-top-10-controls.md
│   └── prompt-injection-control-plan.md
├── 04-infrastructure-as-code/
│   └── README.md
├── 05-rag-knowledge-architecture/
│   ├── document-ingestion-pipeline.md
│   ├── rag-design-pattern.md
│   ├── retrieval-security.md
│   ├── sample-use-cases.md
│   └── vector-database-model.md
├── 06-operations-observability/
│   ├── ai-ops-runbook.md
│   ├── cost-management.md
│   ├── incident-response-playbook.md
│   ├── logging-monitoring-model.md
│   └── sla-slo-model.md
├── 07-demo-lab/
│   ├── README.md
│   ├── sample-prompts.md
│   ├── test-cases.md
│   └── synthetic-data/
│       ├── fake-change-request.md
│       ├── fake-network-standard.md
│       └── fake-policy-doc.md
├── 08-diagrams/
│   ├── enterprise-ai-reference-architecture.mmd
│   ├── sdwan-ai-edge-architecture.mmd
│   └── zero-trust-ai-flow.mmd
└── 09-portfolio-story/
    ├── interview-talking-points.md
    ├── linkedin-post.md
    └── solution-architect-story.md
```

## Architecture Pillars

| Pillar                | Design Intent                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Mission alignment     | Connect the AI capability to a defined operational, workforce, risk, or customer outcome                         |
| Zero-Trust access     | Authenticate and authorize every user, workload, retrieval request, model interaction, and administrative action |
| Secure RAG            | Classify, approve, ingest, retrieve, and retain knowledge through controlled processes                           |
| Network segmentation  | Separate presentation, application, retrieval, model, data, and management services                              |
| Governance by design  | Translate AI policy and risk requirements into enforceable controls                                              |
| Human accountability  | Require human approval for consequential decisions and higher-risk actions                                       |
| Operational ownership | Define support, monitoring, escalation, service levels, incident response, and lifecycle responsibilities        |
| Auditability          | Log access, retrieval, model, tool, administrative, and security events                                          |
| Resilience            | Design failure handling, rollback, recovery, and continuity requirements before deployment                       |
| Cost governance       | Estimate, monitor, allocate, and review the cost of AI infrastructure and model consumption                      |
| Workforce readiness   | Prepare users, support teams, security teams, and leaders to operate the capability responsibly                  |

## Zero-Trust AI Control Model

The architecture applies Zero-Trust principles across:

1. **Identity** — Human and nonhuman identities are explicitly verified.
2. **Devices and workloads** — Access depends on approved security posture and workload identity.
3. **Data** — Classification and authorization determine what may be retrieved.
4. **Networks** — Segmentation and deny-by-default rules restrict communication paths.
5. **Models** — Model access is approved, monitored, and bounded by use case.
6. **Tools and integrations** — Agent actions use scoped permissions and explicit authorization.
7. **Outputs** — Responses are validated before they influence consequential activity.
8. **Operations** — Administrative actions, exceptions, and incidents are logged and reviewed.

## Repository Navigation

| Section                                                      | Primary Question                                                                        |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| [Executive Brief](01-executive-brief/)                       | Why should leaders consider this architecture?                                          |
| [Reference Architecture](02-reference-architecture/)         | How are the components, trust boundaries, and decisions organized?                      |
| [Security and Governance](03-security-governance/)           | What risks and controls govern the solution?                                            |
| [Infrastructure as Code](04-infrastructure-as-code/)         | How will secure, repeatable deployment assets be developed and validated?               |
| [RAG Knowledge Architecture](05-rag-knowledge-architecture/) | How are documents ingested, protected, retrieved, and governed?                         |
| [Operations and Observability](06-operations-observability/) | How will the solution be monitored, supported, measured, and recovered?                 |
| [Demo Lab](07-demo-lab/)                                     | How can the design be explored safely with synthetic examples?                          |
| [Diagrams](08-diagrams/)                                     | How are the major architecture relationships visualized?                                |
| [Portfolio Story](09-portfolio-story/)                       | How can the architecture be explained during interviews and professional conversations? |
| [30-Day Build Plan](30-day-build-plan.md)                    | How was the portfolio development organized?                                            |

## Framework Alignment

The repository references concepts and controls from:

* NIST AI Risk Management Framework
* NIST Cybersecurity Framework
* NIST SP 800-53
* NIST SP 800-207 Zero-Trust Architecture
* OWASP guidance for large language model and generative AI applications
* CIS Controls
* HIPAA Security Rule concepts for regulated administrative environments
* ISO/IEC 42001
* Secure software-development and data-governance practices
* Human-in-the-loop and responsible AI principles

Framework references demonstrate design alignment. They do not represent certification, endorsement, legal advice, or a formal compliance determination.

## Portfolio Status

| Section                      | Status                                      |
| ---------------------------- | ------------------------------------------- |
| Executive brief              | Available                                   |
| Reference architecture       | Available                                   |
| Security and governance      | Available                                   |
| Infrastructure as Code       | Roadmap established; implementation planned |
| RAG knowledge architecture   | Available                                   |
| Operations and observability | Available                                   |
| Synthetic demo lab           | Available                                   |
| Architecture diagrams        | Three Mermaid source diagrams available     |
| Portfolio story              | Available                                   |
| 30-day build plan            | Available                                   |

## Development Roadmap

Future development priorities include:

* Azure Terraform reference modules
* Local Docker Compose demonstration environment
* Policy-as-Code examples
* Infrastructure validation tests
* Security-scanning workflow
* Cost-estimation workflow
* Deployment, verification, rollback, and teardown runbooks
* Additional architecture diagrams
* Controlled synthetic deployment exercises

Items remain planned until their files, tests, and validation evidence are present in the repository.

## Deployment and Privacy Safeguards

Any future deployment assets should use synthetic data, fictional identities, nonproduction addresses, isolated accounts or subscriptions, approved secrets management, least-privilege access, and documented teardown procedures.

Users are responsible for reviewing configuration, target environments, identity permissions, network exposure, cost, regulatory obligations, and organizational authorization before deploying any example.

No public portfolio asset should contain employer, client, student, patient, production, or protected information.

## Privacy and Independence Statement

This portfolio is independently developed for architecture, education, professional development, and demonstration.

It does not contain confidential employer information, proprietary client documentation, protected health information, student records, production credentials, real network addresses, internal architecture, or operational data from any organization.

The views and materials presented here are those of the author and do not represent any employer, client, educational institution, technology provider, government agency, or certification body.

## Author

**James D. McClain, MBA**

Enterprise AI | Secure Infrastructure | Cybersecurity Governance | Zero Trust | Servant Leadership | Workforce Transformation

[View the complete GitHub portfolio](https://github.com/jdmc-services)

## Continue Exploring

Part of the [James D. McClain Technology & Learning Lab](https://github.com/jdmc-services): enterprise infrastructure, cybersecurity, responsible AI, and workforce development.

- [GitHub Portfolio & Skill-Validation Guide](https://github.com/jdmc-services/open-technology-learning-lab/blob/main/guides/github-portfolio-guide.md)
- [Professional networking and employment](https://www.linkedin.com/in/jdmcclain/)
- [Commercial advisory: JDMC Services](https://jdmcservices.com)
- [Nonprofit education and mentoring: EmpowerTechPathway](https://empowertechpathway.org)

Commercial and nonprofit activities have separate scopes. Keep inquiries and public examples free of confidential or sensitive information.

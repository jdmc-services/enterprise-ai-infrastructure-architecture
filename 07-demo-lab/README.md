# Demo Lab: Secure Enterprise RAG Assistant

**Section:** 07 — Demo Lab
**Version:** 1.0

---

**Maturity:** Documentation exercise with synthetic sources, illustrative responses, and proposed test cases. No runnable RAG application, deployed assistant, or measured control-effectiveness results are supplied.

## Purpose

This demo lab provides synthetic examples, sample prompts, test cases, and reference data that demonstrate how the Secure Enterprise RAG Assistant works in practice — without using any real enterprise data, systems, or configurations.

The demo lab is designed for:
- Portfolio demonstration to hiring managers and technical evaluators
- Architecture review conversations with enterprise teams
- Interview preparation — concrete examples to reference
- Onboarding new team members to the RAG system design

---

## Contents

| File | Description |
|---|---|
| `sample-prompts.md` | Example user queries and expected RAG responses |
| `test-cases.md` | Test cases for security, quality, and access control validation |
| `synthetic-data/fake-policy-doc.md` | Synthetic enterprise policy document for testing |
| `synthetic-data/fake-network-standard.md` | Synthetic network standard document for testing |
| `synthetic-data/fake-change-request.md` | Synthetic change request for testing |

---

## Important Notice

> All content in this demo lab is **synthetic and fictional**. No real enterprise policies, network configurations, system names, employee names, IP addresses, or confidential information are included. This content exists solely for portfolio and demonstration purposes.

---

## How to Use This Lab

### For Portfolio Review
Read `sample-prompts.md` to inspect illustrative expected responses to fictional enterprise queries; these are not captured outputs from a running assistant. Read `test-cases.md` to understand the security and quality validation approach.

### For Architecture Conversations
Read the [architecture overview](../02-reference-architecture/architecture-overview.md) when discussing design decisions. No runnable application or deployment walkthrough is supplied in this folder.

### For Security Discussions
Reference `test-cases.md` — specifically the prompt injection and RBAC bypass test cases — when discussing the security posture of the AI system.
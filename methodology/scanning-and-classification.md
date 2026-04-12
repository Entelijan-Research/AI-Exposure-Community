# Scanning and Classification Methodology

*Last updated: April 2026*

This document describes how Umai identifies and classifies exposed AI infrastructure on the public internet.

---

## What We Detect

Umai identifies AI and machine learning services that are accessible from the public internet without requiring authentication or insider knowledge. We look for:

- LLM inference endpoints (model serving APIs)
- Vector databases used for retrieval-augmented generation
- ML experiment tracking and model registries
- AI agent orchestrators and workflow engines
- GPU compute dashboards and training infrastructure
- Computer vision and generative AI interfaces
- AI-powered chatbot and assistant frontends

We maintain a library of detection signatures, each tailored to a specific AI product or framework. These signatures match on technical response characteristics rather than guesswork.

---

## Confidence Levels

Every record in our index is assigned a confidence level reflecting the strength of evidence:

**HIGH** - Strong, unambiguous evidence of an AI service. The detected product is purpose-built for AI/ML and the service responded with product-specific technical indicators. Published immediately.

**MEDIUM** - Moderate evidence. A single indicator matched but the service could potentially be non-AI. Published after automated re-verification confirms the service is still present.

**LOW/POSSIBLE** - Weak or ambiguous signals. These are never published to the public index. They remain internal candidates for future re-evaluation as our detection capabilities improve.

---

## Verification

Published records are continuously re-verified to ensure accuracy:

- Records are re-checked on a regular cadence
- Services that go offline or change are updated or removed
- An LLM-assisted review system flags potential misclassifications for human review
- Organizations can request manual review of any record via our opt-out process

---

## What We Do Not Do

- We do not attempt authentication or brute-force credentials
- We do not exploit vulnerabilities or access private data
- We do not modify, delete, or interact with discovered services beyond identification
- We do not scan private/RFC1918 address space
- We do not scan networks that have opted out
- We honor robots.txt for web-based discovery sources

---

## Responsible Practices

- Rate-limited probing with conservative connection limits per target
- Exponential backoff on connection failures
- Permanent exclusion lists for opted-out organizations
- Coordinated disclosure for critical findings (e.g., exposed secrets, patient data)
- All scanning originates from identifiable IP ranges with valid reverse DNS and abuse contacts

---

## Coverage

As of April 2026, Umai tracks:

- 120,000+ verified exposed AI services in the public index
- 140+ product-specific detection signatures
- Coverage across 140+ countries
- Continuous monitoring with updates multiple times daily

For questions about our methodology or to report a concern, contact methodology@entelijan.com.

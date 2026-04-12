# Scanning and Classification Methodology

*Last updated: April 2026*

This document describes Umai's full pipeline from initial discovery through classification and publication. It is intended for security researchers, infrastructure operators, and anyone seeking to understand how our data is produced.

---

## Table of Contents

1. [Overview](#overview)
2. [Discovery Sources](#discovery-sources)
3. [Port Discovery](#port-discovery)
4. [Deep Inspection](#deep-inspection)
5. [Fingerprint Architecture](#fingerprint-architecture)
6. [Confidence Classification](#confidence-classification)
7. [Publishing Gate](#publishing-gate)
8. [Verification Rescan Cycle](#verification-rescan-cycle)
9. [LLM-Assisted Classification](#llm-assisted-classification)
10. [Responsible Scanning Practices](#responsible-scanning-practices)

---

## Overview

Umai's pipeline transforms raw internet signals into classified, verified records of exposed AI infrastructure. The pipeline stages are:

```mermaid
flowchart LR
    subgraph Discovery
        A1[CertStream] --> Q
        A2[Passive DNS Feeds] --> Q
        A3[ASN Rotation<br>60 ASNs daily] --> Q
        A4[IPv4 Sweep<br>56K /16 blocks monthly] --> Q
        A5[Gov/Mil Discovery<br>76 domains, 30min] --> Q
    end

    Q[(ReconHit<br>242M rows)] --> B[Recon Batcher<br>500K hits/cycle]
    B --> SJ[(ScanJob Queue<br>global)]

    subgraph Workers["110 Workers (13 servers)"]
        SJ --> W1[Port Discovery<br>TCP probe]
        W1 --> W2[Deep Inspection<br>140+ fingerprints]
    end

    W2 --> C{Confidence?}
    C -->|AI-exclusive match| H[HIGH ✓]
    C -->|2+ probe matches| H
    C -->|1 non-exclusive probe| M[MEDIUM]
    C -->|Weak signal| P[POSSIBLE ✗]

    H --> PUB[(PublicAgentRecord<br>120K+ published)]
    M -->|After verification| PUB
    P -.->|Blocked| X[Never published]

    PUB --> VR[Verification Rescan<br>every 10min]
    VR --> PUB
    PUB --> LLM[LLM Classification<br>scan-interpret agent]
    LLM --> PUB
```

Each stage applies progressive filtering. Of millions of initial discovery candidates, only services that survive multi-stage verification reach the public index.

**Scale as of April 2026:**
- 242M ReconHit rows (71M unscanned backlog)
- 784,000 scan jobs processed per hour
- 4.7M ports deep-inspected every 2 hours
- 120,000+ verified published records
- 0.016% conversion rate (port → published record)

---

## Discovery Sources

We employ four primary discovery mechanisms, each optimized for different signal types:

### CertStream (Real-Time)

We monitor Certificate Transparency logs in real-time via CertStream. When a new certificate is issued for a domain matching AI-related patterns (e.g., `ml.`, `ai.`, `llm.`, `gpu.`, `inference.`, `model.`), the associated IP is queued for port scanning.

This catches newly deployed AI services within minutes of their TLS certificate being issued — often before the operator has finished configuration.

### Passive DNS Feeds

We ingest passive DNS data to identify domains resolving to IPs within known cloud ASN ranges that match AI-related naming patterns. This provides historical context and catches services that may not issue new certificates frequently.

### ASN Rotation Sweep

We maintain a curated list of 50+ ASN groups encompassing major cloud providers (AWS, GCP, Azure, OVH, Hetzner, DigitalOcean, etc.) and GPU-hosting specialists. We perform systematic IPv4 enumeration across these ASNs, rotating through the list to ensure full coverage within each scan cycle.

### IPv4 Sweep

A background full-IPv4 sweep runs continuously at regulated packet rates, covering the entire routable address space across our target port list. This catches AI services deployed on non-cloud infrastructure, residential IPs, and smaller hosting providers not in our ASN list.

---

## Port Discovery

### Methodology

We use masscan at 50,000 packets per second for initial port discovery across 49 ports selected for their association with AI/ML services:

**AI-Specific Default Ports:**
| Port | Common Service |
|------|---------------|
| 11434 | Ollama |
| 7860 | Gradio |
| 6333-6334 | Qdrant |
| 8265 | Ray Dashboard |
| 19530 | Milvus |
| 8080 | vLLM / TGI |
| 5000 | MLflow |
| 8888 | Jupyter |
| 3000 | Open WebUI / Streamlit |
| 9090 | Prometheus (ML monitoring) |

**Multi-Purpose Ports (also scanned):**
| Port | Rationale |
|------|-----------|
| 80, 443, 8080, 8443 | AI services behind reverse proxies |
| 3000, 5000, 8000 | Common dev server ports |
| 4000, 7000, 9000 | Various AI frameworks |

### Output

Each open port generates a **ReconHit** record containing the IP, port, timestamp, and discovery source. ReconHits are batched and deduplicated before being passed to deep inspection.

---

## Deep Inspection

When a port is confirmed open, we perform HTTP(S) probing to identify the specific service. Deep inspection sends targeted requests designed to elicit identifying responses from known AI products.

### Probe Methodology

For each fingerprint that targets the discovered port, we send the defined probe requests:

1. **Path requests**: GET/POST to paths like `/api/tags`, `/api/health`, `/v1/models`, `/docs`
2. **Header analysis**: Examine response headers for product-specific patterns
3. **Body matching**: Search response bodies for identifying strings, JSON structures, or HTML patterns
4. **Status code interpretation**: Certain 4xx codes with specific bodies indicate gated but identifiable services

### Connection Handling

- **Timeout**: 10-second connection timeout, 15-second response timeout
- **TLS**: We probe both HTTP and HTTPS on applicable ports
- **Redirects**: We follow up to 3 redirects within the same host
- **Abort cleanup**: Connections are forcefully terminated via Promise.race to prevent TLS socket leaks

### Rate Limiting

Deep inspection is rate-limited per target:

- Maximum 6 concurrent connections to any single IP
- 200ms stagger between probe requests to the same host
- Batch sizes capped to prevent connection flooding
- Exponential backoff on connection failures

---

## Fingerprint Architecture

Fingerprints are defined in YAML files, each targeting a specific AI product. As of April 2026, we maintain 140+ fingerprint definitions.

### Fingerprint Structure

```yaml
name: "ollama"
display_name: "Ollama"
category: "llm-inference"
ai_exclusive: true
default_ports: [11434]
probes:
  - path: "/api/tags"
    method: GET
    matchers:
      - type: body
        pattern: '"models"'
      - type: header
        key: "content-type"
        value: "application/json"
  - path: "/api/version"
    method: GET
    matchers:
      - type: body
        pattern: '"version"'
  - path: "/"
    method: GET
    matchers:
      - type: body
        pattern: "Ollama is running"
```

### Matcher Types

- **body**: Substring or regex match against response body
- **header**: Key-value match against response headers
- **status**: Expected HTTP status code
- **body_json**: JSONPath expression evaluation against parsed response
- **body_regex**: Full regex pattern with capture groups

### AI-Exclusive Flag

The `ai_exclusive` field is critical to our confidence system. Products marked as AI-exclusive are services that **only** exist in the AI/ML ecosystem:

**AI-Exclusive (single match = HIGH confidence):**
Ollama, Qdrant, Milvus, Weaviate, ChromaDB, vLLM, TGI, ComfyUI, Stable Diffusion WebUI, Ray, MLflow, Gradio, Kubeflow, HuggingFace Hub, LangServe, Triton Inference Server, BentoML, Open WebUI, text-generation-webui, LocalAI

**Non-Exclusive (requires multi-probe verification):**
Services running on generic frameworks that could serve non-AI purposes (e.g., a FastAPI server that happens to have `/docs`, a generic JSON API).

---

## Confidence Classification

Every finding is assigned a confidence level based on the strength of evidence:

```mermaid
flowchart TD
    MATCH[Fingerprint Matched] --> EXCLUSIVE{AI-Exclusive<br>product?}
    
    EXCLUSIVE -->|Yes| EXCLUSIVE_CHECK{Probe returned<br>valid data?}
    EXCLUSIVE_CHECK -->|Yes, model list etc| HIGH_1[HIGH ✓ Publish]
    EXCLUSIVE_CHECK -->|Empty/ambiguous| MEDIUM_1[MEDIUM → Verify]
    
    EXCLUSIVE -->|No| PROBE_COUNT{How many<br>probes matched?}
    PROBE_COUNT -->|2+ probes| HIGH_2[HIGH ✓ Publish]
    PROBE_COUNT -->|1 probe + corroboration| HIGH_3[HIGH ✓ Publish]
    PROBE_COUNT -->|1 probe only| MEDIUM_2[MEDIUM → Verify]
    PROBE_COUNT -->|0 probes, heuristic only| POSSIBLE[POSSIBLE ✗ Blocked]
    
    HIGH_1 --> PUB[Public Index]
    HIGH_2 --> PUB
    HIGH_3 --> PUB
    MEDIUM_1 --> VERIFY[Verification Rescan]
    MEDIUM_2 --> VERIFY
    VERIFY -->|Confirmed alive| PUB
    VERIFY -->|Failed/stale >7d| DELIST[Delisted]
    POSSIBLE --> QUEUE[Held for future rescan]
```

### Classification Rules

**HIGH Confidence:**
- Any match on an AI-exclusive fingerprint (single probe sufficient), OR
- Two or more probe matches on a non-exclusive fingerprint, OR
- One probe match on non-exclusive + corroborating evidence (AI-related certificate CN, known AI-hosting ASN + AI port)

**MEDIUM Confidence:**
- Single probe match on a non-exclusive fingerprint, OR
- AI-exclusive match that returned ambiguous data (e.g., empty model list)

**POSSIBLE (LOW) Confidence:**
- Weak signal matches (generic headers, common body strings on non-standard paths)
- Port open on AI-associated port but no fingerprint match
- Heuristic matches without probe confirmation

### False Positive Mitigation

We have identified and mitigated several classes of false positive:

- **Header-only matches**: A `content-type: application/json` header alone matches any REST API. We require body content for non-exclusive fingerprints.
- **Short keyword matches**: Terms like "model", "completion", or "inference" appear in non-AI contexts. We require path-specific matching and multi-signal confirmation.
- **SPA routing**: Single-page applications return the same HTML for all routes. We detect SPA patterns and discount body matches on these hosts.
- **Generic framework detection**: FastAPI's `/docs` endpoint exists on thousands of non-AI services. We only classify as AI when combined with AI-specific route matches.

---

## Publishing Gate

Not all findings reach the public index. The publishing gate enforces quality standards:

| Confidence | Action |
|-----------|--------|
| HIGH | Published immediately to public index |
| MEDIUM | Held for verification rescan; published only after confirmation |
| POSSIBLE | Never published; retained internally for research |

This three-tier gate ensures our public index maintains high accuracy. Currently, 120,000+ HIGH-confidence records are published, while 549,000+ POSSIBLE-confidence findings remain internal.

---

## Verification Rescan Cycle

Published records are continuously re-verified to ensure accuracy and freshness:

### Process

1. Records are queued for rescan every 48-72 hours
2. The original fingerprint probes are re-executed against the target
3. If the service is still present and matches: `last_seen` timestamp is updated
4. If the service no longer matches:
   - First failure: marked as "unverified"
   - Still failing after 7 days: removed from public index
5. If the service now requires authentication: reclassified as "secured" and removed

### Rationale for 7-Day Grace Period

AI services frequently experience brief outages, maintenance windows, or temporary network changes. The 7-day grace period prevents churn in the index from transient unavailability while still ensuring stale records are eventually purged.

---

## LLM-Assisted Classification

For ambiguous cases where automated fingerprinting produces uncertain results, we employ LLM-assisted classification:

### Use Cases

- **Ambiguous response analysis**: When probe responses contain mixed signals, an LLM evaluates whether the overall context indicates an AI service
- **Novel service detection**: When responses match no existing fingerprint but contain AI-related content, LLM classification helps identify new products for fingerprint development
- **False positive adjudication**: Edge cases flagged by automated checks are reviewed with LLM reasoning

### Implementation

- Self-hosted model (no data leaves our infrastructure)
- Classification is advisory — it informs confidence scoring but does not override fingerprint logic
- All LLM classifications are logged for audit and fingerprint improvement

---

## Responsible Scanning Practices

### Rate Limiting

- **Per-host**: Maximum 6 concurrent connections, 200ms between requests
- **Global**: 50,000 packets/second cap on port discovery
- **Backoff**: Exponential backoff on timeouts and connection refusals
- **Batch sizing**: Deep inspection batches are sized to prevent thundering herd effects

### Exclusion Lists

We maintain permanent exclusion lists for:
- Organizations that have requested opt-out
- Critical infrastructure identified as sensitive
- IPs that respond with abuse complaints
- Residential IP ranges (where identified)

### Abuse Complaint Handling

- All complaints are acknowledged within 24 hours
- Source IPs are immediately added to exclusion list pending review
- We maintain abuse contact addresses in rDNS and response headers on our scanning infrastructure
- Our scan packets identify themselves via rDNS (`scan-XX.umai.entelijan.com`)

### What We Never Do

- Attempt authentication bypass or credential stuffing
- Exploit discovered vulnerabilities
- Access or exfiltrate data from exposed services
- Perform denial-of-service or stress testing
- Scan at rates that could degrade target service availability
- Ignore opt-out requests

---

## Contact

For questions about our methodology, fingerprint submissions, or scanning concerns:

- **Technical**: methodology@entelijan.com
- **Opt-out**: optout@entelijan.com
- **Abuse**: abuse@entelijan.com

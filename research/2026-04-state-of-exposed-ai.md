# State of Exposed AI Infrastructure — April 2026

**Authors:** Entelijan Research Team  
**Published:** April 2026  
**Platform:** Umai AI Ecosystem Intelligence  

---

## Abstract

We present a comprehensive analysis of publicly exposed AI infrastructure on the internet as of April 2026, based on continuous scanning by the Umai platform. Our dataset encompasses 120,000+ confirmed exposed AI services across 140+ countries, identified through 140+ service-specific fingerprints. We find that 87% of exposed AI services operate without authentication, that Ollama and HuggingFace Hub constitute the largest share of exposures, and that government and military networks in multiple nations host discoverable AI endpoints. We discuss the security implications of unauthenticated LLM inference, exposed model weights, and vector database data leakage as critical attack surface categories requiring immediate industry attention.

---

## 1. Introduction

The rapid proliferation of AI/ML infrastructure has created a new class of internet-facing attack surface. Unlike traditional web services where security practices are well-established, AI deployments often prioritize ease of development and inference speed over access controls. Default configurations for popular frameworks frequently bind to all interfaces without authentication, making them discoverable by any internet scanner.

This paper quantifies the scope of this problem using data from Umai, a purpose-built AI infrastructure reconnaissance platform. We present findings from our production database as of April 2026, covering the full spectrum of exposed services from single-GPU hobbyist Ollama instances to enterprise-scale inference clusters.

### 1.1 Scope

Our analysis covers:
- 120,000+ HIGH-confidence published records (services confirmed via multi-probe fingerprinting)
- 549,000+ POSSIBLE-confidence findings (weaker signals not included in published counts)
- 76 government/military domains across US, allied, and adversary nations
- Geographic distribution across 140+ countries
- Authentication posture assessment for all published records

### 1.2 Definitions

- **Exposed**: Publicly reachable from the internet on a non-authenticated endpoint
- **AI service**: Any software primarily designed for machine learning training, inference, data management, or orchestration
- **Authentication posture**: Whether the service requires credentials for basic access (read operations, health checks, model listing)

---

## 2. Methodology

### 2.1 Discovery

Umai employs four discovery methods operating continuously:

1. **CertStream monitoring**: Real-time ingestion of Certificate Transparency logs, filtering for AI-related domain patterns
2. **Passive DNS feeds**: Historical resolution data cross-referenced with cloud ASN ranges
3. **ASN rotation sweep**: Systematic enumeration of 50+ cloud and GPU-hosting ASN groups
4. **IPv4 sweep**: Background full-internet scanning at 50Kpps across 49 target ports

### 2.2 Fingerprinting

Each discovered open port undergoes deep inspection against our library of 140+ fingerprint definitions. Fingerprints specify HTTP probe paths, expected response patterns, and confidence modifiers. Services are classified only when probe responses match known AI product signatures.

### 2.3 Confidence System

- **HIGH**: AI-exclusive product match OR multi-probe confirmation on non-exclusive service
- **MEDIUM**: Single-probe match requiring verification rescan
- **POSSIBLE**: Weak signals retained internally but not published

All statistics in this paper reference HIGH-confidence records unless otherwise stated.

### 2.4 Limitations

- IPv6 space is not systematically scanned (sampled only via DNS discovery)
- Services behind CDN/WAF may be undercounted
- Geographic attribution uses GeoIP databases with known inaccuracies for some regions
- Authentication posture is assessed at the API level; network-layer controls (VPN, IP allowlists) are not detectable

---

## 3. Findings

### 3.1 Overall Exposure Landscape

As of April 2026, Umai's public index contains **120,000+ confirmed exposed AI services**. An additional **549,000+ POSSIBLE-confidence findings** exist in our internal database, representing services with weaker classification signals that may include both true AI services and false positives.

The published index has grown approximately 340% since January 2026, driven by the explosive adoption of local LLM inference tools (particularly Ollama) and the proliferation of AI development frameworks in production environments.

### 3.2 Top Exposed Products

| Product | Count | Share | Primary Port |
|---------|-------|-------|-------------|
| HuggingFace Hub | 22,000+ | 18.3% | 443, 8080 |
| Ollama | 19,000+ | 15.8% | 11434 |
| OpenClaw | 14,000+ | 11.7% | 8080, 3000 |
| Qdrant | 7,000+ | 5.8% | 6333 |
| ComfyUI | 4,000+ | 3.3% | 8188 |
| vLLM | 2,000+ | 1.7% | 8000 |
| Gradio | 1,800+ | 1.5% | 7860 |
| Ray | 1,700+ | 1.4% | 8265 |

**Key observations:**

- **HuggingFace Hub** leads in raw count, reflecting both the platform's dominance in model distribution and the common practice of self-hosting Hub mirrors without access controls.
- **Ollama** represents the fastest-growing category, having tripled in exposure count since February 2026. Its default binding to `0.0.0.0:11434` with no authentication is the primary contributing factor.
- **Qdrant** at 7,000+ instances represents a significant data leakage risk — each instance potentially contains embeddings derived from proprietary documents.

### 3.3 Geographic Distribution

| Country | Count | Share |
|---------|-------|-------|
| United States | 23,500+ | 19.6% |
| China | 13,000+ | 10.8% |
| Japan | 6,900+ | 5.8% |
| Germany | 4,800+ | 4.0% |
| France | 2,500+ | 2.1% |
| United Kingdom | 2,100+ | 1.8% |
| Russia | 1,800+ | 1.5% |
| Iran | 1,800+ | 1.5% |
| South Korea | 1,600+ | 1.3% |
| Netherlands | 1,400+ | 1.2% |

**Analysis:**

The United States dominates with nearly 20% of all exposures, driven by the concentration of cloud infrastructure (AWS, GCP, Azure) and the large AI developer population. China's 13,000+ exposures are notable given the Great Firewall — these represent services on Chinese cloud providers (Alibaba Cloud, Tencent Cloud) that are internet-facing by design.

Japan's disproportionately high count (6,900+ for a country its size) correlates with the rapid adoption of local LLM tools in Japanese developer communities, particularly Ollama and ComfyUI.

Iran's 1,800+ exposures warrant attention given sanctions regimes — many appear to be research institutions running HuggingFace model mirrors and Ollama instances.

### 3.4 Port Distribution

| Port | Count | Primary Service |
|------|-------|----------------|
| 11434 | 19,200+ | Ollama |
| 8080 | 18,400+ | Various (vLLM, TGI, HF Hub) |
| 443 | 15,300+ | HTTPS (multiple services) |
| 7860 | 2,100+ | Gradio |
| 6333 | 7,200+ | Qdrant |
| 8265 | 1,700+ | Ray Dashboard |
| 8188 | 4,100+ | ComfyUI |
| 3000 | 3,200+ | Open WebUI, various |
| 5000 | 1,900+ | MLflow, various |
| 8888 | 1,100+ | Jupyter |

Port 11434 has emerged as the single most significant AI-specific port on the internet, surpassing traditional ML ports like 8888 (Jupyter) that have existed for a decade.

### 3.5 Authentication Posture

```mermaid
pie title Authentication Posture of 120K+ Exposed AI Services
    "No Authentication" : 87
    "API Key" : 6
    "Basic Auth" : 3
    "Bearer Token" : 2
    "OAuth / SSO" : 1
    "Unknown" : 1
```

Of our 120,000+ published records:

| Posture | Count | Share |
|---------|-------|-------|
| No Authentication | 104,400+ | 87% |
| Partial Authentication | 9,600+ | 8% |
| Token/Key Required (misconfigured) | 6,000+ | 5% |

**87% of exposed AI services have no authentication whatsoever.** An attacker can interact with them using a single curl command.

"Partial authentication" indicates services where some endpoints are protected but critical ones are not (e.g., inference endpoint requires a key but model listing and health endpoints are open).

"Token/Key Required (misconfigured)" indicates services that implement authentication but leak the key in client-side code, documentation endpoints, or error messages.

### 3.6 Government and Military Exposure

We specifically track AI service exposure across government and military networks. Our current dataset spans **76 domains** across three categories:

**US Government/Military:**
- Department of Defense networks (.mil)
- Federal civilian agencies (.gov)
- National laboratories and federally funded research centers

**Allied Nations:**
- Five Eyes member military/government networks
- NATO member defense networks
- EU institutional networks

**Adversary/Competitor Nations:**
- Chinese military and government research institutes
- Russian federal networks
- Iranian government infrastructure

We do not disclose specific IP addresses or access details for government/military findings in public research. Organizations are notified through appropriate channels.

---

## 4. Discussion

### 4.1 Attack Surface Growth

The AI exposure surface is growing faster than any other category of internet-facing infrastructure we have measured. Contributing factors:

1. **"Works on my machine" to production in one step**: Tools like Ollama encourage local development with zero configuration, and developers deploy the same unconfigured instance to cloud VMs.
2. **No security defaults**: Unlike databases (which increasingly default to localhost-only binding), most AI tools default to binding all interfaces.
3. **GPU scarcity drives sharing**: Teams share GPU instances by making them internet-accessible rather than implementing proper access controls.
4. **Rapid ecosystem churn**: New AI tools launch weekly, each with their own security model (or lack thereof).

### 4.2 Critical Exposure Patterns

#### 4.2.1 Unauthenticated LLM Inference

An exposed Ollama instance allows an attacker to:
- Run arbitrary inference on the victim's GPU (resource theft)
- Pull/download models (bandwidth theft, potential IP theft for fine-tuned models)
- Push malicious models to the instance
- Extract the system prompt and any loaded context
- Use the instance as an anonymous proxy for generating harmful content

With 19,000+ exposed Ollama instances, this represents a massive pool of free compute for malicious actors.

#### 4.2.2 Exposed Model Weights

Self-hosted HuggingFace Hub instances and MLflow registries frequently expose proprietary fine-tuned models. These models may contain:
- Trade secrets embedded in fine-tuning data
- PII from training datasets
- Organization-specific knowledge bases
- Months of compute investment in fine-tuning

An attacker can download these models in minutes, gaining permanent access to the organization's AI IP.

#### 4.2.3 Vector Database Data Leakage

Qdrant, Milvus, and similar vector databases store embeddings derived from source documents. Exposed instances allow:
- Enumeration of all stored collections
- Full vector dumps (from which source text can often be reconstructed)
- Semantic search across private data
- Deletion or poisoning of vector data

The 7,000+ exposed Qdrant instances are particularly concerning as they commonly store RAG (Retrieval-Augmented Generation) data — embeddings of internal documents, support tickets, codebases, and communications.

#### 4.2.4 Training Infrastructure Compromise

Exposed Ray clusters and Jupyter instances with GPU access allow:
- Arbitrary code execution on GPU-equipped machines
- Cryptomining on expensive hardware
- Poisoning of active training runs
- Lateral movement into internal networks

### 4.3 The Authentication Gap

The finding that 87% of exposed AI services lack authentication points to a systemic industry failure rather than individual misconfiguration. Root causes:

1. **Framework defaults**: Ollama, Qdrant, Gradio, and others ship without authentication enabled
2. **Documentation gaps**: Security configuration is often buried or treated as optional
3. **Developer tooling mindset**: Many frameworks position themselves as development tools, not production infrastructure
4. **Authentication complexity**: Adding auth to a model serving endpoint requires integrating separate systems (reverse proxies, OAuth providers)

### 4.4 Comparison to Traditional Infrastructure

For context, the closest analog is the exposed database problem of the 2010s-2020s (MongoDB, Elasticsearch instances open to the internet). AI infrastructure exposure differs in key ways:

| Dimension | Exposed Databases (2018) | Exposed AI (2026) |
|-----------|--------------------------|-------------------|
| Time to exploit | Seconds | Seconds |
| Data at risk | Stored records | Models + inference + data |
| Compute risk | None | GPU resource theft |
| Supply chain risk | Low | High (model poisoning) |
| Lateral movement | Limited | High (code execution) |
| Scale | ~60K MongoDB | 120K+ AI services |

---

## 5. Recommendations

### For AI Framework Developers

1. **Default to localhost binding** — require explicit opt-in for network exposure
2. **Ship with authentication enabled** — even a simple token is better than nothing
3. **Warn on first remote connection** — detect and alert when first non-localhost request arrives
4. **Security documentation first** — make deployment security guides prominent, not afterthoughts

### For Deployers

1. **Never expose AI services directly to the internet** — use reverse proxies with authentication
2. **Audit your cloud VMs** — check for ports 11434, 7860, 6333, 8265 open to 0.0.0.0/0
3. **Use Umai** — search for your IP ranges and domains to discover exposures you don't know about
4. **Implement network segmentation** — AI training infrastructure should not be internet-routable

### For Cloud Providers

1. **Default security groups should block AI ports** — add 11434, 7860, 6333 to default deny lists
2. **Marketplace images should be hardened** — GPU instance images with pre-installed AI tools should include auth
3. **Alerting on known-bad configurations** — warn customers when AI-associated ports are opened to 0.0.0.0/0

---

## 6. Conclusion

The exposed AI infrastructure problem in April 2026 mirrors the exposed database epidemic of the previous decade, but with higher stakes. Unauthenticated LLM endpoints enable resource theft and content generation laundering. Exposed model registries leak proprietary IP worth millions in compute investment. Open vector databases expose the contents of RAG systems built on confidential documents.

With 120,000+ confirmed exposures, 87% lacking any authentication, and the growth rate showing no signs of deceleration, this represents one of the most significant and underappreciated attack surfaces on the modern internet.

The AI ecosystem must adopt security-by-default principles before the inevitable large-scale exploitation events drive reactive regulation. The window for proactive industry self-correction is narrowing.

---

## Appendix A: Data Access

Researchers can request access to aggregated, anonymized datasets from this study for academic purposes. Contact research@entelijan.com with your institutional affiliation and intended use.

## Appendix B: Methodology Reproducibility

Our full scanning methodology is documented at [methodology/scanning-and-classification.md](../methodology/scanning-and-classification.md). Fingerprint definitions are proprietary but detection logic is described in sufficient detail for independent verification.

---

*For questions about this research, contact research@entelijan.com.*  
*Cite as: Entelijan Research, "State of Exposed AI Infrastructure — April 2026," Umai Technical Report, April 2026.*

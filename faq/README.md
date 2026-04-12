# Frequently Asked Questions

## General

### What is Umai?

Umai is an AI ecosystem intelligence platform built by Entelijan Research. We continuously scan the public internet to discover and classify exposed AI infrastructure — LLM inference endpoints, model registries, vector databases, training clusters, and agent frameworks. Think of it as a specialized search engine for AI/ML services that are unintentionally accessible from the public internet.

### How is Umai different from Shodan or Censys?

Shodan and Censys are general-purpose internet scanners that catalog all services. Umai is purpose-built for AI/ML infrastructure with deep domain expertise:

- **140+ AI-specific fingerprints** that detect services general scanners miss entirely
- **Multi-probe confidence classification** that reduces false positives
- **AI-aware risk scoring** that understands the difference between an exposed model registry and a generic HTTP server
- **Continuous verification** that removes stale entries and confirms persistent exposures

General scanners might tell you port 11434 is open. Umai tells you it's running Ollama 0.3.x with 4 loaded models, no authentication, and the `/api/pull` endpoint accepts arbitrary model downloads to your GPU.

### Who uses Umai?

- **Security teams** monitoring their organization's AI attack surface
- **Penetration testers** scoping AI infrastructure during engagements
- **Researchers** studying the state of AI security at internet scale
- **Policy makers** understanding national AI exposure posture
- **AI developers** checking if their deployments are inadvertently public

### Is Umai free?

Umai offers a free tier with access to aggregate statistics and limited search. The Pro tier provides full record access, API queries, alerting, and historical data. Enterprise clients get custom scanning, private indexes, and dedicated coverage.

### What's the difference between Free and Pro?

| Feature | Free | Pro |
|---------|------|-----|
| Search public index | Limited (10/day) | Unlimited |
| Record detail | Summary only | Full fingerprint + metadata |
| API access | No | Yes |
| Alerts & monitoring | No | Yes |
| Historical data | No | 12-month lookback |
| Bulk export | No | Yes |
| Custom scan requests | No | Yes |

---

## Scanning & Data

### What does Umai scan?

We scan the public IPv4 address space across 49 ports commonly associated with AI/ML services. This includes standard ports like 8080 and 443, as well as AI-specific defaults like 11434 (Ollama), 7860 (Gradio), 6333 (Qdrant), 8265 (Ray), and others.

We only collect data that is publicly accessible without authentication. We never attempt to bypass access controls, brute-force credentials, or exploit vulnerabilities.

### How often do you scan?

Our scanning is continuous. Different discovery methods run at different cadences:

- **CertStream monitoring**: Real-time (processes certificate transparency logs as they're issued)
- **IPv4 sweep**: Full cycle completes approximately every 7 days
- **Verification rescan**: Existing records are re-verified every 48-72 hours
- **DNS discovery**: Continuous passive monitoring with active resolution cycles

A given IP/port combination is typically re-scanned every 2-3 days.

### Is this scanning legal?

Yes. Umai's scanning practices are consistent with those of established internet measurement platforms (Shodan, Censys, Project Sonar, etc.) that have operated for over a decade. We:

- Only access publicly reachable services on the internet
- Never attempt authentication bypass or credential guessing
- Never exploit vulnerabilities or access private data
- Respect robots.txt and abuse complaints
- Maintain an opt-out/exclusion list
- Rate-limit our scanning to avoid service disruption

Port scanning and banner grabbing of public internet services is legal in virtually all jurisdictions. Multiple courts have held that accessing publicly available data on the internet does not constitute unauthorized access.

### Do you scan government and military networks?

Umai does discover AI services running on government and military networks when those services are publicly reachable from the internet. We currently track exposures across 76 government and military domains spanning US, allied, and other nations.

We apply the same responsible practices to all targets regardless of operator. Government entities can request opt-out through the same process as any other organization.

### What countries do you cover?

Umai scans globally. Our current index includes services in 140+ countries. The top countries by exposure count are the United States, China, Japan, Germany, France, the United Kingdom, Russia, and Iran — reflecting where AI infrastructure is most heavily deployed.

### What data do you store about discovered services?

For each confirmed AI service, we store:

- IP address and port
- Service fingerprint (product name, version if detectable)
- Authentication posture (authenticated, unauthenticated, partially authenticated)
- TLS status
- Geographic location (country, ASN)
- First seen / last seen timestamps
- Confidence classification
- Risk band and severity score

We do **not** store:

- Actual model weights or data from vector databases
- Authentication credentials
- Request/response bodies beyond what's needed for fingerprinting
- Personal information about service operators

### What AI services does Umai detect?

Our fingerprint library covers 140+ distinct AI products and frameworks including:

- **LLM Serving**: Ollama, vLLM, TGI (Text Generation Inference), llama.cpp server, LocalAI, GPT4All, Kobold.cpp
- **Model Hubs**: HuggingFace Hub, MLflow Model Registry, BentoML, Seldon Core
- **Vector Databases**: Qdrant, Milvus, Weaviate, ChromaDB, LanceDB, Pinecone (self-hosted)
- **AI Frontends**: Gradio, Streamlit, Chainlit, Open WebUI, LibreChat, text-generation-webui
- **Orchestration**: Ray, Kubeflow, Apache Airflow (ML pipelines), Prefect
- **Training**: Jupyter with GPU, NVIDIA Triton, DeepSpeed, distributed PyTorch
- **Computer Vision**: ComfyUI, Stable Diffusion WebUI (AUTOMATIC1111, Forge), YOLO inference servers
- **Agent Frameworks**: LangServe, AutoGPT, CrewAI endpoints
- **Speech/Audio**: Whisper API, Coqui TTS, ElevenLabs self-hosted

### What is a "fingerprint" in Umai's context?

A fingerprint is a set of detection criteria that identifies a specific AI product or service. Each fingerprint is defined in a YAML file and specifies:

- Which ports to probe
- What HTTP paths to request
- What response patterns to look for (headers, body content, status codes)
- Whether the product is "AI-exclusive" (only AI services would match) or could match non-AI services
- Confidence modifiers

For example, a request to `/api/tags` on port 11434 that returns JSON with a `models` array is a strong fingerprint for Ollama.

---

## Opt-Out & Removal

### How do I get my IP removed from Umai?

Email optout@entelijan.com with:

1. The IP address(es) or CIDR range(s) you want excluded
2. Brief verification of ownership (a whois match, reverse DNS, or email from a domain matching the IP's rDNS)

We process removal requests within 48 hours. Removed ranges are added to a permanent exclusion list and will not be re-scanned.

### Can I request that Umai not scan my infrastructure at all?

Yes. Send your CIDR ranges to optout@entelijan.com. We add them to our permanent exclusion list before the next scan cycle. This excludes both discovery scanning and verification rescans.

### I secured my service. How long until it disappears from the index?

Our verification rescan runs every 48-72 hours. If your service is no longer publicly accessible or now requires authentication, it will be automatically removed from the public index within 3-7 days. You can also email us to expedite removal.

---

## Coverage & Requests

### Can I request scanning for a specific IP or network?

Pro and Enterprise users can submit scan requests for specific targets. Free users cannot direct our scanning — discovery is driven by our automated pipeline.

Note that we will only scan targets you are authorized to have scanned (your own infrastructure or infrastructure you have written permission to assess).

### Why isn't my AI service showing up in Umai?

Possible reasons:

1. **It's properly secured**: If your service requires authentication, Umai won't classify it as exposed
2. **Non-standard port**: We scan 49 ports; if your service runs on an uncommon port, we may not have discovered it yet
3. **Recently deployed**: Our full scan cycle takes ~7 days; new services may not appear immediately
4. **Behind CDN/WAF**: Services behind Cloudflare or similar may not be reachable on their origin IP
5. **No matching fingerprint**: If it's a niche or custom AI service, we may not have a fingerprint for it yet

### How do I report a false positive?

Open an issue in this repository or email fp@entelijan.com with:

- The IP and port
- What Umai classified it as
- What it actually is
- Any evidence (screenshot, headers)

We take false positive reports seriously and use them to improve our fingerprint accuracy.

---

## Security & Ethics

### Is Umai itself a security risk?

We understand the concern. Our position:

- The services we index are already publicly reachable — anyone with nmap could find them
- We do not provide exploitation tools or techniques
- Our public index shows less detail than what an attacker would gather in seconds with curl
- The value we provide is **defensive awareness** — helping organizations discover exposures they didn't know existed
- This mirrors the established model of Shodan, Censys, and similar platforms

### Do you notify organizations about critical exposures?

For critical exposures (unauthenticated LLM endpoints on government networks, healthcare AI with potential patient data, etc.), we make reasonable attempts to notify the responsible party through standard abuse contacts and security@ email addresses.

### What is your data retention policy?

- Active records (service still accessible): Retained indefinitely while the service is public
- Removed records (opted out or no longer accessible): Purged within 30 days
- Scan metadata (connection logs, raw responses): Retained for 90 days for debugging, then purged
- We do not sell raw scan data to third parties

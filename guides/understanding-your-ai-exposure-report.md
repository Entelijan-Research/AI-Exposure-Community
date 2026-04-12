# Understanding Your Umai Exposure Report

*A guide for organizations that have received an exposure notification from Umai.*

---

## Overview

If you're reading this, your organization likely has one or more AI services that are publicly accessible on the internet. This guide explains what each field in an Umai exposure report means, what actions to take, and how to work with us.

---

## Report Fields Explained

### IP Address and Port

The network endpoint where the exposed service was discovered. This is the public-facing IP and port that responded to our probes.

**What to check**: Verify this IP belongs to your organization. Cross-reference with your cloud provider's console, IPAM system, or asset inventory.

### Product / Service Name

The AI software identified through our fingerprinting process (e.g., "Ollama", "Qdrant", "Gradio", "HuggingFace Hub").

**What to check**: Confirm whether this product is intentionally deployed and whether it should be internet-facing.

### Confidence Level

How certain we are that this is genuinely an AI service (not a false positive):

| Level | Meaning | Implication |
|-------|---------|-------------|
| **HIGH** | AI-exclusive product positively identified via multiple probe responses | Very likely accurate. Treat as confirmed. |
| **MEDIUM** | Single-probe match on a non-exclusive fingerprint, awaiting verification rescan | Probably accurate but verify manually before taking action. |

Only HIGH and verified MEDIUM records appear in public reports. POSSIBLE-confidence findings are never shared externally.

### Authentication Posture (authPosture)

Whether the service requires credentials for access:

| Value | Meaning |
|-------|---------|
| **NONE** | No authentication required. Anyone can interact with the full API. |
| **PARTIAL** | Some endpoints are protected, but critical ones are open (e.g., inference works without auth but model management requires a key). |
| **WEAK** | Authentication exists but is bypassable (default credentials, key leaked in client code, etc.). |
| **PRESENT_MISCONFIGURED** | Auth is implemented but a misconfiguration allows bypass on certain paths or methods. |

### Risk Band

An overall risk categorization based on the combination of product type, authentication posture, and exposure context:

| Band | Meaning | Urgency |
|------|---------|---------|
| **CRITICAL** | Unauthenticated access to services capable of code execution, data exfiltration, or model manipulation on high-value infrastructure | Immediate action required (hours) |
| **HIGH** | Unauthenticated access to inference endpoints or data stores with potential sensitive content | Action required within 24-48 hours |
| **MEDIUM** | Exposed services with limited capability or partial authentication | Action required within 1-2 weeks |
| **LOW** | Services with minimal attack surface or read-only exposure of non-sensitive data | Address in next maintenance cycle |

### Severity Score

A numeric score from 0-100 computed from:

- **Product risk weight** (40%): Based on what the product is capable of (code execution > inference > read-only)
- **Authentication posture** (30%): NONE scores highest, PRESENT_MISCONFIGURED lower
- **Network context** (15%): Government/military/healthcare networks score higher
- **Exposure duration** (15%): Longer exposure = higher score (more time for exploitation)

**Score ranges:**
- 80-100: Critical (matches CRITICAL risk band)
- 60-79: High
- 40-59: Medium
- 0-39: Low

### First Seen / Last Seen

- **First Seen**: When our scanners first detected this exposure
- **Last Seen**: When our most recent verification confirmed it's still exposed

If `Last Seen` is more than 7 days old, the record may have already been removed from our public index (service was secured or went offline).

### Geographic Location

Country and ASN derived from GeoIP databases. Note that this reflects where the IP is registered, which may differ from the physical server location in some cloud deployments.

### TLS Status

Whether the service uses encrypted transport:

| Value | Meaning |
|-------|---------|
| **NONE** | Plain HTTP only — traffic is unencrypted |
| **PRESENT** | HTTPS available (valid or self-signed certificate) |
| **INVALID** | TLS present but certificate is expired, wrong hostname, or otherwise invalid |

---

## Recommended Actions by Risk Band

### CRITICAL — Immediate Response

1. **Block access NOW**: Add a firewall rule or security group change to deny all inbound traffic to the affected port within minutes of reading this report
2. **Assume compromise**: If the service has been exposed for more than 24 hours, assume an attacker has already accessed it
3. **Audit logs**: Check application and access logs for unauthorized activity
4. **Assess data impact**: Determine what data was accessible (models, embeddings, inference context)
5. **Incident response**: Engage your security team for full incident investigation
6. **Secure and redeploy**: Do not simply add auth to the existing instance — rebuild from a known-good state

### HIGH — Urgent Action

1. **Restrict access**: Implement authentication or network-level access controls within 24 hours
2. **Audit for abuse**: Review logs for unfamiliar requests or data access patterns
3. **Inventory**: Determine what models, data, or capabilities were exposed
4. **Harden**: Follow the product-specific hardening guide (see our [Guides](../guides/) section)
5. **Monitor**: Set up alerts for future exposure

### MEDIUM — Planned Remediation

1. **Verify the finding**: Confirm the service is yours and assess whether the exposure is intentional
2. **Plan remediation**: Schedule access control implementation in your next sprint
3. **Assess risk**: Determine if any sensitive data is accessible through the exposed endpoints
4. **Implement controls**: Add authentication, restrict to VPN/internal network, or decommission if unused

### LOW — Maintenance

1. **Acknowledge**: Confirm you're aware of the exposure
2. **Assess intent**: Determine if this is intentionally public (some services are meant to be open)
3. **Add to backlog**: If unintentional, schedule hardening in a future maintenance window
4. **Document**: If intentional, document the risk acceptance decision

---

## How to Verify the Finding Yourself

Before taking action, you may want to independently verify what we found:

### Basic verification:

```bash
# Replace IP, PORT, and PATH with values from your report
curl -v http://IP:PORT/

# For Ollama specifically:
curl http://IP:11434/api/tags

# For Qdrant:
curl http://IP:6333/collections

# For Gradio:
curl http://IP:7860/info

# For HuggingFace Hub:
curl http://IP:8080/api/models
```

### From outside your network:

It's important to test from OUTSIDE your corporate network/VPN to confirm the service is truly internet-accessible. Use:
- A mobile hotspot
- A cloud shell (AWS CloudShell, GCP Cloud Shell)
- A VPS in a different network

If you can reach the service from outside your network without credentials, it's exposed.

---

## Requesting Removal / Opt-Out

### Immediate removal request:

Email **optout@entelijan.com** with:
- The IP address(es) from your report
- Your organization name
- Brief ownership verification (matching whois record, email from the registered domain, or screenshot of cloud provider console)

We process removal requests within 48 hours.

### Automatic removal:

If you secure the service (add authentication, block the port, or take it offline), our verification rescan will detect this within 3-7 days and automatically remove the record.

### Permanent exclusion:

If you want your entire IP range excluded from future scanning:
- Email optout@entelijan.com with CIDR ranges
- These are added to our permanent exclusion list
- Excluded ranges are never re-scanned

---

## Setting Up Monitoring

### Umai Pro Monitoring

With a Pro subscription, you can:

1. **Register your IP ranges**: Add CIDR blocks associated with your organization
2. **Enable alerting**: Receive email/webhook notifications within hours if a new AI exposure is detected on your registered ranges
3. **Historical tracking**: View exposure history and remediation timelines
4. **API integration**: Pull exposure data into your SIEM or vulnerability management platform

### Self-Monitoring

Even without an Umai subscription, you can monitor your own exposure:

```bash
# Scan your own infrastructure for common AI ports:
nmap -p 11434,7860,6333,8265,8188,19530,5000,8888 YOUR_IP_RANGE

# Check if any respond:
for port in 11434 7860 6333 8265 8188; do
  timeout 3 bash -c "echo > /dev/tcp/YOUR_IP/$port" 2>/dev/null && echo "Port $port OPEN"
done
```

### Integration with Existing Tools

Add AI-specific port checks to your existing:
- **Vulnerability scanners** (Nessus, Qualys): Custom port checks for 11434, 7860, 6333
- **Cloud security posture management** (CSPM): Rules for security groups allowing AI ports from 0.0.0.0/0
- **Network monitoring**: Alerts on outbound traffic to AI-associated ports from unexpected hosts

---

## Frequently Asked Questions About Reports

### "Is this a real finding or a false positive?"

If the confidence level is HIGH and the product name matches something you actually deploy, it's almost certainly real. Our false positive rate for HIGH-confidence records is below 2%.

If you believe it's a false positive, email fp@entelijan.com with evidence and we'll investigate.

### "The service is intentionally public. Is that a problem?"

Some AI services are meant to be public (demo endpoints, open research models). If this is intentional:
- Ensure you've performed a risk assessment
- Document the risk acceptance
- Consider whether authentication-free access is truly necessary
- Monitor usage to detect abuse

### "How long has this been exposed?"

Check the `First Seen` field in your report. This is when OUR scanner first detected it — the actual exposure may have started earlier (before our scanner reached that IP in its rotation).

### "Could someone have already exploited this?"

If `authPosture` is NONE and `First Seen` is more than a few days ago: **assume yes**. The internet is continuously scanned by malicious actors. An unauthenticated AI service is typically discovered and probed within hours of being exposed.

### "We use a VPN — how is this exposed?"

Common causes:
- The cloud VM has a public IP in addition to the VPN interface
- Docker port publishing bypasses host firewall rules
- The security group allows inbound traffic that the OS firewall doesn't block
- A load balancer or NAT device forwards the port

### "What should I tell my management?"

Key points:
1. An AI service owned by our organization is accessible from the public internet without authentication
2. The risk level is [CRITICAL/HIGH/MEDIUM/LOW] based on what an attacker could do with access
3. We need to [immediate action / scheduled remediation] to resolve this
4. We should audit for potential unauthorized access during the exposure window

---

## Need Help?

- **Product-specific guides**: See our [Guides](../guides/) section for detailed hardening instructions
- **Technical questions**: Open an issue in this repository
- **Urgent concerns**: Contact security@entelijan.com
- **Enterprise support**: Enterprise customers have access to dedicated security engineering assistance

---

*This guide is maintained by Entelijan Research. Last updated April 2026.*

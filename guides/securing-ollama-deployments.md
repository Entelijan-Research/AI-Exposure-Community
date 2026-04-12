# Securing Ollama Deployments

*A practical guide for the 19,000+ exposed Ollama instances we've found on the internet.*

---

## Why This Guide Exists

Ollama is the most commonly exposed AI service on the public internet. As of April 2026, Umai's index contains over 19,000 Ollama instances accessible without authentication. This guide explains why this happens and how to fix it.

---

## The Problem: Ollama's Default Configuration

By default, Ollama binds to `0.0.0.0:11434` - listening on all network interfaces with no authentication. This is a deliberate design choice for local development convenience, but it means that **any Ollama instance running on a cloud VM is immediately accessible to the entire internet**.

There is no built-in authentication mechanism in Ollama. The API is fully open by design.

### What this looks like

```bash
# Anyone on the internet can do this to your Ollama instance:
curl http://YOUR_PUBLIC_IP:11434/api/tags
```

Response:
```json
{
  "models": [
    {"name": "llama3:70b", "size": 39943204864, ...},
    {"name": "codellama:34b", "size": 19832381440, ...},
    {"name": "mistral:latest", "size": 4109853440, ...}
  ]
}
```

---

## What an Attacker Can Do

With access to an unauthenticated Ollama instance, an attacker can:

### 1. Run Inference (Resource Theft)

```bash
curl http://TARGET:11434/api/generate -d '{
  "model": "llama3:70b",
  "prompt": "Write me a phishing email targeting Bank of America customers"
}'
```

Your GPU cycles are consumed. The attacker gets free inference for any purpose - malware generation, social engineering content, CSAM, or simply running production workloads at your expense.

### 2. Download Your Models (IP Theft)

```bash
# List all models
curl http://TARGET:11434/api/tags

# Pull (download) model weights
curl http://TARGET:11434/api/show -d '{"name": "your-fine-tuned-model:latest"}'
```

If you've loaded fine-tuned models containing proprietary knowledge, an attacker can exfiltrate them entirely. Months of training compute and proprietary data - gone in minutes.

### 3. Push Malicious Models

```bash
curl http://TARGET:11434/api/pull -d '{
  "name": "malicious-user/backdoored-llama3:latest"
}'
```

An attacker can push or pull arbitrary models to your instance. This enables:
- Model poisoning (replacing your model with a backdoored version)
- Disk exhaustion (pulling massive models to fill storage)
- Supply chain attacks on downstream applications using your Ollama instance

### 4. Denial of Service

```bash
# Load the largest available model, consuming all VRAM
curl http://TARGET:11434/api/generate -d '{
  "model": "llama3:70b",
  "prompt": "x",
  "options": {"num_ctx": 128000}
}'
```

Saturating GPU memory crashes other workloads sharing the same hardware.

### 5. Network Reconnaissance

Ollama's API reveals system information (GPU type, available memory, loaded models) that helps an attacker understand your infrastructure for further exploitation.

---

## How to Secure Ollama

### Option 1: Bind to Localhost Only (Simplest)

If Ollama only needs to be accessed from the same machine:

```bash
# Set the OLLAMA_HOST environment variable
export OLLAMA_HOST=127.0.0.1:11434

# Or in systemd service file:
# /etc/systemd/system/ollama.service
[Service]
Environment="OLLAMA_HOST=127.0.0.1:11434"
```

Then restart Ollama:
```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

**Verify it's working:**
```bash
# This should work (from the same machine):
curl http://127.0.0.1:11434/api/tags

# This should NOT work (from another machine):
curl http://YOUR_PUBLIC_IP:11434/api/tags
# Expected: connection refused
```

### Option 2: Reverse Proxy with Authentication

If you need remote access to Ollama (e.g., from a separate application server), put it behind an authenticated reverse proxy.

**Nginx with basic auth:**

```nginx
# /etc/nginx/sites-available/ollama
server {
    listen 443 ssl;
    server_name ollama.internal.yourcompany.com;

    ssl_certificate /etc/ssl/certs/ollama.crt;
    ssl_certificate_key /etc/ssl/private/ollama.key;

    # Basic auth
    auth_basic "Ollama API";
    auth_basic_user_file /etc/nginx/.ollama_htpasswd;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=ollama:10m rate=10r/s;
    limit_req zone=ollama burst=20 nodelay;

    location / {
        proxy_pass http://127.0.0.1:11434;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # Timeout for long inference requests
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }

    # Block model management endpoints from non-admin IPs
    location ~ ^/api/(pull|push|delete|copy) {
        allow 10.0.0.0/8;  # Internal network only
        deny all;
        proxy_pass http://127.0.0.1:11434;
    }
}
```

Generate the password file:
```bash
sudo apt install apache2-utils
sudo htpasswd -c /etc/nginx/.ollama_htpasswd apiuser
```

**Caddy with bearer token (simpler):**

```
ollama.internal.yourcompany.com {
    @unauthorized {
        not header Authorization "Bearer YOUR_SECRET_TOKEN_HERE"
    }
    respond @unauthorized 401

    reverse_proxy 127.0.0.1:11434
}
```

### Option 3: Firewall Rules

If you need Ollama accessible on the network but only from specific IPs:

**Using UFW (Ubuntu/Debian):**
```bash
# Deny all traffic to Ollama port by default
sudo ufw deny 11434

# Allow only specific IPs
sudo ufw allow from 10.0.1.50 to any port 11434
sudo ufw allow from 192.168.1.0/24 to any port 11434

sudo ufw reload
```

**Using iptables:**
```bash
# Drop all incoming traffic to 11434
sudo iptables -A INPUT -p tcp --dport 11434 -j DROP

# Allow from specific IP (insert BEFORE the drop rule)
sudo iptables -I INPUT -p tcp -s 10.0.1.50 --dport 11434 -j ACCEPT
```

**Cloud provider security groups (AWS example):**
```
Inbound rule:
  Type: Custom TCP
  Port: 11434
  Source: sg-xxxxxxxx (your application server's security group)
  # DO NOT use 0.0.0.0/0
```

### Option 4: SSH Tunnel (For Development)

If you need occasional remote access during development:

```bash
# From your local machine, create a tunnel:
ssh -L 11434:127.0.0.1:11434 user@your-gpu-server

# Now access Ollama locally:
curl http://127.0.0.1:11434/api/tags
# Traffic is encrypted and authenticated through SSH
```

### Option 5: WireGuard/VPN

For production multi-machine setups, place Ollama on a private network accessible only via VPN:

```ini
# /etc/wireguard/wg0.conf on the Ollama server
[Interface]
Address = 10.100.0.1/24
ListenPort = 51820
PrivateKey = <server_private_key>

[Peer]
PublicKey = <client_public_key>
AllowedIPs = 10.100.0.2/32
```

Bind Ollama to the WireGuard interface:
```bash
export OLLAMA_HOST=10.100.0.1:11434
```

---

## Recommended Security Checklist

| Action | Priority | Effort |
|--------|----------|--------|
| Set `OLLAMA_HOST=127.0.0.1` | Critical | 1 minute |
| Block port 11434 in cloud security group | Critical | 2 minutes |
| Add reverse proxy with authentication | High | 30 minutes |
| Enable TLS on proxy | High | 15 minutes |
| Rate-limit API requests | Medium | 10 minutes |
| Restrict model management endpoints | Medium | 15 minutes |
| Set up access logging | Medium | 10 minutes |
| Implement IP allowlisting | Low | 10 minutes |

---

## How to Check If You're Exposed Right Now

### Self-check:

```bash
# From a machine OUTSIDE your network (e.g., your phone's hotspot):
curl -m 5 http://YOUR_SERVER_IP:11434/api/tags

# If you get a JSON response with models listed: YOU ARE EXPOSED
# If you get "connection refused" or timeout: you're probably fine
```

### Check via Umai:

Visit [umai.entelijan.com](https://umai.entelijan.com) and search for your IP address or domain. If your Ollama instance appears in our index, it was publicly accessible when we last scanned it.

---

## Common Mistakes

### "I set OLLAMA_HOST but it's still exposed"

Make sure you restarted the Ollama service AFTER setting the variable:
```bash
sudo systemctl restart ollama
# Verify:
ss -tlnp | grep 11434
# Should show 127.0.0.1:11434, NOT 0.0.0.0:11434
```

### "I'm behind a firewall but Ollama is still in Umai's index"

- Check if your cloud provider's security group allows 11434 inbound
- Check if you have a load balancer or NAT forwarding the port
- Docker containers with `-p 11434:11434` bypass host firewall rules (UFW, iptables) on many Linux configurations

### "I use Docker and thought the network was isolated"

Docker's default bridge network does NOT isolate from the host's public interface when you publish ports:

```bash
# THIS EXPOSES OLLAMA TO THE INTERNET:
docker run -p 11434:11434 ollama/ollama

# This restricts to localhost:
docker run -p 127.0.0.1:11434:11434 ollama/ollama
```

### "I added auth to my reverse proxy but Ollama is still directly accessible"

Having a reverse proxy doesn't help if Ollama is ALSO listening on the public interface. You must:
1. Bind Ollama to 127.0.0.1
2. AND set up the reverse proxy
3. AND block direct port access via firewall

---

## Reporting an Exposure

If you've been notified by Umai that your Ollama instance is exposed:

1. **Secure it immediately** using one of the methods above
2. **Audit for abuse**: Check Ollama logs for unfamiliar model pulls or inference requests
3. **Rotate any secrets**: If your Ollama instance had access to fine-tuned models or custom system prompts, consider them compromised
4. **Request removal**: After securing, email optout@entelijan.com or wait 3-7 days for our verification rescan to remove the record automatically

---

*Questions? Open an issue in this repository or contact guides@entelijan.com.*

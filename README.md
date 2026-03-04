<div align="center">

# ClawProtect

### Defense-in-Depth AI Security Stack for Agent Gateways

[![Version](https://img.shields.io/badge/version-1.0.0-orange)](https://github.com/ibrahimsaleem/ClawProtect)
[![Go](https://img.shields.io/badge/go-1.24%2B-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-Apache%202.0-7CB342)](#license)
[![OWASP](https://img.shields.io/badge/OWASP-LLM%20Top%2010-2E86C1)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
[![Modules](https://img.shields.io/badge/modules-29-6A1B9A)](#whats-included)

**Mohammad Ibrahim Saleem** · He/Him  
AI Security Engineer @ AT&T · Researcher @ University of Houston  
Houston, Texas, United States

[Quickstart](#quickstart-docker) • [What’s Included](#whats-included) • [Architecture](#architecture) • [Installation](#installation-options) • [Deployment](#production-deployment) • [Configuration](#configuration) • [Testing](#testing) • [Paper](paper.tex)

[Install Guide](docs/install-guide.md) • [Policy Language](docs/policy-language.md) • [Audit Log Format](docs/audit-log-format.md) • [WSL2 Notes](docs/wsl2-constraints.md) • [Test Summary](TEST_SUMMARY.md) • [Paper PDF](ClawProtect%20A%20Defense-in-Depth%20Security%20Stack%20for%20AI%20Agent%20Gateways.pdf)

</div>

---

**Security proxy and defense-in-depth stack for AI agents.** ClawProtect sits in front of your AI gateway (for example [OpenClaw](https://github.com/openclaw/openclaw)) and inspects every request and response for prompt injection, PII leaks, secrets, vulnerabilities, and malware—before they reach the model or leave your network.

ClawProtect ships with:

- **HTTP security proxy** with streaming inspection and a YAML policy engine
- **eBPF kernel monitor** for syscall-level anomaly detection
- **Network egress firewall** for tight outbound control
- **RAG-backed helper agents** and a web dashboard

Everything can be run via Docker or built from source.

---

## Quickstart (Docker)

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) and an [Anthropic API key](#getting-an-anthropic-api-key).

```bash
# 1. Clone this repository
git clone https://github.com/ibrahimsaleem/clawprotect.git
cd clawprotect

# 2. Configure environment
cp standalone/.env.template standalone/.env
# Edit standalone/.env and set your ANTHROPIC_API_KEY (and any other variables)

# 3. Start the stack
cd standalone
docker compose up -d
```

Then open `http://localhost:18801` in your browser to access the ClawProtect dashboard and built‑in agents.

---

## Getting an Anthropic API Key

ClawProtect uses Claude (via Anthropic's API) as the default language model.

1. Go to `https://console.anthropic.com` and sign up or log in.
2. Navigate to **API Keys**.
3. Click **Create Key**.
4. Copy the key (it starts with `sk-ant-`).
5. Paste it into `standalone/.env`:

```bash
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

You can also configure other OpenAI‑compatible providers by editing `standalone/config/openclaw.json`.

---

## Installation Options

### Option 1: Docker (recommended)

The `docker-compose.yml` files in the root and `standalone/` directories provide ready‑to‑run stacks for:

- ClawProtect proxy
- OpenClaw gateway
- Supporting services (dashboard, storage, etc.)

See the comments in those compose files for the latest environment variables and ports.

### Option 2: Pre‑built binaries

If you package ClawProtect as binaries, the primary components are:

- `clawprotect-proxy` – HTTP security proxy
- `clawprotect-setup` – interactive configuration helper
- `clawprotect-fw` – network firewall controller
- `clawprotect-ebpf` – kernel monitor

The exact download location and filenames depend on where you publish your builds (for example, GitHub Releases or your internal artifact registry).

### Option 3: Build from source

Requires [Go 1.24+](https://go.dev/dl/) and (optionally) Python for the eBPF monitor.

```bash
git clone https://github.com/your-org/clawprotect.git
cd clawprotect

# Build the proxy
cd proxy/cmd/clawprotect-proxy
go build -o clawprotect-proxy

# Build the setup helper
cd ../../clawprotect-setup
go build -o clawprotect-setup
```

See the individual `cmd/` directories for additional flags and usage examples.

---

## What’s Included

### Observability

ClawProtect exposes a Prometheus‑compatible `/metrics` endpoint for real‑time monitoring:

```bash
curl http://localhost:18789/metrics
```

Example metrics (names may vary depending on your build/config):

- `clawprotect_requests_total` – total requests evaluated
- `clawprotect_decisions_allowed_total` / `_denied_total` / `_redacted_total`
- `clawprotect_scanner_detections_total{scanner,action}`
- `clawprotect_evaluation_duration_seconds`
- `clawprotect_active_connections`

### Security Proxy

The ClawProtect proxy is an HTTP reverse proxy that intermediates all traffic between users and your AI gateway.

Capabilities:

- **Prompt injection detection** – jailbreaks, role manipulation, instruction override
- **PII detection and redaction** – emails, phone numbers, SSNs, credit cards
- **Secrets detection** – API keys, tokens, passwords before they leave your environment
- **Vulnerability scanning** – SQLi, SSRF, XSS, path traversal, command injection patterns
- **Malware analysis** – detection of suspicious binaries, scripts, and archive bombs

Policies are defined in YAML and are deny‑by‑default. See `policy/examples/` for sample policies.

### eBPF Monitor (optional)

The eBPF component (`clawprotect-ebpf`) attaches to kernel syscalls and emits high‑fidelity security events, for example:

- Suspicious process execution (reverse shells, fork bombs)
- Sensitive file access (`/etc/shadow`, `sudoers`, SSH keys)
- Suspicious outbound connections and port scans
- Privilege escalation attempts

See `ebpf/README.md` and `ebpf/config/` for configuration.

### Network Firewall (optional)

The firewall component (`clawprotect-fw`) configures iptables‑based egress rules to restrict which domains and IPs your agents can reach.

Example:

```bash
cd firewall/cmd/clawprotect-fw
go build -o clawprotect-fw
sudo ./clawprotect-fw apply --config firewall/examples/firewall.yaml
```

---

## Architecture

![ClawProtect AI Security Stack Architecture](docs/clawprotect-architecture.png)

ClawProtect is designed as a **defense‑in‑depth** stack with three layers:

1. **Application layer** – ClawProtect proxy (content and policy enforcement)
2. **Network layer** – ClawProtect firewall (egress control)
3. **Kernel layer** – ClawProtect eBPF monitor (behavioral detection)

Layers can be deployed independently, but work best together.

![Defense-in-depth layered architecture](docs/clawprotect-layers.png)

Some deployments wire these layers together with a Unix socket‑based event bus so that high‑severity events at one layer can trigger automatic reactions at another (for example, a port scan detected by eBPF can tighten firewall rules temporarily).

See `docs/` and `policy/examples/adaptive_crosslayer.yaml` for more detail.

---

## Production Deployment

For TLS‑terminated production deployments, see `docs/install-guide.md` and the manifests in `deploy/`:

- `cloud-init.yaml` – VM hardening and base setup
- `docker-compose.yml` – full stack with reverse proxy
- `nginx/conf.d/` – example nginx configuration
- `deploy.sh`, `smoke-test.sh` – automation and verification helpers

Adapt these to your environment, security requirements, and infrastructure.

---

## Configuration

### Environment variables

Common environment variables (exact names may vary depending on your configuration):

| Variable                | Required | Description                                  |
|-------------------------|----------|----------------------------------------------|
| `ANTHROPIC_API_KEY`     | Yes      | Anthropic API key (`sk-ant-...`)            |
| `GATEWAY_AUTH_TOKEN`    | No       | Shared auth token for the AI gateway        |
| `CLAWPROTECT_PORT`      | No       | Host port for the proxy UI / API            |
| `CLAWPROTECT_STUDIO_URL`| No       | Optional deep‑link base URL for dashboards  |

### Key files

| File                             | Purpose                                      |
|----------------------------------|----------------------------------------------|
| `standalone/config/openclaw.json` | OpenClaw gateway configuration             |
| `standalone/config/policy.yaml`   | ClawProtect security policy                 |
| `standalone/agents/*/`            | Agent configs and knowledge bases           |

---

## Testing

```bash
# Unit tests
go test ./proxy/...
go test ./firewall/...

# Integration tests (if present)
go test ./integration/...
```

---

## Contributing

Issues, feature requests, and pull requests are welcome. Open them against this repository in your own hosting environment (for example, GitHub, GitLab, or an internal forge).

---

## License

Apache 2.0 (see `LICENSE` for details).

# ClawShield

**Security proxy for AI agents.** Sits in front of [OpenClaw](https://github.com/openclaw/openclaw) and scans every message for prompt injection, PII leaks, and secrets — before they reach the model or leave the network.

Ships with 5 specialized AI agents, a built-in dashboard, and a YAML policy engine. One command to start.

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│   Browser    │────▶│  ClawShield      │────▶│   OpenClaw   │
│   (you)      │◀────│  Security Proxy  │◀────│   Gateway    │
└──────────────┘     └──────────────────┘     └──────────────┘
                      ▪ Prompt injection       ▪ Claude, GPT,
                        detection                LM Studio
                      ▪ PII/secrets redaction  ▪ Multi-agent
                      ▪ Policy enforcement       routing
                      ▪ Audit logging          ▪ RAG knowledge
```

---

## Quickstart (Docker)

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) and an [Anthropic API key](#getting-an-anthropic-api-key).

```bash
# 1. Clone the repo
git clone https://github.com/SleuthCo/clawshield-public.git
cd clawshield-public

# 2. Set your API key
cp standalone/.env.template standalone/.env
# Edit standalone/.env and paste your Anthropic API key

# 3. Start
cd standalone
docker compose up -d
```

Open **http://localhost:18801** in your browser. You'll see the ClawShield dashboard with 5 AI agents ready to chat.

That's it. ClawShield is scanning all traffic between you and the agents.

---

## Getting an Anthropic API Key

ClawShield uses Claude (via Anthropic's API) as the default language model. Here's how to get your key:

1. Go to [console.anthropic.com](https://console.anthropic.com/) and sign up (or log in)
2. Click **API Keys** in the left sidebar
3. Click **Create Key**
4. Give it a name (e.g., "clawshield") and click **Create**
5. Copy the key — it starts with `sk-ant-`
6. Paste it into your `standalone/.env` file:
   ```
   ANTHROPIC_API_KEY=sk-ant-your-key-here
   ```

**Cost:** Anthropic charges per token. A typical chat session costs a few cents. New accounts get $5 in free credits. See [anthropic.com/pricing](https://www.anthropic.com/pricing) for details.

**Using a different model?** ClawShield works with any OpenAI-compatible API (GPT, LM Studio, Ollama, etc.). Edit `standalone/config/openclaw.json` to point at your preferred provider.

---

## Installation Options

### Option 1: Docker (recommended)

Everything runs in a single container — ClawShield proxy + OpenClaw gateway + 5 agents.

See [Quickstart](#quickstart-docker) above.

### Option 2: Pre-built Binaries

Download the latest release from [GitHub Releases](https://github.com/SleuthCo/clawshield-public/releases):

| Platform | File |
|----------|------|
| Windows | `clawshield-proxy-windows-amd64.exe` |
| Linux x64 | `clawshield-proxy-linux-amd64` |
| Linux ARM64 | `clawshield-proxy-linux-arm64` |
| macOS Apple Silicon | `clawshield-proxy-darwin-arm64` |
| macOS Intel | `clawshield-proxy-darwin-amd64` |

Then run the interactive setup wizard:

```bash
# Download the setup wizard too
chmod +x clawshield-setup-*

# Run the wizard — it walks you through everything
./clawshield-setup-linux-amd64
```

The wizard will:
- Ask for your Anthropic API key
- Configure your agents
- Generate the OpenClaw config
- Create start/stop scripts

### Option 3: Build from Source

Requires [Go 1.24+](https://go.dev/dl/).

```bash
git clone https://github.com/SleuthCo/clawshield-public.git
cd clawshield-public

# Build the proxy
cd proxy/cmd/clawshield-proxy
go build -o clawshield-proxy

# Build the setup wizard
cd ../../clawshield-setup
go build -o clawshield-setup

# Run setup
./clawshield-setup
```

---

## What's Included

### Observability

ClawShield exposes a Prometheus-compatible `/metrics` endpoint for real-time monitoring:

```bash
curl http://localhost:18789/metrics
```

Key metrics:
- `clawshield_requests_total` — Total requests evaluated
- `clawshield_decisions_allowed_total` / `_denied_total` / `_redacted_total` — Decision outcomes
- `clawshield_scanner_detections_total{scanner,action}` — Detections by scanner type
- `clawshield_evaluation_duration_seconds` — Evaluation latency histogram
- `clawshield_active_connections` — Current WebSocket connections
- `clawshield_crosslayer_events_*` — Cross-layer event bus activity

### Security Proxy

The core of ClawShield. An HTTP reverse proxy that intercepts all traffic between users and the AI gateway.

**Scanners** (each produces structured forensic audit records with rule IDs and redacted match excerpts):
- **Prompt injection detection** — blocks jailbreak attempts, instruction override, role manipulation
- **PII redaction** — detects and redacts emails, phone numbers, SSNs, credit cards
- **Secrets detection** — catches API keys, tokens, passwords before they leak
- **Vulnerability scanning** — flags SQL injection, SSRF, path traversal, command injection, XSS
- **Malware analysis** — detects executables, scripts, archive bombs, known signatures

**Streaming Response Scanning:**
- Real-time chunk-by-chunk scanning of SSE and NDJSON streams — no buffering delay
- Sliding overlap window (200 chars) catches patterns spanning chunk boundaries
- Context-carrying from request to response reduces false positives (e.g., code generation responses can contain script patterns)
- Per-chunk redaction of secrets and PII in streaming output

**Policy engine** — YAML-based, deny-by-default:
```yaml
default_action: deny

scanners:
  prompt_injection:
    enabled: true
    action: block
  pii:
    enabled: true
    action: redact
  secrets:
    enabled: true
    action: block

domain_allowlist:
  - "api.anthropic.com"
  - "api.openai.com"
```

See [policy/examples/](policy/examples/) for more examples.

### 5 AI Agents

Each agent has a specialized role and its own RAG knowledge base:

| Agent | Role | Knowledge |
|-------|------|-----------|
| **Anvil** | Software Development | Languages, architecture, DevOps, testing, secure coding |
| **Shield** | Security Engineering | NIST, MITRE ATT&CK, OWASP, zero trust, threat modeling |
| **Harbor** | Cloud Engineering | AWS, Azure, GCP, Kubernetes, IaC, networking |
| **Beacon** | Communications | Crisis comms, content strategy, executive briefings |
| **Lens** | Research & Analysis | OSINT, structured analysis, cognitive biases, intelligence |

### Audit Logging

Every request and response is logged to a local SQLite database with:
- Timestamp, source IP, request method
- Scanner decisions (allow/block/redact) with reasons
- **Decision explainability** — structured forensic detail for every deny/redact decision, including which scanner fired, which rule matched, a safely redacted excerpt of the match, and confidence level
- Full request/response payloads (configurable)
- Query via the built-in audit CLI:

```bash
clawshield-audit --db /var/lib/clawshield/audit.db --last 50
clawshield-audit --db /var/lib/clawshield/audit.db --blocked-only
clawshield-audit --db /var/lib/clawshield/audit.db --scanner injection
clawshield-audit --db /var/lib/clawshield/audit.db --rule-id sqli
```

See [docs/audit-log-format.md](docs/audit-log-format.md) for the full schema and [Decision Explainability](docs/audit-log-format.md#decision-explainability) for forensic query details.

**SIEM Integration:**
- Real-time forwarding of Critical and High severity events to enterprise SIEM systems
- [OCSF v1.1](https://schema.ocsf.io/) Detection Finding format for universal SIEM compatibility
- Syslog (RFC 5424 over TCP/TLS) and webhook (HTTPS POST) transports
- Configurable severity threshold — default forwards only High (4) and Critical (5) alerts
- See [docs/audit-log-format.md](docs/audit-log-format.md#siem-integration) for configuration

### Network Firewall (optional)

iptables-based egress firewall that restricts which domains/IPs agents can reach:

```bash
cd firewall/cmd/clawshield-fw && go build -o clawshield-fw
sudo ./clawshield-fw apply --config firewall/examples/firewall.yaml
```

### eBPF Monitor (optional)

Kernel-level syscall monitoring for detecting suspicious agent behavior:

```bash
sudo python3 ebpf/cmd/clawshield-ebpf/main.py --config ebpf/config/default.yaml
```

Detects: fork bombs, sensitive file access, privilege escalation, anomalous network connections.

---

## Architecture

ClawShield uses **defense-in-depth** — three security layers connected by a cross-layer event bus:

```
Layer 1: Application (ClawShield Proxy)
  ▪ Scans message content
  ▪ Enforces YAML policies
  ▪ Logs all decisions

Layer 2: Network (ClawShield Firewall)
  ▪ iptables egress rules
  ▪ Domain/IP allowlist
  ▪ Blocks unapproved connections
  ▪ Dynamic temporary rules from cross-layer events

Layer 3: Kernel (ClawShield eBPF)
  ▪ Syscall monitoring
  ▪ Behavioral anomaly detection
  ▪ Real-time alerts
```

Each layer works independently. If one is bypassed, the others still protect.

### Cross-Layer Event Bus

The three layers communicate via a Unix socket-based event bus, enabling **adaptive security responses** across layers:

```
┌──────────────┐                          ┌──────────────┐
│  eBPF        │──── Unix Socket ────────▶│  Proxy       │
│  (Layer 3)   │  /tmp/clawshield-       │  (Layer 1)   │
│  Produces:   │   events.sock           │  Produces:   │
│  • privesc   │                          │  • injection │
│  • port_scan │◀── Adaptive Controller ──│  • malware   │
│  • file_access│                         │  • vuln_scan │
└──────────────┘                          └──────────────┘
                         │
                         ▼
                ┌──────────────┐
                │  Firewall    │
                │  (Layer 2)   │
                │  Consumes:   │
                │  • temp block│
                │    rules     │
                └──────────────┘
```

**Example adaptive reactions:**

| Trigger | Automatic Response |
|---------|-------------------|
| eBPF detects privilege escalation | Proxy elevates injection sensitivity to `high` for 5 min |
| eBPF detects port scanning | Proxy restricts domain access for 10 min |
| Proxy blocks 3+ injections in 60s | Default action forced to `deny` for 15 min |
| Proxy detects malware in response | Firewall adds temporary IP block rules |

Enable cross-layer integration by adding an `adaptive` section to your policy YAML. See [policy/examples/adaptive_crosslayer.yaml](policy/examples/adaptive_crosslayer.yaml) for a complete example.

---

## Production Deployment

For deploying on a real server with TLS, see [docs/install-guide.md](docs/install-guide.md).

The `deploy/` directory contains:
- `cloud-init.yaml` — Hardened VM provisioning (SSH lockdown, fail2ban, nftables, auditd)
- `docker-compose.yml` — Full production stack with nginx TLS termination
- `nginx/conf.d/` — Production nginx configs with rate limiting, security headers, WebSocket proxy
- `deploy.sh` — Automated deployment script
- `smoke-test.sh` — Post-deployment verification

---

## Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Your Anthropic API key (`sk-ant-...`) |
| `GATEWAY_AUTH_TOKEN` | No | Shared auth token (auto-generated if omitted) |
| `CLAWSHIELD_PORT` | No | Host port (default: 18801) |
| `CLAWSHIELD_STUDIO_URL` | No | Studio deep-link base URL |

### Files

| File | Purpose |
|------|---------|
| `standalone/config/openclaw.json` | OpenClaw gateway config (models, agents, auth) |
| `standalone/config/policy.yaml` | ClawShield security policy |
| `standalone/agents/*/` | Agent configs and knowledge bases |

---

## Testing

```bash
# Unit tests
go test ./proxy/...
go test ./firewall/...

# Integration tests
go test ./integration/...
```

---

## Contributing

Issues and pull requests welcome at [github.com/SleuthCo/clawshield-public](https://github.com/SleuthCo/clawshield-public).

## License

Apache 2.0

## Acknowledgments

Built on [OpenClaw](https://github.com/openclaw/openclaw). Inspired by traditional network security architectures applied to AI agent contexts.

# Bare-Metal K3s GitOps Homelab

[![GitOps CI & Policy Pipeline](https://github.com/jakubswi/homelab/actions/workflows/ci.yaml/badge.svg)](https://github.com/jakubswi/homelab/actions/workflows/ci.yaml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=jakubswi_homelab&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=jakubswi_homelab)
![Kubernetes](https://img.shields.io/badge/K3s-Bare--Metal-326CE5?logo=kubernetes&logoColor=white)
![GitOps](https://img.shields.io/badge/ArgoCD-ApplicationSet-EF7B4D?logo=argo&logoColor=white)
![eBPF Networking & Security](https://img.shields.io/badge/Cilium%20%2B%20Tetragon-eBPF-F8C517?logo=cilium&logoColor=black)
![Supply Chain & Policy](https://img.shields.io/badge/Kyverno%20%2B%20Cosign-SLSA-7D9199?logo=sigstore&logoColor=white)

Production-grade, zero-trust Kubernetes platform running on bare-metal Ubuntu Server LTS. Provisioned idempotently via **Ansible**, reconciled continuously by **ArgoCD (`ApplicationSet`)**, secured across the supply chain, admission, network, and kernel layers via **Cosign + Kyverno** and **Cilium + Hubble + Tetragon**, backed up off-site with **Velero + Kopia**, and validated through **Argo Rollouts + Chaos Mesh**.

> **End-to-End Portfolio Ecosystem:** This GitOps infrastructure repository serves as the continuous delivery target for [`spotify-wrapped-game`](https://github.com/jakubswi/spotify-wrapped-game), deploying keyless OIDC-signed, commit-SHA-pinned builds (`ghcr.io/jakubswi/spotify-wrapped-game-*`) behind Cilium L7 `CiliumNetworkPolicy` guardrails, Tetragon eBPF syscall rules, and Prometheus-gated canary rollouts.

---

## Architecture & Traffic Flows

### 1. Split-Horizon Network, eBPF Mesh & Ingress Topology

```mermaid
flowchart TD
    subgraph WAN["Public Internet (WAN)"]
        ExtUser["External Client"]
        CFEdge["Cloudflare WAF & Edge"]
    end

    subgraph LAN["Home Network (192.168.0.0/24) & Tailscale (100.64.0.0/10)"]
        IntUser["Internal Client"]
        AdGuard["AdGuard Home DNS<br/>192.168.0.241:53"]
    end

    subgraph K3s["K3s Cluster (192.168.0.52) — Cilium eBPF Native Routing (No kube-proxy)"]
        Cloudflared["cloudflared<br/>(2 Replicas, QUIC)"]
        Traefik["Traefik Ingress<br/>192.168.0.240:443"]
        MiddlewareLAN["Middleware: lan-only<br/>(RFC1918 + Tailscale CGNAT)"]
        MiddlewarePub["Middleware: rate-limit +<br/>security-headers"]
        PublicApps["Public Workloads<br/>Jellyfin (/dev/dri iGPU) • Audiobookshelf<br/>Vaultwarden • Authentik SSO<br/>Spotify Wrapped (Argo Rollout Canary + Cilium L7)"]
        AdminUIs["LAN-Only Control Plane<br/>Grafana • ArgoCD • Hubble UI<br/>Argo Rollouts • Chaos Mesh"]
    end

    ExtUser -->|HTTPS| CFEdge
    CFEdge ==>|Outbound QUIC Tunnel| Cloudflared
    Cloudflared -->|HTTP/2 Origin| Traefik

    IntUser -->|DNS Query: *.jakubswi.dev| AdGuard
    AdGuard -.->|A Record: 192.168.0.240| IntUser
    IntUser -->|Direct LAN HTTPS| Traefik

    Traefik --> MiddlewarePub
    MiddlewarePub --> PublicApps

    Traefik --> MiddlewareLAN
    MiddlewareLAN --> AdminUIs
```

### 2. Supply Chain Security, Progressive Delivery & Disaster Recovery Pipeline

```mermaid
flowchart LR
    Dev["Developer"] -->|PR / Push| GH["GitHub Repo"]
    GH -->|CI Gates| CI["GitHub Actions CI<br/>Gitleaks • Trivy SARIF • SonarCloud<br/>Ansible/ShellCheck • Kubeconform<br/>OPA Conftest • dyff PR Diff"]
    Argo["ArgoCD<br/>(ApplicationSet)"] -->|Server-Side Apply| Kyverno["Kyverno Admission<br/>Cosign OIDC + SLSA Check"]
    Kyverno -->|Admit Signed Pods| K8s["K3s Workloads<br/>(Tetragon Kernel Enforcement)"]
    Rollouts["Argo Rollouts"] <-->|Hubble HTTP SLOs| Prom["Prometheus"]
    Chaos["Chaos Mesh"] -.->|NetworkChaos Drills| K8s
    Velero["Velero + Kopia<br/>(Nightly 03:00 UTC)"] ==>|Encrypted Backup| S3["AWS S3<br/>(eu-north-1)"]
```

## Live Cluster & Pipeline Showcase

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/argocd-topology.png">
        <img src="docs/images/argocd-topology.png" alt="ArgoCD ApplicationSet Topology" />
      </a>
      <br />
      <sub><strong>1. GitOps Reconciliation (ArgoCD):</strong> <code>ApplicationSet</code> auto-discovering and syncing <code>platform/*</code> and <code>apps/*</code> workloads with <code>ServerSideApply</code> and zero drift.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/grafana-workloads.png">
        <img src="docs/images/grafana-workloads.png" alt="Grafana Homelab Workloads Dashboard" />
      </a>
      <br />
      <sub><strong>2. Observability (Grafana):</strong> Custom <code>homelab-workloads</code> dashboard tracking pod readiness, Cloudflare QUIC active connections, Traefik HTTP rates, and Intel iGPU metrics.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/github-security-sarif.png">
        <img src="docs/images/github-security-sarif.png" alt="GitHub Security Trivy SARIF Integration" />
      </a>
      <br />
      <sub><strong>3. DevSecOps Gate (Trivy SARIF):</strong> Automated Kubernetes misconfiguration scanning integrated directly into GitHub Code Scanning alerts.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/pr-dyff-comment.png">
        <img src="docs/images/pr-dyff-comment.png" alt="Automated dyff PR Manifest Diff" />
      </a>
      <br />
      <sub><strong>4. GitOps PR Review (<code>dyff</code>):</strong> Rendered Kubernetes manifest diff posted automatically on pull requests before merge.</sub>
    </td>
  </tr>
</table>

---

## Core Platform Pillars & Resource Footprint

Designed to run reliably on constrained bare-metal hardware while demonstrating production cloud-native engineering practices:

| Platform Pillar | Footprint | Engineering Capabilities |
| :--- | :--- | :--- |
| **Velero + Kopia Off-site Backups** | Very Low (~100Mi RAM idle) | Rootless Kopia filesystem backups (`03:00 UTC` schedule, `720h` retention) for stateful namespaces (`vaultwarden`, `authentik`, `audiobookshelf`, `adguard`) to AWS S3 (`eu-north-1`), enabling deterministic RTO/RPO disaster recovery drills without CSI volume snapshots. |
| **Cosign + Kyverno Image Signing** | Low (~150Mi RAM) | SLSA supply chain security via Kyverno admission control (`ClusterPolicy/verify-cosign-keyless-images`), validating GitHub Actions OIDC keyless signatures, Rekor transparency log entries, and SLSA v0.2 builder provenance on `ghcr.io/jakubswi/*` images. |
| **Cilium + Hubble + Tetragon** | Moderate (~350–450Mi RAM) | eBPF CNI native routing (`10.42.0.0/16`) with full `kube-proxy` replacement, Envoy L7 HTTP path/method enforcement (`CiliumNetworkPolicy`), Hubble flow observability (`hubble.jakubswi.dev`), and Tetragon kernel-level syscall blocking (`TracingPolicyNamespaced`). |
| **Argo Rollouts + Chaos Mesh** | Moderate (~300Mi RAM) | Progressive canary deployments (`20% -> 50% -> 100%`) gated automatically by Prometheus Hubble HTTP 5xx error-rate and P95 latency `AnalysisTemplate` SLOs, paired with controlled `NetworkChaos` fault-injection rollback drills. |

---

## Technology Stack

| Layer | Technology | Implementation Details |
| :--- | :--- | :--- |
| **OS & Host Provisioning** | Ubuntu Server LTS, Ansible | Hardened SSH (`PasswordAuthentication no`), `ufw` default-deny firewall + Pod/Service CIDR rules, `fail2ban`, `unattended-upgrades`, LVM root expansion (`+100%FREE`), `simpledrm` blacklist for Intel i915, Tailscale subnet router |
| **Container Orchestration** | K3s | Single-node bare-metal control plane (`192.168.0.52`); Flannel, built-in network policy, `kube-proxy`, Traefik, and ServiceLB disabled in favor of Cilium eBPF & GitOps charts |
| **GitOps Continuous Delivery** | ArgoCD | App-of-Apps bootstrap (`clusters/home/root-app.yaml`) + `ApplicationSet` Git directory generator (`platform/*`, `apps/*`) with automated pruning, self-healing, Authentik OIDC SSO, and Server-Side Apply |
| **eBPF Networking & Ingress** | Cilium, Hubble, MetalLB, Traefik, Cloudflared, AdGuard Home | Native eBPF routing, `kube-proxy` replacement, Envoy L7 proxy, Hubble UI (`hubble.jakubswi.dev`), L2 ARP IP pool (`192.168.0.240–250`), HA QUIC Cloudflare Tunnel, Split-Horizon DNS (`192.168.0.241`), wildcard Let's Encrypt TLS |
| **Supply Chain & Runtime Security** | Kyverno, Cosign, Tetragon, External Secrets Operator, cert-manager | Keyless OIDC Cosign + SLSA v0.2 verification, Tetragon eBPF kernel kprobe enforcement (`Sigkill` on sensitive file opens), ESO + AWS Secrets Manager (`eu-north-1`), DNS-01 wildcard certificate (`*.jakubswi.dev`) |
| **Progressive Delivery & Chaos** | Argo Rollouts, Chaos Mesh | Metric-driven canary analysis (`rollouts.jakubswi.dev`) consuming Hubble HTTP telemetry; fault-injection drills (`chaos.jakubswi.dev`) validating automated rollback under latency/packet loss |
| **Disaster Recovery** | Velero, Kopia, AWS S3 | Automated nightly (`03:00 UTC`) rootless Kopia pod-volume backups with `30-day` (`720h`) retention to AWS S3 (`eu-north-1`) |
| **Workloads & Identity** | Authentik, Jellyfin, Audiobookshelf, Vaultwarden, Spotify Wrapped Game | Centralized SSO/OIDC/ForwardAuth (`auth.jakubswi.dev`), Intel QuickSync (`/dev/dri`) hardware transcoding, self-hosted audiobook server, Vaultwarden password manager, and multiplayer Spotify guessing game |
| **Observability** | kube-prometheus-stack, Loki, Tempo, Grafana Alloy, intel-gpu-exporter | Prometheus, Alertmanager, Grafana (Authentik OIDC SSO + custom workload/pipeline dashboards), Loki log aggregation, Tempo distributed tracing, Alloy log collector, Intel iGPU metrics, and custom `PrometheusRule` alerts |
| **DevSecOps CI/CD** | GitHub Actions, OPA/Conftest, Trivy, SonarCloud, Renovate | SHA-pinned Actions, Gitleaks, Trivy SARIF + GitHub Security integration, SonarCloud SAST, `kubeconform` CRD validation, Rego v1 policy gates, `dyff` PR diffs |

---

## Architectural Decisions & Trade-Offs

| Decision | Chosen Approach | Engineering Rationale |
| :--- | :--- | :--- |
| **eBPF CNI & Service Proxy** | Disable K3s Flannel & `kube-proxy`; deploy Cilium in native-routing mode with eBPF `kube-proxy` replacement | Eliminates iptables rule overhead on single-node bare metal, enables Envoy L7 HTTP path/method filtering (`CiliumNetworkPolicy`), and feeds Hubble HTTP request/latency metrics directly into Prometheus for Argo Rollouts canary gating. |
| **Admission & Kernel Defense** | Kyverno Cosign OIDC verification + Tetragon `TracingPolicyNamespaced` | Enforces cryptographic image provenance before pod scheduling (`verifyImages` + SLSA attestation) and terminates unauthorized reads of `/etc/shadow`, `/etc/sudoers`, and `/root/.ssh` directly in the Linux kernel (`security_file_open` -> `Sigkill`). |
| **Canary Validation & Chaos** | Argo Rollouts (`AnalysisTemplate`) + Chaos Mesh (`NetworkChaos`) | Replaces static `Recreate` deployments with automated metric gates (`hubble_http_requests_total` >= 98% success, P95 latency <= 500ms) and verifies rollback behavior deterministically via `800ms` latency fault-injection drills. |
| **Bare-Metal Stateful Backups** | Velero + Kopia rootless filesystem backups to AWS S3 (`eu-north-1`) | Avoids CSI snapshot driver complexity on bare-metal `local-path` / `hostPath` storage while providing encrypted, deduplicated off-site backups with a 24h RPO and scripted namespace restore. |
| **External vs. Internal Routing** | Cloudflare QUIC Tunnel (WAN) + AdGuard Split-Horizon DNS (LAN) | Eliminates router port-forwarding and dynamic-IP fragility while avoiding WAN hairpin latency for local clients; internal control planes (`argocd`, `grafana`, `hubble`, `rollouts`, `chaos`) are isolated behind `traefik-lan-only`. |

---

## Security & Defense-in-Depth

* **Zero Inbound Port Forwarding:** Public services (`jellyfin.jakubswi.dev`, `wrapped.jakubswi.dev`, `vaultwarden.jakubswi.dev`, `auth.jakubswi.dev`, `audiobooks.jakubswi.dev`) are exposed exclusively through an outbound-only HA QUIC tunnel (`cloudflared`, 2 replicas running as UID `65532` with `readOnlyRootFilesystem: true`) with a catch-all HTTP `404` rule for unmapped hostnames.
* **Control Plane Segregation & SSO:** Administrative interfaces (`grafana.jakubswi.dev`, `argocd.jakubswi.dev`, `hubble.jakubswi.dev`, `rollouts.jakubswi.dev`, `chaos.jakubswi.dev`) are restricted at Traefik via the `lan-only` IP allowlist (`192.168.0.0/24` LAN, `100.64.0.0/10` Tailscale CGNAT, `10.42.0.0/16` Pod CIDR) and protected by Authentik OIDC / ForwardAuth.
* **Supply Chain Verification (Cosign + Kyverno):** `ClusterPolicy/verify-cosign-keyless-images` enforces GitHub Actions OIDC keyless image signing, Rekor transparency log verification, and SLSA v0.2 builder provenance for `ghcr.io/jakubswi/*` containers.
* **Kernel-Level Runtime Security (Tetragon):** `TracingPolicyNamespaced` policies in `spotify-wrapped` immediately terminate (`Sigkill`) processes accessing `/etc/shadow`, `/etc/sudoers`, or `/root/.ssh` and audit (`Post`) shell and network utility executions (`/bin/sh`, `/bin/bash`, `curl`, `wget`).
* **L3/L4 & L7 Micro-Segmentation (`NetworkPolicy` & `CiliumNetworkPolicy`):**
  * **Spotify Wrapped (`apps/spotify-wrapped`):** Zero-trust L3/L4 `NetworkPolicy` paired with a Cilium L7 `CiliumNetworkPolicy` permitting only `GET /api/.*`, `POST /api/.*`, and `GET /ws.*` from `spotify-wrapped-frontend` to `spotify-wrapped-backend:5000`.
  * **Stateful Apps (`jellyfin`, `audiobookshelf`, `vaultwarden`, `authentik`):** Default-deny `NetworkPolicy` isolation blocking egress to all RFC1918 and CGNAT private ranges.
* **Policy-as-Code & CI Guardrails (`policy/security.rego`):** Enforces Rego v1 rules across all rendered Helm manifests to reject plaintext `Secret` objects (requiring `ExternalSecret` resources) and block `:latest` or untagged container images.

---

## CI/CD Pipeline Stages (`.github/workflows/ci.yaml`)

| Job | Trigger Condition | Checks Executed |
| :--- | :--- | :--- |
| **Detect Changed Paths** | All PRs, `master` pushes, `workflow_dispatch` | `dorny/paths-filter` classifies changes across `helm`, `ansible`, and `scripts` |
| **Secrets, SAST & Misconfig Scan** | Always | `gitleaks` secret scan, Helm chart rendering, `trivy` Kubernetes misconfiguration scan (uploads SARIF to GitHub Security + enforces `CRITICAL,HIGH` gate), and **SonarCloud** static analysis |
| **Lint Ansible & Shell Scripts** | Changes in `ansible/**`, `scripts/**`, or `bootstrap/**` | `shellcheck` across all tracked `.sh` files, `ansible-lint`, and `ansible-playbook --syntax-check` |
| **Render Charts, Kubeconform & Policy Check** | Changes in `apps/**`, `platform/**`, `clusters/**`, `policy/**`, or `master` push | `yamllint`, `kubeconform` strict validation against upstream CRD schemas, and `conftest test` against `policy/security.rego` |
| **Post Rendered Manifest Diff on PR** | Pull requests modifying charts or manifests | Renders `base` vs. `pr` Helm manifests and posts a collapsible `dyff` resource diff comment on the PR |

---

## Repository Structure

```text
.
├── .github/workflows/
│   └── ci.yaml               # Multi-stage GitOps CI, security scanning, OPA & PR diff pipeline
├── ansible/                  # Host hardening (UFW, fail2ban, SSH), firewall CIDRs, LVM resize, K3s & Tailscale
├── apps/
│   ├── adguard/              # Split-Horizon DNS server (LoadBalancer: 192.168.0.241)
│   ├── audiobookshelf/       # Self-hosted audiobook & podcast server with NetworkPolicy isolation
│   ├── jellyfin/             # Media server with Intel QuickSync (/dev/dri) & NetworkPolicy
│   ├── spotify-wrapped/      # Multiplayer game, Argo Rollout canary, AnalysisTemplate, Cilium L7 & Chaos drills
│   └── vaultwarden/          # Self-hosted password manager with ESO & NetworkPolicy
├── bootstrap/
│   └── bootstrap.sh          # One-time ArgoCD installation & root-app entrypoint
├── clusters/home/
│   ├── apps.yaml             # ArgoCD ApplicationSet auto-discovering platform/* and apps/*
│   ├── argocd-cm.yaml        # ArgoCD OIDC configuration (Authentik SSO)
│   ├── argocd-ingress.yaml   # LAN-only HTTPS ingress for ArgoCD UI
│   ├── argocd-rbac-cm.yaml   # RBAC group mapping (homelab-admins -> role:admin)
│   ├── oidc-secret.yaml      # ExternalSecret syncing ArgoCD OIDC secret from AWS
│   └── root-app.yaml         # App-of-Apps root Application
├── platform/
│   ├── argo-rollouts/        # Progressive delivery controller & dashboard (rollouts.jakubswi.dev)
│   ├── authentik/            # Centralized SSO / OIDC / ForwardAuth identity provider (auth.jakubswi.dev)
│   ├── cert-manager/         # Let's Encrypt DNS-01 ClusterIssuer via Cloudflare
│   ├── chaos-mesh/           # Cloud-native chaos engineering controller & dashboard (chaos.jakubswi.dev)
│   ├── cilium/               # eBPF CNI, kube-proxy replacement, Envoy L7 & Hubble UI (hubble.jakubswi.dev)
│   ├── cloudflared/          # HA Cloudflare Zero Trust Tunnel deployment
│   ├── external-secrets/     # ESO controller & AWS Secrets Manager ClusterSecretStore
│   ├── intel-gpu-plugin/     # Intel iGPU device plugin DaemonSet for K3s
│   ├── kyverno/              # Admission controller & Cosign OIDC image verification ClusterPolicy
│   ├── metallb/              # Bare-metal L2 LoadBalancer IP pool (192.168.0.240–250)
│   ├── monitoring/           # kube-prometheus-stack, Loki, Tempo, Alloy, intel-gpu-exporter & alerts
│   ├── tetragon/             # eBPF kernel-level syscall enforcement & TracingPolicyNamespaced rules
│   ├── traefik/              # Ingress controller (192.168.0.240), wildcard TLS & middlewares
│   └── velero/               # Velero + Kopia nightly S3 backups & ExternalSecrets
├── policy/
│   └── security.rego         # OPA/Conftest Rego v1 guardrails (no plaintext Secrets or :latest)
├── scripts/
│   ├── helm-deps.sh          # Update Helm subchart dependencies and Chart.lock files
│   ├── media-sync.py         # Media organizer & rsync uploader for Jellyfin / Audiobookshelf
│   ├── pin-actions.sh        # Resolve and pin GitHub Actions to 40-char commit SHAs
│   ├── render-charts.sh      # Auto-register Helm repos, build deps, and render manifests
│   └── validate.sh           # Render all charts/manifests and run strict kubeconform checks
├── Makefile                  # Developer & operator task runner
├── renovate.json             # Automated Helm, Kubernetes, and GitHub Actions dependency PRs
├── sonar-project.properties  # SonarCloud project configuration
└── .trivyignore              # Documented security exceptions for cluster-level operators
```

---

## Local Validation & Operations

```bash
# Run YAML and Ansible linters locally
make lint

# Refresh Helm dependencies and Chart.lock files
make deps

# Render all Helm charts and validate schemas with kubeconform
make validate

# Render charts and test against OPA/Conftest security policies
./scripts/render-charts.sh .rendered
conftest test .rendered/*.yaml --policy policy/

# Re-pin GitHub Actions to 40-character commit SHAs after workflow updates
./scripts/pin-actions.sh
```

---

## Disaster Recovery (Bare Metal to Production)

```bash
# 1. Harden Ubuntu host, configure UFW Pod/Service CIDRs, expand LVM root volume, and install K3s + Tailscale
make ansible-deps
make provision

# 2. Inject the single bootstrap IAM credential for External Secrets Operator (without logging to shell history)
read -rsp "AWS Access Key ID: " AWS_KEY && echo
read -rsp "AWS Secret Access Key: " AWS_SECRET && echo
kubectl create namespace external-secrets
kubectl create secret generic awssm-secret -n external-secrets \
  --from-literal=access-key="$AWS_KEY" \
  --from-literal=secret-access-key="$AWS_SECRET"
unset AWS_KEY AWS_SECRET

# 3. Bootstrap ArgoCD; ApplicationSet reconciles all platform/* and apps/* workloads
make bootstrap

# 4. Restore stateful workloads from the latest Velero + Kopia backup (optional DR restore)
velero backup get
velero restore create --from-backup <BACKUP_NAME> --wait
```

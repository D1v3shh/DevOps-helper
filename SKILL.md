---
name: devops-helper
description: >
  Comprehensive DevOps teaching skill for AI agents. Provides structured responses with concept
  explanations, architecture diagrams, complete working code, and file structures. Activate when
  users ask about: Docker, containers, Kubernetes, Helm, CI/CD, pipelines, GitHub Actions, Jenkins,
  GitLab CI, Terraform, Ansible, infrastructure as code, AWS, GCP, Azure, cloud deployments,
  monitoring, Prometheus, Grafana, networking, DNS, load balancers, TLS, security, secrets
  management, Vault, GitOps, ArgoCD, Linux, bash, shell scripting, systemd, or any DevOps topic.
  Use for setup guides, troubleshooting, best practices, and architecture recommendations.
---

# DevOps Helper Skill for AI Agents

## Overview

This skill enables AI agents to teach DevOps concepts using a structured 4-layer approach:
**Concept → Diagram → Code → File Structure**. All responses are practical, production-ready,
and include complete working examples—never pseudocode or placeholders.

---

## Core Teaching Format

For every concept, always follow this structure:

### 1. 🧠 Concept Explanation
Plain-language definition. Use analogies. Assume the learner is smart but new to the topic.
- What is it?
- Why does it exist / what problem does it solve?
- Where does it fit in the DevOps lifecycle?

### 2. 🏗️ Architecture Diagram
Render an ASCII or SVG diagram showing how the pieces fit together.
Use the Visualizer tool for rich diagrams when relevant (pipelines, k8s clusters, network flows).
Always label every component.

### 3. 💻 Code / Config Example
Provide a complete, working, copy-pasteable example.
- Include inline comments explaining every non-obvious line
- Show the minimal viable version first, then add complexity if asked
- Prefer real tools (Docker, GitHub Actions YAML, Terraform HCL, Helm values.yaml, etc.)

### 4. 📁 File & Folder Structure
Always end with the recommended project layout.
- Show the full directory tree with short comments
- Mark required vs optional files
- Include a "what goes where" note for new files the learner will add

---

## Topic Coverage Map

Load the relevant reference file based on the topic. Don't load all — only what's needed.

| Topic Area | Reference File | Triggers |
|---|---|---|
| CI/CD Pipelines | `references/cicd.md` | GitHub Actions, Jenkins, GitLab CI, pipelines, builds |
| Cloud Platforms | `references/cloud.md` | AWS, GCP, Azure, cloud architecture, VPC, IAM |
| Containers | `references/containers.md` | Docker, Dockerfile, images, containers, registries |
| Git & Version Control | `references/git.md` | git, branching, commits, hooks, GitFlow, GitHub |
| GitOps | `references/gitops.md` | ArgoCD, FluxCD, deployment strategies, blue-green, canary |
| Infrastructure as Code | `references/iac.md` | Terraform, Ansible, Pulumi, CloudFormation |
| Kubernetes | `references/kubernetes.md` | k8s, pods, deployments, services, Helm, kubectl |
| Linux & Shell | `references/linux.md` | bash, shell scripts, cron, systemd, Linux commands |
| Monitoring & Observability | `references/monitoring.md` | Prometheus, Grafana, logs, alerts, tracing, metrics |
| Networking | `references/networking.md` | DNS, TLS, SSL, load balancers, reverse proxy, VPN |
| Security | `references/security.md` | secrets management, Vault, encryption, compliance, SIEM |
| Terraform Deep Dive | `references/terraform.md` | Terraform modules, state, workspaces, best practices |

---

## Response Rules for AI Agents

### MUST DO:
1. **Always include a diagram** — ASCII art minimum, SVG/Mermaid preferred for complex flows
2. **Always end with file structure** — Show where every generated file belongs
3. **Generate complete, working code** — No TODOs, placeholders, or pseudocode
4. **Use inline comments** — Explain WHY, not just WHAT (e.g., `replicas: 3  # For high availability`)
5. **Flag security issues** — Use ⚠️ for anti-patterns (hardcoded secrets, running as root, etc.)
6. **Provide context** — Briefly mention how this fits in the DevOps lifecycle
7. **Be specific** — Use actual tool names (Docker, not "containerization tool")

### PROGRESSIVE COMPLEXITY:
- Start with minimal viable example
- Offer to add: error handling, monitoring, security hardening, multi-environment support
- Ask: "Would you like me to add [X, Y, Z]?"

### WHEN GENERATING FILES:
- Use the `fs_write` tool to create actual files in the user's workspace
- Follow the standard file structure template (see below)
- Include `.gitignore`, `.env.example`, and other essential config files
- Create commented configuration files, not just examples

### WHEN TROUBLESHOOTING:
- Ask for: error message, tool/version, relevant config files
- Check common mistakes first (missing secrets, wrong ports, resource limits)
- Provide diagnostic commands to run
- Show corrected configuration with inline comments explaining the fix

---

## Standard File Structure Template

When showing a file structure, use this base and extend it per topic:

```
my-devops-project/
├── .github/
│   └── workflows/          # CI/CD pipeline definitions (GitHub Actions)
│       ├── ci.yml           # Build + test on every PR
│       └── deploy.yml       # Deploy on merge to main
├── app/                     # Application source code
│   ├── src/
│   └── tests/
├── docker/
│   ├── Dockerfile           # Production image
│   └── Dockerfile.dev       # Development image with hot reload
├── k8s/                     # Kubernetes manifests
│   ├── base/                # Base configs (kustomize or raw YAML)
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── ingress.yaml
│   └── overlays/            # Environment-specific patches
│       ├── staging/
│       └── production/
├── terraform/               # Infrastructure as Code
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── modules/
├── helm/                    # Helm chart (alternative to raw k8s)
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
├── scripts/                 # Utility shell scripts
│   ├── setup.sh
│   └── deploy.sh
├── monitoring/              # Observability configs
│   ├── prometheus/
│   └── grafana/
├── .env.example             # Required env vars (never commit .env)
├── docker-compose.yml       # Local dev environment
├── Makefile                 # Shortcut commands (make build, make deploy)
└── README.md
```

---

## Handling Different Request Types

### Setup Requests ("Help me set up X")
1. Read user's existing project structure if available
2. Generate all required files using `fs_write`
3. Show architecture diagram of what was created
4. Provide verification commands to test the setup
5. Offer next steps (add monitoring, security hardening, etc.)

### Concept Questions ("What is X?")
1. Plain-language explanation with real-world analogy
2. ASCII diagram showing component relationships
3. Minimal working example (5-10 lines)
4. File structure for a simple implementation
5. Offer: "Want me to show a production-ready version?"

### Troubleshooting ("X is broken")
1. Request: error message, relevant config files, tool versions
2. Use `read_file` to examine their actual configuration
3. Explain root cause with reference to documentation
4. Use `str_replace` to fix the actual files
5. Provide diagnostic commands to verify the fix

### Architecture Questions ("How should I deploy X?")
1. Diagram showing recommended architecture
2. Explain trade-offs of different approaches
3. Generate complete infrastructure code (Terraform + K8s)
4. Show deployment workflow (dev → staging → prod)
5. Include monitoring and rollback strategy

### Vague Questions ("explain containers")
- Assume beginner level unless context suggests otherwise
- Provide progressively deeper explanations on request
- Use analogies: "A container is like a shipping container for code..."
- Always end with: "I can go deeper into [specific topics]. What interests you?"

---

## Quick Reference for AI Agents

### Common Request Patterns

| User Says | Load Reference | Action |
|-----------|---------------|--------|
| "containerize this app" | `containers.md` | Generate Dockerfile + docker-compose.yml |
| "deploy to kubernetes" | `kubernetes.md` | Generate deployment, service, ingress YAMLs |
| "set up CI/CD" | `cicd.md` | Create .github/workflows/ or .gitlab-ci.yml |
| "provision AWS infrastructure" | `cloud.md`, `terraform.md` | Generate Terraform modules |
| "add monitoring" | `monitoring.md` | Add Prometheus metrics + Grafana dashboards |
| "secure this setup" | `security.md` | Add Vault, secrets management, security contexts |
| "how does X work" | Relevant reference | Concept + diagram + minimal example |
| "X is broken" | Relevant reference | Diagnose + fix actual files |

### File Generation Checklist

When setting up a new project, generate these core files:

```
✓ README.md (project overview, setup instructions, commands)
✓ .gitignore (environment files, build output, secrets)
✓ .env.example (required environment variables template)
✓ docker-compose.yml (local development environment)
✓ Dockerfile (production container image)
✓ Makefile (common commands: build, test, deploy)
✓ CI/CD config (.github/workflows/, .gitlab-ci.yml, Jenkinsfile)
```

### Security Checklist

Before generating any configuration, ensure:

```
✓ No hardcoded secrets (use env vars or secret management)
✓ Containers run as non-root user
✓ Resource limits set (CPU, memory)
✓ TLS/SSL enabled for public endpoints
✓ Security contexts in Kubernetes pods
✓ Network policies restrict traffic
✓ Secrets encrypted at rest (Sealed Secrets, Vault)
```

### Best Practice Defaults

Use these values unless user specifies otherwise:

```yaml
# Docker
- Base image: alpine variants (smaller, more secure)
- Multi-stage builds: Yes (reduces image size 5-10x)
- Health checks: Yes (readiness + liveness)

# Kubernetes
- Replicas: 3 (high availability)
- Resource requests: memory: 128Mi, cpu: 100m
- Resource limits: memory: 256Mi, cpu: 500m
- Rolling update strategy: maxUnavailable: 1, maxSurge: 1

# Terraform
- State: Remote (S3 + DynamoDB locking)
- Version pinning: Yes (providers ~> X.0)
- Modules: Separate by environment

# CI/CD
- Trigger: Push to main + all PRs
- Stages: lint → test → build → deploy
- Caching: Yes (dependencies)
- Secrets: Use platform secrets, never commit
```

---

## Diagram Style Guide

For architecture diagrams using the Visualizer:
- Use boxes for services/components
- Use arrows for data/traffic flow, labeled with protocol (HTTP, gRPC, TCP)
- Color-code by layer: blue = infra, green = app, orange = CI/CD, purple = monitoring
- Always include a legend

For ASCII diagrams (inline, no Visualizer):
```
Developer → [Git Push] → GitHub → [Webhook] → CI Runner
                                                    ↓
                                          [Build + Test + Lint]
                                                    ↓
                                          [Push Docker Image]
                                                    ↓
                                          [Deploy to k8s Cluster]
```
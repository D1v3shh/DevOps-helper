# DevOps Helper — AI Agent Skill 🤖

A comprehensive DevOps knowledge base designed for AI agents (like Kiro) to teach DevOps concepts using a proven 4-layer format: **Concept → Diagram → Code → File Structure**.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 👤 Owner

**Divesh**  
GitHub: [@D1v3shh](https://github.com/D1v3shh/)

---

## 🤖 What This Skill Does

This skill enables AI agents to provide comprehensive DevOps guidance by:

1. **Teaching Concepts** — Plain-language explanations of DevOps topics
2. **Visualizing Architecture** — ASCII/SVG diagrams of system components
3. **Generating Working Code** — Complete, production-ready configurations
4. **Structuring Projects** — Recommended file/folder layouts

### Covered Topics

| Category | Topics Covered |
|----------|---------------|
| **Containers** | Docker, Dockerfile, Multi-stage builds, Docker Compose, Registries |
| **Orchestration** | Kubernetes, Pods, Deployments, Services, Ingress, Helm Charts |
| **CI/CD** | GitHub Actions, GitLab CI, Jenkins, Pipeline as Code |
| **Infrastructure as Code** | Terraform, Ansible, Pulumi, CloudFormation |
| **Cloud Platforms** | AWS, GCP, Azure (compute, storage, networking, IAM) |
| **Monitoring** | Prometheus, Grafana, Loki, Alerting, Tracing |
| **Networking** | DNS, TLS/SSL, Load Balancers, VPCs, Security Groups |
| **Security** | Secrets Management, Vault, Container Security, Compliance |
| **GitOps** | ArgoCD, FluxCD, Deployment Strategies |
| **Linux & Shell** | Bash scripting, systemd, cron, essential commands |

---

## 📂 Repository Structure

```
DevOps-helper/
├── SKILL.md                    # Main skill instruction set for AI agents
├── README.md                   # This file
├── LICENSE                     # MIT License
├── .gitignore                  # Git ignore patterns
│
└── references/                 # Topic-specific knowledge base
    ├── cicd.md                 # CI/CD pipelines & tools
    ├── cloud.md                # Cloud platforms (AWS, GCP, Azure)
    ├── containers.md           # Docker & containerization
    ├── git.md                  # Git workflows & version control
    ├── gitops.md               # GitOps practices & ArgoCD
    ├── iac.md                  # Infrastructure as Code
    ├── kubernetes.md           # Kubernetes resources & patterns
    ├── linux.md                # Linux administration & shell
    ├── monitoring.md           # Observability & monitoring
    ├── networking.md           # Networking & security
    ├── security.md             # Security & secrets management
    └── terraform.md            # Terraform deep dive
```

---

## 🚀 Usage for AI Agents

### Integration with Kiro

**Option 1: Workspace-level skill**
```bash
# Copy to workspace
cp SKILL.md /path/to/project/.kiro/skills/devops-helper.md
```

**Option 2: User-level skill (global)**
```bash
# Copy to user config
cp SKILL.md ~/.kiro/skills/devops-helper.md
```

### Auto-Activation Triggers

The skill automatically activates when users ask about:
- Docker, containers, Kubernetes, Helm
- CI/CD, pipelines, GitHub Actions, Jenkins
- Terraform, Ansible, infrastructure as code
- AWS, GCP, Azure, cloud deployments
- Monitoring, Prometheus, Grafana
- GitOps, ArgoCD, deployments
- Linux, bash scripting, shell commands
- Networking, DNS, TLS, load balancers
- Security, secrets, Vault

### Example Interactions

```
User: "How do I containerize a Node.js app?"
Agent: [Loads references/containers.md]
        → Provides concept explanation
        → Shows architecture diagram
        → Generates complete Dockerfile with comments
        → Displays project file structure

User: "Set up a CI/CD pipeline with GitHub Actions"
Agent: [Loads references/cicd.md]
        → Explains CI/CD concepts
        → Shows pipeline flow diagram
        → Creates .github/workflows/ci.yml
        → Recommends complete workflow structure

User: "Deploy this to Kubernetes"
Agent: [Loads references/kubernetes.md]
        → Explains Kubernetes resources
        → Shows pod/service/ingress architecture
        → Generates deployment.yaml, service.yaml, ingress.yaml
        → Provides k8s/ directory structure
```

---

## 🎯 AI Agent Response Format

Every response follows this structure:

### 1. 🧠 Concept Explanation
Clear, jargon-free explanation of what the technology is, why it exists, and where it fits in the DevOps lifecycle.

### 2. 🏗️ Architecture Diagram
ASCII or SVG diagram showing component relationships and data flow.

### 3. 💻 Working Code
Complete, copy-pasteable configuration files with inline comments explaining non-obvious parts.

### 4. 📁 File Structure
Recommended project layout showing where each file belongs.

---

## 🔧 Customization

### Adding New Topics

1. Create new reference file: `references/new-topic.md`
2. Follow existing format: Concepts → Examples → Best Practices → File Structure
3. Update topic map in `SKILL.md`

### Reference File Template

```markdown
# Topic Name Reference

## Table of Contents
1. Core Concepts
2. Practical Examples
3. Best Practices
4. File Structure

---

## 1. Core Concepts

[Plain-language explanation]

---

## 2. Practical Examples

```yaml
# Complete, working code example
# with inline comments
```

---

## 3. Best Practices

⚠️ **Common mistakes:**
- Don't do X because Y

✅ **Recommended approach:**
- Do Z instead

---

## 4. File Structure

```
project/
├── config/
└── ...
```
```

---

## 📊 Knowledge Base Quality Standards

All reference files maintain:
- ✅ **Accuracy** — Verified against official documentation
- ✅ **Completeness** — Working, production-ready examples
- ✅ **Currency** — Up-to-date with current versions and best practices
- ✅ **Clarity** — Inline comments explain the "why", not just the "what"
- ✅ **Security** — Follow security best practices (no hardcoded secrets, etc.)

---

## 🔄 Updates & Maintenance

| Component | Update Frequency | Reason |
|-----------|------------------|--------|
| Reference files | Quarterly | Keep up with tool versions |
| SKILL.md | As needed | Improve response quality |
| Code examples | Quarterly | Update to latest patterns |

---

## 💡 Use Cases

### For Development Teams
- **Onboarding** — Quickly teach new engineers DevOps practices
- **Standards** — Ensure consistent infrastructure patterns
- **Troubleshooting** — Debug deployment issues with AI assistance

### For AI-Powered IDEs
- **Kiro** — Primary use case, integrated skill
- **Cursor** — Can reference as knowledge base
- **GitHub Copilot** — Can use as context

### For Developers
- **Learning** — Ask questions, get structured answers with code
- **Scaffolding** — Generate DevOps configs for new projects
- **Review** — Get feedback on existing configurations

---

## 🤝 Contributing

This is an AI agent skill, so contributions should focus on:

1. **Improving reference content** — More accurate, clearer explanations
2. **Adding missing topics** — Extend coverage (service mesh, chaos engineering, etc.)
3. **Updating examples** — Keep code current with latest versions
4. **Fixing errors** — Correct technical inaccuracies

**Contribution Guidelines:**
- All code must be tested and working
- Follow the 4-layer format (Concept → Diagram → Code → Files)
- Include inline comments explaining complex parts
- No hardcoded secrets or credentials

---

## 📄 License

MIT License — Free to use, modify, and distribute.

---

## 🙏 Acknowledgments

- Knowledge synthesized from official documentation (Docker, Kubernetes, AWS, etc.)
- Patterns from production DevOps experience
- Community best practices

---

## 📞 Contact

- **Owner:** [@D1v3shh](https://github.com/D1v3shh/)
- **Issues:** [GitHub Issues](https://github.com/D1v3shh/DevOps-helper/issues)
- **Discussions:** [GitHub Discussions](https://github.com/D1v3shh/DevOps-helper/discussions)

---

**Empowering AI agents to teach DevOps! 🚀**

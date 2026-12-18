# Security & Secrets Management Reference

## Table of Contents
1. Core Concepts
2. Secrets Management Tools
3. Kubernetes Secrets Best Practices
4. HashiCorp Vault
5. SIEM & Compliance
6. Container Security
7. File Structure

---

## 1. Core Concepts

**Security layers in DevOps:**
```
Infrastructure → Network → Application → Secrets → Access Control → Audit
```

**Key principles:**
- **Least privilege**: Grant only necessary permissions
- **Defense in depth**: Multiple security layers
- **Zero trust**: Verify every request, never assume trust
- **Rotate credentials**: Regular rotation prevents long-term exposure
- **Encrypt at rest & in transit**: Always use TLS/SSL

---

## 2. Secrets Management Tools

| Tool | Use Case |
|---|---|
| HashiCorp Vault | Full-featured secrets management, dynamic credentials |
| AWS Secrets Manager | AWS-native, auto-rotation for RDS/Aurora |
| Azure Key Vault | Azure-native, certificates + keys + secrets |
| GCP Secret Manager | GCP-native, versioned secrets |
| Sealed Secrets | Kubernetes-native, encrypted secrets in Git |
| External Secrets Operator | Sync secrets from external vaults to k8s |

---

## 3. Kubernetes Secrets Best Practices

❌ **Never do this:**
```yaml
# BAD — base64 is not encryption!
apiVersion: v1
kind: Secret
data:
  password: cGFzc3dvcmQxMjM=  # Easily decoded
```

✅ **Better approaches:**

### Option A — Sealed Secrets (encrypt secrets for Git)
```bash
# Install sealed-secrets controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.0/controller.yaml

# Install kubeseal CLI
brew install kubeseal

# Create a sealed secret (safe to commit)
kubectl create secret generic my-secret \
  --from-literal=password=supersecret \
  --dry-run=client -o yaml | \
  kubeseal -o yaml > sealed-secret.yaml

# Apply it
kubectl apply -f sealed-secret.yaml
# Controller decrypts and creates the real Secret in the cluster
```

### Option B — External Secrets Operator
```yaml
# Install ESO
helm install external-secrets external-secrets/external-secrets -n external-secrets

# Define a SecretStore (connects to Vault/AWS/GCP)
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "https://vault.example.com"
      path: "secret"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "my-app"

# Define an ExternalSecret (syncs from Vault)
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: my-app-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
  target:
    name: my-app-secrets   # Creates this k8s Secret
  data:
    - secretKey: database-url
      remoteRef:
        key: my-app/production/db
        property: url
```

---

## 4. HashiCorp Vault

```bash
# Start Vault dev server (testing only!)
vault server -dev

# Production setup requires unsealing + HA config
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='dev-token'

# Store a secret
vault kv put secret/my-app/production \
  db_password=supersecret \
  api_key=abc123

# Retrieve a secret
vault kv get secret/my-app/production
vault kv get -field=db_password secret/my-app/production

# Dynamic database credentials (auto-generated, auto-expire)
vault write database/roles/my-app \
  db_name=postgres \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';" \
  default_ttl="1h" \
  max_ttl="24h"

# Generate credentials
vault read database/creds/my-app
# Returns: username, password (valid for 1 hour, then auto-revoked)
```

---

## 5. SIEM & Compliance

**Security scanning tools:**
```bash
# Container image scanning
trivy image myapp:latest

# Kubernetes manifest scanning
kubesec scan deployment.yaml

# IaC scanning (Terraform, CloudFormation)
checkov -d terraform/
tfsec terraform/

# Secret scanning (pre-commit hook)
gitleaks detect --source . --verbose

# SBOM generation
syft packages myapp:latest -o json > sbom.json
```

**Compliance frameworks:**
- **CIS Benchmarks**: Security configuration standards
- **SOC 2**: Trust service criteria
- **PCI-DSS**: Payment card industry
- **HIPAA**: Healthcare data
- **GDPR**: EU data privacy

---

## 6. Container Security

```dockerfile
# Security-hardened Dockerfile
FROM node:20-alpine AS base

# Run as non-root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app
COPY --chown=appuser:appgroup package*.json ./
RUN npm ci --only=production

COPY --chown=appuser:appgroup . .

# Drop to non-root user
USER appuser

# Read-only root filesystem
RUN chmod -R 555 /app

EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**Container runtime security:**
```yaml
# Kubernetes Pod security context
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
        readOnlyRootFilesystem: true
      volumeMounts:
        - name: tmp
          mountPath: /tmp   # Writable temp directory
  volumes:
    - name: tmp
      emptyDir: {}
```

---

## 7. File Structure

```
security/
├── vault/
│   ├── config.hcl              # Vault server config
│   └── policies/
│       ├── my-app-read.hcl     # Read-only policy
│       └── my-app-write.hcl    # Write policy
├── scanning/
│   ├── .trivyignore            # CVE exceptions
│   └── checkov.yml             # IaC scanning config
├── sealed-secrets/
│   ├── sealed-secret.yaml      # Encrypted secrets (safe for Git)
│   └── controller.yaml         # Sealed Secrets controller
└── policies/
    ├── network-policy.yaml     # K8s network segmentation
    └── pod-security.yaml       # K8s Pod Security Standards
```

# Security Basics Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. The Golden Rules
3. RBAC
4. Secrets Management
5. SSL/TLS & Certificates
6. Container Security
7. Cloud Security (Azure & AWS)
8. Real-World Scenarios

---

## 1. Mental Model

Security in DevOps is about layers — no single measure is enough. Think of it like hotel security:
- **Authentication** = checking the guest's ID at reception (who are you?)
- **Authorization** = the room key that only opens their room (what can you do?)
- **Encryption** = the safe in the room (protect valuable stuff)
- **Least privilege** = staff only have keys to the areas they need
- **Audit logging** = security cameras (who did what, when)

## 2. The Golden Rules

1. **Never hardcode secrets** — not in code, not in Dockerfiles, not in YAML, not in CI configs
2. **Principle of least privilege** — give the minimum access needed, nothing more
3. **Defense in depth** — multiple layers of security (firewall + RBAC + encryption + logging)
4. **Rotate secrets regularly** — passwords, API keys, certificates
5. **Patch and update** — vulnerabilities are discovered daily
6. **Log everything** — you can't investigate what you didn't record
7. **Assume breach** — design systems so that one compromised component doesn't compromise everything
8. **Don't roll your own crypto** — use established libraries and protocols

## 3. RBAC (Role-Based Access Control)

### Kubernetes RBAC
```yaml
# Role — defines what actions are allowed in a namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "watch", "list"]       # read-only

---
# RoleBinding — assigns the role to a user/group
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: dev
  name: read-pods
subjects:
- kind: User
  name: fotios@company.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

- **Role** = permissions within a namespace
- **ClusterRole** = permissions cluster-wide
- **RoleBinding** = assigns a Role to users in a namespace
- **ClusterRoleBinding** = assigns a ClusterRole cluster-wide

### Common RBAC verbs
`get`, `list`, `watch` (read), `create`, `update`, `patch`, `delete` (write)

### Checking your access
```bash
kubectl auth can-i get pods                        # can I list pods?
kubectl auth can-i delete deployments -n prod      # can I delete deployments in prod?
kubectl auth can-i --list                           # what can I do?
```

## 4. Secrets Management

### Where NOT to put secrets
- Source code (even private repos)
- Dockerfiles or docker-compose files
- CI/CD pipeline configs (in plain text)
- Environment variables in Kubernetes YAML committed to Git
- Chat messages, emails, or shared documents
- Anywhere that gets logged

### Where to put secrets

**Kubernetes Secrets** (basic — base64 encoded, NOT encrypted by default)
```bash
# Create a secret
kubectl create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password=s3cr3t \
  -n myapp

# Use in a pod
env:
- name: DB_USERNAME
  valueFrom:
    secretKeyRef:
      name: db-creds
      key: username
```

**Azure Key Vault** (recommended for Azure)
```bash
# Store a secret
az keyvault secret set --vault-name mykeyvault --name db-password --value "s3cr3t"

# Retrieve a secret
az keyvault secret show --vault-name mykeyvault --name db-password --query value -o tsv
```

**AWS Secrets Manager**
```bash
# Store a secret
aws secretsmanager create-secret --name db-password --secret-string "s3cr3t"

# Retrieve a secret
aws secretsmanager get-secret-value --secret-id db-password --query SecretString --output text
```

**External Secrets Operator** (best practice for Kubernetes)
Syncs secrets from Azure Key Vault / AWS Secrets Manager into Kubernetes Secrets automatically.

### Sealed Secrets (for GitOps)
Encrypt secrets so they CAN be committed to Git. Only the cluster can decrypt them.
```bash
kubeseal --format yaml < secret.yaml > sealed-secret.yaml
# sealed-secret.yaml is safe to commit
```

## 5. SSL/TLS & Certificates

### How HTTPS works (simplified)
1. Client connects to server on port 443
2. Server presents its certificate (proves identity)
3. Client verifies certificate against trusted CAs
4. They negotiate an encryption key
5. All traffic is now encrypted

### cert-manager in Kubernetes
cert-manager automates certificate management — it gets certificates from Let's Encrypt
(free!) and renews them automatically.

```yaml
# ClusterIssuer — tells cert-manager how to get certificates
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx

# Ingress with automatic TLS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app
            port:
              number: 80
```

### Certificate debugging
```bash
# Check a website's certificate
openssl s_client -connect example.com:443 -servername example.com

# Check certificate expiry
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates

# Check a local certificate file
openssl x509 -in cert.pem -text -noout

# In Kubernetes
kubectl get certificate -A                    # check cert-manager certificates
kubectl describe certificate <name>           # see status and events
kubectl get secret myapp-tls -o yaml          # the actual cert is stored here
```

## 6. Container Security

1. **Don't run as root** — use `USER` in Dockerfile
2. **Use minimal base images** — `alpine`, `distroless`, or `slim` variants
3. **Scan images for vulnerabilities** — `trivy image myapp:latest`
4. **Don't store secrets in images** — use env vars or mounted secrets
5. **Use read-only filesystem where possible**
6. **Set resource limits** — prevent a container from eating all CPU/memory
7. **Use SecurityContext in Kubernetes:**
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
```

## 7. Cloud Security

### Azure
- **Azure AD / Entra ID** — identity and access management
- **Managed Identities** — let Azure resources authenticate without passwords
- **Key Vault** — secrets, keys, and certificates
- **NSGs** — network-level firewall
- **Azure Policy** — enforce rules across your subscription
- **Defender for Cloud** — security posture management

### AWS
- **IAM** — identity and access management
- **IAM Roles** — temporary credentials for services (no hardcoded keys!)
- **Secrets Manager / SSM Parameter Store** — secrets storage
- **Security Groups** — instance-level firewall
- **AWS Organizations + SCPs** — governance across accounts
- **GuardDuty** — threat detection

### Common mistakes to avoid
- Using root/admin accounts for daily work
- Leaving default passwords
- Opening port 22 (SSH) to the entire internet (`0.0.0.0/0`)
- Using access keys instead of IAM roles (AWS) or Managed Identities (Azure)
- Not enabling MFA on cloud accounts
- Putting secrets in Terraform state (use `sensitive = true`)

## 8. Real-World Scenarios

### "Our SSL certificate expired"
1. Check cert-manager status: `kubectl get certificate -A`
2. Look at events: `kubectl describe certificate <name>`
3. Check if the ACME challenge can reach your domain (firewall, DNS)
4. If cert-manager is stuck, delete the Certificate resource and let it recreate
5. Verify: `openssl s_client -connect yourdomain.com:443`
6. Set up an alert for certificates expiring in <14 days

### "Someone needs access to the Kubernetes cluster"
1. Determine what they need (read-only? deploy to dev? full admin?)
2. Create a Role with minimum required permissions
3. Create a RoleBinding for their user/group
4. Test: `kubectl auth can-i --as=<user> get pods -n dev`
5. Document who has access and review regularly

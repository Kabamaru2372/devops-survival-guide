# Kubernetes Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. Essential kubectl Commands
3. Core Resources Explained
4. Debugging Common Issues
5. YAML Manifests Demystified
6. Networking Inside the Cluster
7. Storage
8. Helm
9. Real-World Scenarios

---

## 1. Mental Model

Think of Kubernetes like a hotel (you know hotels!):
- **Cluster** = the entire hotel property
- **Nodes** = individual buildings or floors (the physical/virtual machines)
- **Pods** = hotel rooms (smallest deployable unit — usually one container per pod)
- **Containers** = the guest in the room (your actual application)
- **Services** = the front desk — they route guests (traffic) to the right room (pod)
- **Ingress** = the main entrance with the sign outside — routes external traffic in
- **Namespaces** = different wings of the hotel (dev, staging, prod) keeping things separated

## 2. Essential kubectl Commands

### Getting Information (safe, read-only)
```bash
# See what's running
kubectl get pods                          # list pods in current namespace
kubectl get pods -n <namespace>           # list pods in a specific namespace
kubectl get pods -A                       # list pods across ALL namespaces
kubectl get pods -o wide                  # show more details (node, IP)

# See all resource types
kubectl get deployments
kubectl get services                      # or: kubectl get svc
kubectl get ingress
kubectl get configmaps                    # or: kubectl get cm
kubectl get secrets
kubectl get nodes                         # see the machines in your cluster
kubectl get namespaces                    # or: kubectl get ns
kubectl get pv                            # persistent volumes
kubectl get pvc                           # persistent volume claims

# Detailed info about a specific resource
kubectl describe pod <pod-name>           # VERY useful for debugging
kubectl describe deployment <name>
kubectl describe service <name>
kubectl describe node <node-name>

# View logs
kubectl logs <pod-name>                   # current logs
kubectl logs <pod-name> -f                # follow/stream logs (like tail -f)
kubectl logs <pod-name> --previous        # logs from the LAST crashed container
kubectl logs <pod-name> -c <container>    # specific container in multi-container pod

# Get inside a running container
kubectl exec -it <pod-name> -- /bin/bash  # open a shell inside the pod
kubectl exec -it <pod-name> -- /bin/sh    # if bash isn't available
kubectl exec <pod-name> -- cat /etc/config/app.conf  # run a single command
```

### Making Changes (be careful!)
```bash
# Apply a YAML manifest (create or update)
kubectl apply -f <file.yaml>
kubectl apply -f <directory>/              # apply all YAML files in a directory

# Delete resources
kubectl delete pod <pod-name>              # delete a specific pod
kubectl delete -f <file.yaml>              # delete everything defined in the file

# Scale a deployment
kubectl scale deployment <name> --replicas=3

# Restart a deployment (rolling restart)
kubectl rollout restart deployment <name>

# Check rollout status
kubectl rollout status deployment <name>
kubectl rollout history deployment <name>

# Undo a bad deployment
kubectl rollout undo deployment <name>

# Port forward (access a pod from your machine)
kubectl port-forward <pod-name> 8080:80    # local:8080 → pod:80
kubectl port-forward svc/<service-name> 8080:80  # forward to a service
```

### ⚠️ Danger Zone
```bash
# These can cause real damage — always double-check namespace and context
kubectl delete namespace <name>            # deletes EVERYTHING in that namespace
kubectl delete pods --all -n <namespace>   # kills all pods in a namespace
kubectl drain <node>                       # evicts all pods from a node
kubectl cordon <node>                      # prevents new pods from scheduling

# ALWAYS check your context before running commands
kubectl config current-context             # which cluster am I talking to?
kubectl config get-contexts                # list all configured clusters
kubectl config use-context <name>          # switch to a different cluster
```

## 3. Core Resources Explained

### Pod
The smallest thing you can deploy. Usually contains one container. Pods are ephemeral — they
can be killed and recreated at any time. Never create pods directly; use Deployments instead.

### Deployment
Manages a set of identical pods. You tell it "I want 3 replicas of my app" and it makes sure
3 pods are always running. If one dies, it creates a new one. This is what you'll work with
most of the time.

### Service
Gives your pods a stable network identity. Pods get random IPs that change when they restart.
A Service provides a fixed IP and DNS name that always routes to the right pods.

Types:
- **ClusterIP** (default) — only accessible inside the cluster
- **NodePort** — exposes on a port on every node (good for dev/testing)
- **LoadBalancer** — creates an external load balancer (what you use in production)

### Ingress
Routes external HTTP/HTTPS traffic to services based on hostname or path. Like a reverse proxy.
You need an Ingress Controller (e.g., nginx-ingress, traefik) installed in the cluster for
Ingress resources to work.

### ConfigMap
Stores non-sensitive configuration (env vars, config files). Mounted into pods as environment
variables or files.

### Secret
Like ConfigMap but for sensitive data (passwords, API keys, certificates). Base64 encoded (NOT
encrypted by default — don't let the name fool you). Use external secret managers for real security.

### Namespace
A way to divide your cluster into logical sections. Common pattern:
- `default` — don't use this for real workloads
- `dev`, `staging`, `production` — environment separation
- `monitoring` — Prometheus, Grafana
- `cert-manager`, `ingress-nginx` — infrastructure components

## 4. Debugging Common Issues

### CrashLoopBackOff
**What it means:** Your container starts, crashes, Kubernetes restarts it, it crashes again.
**How to debug:**
```bash
kubectl logs <pod-name> --previous    # see why it crashed
kubectl describe pod <pod-name>       # check Events section at the bottom
```
**Common causes:** missing env vars, wrong command, database not reachable, config errors.

### ImagePullBackOff
**What it means:** Kubernetes can't download your container image.
**How to debug:**
```bash
kubectl describe pod <pod-name>       # look at Events for the exact error
```
**Common causes:** typo in image name, private registry without imagePullSecret, image doesn't
exist, wrong tag.

### Pending Pod
**What it means:** The pod is waiting to be scheduled on a node.
**How to debug:**
```bash
kubectl describe pod <pod-name>       # look at Events and Conditions
```
**Common causes:** not enough CPU/memory on any node, PVC can't be bound, node selector doesn't
match any node, taints preventing scheduling.

### OOMKilled
**What it means:** Your container used more memory than its limit allows.
**Fix:** Increase the memory limit in your deployment manifest, or fix the memory leak.

### Connection refused / timeout
**How to debug:**
```bash
# Check if the pod is running
kubectl get pods

# Check if the service is pointing to the right pods
kubectl get endpoints <service-name>   # should show pod IPs

# Test connectivity from inside the cluster
kubectl run debug --image=busybox -it --rm -- /bin/sh
# then: wget -qO- http://<service-name>:<port>
```

## 5. YAML Manifests Demystified

A typical Deployment YAML:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app                    # name of this deployment
  namespace: dev                  # which namespace it lives in
  labels:
    app: my-app                   # labels for organizing/selecting
spec:
  replicas: 3                     # how many pods to run
  selector:
    matchLabels:
      app: my-app                 # must match the pod template labels
  template:                       # this is the pod template
    metadata:
      labels:
        app: my-app               # must match selector above
    spec:
      containers:
      - name: my-app
        image: myregistry/my-app:v1.2.3
        ports:
        - containerPort: 8080     # port your app listens on
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
        resources:                # always set these!
          requests:               # minimum guaranteed
            cpu: "100m"           # 0.1 CPU cores
            memory: "128Mi"
          limits:                 # maximum allowed
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:            # "is the app alive?"
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 15
        readinessProbe:           # "is the app ready for traffic?"
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
```

## 6. Networking Inside the Cluster

Every pod gets its own IP. Pods can talk to each other directly, but those IPs change. Use
Service DNS names instead:
- `<service-name>` — works within the same namespace
- `<service-name>.<namespace>.svc.cluster.local` — full DNS name, works across namespaces

Traffic flow for a web request:
```
Internet → LoadBalancer/Ingress → Service → Pod(s)
```

## 7. Storage

- **emptyDir** — temporary storage, dies with the pod. Good for caches.
- **PersistentVolume (PV)** — a piece of storage in the cluster
- **PersistentVolumeClaim (PVC)** — a request for storage (your app asks for "10Gi of SSD")
- **StorageClass** — defines the type of storage (SSD, HDD, Azure Disk, AWS EBS)

## 8. Helm

Helm is like a package manager for Kubernetes (think: apt-get for clusters). Instead of writing
20 YAML files, you install a "chart" that bundles everything.

```bash
helm repo add <name> <url>         # add a chart repository
helm repo update                   # refresh available charts
helm search repo <keyword>         # find charts
helm install <release> <chart>     # install a chart
helm upgrade <release> <chart>     # upgrade an existing release
helm list                          # see what's installed
helm uninstall <release>           # remove a release
helm values <chart>                # see configurable values
```

## 9. Real-World Scenarios

### "Deploy a new version of the app"
1. Build and push new Docker image with new tag
2. Update the image tag in your deployment YAML (or Helm values)
3. `kubectl apply -f deployment.yaml` (or `helm upgrade`)
4. `kubectl rollout status deployment/<name>` — watch it roll out
5. Check logs and monitoring to make sure it's healthy

### "Something is broken in production"
1. Don't panic. Check monitoring dashboards first.
2. `kubectl get pods -n production` — any pods in bad states?
3. `kubectl logs <pod> -n production` — what do the logs say?
4. `kubectl describe pod <pod> -n production` — check Events
5. If needed: `kubectl rollout undo deployment/<name>` — rollback
6. Communicate with your team. Write up what happened afterwards.

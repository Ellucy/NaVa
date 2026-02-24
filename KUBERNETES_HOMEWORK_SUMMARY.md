# Kubernetes Homework Summary - Team 12

## Objective
Debug and fix three broken Kubernetes deployments in the `tiim-12` namespace on AWS EKS cluster `nava`.

---

## Setup & Configuration

### 1. AWS Credentials Setup
```bash
export AWS_ACCESS_KEY_ID=""
export AWS_SECRET_ACCESS_KEY=""
```

### 2. Connect to EKS Cluster
```bash
aws eks update-kubeconfig --region eu-north-1 --name nava
```

### 3. Verify Connection
```bash
kubectl get pods -A
```

**Initial Status:**
```
tiim-12    exercise-1-5fd6c76dbf-94g4x    0/1    ImagePullBackOff    0    5d20h
tiim-12    exercise-2-7fd6bddd97-v2shp    0/1    Pending             0    2d15h
```

---

## Bugs Identified & Fixed

### Exercise 1: Image Architecture Error
**File:** `kubernetes/homework-manifests/exercise-1.yaml`

**Bug:** Line 25 - Wrong image architecture
```yaml
# Before (incorrect):
image: public.ecr.aws/nginx/nginx:1.29-alpine-amd6

# After (fixed):
image: public.ecr.aws/nginx/nginx:1.29-alpine-amd64
```

**Error:** `ImagePullBackOff` - Image could not be pulled due to typo in architecture name.

---

### Exercise 2: Multiple Issues
**File:** `kubernetes/homework-manifests/exercise-2.yaml`

**Bug 1:** NodeSelector for non-existent nodes (Lines 21-22)
```yaml
# Before (incorrect):
spec:
  nodeSelector:
    node: broken-nodes
  containers:

# After (fixed):
spec:
  containers:
```

**Bug 2:** ConfigMap name mismatch (Line 38)
```yaml
# Before (incorrect):
configMapKeyRef:
  name: exercise-2

# After (fixed):
configMapKeyRef:
  name: exercise-2-config
```

**Errors:** 
- Pod stuck in `Pending` state - scheduler couldn't find nodes matching the selector
- ConfigMap reference was incorrect

---

### Exercise 3: Resource Limits Missing
**File:** `kubernetes/homework-manifests/exercise-3.yaml`

**Bug 1:** Excessive CPU request (Line 30)
```yaml
# Before (incorrect):
requests:
  cpu: "3000m"

# After (fixed):
requests:
  cpu: "50m"
```

**Bug 2:** Wrong probe port (Line 34)
```yaml
# Before (incorrect):
startupProbe:
  httpGet:
    port: 81

# After (fixed):
startupProbe:
  httpGet:
    port: 80
```

**Bug 3:** Missing resource limits (discovered during deployment)
```yaml
# Added:
limits:
  cpu: "50m"
  memory: "64Mi"
```

**Errors:**
- `FailedCreate` - Namespace quota requires both requests AND limits
- Error message: "must specify limits.cpu for: nginx; limits.memory for: nginx"

---

## Deployment Commands

### Apply Fixed Manifests
```bash
kubectl apply -f kubernetes/homework-manifests/ -n tiim-12
```

### Monitor Deployment
```bash
kubectl get pods -n tiim-12 -w
```

### Check Deployment Status
```bash
kubectl get deployments -n tiim-12
```

### Debug Failed Deployment (Exercise 3)
```bash
kubectl describe deployment exercise-3 -n tiim-12
kubectl describe replicaset exercise-3-774d749b5b -n tiim-12
```

### Apply Individual Fix
```bash
kubectl apply -f kubernetes/homework-manifests/exercise-3.yaml -n tiim-12
```

---

## Obstacles Encountered

### 1. Terminal Session Credential Loss
**Issue:** AWS credentials are session-specific and don't persist across new terminal windows.

**Solution:** Re-export credentials in each new terminal session:
```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
```

### 2. AWS Console "Last Used" Not Updating
**Issue:** AWS console showed access keys as "never used" despite successful commands.

**Explanation:** AWS's "Last used" metrics can take several hours to update - not real-time.

**Verification:** Used `kubectl get pods -A` to confirm connectivity worked regardless of console display.

### 3. Exercise-3 Hidden Bug
**Issue:** After fixing the obvious bugs (CPU request & probe port), exercise-3 still failed to deploy.

**Root Cause:** Namespace has a ResourceQuota that requires both `requests` AND `limits` to be specified.

**Discovery Process:**
1. Noticed `0/1` ready state in deployment
2. Used `kubectl describe deployment` - showed "FailedCreate"
3. Used `kubectl describe replicaset` - revealed quota violation error
4. Added missing `limits` section to match `requests`

---

## Final Results

```bash
kubectl get pods -n tiim-12
```

**Output:**
```
NAME                          READY   STATUS    RESTARTS   AGE
exercise-1-865ffb8dbf-xtd9d   1/1     Running   0          7m
exercise-2-54896fb976-4t9lr   1/1     Running   0          7m
exercise-3-9c467bbdc-txnsl    1/1     Running   0          15s
```

✅ **All 3 exercises successfully running**

---

## Key Learnings

1. **YAML syntax matters** - Even small typos (amd6 vs amd64) cause deployment failures
2. **NodeSelectors must match existing nodes** - Invalid selectors leave pods pending indefinitely
3. **ConfigMap names must match exactly** - Reference errors prevent pod startup
4. **Namespace quotas can require both requests and limits** - Not just one or the other
5. **Kubernetes debugging workflow:**
   - Check pod status → describe deployment → describe replicaset → find root cause
6. **AWS credential management** - Environment variables are session-scoped

---

## Repository Changes

All fixes committed to personal fork:
- **Repository:** `git@github.com:Ellucy/NaVa.git`
- **Modified files:**
  - `kubernetes/homework-manifests/exercise-1.yaml`
  - `kubernetes/homework-manifests/exercise-2.yaml`
  - `kubernetes/homework-manifests/exercise-3.yaml`

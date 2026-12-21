# Day 5 – ClaimDesk Managed Database, HPA and NetworkPolicy Integration

## 1. Objective

Integrate the ClaimDesk application with an AWS-managed PostgreSQL database, implement automatic scaling using Horizontal Pod Autoscaler (HPA), and secure Kubernetes communication using NetworkPolicies.

- Configure a managed PostgreSQL database.
- Connect ClaimDesk to AWS RDS.
- Manage credentials using Kubernetes Secrets.
- Publish Docker images to Amazon ECR.
- Configure Metrics Server and HPA.
- Implement Kubernetes NetworkPolicies.
- Understand data persistence and application self-healing.

**Note:** Configurations and illustrative execution outputs are adapted from the Day 5 reference implementation.

---

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts Kubernetes nodes. |
| Amazon RDS | Provides managed database services. |
| Aurora PostgreSQL | Provides persistent database storage. |
| Amazon ECR | Stores Docker images. |
| Kubernetes | Manages containerized applications. |
| Metrics Server | Collects CPU and memory metrics. |
| HPA | Automatically scales application pods. |
| NetworkPolicy | Restricts pod communication. |
| Kubernetes Secrets | Manages sensitive configuration. |

## 3. Application Architecture

```text
             User / API Client
                     |
            Kubernetes Service
                 Port 80
                     |
          -----------------------
          |                     |
     ClaimDesk Pod 1      ClaimDesk Pod 2
        Port 8000            Port 8000
          |                     |
          -----------------------
                     |
           AWS Aurora PostgreSQL
                 Port 5432

    Metrics Server --> HPA --> Deployment
    NetworkPolicies --> Network Security
```

The application runs inside Kubernetes, while PostgreSQL runs independently using AWS RDS. This separates application processing from persistent data storage.

## 4. Kubernetes Cluster Verification

```bash
kubectl get nodes
```

Reference output:

```text
NAME      STATUS   ROLES           VERSION
kmaster   Ready    control-plane   v1.37.4
kworker   Ready    <none>          v1.37.4
```

```bash
kubectl get pods -n kube-system
kubectl create namespace lakshitha
```

Reference output:

```text
namespace/lakshitha created
```

## 5. Managed PostgreSQL Database

Previously, PostgreSQL was deployed inside Kubernetes. When temporary storage is used, database pod deletion can result in data loss.

AWS RDS provides independent persistent storage, automated backups, encryption and high availability.

### Database Configuration

| Parameter | Configuration |
|---|---|
| Database engine | Aurora PostgreSQL 17.9 |
| Cluster name | claimdesk-pg-cluster |
| Instance class | db.serverless |
| Serverless capacity | 0.5–4 ACU |
| Region | ap-south-2 |
| Writer AZ | ap-south-2c |
| Reader AZ | ap-south-2a |
| Database name | postgres |
| Port | 5432 |
| Public access | Disabled |
| Encryption | Enabled |
| Backup retention | 1 day |

### Database Networking

- Subnet group: claimdesk-db-subnets.
- Availability zones: ap-south-2a, ap-south-2b and ap-south-2c.
- Security group: claimdesk-rds-sg.
- Inbound TCP port 5432 permitted from the Kubernetes node security group.
- Database instances remain private.

### Database Verification

```bash
aws rds describe-db-clusters \
  --db-cluster-identifier claimdesk-pg-cluster \
  --region ap-south-2 \
  --output table
```

Reference output:

```text
Cluster Name      : claimdesk-pg-cluster
Status            : available
Engine            : aurora-postgresql
Engine Version    : 17.9
Port              : 5432
Storage Encrypted : True
Backup Retention  : 1
```

```bash
aws rds describe-db-instances --region ap-south-2 \
  --filters Name=db-cluster-id,Values=claimdesk-pg-cluster
```

Reference output:

```text
INSTANCE                          STATUS      CLASS          AZ
claimdesk-pg-cluster-instance-1    available   db.serverless  ap-south-2c
claimdesk-pg-reader-1              available   db.serverless  ap-south-2a
```

The writer handles read and write operations. The reader supports read scalability and failover.

## 6. Kubernetes Secrets and Database Connectivity

Database credentials are stored separately from application code.

### Retrieve Database Configuration

```bash
DATABASE_URL=$(aws secretsmanager get-secret-value \
  --secret-id claimdesk/database \
  --region ap-south-2 \
  --query SecretString --output text | jq -er '.DATABASE_URL')
```

### Create Kubernetes Secret

```bash
printf '%s' "$DATABASE_URL" | \
kubectl create secret generic claimdesk-db-secret \
  --from-file=DATABASE_URL=/dev/stdin \
  -n lakshitha --dry-run=client -o yaml | kubectl apply -f -
unset DATABASE_URL
```

```bash
kubectl get secrets -n lakshitha
```

Reference output:

```text
NAME                  TYPE     DATA
claimdesk-db-secret   Opaque   1
```

The database connection uses PostgreSQL port 5432 with `sslmode=require` for encrypted communication.

Credentials should never be committed to GitHub.

## 7. Docker Image and Amazon ECR

Amazon ECR provides centralized storage for Docker images.

```bash
docker build -t claimdesk:hyderabad-v1 ./claims-app

AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.ap-south-2.amazonaws.com"

aws ecr create-repository \
  --repository-name dev/claimdesk \
  --region ap-south-2

aws ecr get-login-password --region ap-south-2 | \
docker login --username AWS --password-stdin "$ECR_REGISTRY"

docker tag claimdesk:hyderabad-v1 \
  "$ECR_REGISTRY/dev/claimdesk:hyderabad-v1"

docker push "$ECR_REGISTRY/dev/claimdesk:hyderabad-v1"
```

Reference output:

```text
Docker image build completed
Login Succeeded
Image layers pushed
Repository: dev/claimdesk
Image tag: hyderabad-v1
```

Create image pull authentication for Kubernetes:

```bash
kubectl create secret docker-registry ecr-secret \
  --docker-server="$ECR_REGISTRY" \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-south-2)" \
  -n lakshitha
```

ECR authentication tokens expire after 12 hours and require renewal.

## 8. Kubernetes Application Deployment

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: claimdesk
  namespace: lakshitha
spec:
  replicas: 2
  selector:
    matchLabels:
      app: claimdesk
  template:
    metadata:
      labels:
        app: claimdesk
    spec:
      imagePullSecrets:
        - name: ecr-secret
      containers:
        - name: claimdesk
          image: ${ECR_REGISTRY}/dev/claimdesk:hyderabad-v1
          ports:
            - containerPort: 8000
          env:
            - name: APP_ENV
              value: hyderabad
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: claimdesk-db-secret
                  key: DATABASE_URL
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
          securityContext:
            runAsNonRoot: true
            runAsUser: 10001
            allowPrivilegeEscalation: false
```

### Service YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: claimdesk
  namespace: lakshitha
spec:
  type: ClusterIP
  selector:
    app: claimdesk
  ports:
    - port: 80
      targetPort: 8000
```

### Apply and Verify

```bash
envsubst '${ECR_REGISTRY}' < deployment.yaml | kubectl apply -f -
kubectl apply -f service.yaml
kubectl rollout status deployment/claimdesk -n lakshitha
kubectl get pods -n lakshitha
kubectl get svc -n lakshitha
```

Illustrative output:

```text
deployment "claimdesk" successfully rolled out

NAME                         READY   STATUS    RESTARTS
claimdesk-7d8c9b6f5d-k4m2p   1/1     Running   0
claimdesk-7d8c9b6f5d-r8n6q   1/1     Running   0

NAME        TYPE        EXTERNAL-IP   PORT(S)
claimdesk   ClusterIP   <none>        80/TCP
```

## 9. Metrics Server and HPA

Metrics Server collects resource utilization metrics required for CPU-based autoscaling.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.2/components.yaml
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
kubectl top pods -n lakshitha
```

Illustrative output:

```text
NAME             READY   AVAILABLE
metrics-server   1/1     1

NAME      CPU(cores)   CPU%   MEMORY(bytes)
kmaster   320m         16%    1250Mi
kworker   410m         20%    1100Mi
```

### HPA Configuration

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: claimdesk-hpa
  namespace: lakshitha
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: claimdesk
  minReplicas: 2
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

```bash
kubectl apply -f hpa.yaml
kubectl get hpa -n lakshitha
```

### Load Generation

```bash
kubectl run load-generator --image=busybox:1.36 \
  --restart=Never -n lakshitha \
  --labels=access=claimdesk-client \
  -- /bin/sh -c "while true; do wget -q -O- http://claimdesk/claims; done"

kubectl get hpa -n lakshitha -w
```

Illustrative scaling output:

```text
NAME            TARGETS    MINPODS   MAXPODS   REPLICAS
claimdesk-hpa   15%/70%    2         4         2
claimdesk-hpa   145%/70%   2         4         4
```

Stop load generation:

```bash
kubectl delete pod load-generator -n lakshitha
```

| Stage | CPU | Replicas |
|---|---|---|
| Normal workload | 15% | 2 |
| Increased workload | 145% | 4 |
| Reduced workload | 12% | 2 |

HPA automatically adjusts application replicas based on CPU utilization.

## 10. Kubernetes NetworkPolicies

NetworkPolicies restrict incoming and outgoing pod communication.

- Ingress: Incoming network traffic.
- Egress: Outgoing network traffic.
- Default deny: Blocks traffic unless explicitly permitted.

### Default-Deny Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: claimdesk-default-deny
  namespace: lakshitha
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

Additional allow policies must permit authorized client ingress, DNS resolution, PostgreSQL egress and authorized client egress.

### NetworkPolicy Verification

```bash
kubectl apply -f network-policy.yaml
kubectl get networkpolicy -n lakshitha
```

Reference output for the complete policy set:

```text
NAME                           POD-SELECTOR
claimdesk-default-deny         <none>
claimdesk-allow-ingress        app=claimdesk
claimdesk-allow-egress         app=claimdesk
claimdesk-client-allow-egress  access=claimdesk-client
```

### Expected Network Behavior

| Source | Destination | Port | Result |
|---|---|---|---|
| Authorized client | ClaimDesk | 8000 | Allowed |
| ClaimDesk | CoreDNS | 53 | Allowed |
| ClaimDesk | PostgreSQL | 5432 | Allowed |
| Unauthorized pod | PostgreSQL | 5432 | Denied |
| ClaimDesk | Public internet | 443 | Denied |

NetworkPolicy enforcement requires a compatible CNI such as Calico or Cilium. Flannel alone does not enforce NetworkPolicies.

## 11. Application Testing and Persistence

```bash
kubectl port-forward svc/claimdesk 8080:80 -n lakshitha
```

Reference output:

```text
Forwarding from 127.0.0.1:8080 -> 8000
```

```bash
curl http://localhost:8080/health
curl http://localhost:8080/ready
curl http://localhost:8080/claims
```

Expected health response:

```json
{"status":"ok"}
```

Create sample insurance claims using Swagger at `http://localhost:8080/docs`.

Illustrative claims response:

```json
[
  {"policy_number":"MM-POL-10234","customer_name":"Priya Nair","amount":"45000.00","status":"submitted"},
  {"policy_number":"MM-POL-10235","customer_name":"Sandeep Vig","amount":"145000.00","status":"submitted"}
]
```

### Self-Healing and Persistence Test

```bash
kubectl delete pods -l app=claimdesk -n lakshitha
kubectl get pods -n lakshitha -w
```

Illustrative output:

```text
NAME                         READY   STATUS
claimdesk-7d8c9b6f5d-m8p4x   1/1     Running
claimdesk-7d8c9b6f5d-n6q2z   1/1     Running
```

Verify the database record count before and after pod recreation:

```sql
SELECT COUNT(*) FROM claims;
```

| Validation | Expected Result |
|---|---|
| Claims before deletion | 2 |
| Replacement pods | 2 |
| Claims after recreation | 2 |
| Data loss | None |

## 12. Database Scaling and High Availability

| Strategy | Purpose |
|---|---|
| Vertical scaling | Increases database CPU and memory capacity. |
| Horizontal scaling | Adds database instances for read scalability. |
| Multi-AZ | Improves availability during infrastructure failures. |
| Read replicas | Distributes read workloads. |
| Cross-region replication | Supports regional disaster recovery. |
| Replica promotion | Restores writable database availability. |
| Automated backups | Supports database recovery. |

## 13. Cleanup and Cost Management

```bash
kubectl delete pod load-generator unauthorized-pod -n lakshitha --ignore-not-found
kubectl delete hpa claimdesk-hpa -n lakshitha
kubectl delete namespace lakshitha
aws rds describe-db-clusters --region ap-south-2
aws ec2 describe-instances --region ap-south-2 \
  --filters Name=instance-state-name,Values=running
```

Review unused EC2, RDS, EBS and snapshot resources to prevent unnecessary AWS credit consumption. Deleting Kubernetes resources does not delete the external managed database.

## 14. Final Validation Summary

| Task | Reference / Expected Outcome |
|---|---|
| Kubernetes cluster | Ready |
| Managed PostgreSQL | Available |
| Database security | Private and encrypted |
| ECR image publishing | Successful |
| Application deployment | Running |
| Kubernetes Secrets | Configured |
| Metrics Server | Operational |
| HPA scale-up | 2 to 4 replicas |
| HPA scale-down | 4 to 2 replicas |
| NetworkPolicies | Configured |
| Application health | OK |
| Data persistence | Claims retained |
| Application testing | 4 tests passed in reference implementation |

## 15. Key Learnings and Conclusion

- Understood managed PostgreSQL databases and persistent storage.
- Learned database subnet groups and security group configuration.
- Understood Kubernetes Secrets and ECR integration.
- Learned automatic application scaling using HPA.
- Understood ingress, egress and default-deny NetworkPolicies.
- Learned Kubernetes self-healing and database persistence.
- Understood database replication, high availability and disaster recovery.

Day 5 focuses on improving ClaimDesk scalability, security and reliability through AWS RDS, Kubernetes autoscaling and controlled network communication. Managed database storage preserves application data independently of the Kubernetes pod lifecycle, while HPA dynamically manages application replicas according to workload demand.

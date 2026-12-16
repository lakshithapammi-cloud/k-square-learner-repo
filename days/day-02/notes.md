# Day 2 – AWS and Kubernetes Deployment

## 1. AWS Services and Image Registry

We used AWS instead of Google Cloud to deploy the ClaimDesk application.

| Service | Purpose |
| --- | --- |
| EC2 | Provides a virtual machine to execute commands. |
| ECR | Stores and manages Docker images. |
| EKS | Runs and manages applications using Kubernetes. |

We authenticated with AWS ECR, tagged the optimized Docker image and successfully pushed it to the registry.

- Original image size: 1.75 GB
- Optimized image size: 252 MB
- Size reduction: Approximately 85.6%
- Image push status: Successful

## 2. Kubernetes and Its Core Concepts

Kubernetes is a container orchestration platform used to deploy, manage, scale and recover containerized applications.

Docker packages applications, while Kubernetes manages their execution.

| Concept | Purpose |
| --- | --- |
| Cluster | A group of machines managed by Kubernetes. |
| Node | A machine where pods run. |
| Pod | The smallest deployable unit in Kubernetes. |
| Deployment | Manages application pods and replicas. |
| ReplicaSet | Maintains the required number of pods. |
| Service | Provides a stable network address for pods. |
| Namespace | Organizes and separates resources. |
| kubectl | Command-line tool for interacting with Kubernetes. |

We used a separate namespace called `lakshitha` for our application and database resources.

```bash
kubectl create namespace lakshitha
kubectl get namespaces
```

## 3. Kubernetes YAML Files and Configuration

YAML files define how Kubernetes should create and manage resources.

| File | Purpose |
| --- | --- |
| `config.yaml` | Defines application settings and database credentials. |
| `postgres.yaml` | Defines the PostgreSQL Deployment and Service. |
| `app.yaml` | Defines the ClaimDesk Deployment and Service. |

A ConfigMap stores non-sensitive configuration, while a Secret stores sensitive information such as database credentials.

We created Kubernetes Secrets manually, configured PostgreSQL and updated `app.yaml` to match our actual AWS deployment.

We kept the original `config.yaml` and `postgres.yaml` in the repository unchanged. Actual database passwords should never be committed to GitHub.

## 4. PostgreSQL and ClaimDesk Deployment

PostgreSQL is a relational database used to store insurance claims.

We deployed PostgreSQL using the following configuration:

| Configuration | Value |
| --- | --- |
| Image | `postgres:16` |
| Replicas | 1 |
| Database | `claimdesk` |
| Port | 5432 |
| Service | ClusterIP |

ClaimDesk connects to PostgreSQL through the `DATABASE_URL` environment variable provided by a Kubernetes Secret.

Initially, the application failed because the optimized image did not contain the correct startup command. We fixed this by configuring Uvicorn in the Deployment.

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

After configuring the startup command and database connection, ClaimDesk started successfully.

## 5. Scaling and Node Capacity

Scaling means increasing or decreasing the number of application instances.

We increased the ClaimDesk replica count from one to two.

```bash
kubectl scale deployment lakshitha --replicas=2 -n lakshitha
```

Initially, the second pod remained Pending because the worker nodes reached their maximum pod capacity.

Our cluster had three worker nodes, each supporting four pods. We investigated the issue using:

```bash
kubectl get nodes
kubectl get pods -A -o wide
kubectl describe pod POD_NAME -n lakshitha
```

Eventually, our deployment contained two application pods and one PostgreSQL pod.

Multiple application replicas improve availability when a pod fails.

## 6. Kubernetes Services and Application Architecture

A Service provides a stable network address for accessing pods even when their IP addresses change.

| Service type | Purpose |
| --- | --- |
| ClusterIP | Provides internal cluster access. |
| NodePort | Exposes an application through a worker node port. |
| LoadBalancer | Exposes an application through a load balancer. |

We created a ClusterIP Service for ClaimDesk.

```bash
kubectl expose deployment lakshitha --name=claimdesk --type=ClusterIP --port=80 --target-port=8000 -n lakshitha
```

### Application Architecture

```text
       ClaimDesk Service (80)
                |
       -------------------
       |                 |
   App Pod 1         App Pod 2
    (8000)            (8000)
       |                 |
       -------------------
                |
       PostgreSQL Service
             (5432)
                |
         PostgreSQL Pod
```

Both application pods connect to the same PostgreSQL database.

## 7. Port Forwarding and Database Seeding

Port forwarding provides temporary access to an application running inside Kubernetes without publicly exposing it.

```bash
kubectl port-forward svc/claimdesk 8080:80 -n lakshitha
```

Seeding means inserting sample data into a database for testing.

```bash
python3 scripts/seed.py http://localhost:8080
```

We verified the inserted claims using:

```bash
curl http://localhost:8080/claims
```

All four sample claims were successfully retrieved.

| ID | Customer | Claim Type |
| --- | --- | --- |
| 1 | Priya Nair | Motor |
| 2 | Arjun Mehta | Health |
| 3 | Fatima Shaikh | Property |
| 4 | Rahul Verma | Travel |

This confirmed that ClaimDesk was successfully communicating with PostgreSQL.

## 8. Pod Failure, Self-Healing and Data Persistence

Self-healing is the ability of Kubernetes to automatically replace failed pods.

### Application Pod Failure

Before deleting an application pod, we checked the running pods.

```bash
kubectl get pods -n lakshitha -o wide
```

**Before deletion:**

```text
NAME                         READY   STATUS    RESTARTS   AGE     IP               NODE                                            NOMINATED NODE   READINESS GATES
lakshitha-6fd945bbfd-48lfw   1/1     Running   0          83m     192.168.54.137   ip-192-168-52-198.ap-south-1.compute.internal   <none>           <none>
lakshitha-6fd945bbfd-vsklv   1/1     Running   0          3h4m    192.168.43.60    ip-192-168-51-78.ap-south-1.compute.internal    <none>           <none>
postgres-795c958c4c-l4zsk    1/1     Running   0          3h19m   192.168.44.6     ip-192-168-51-78.ap-south-1.compute.internal    <none>           <none>
```

We deleted one application pod.

```bash
kubectl delete pod POD_NAME -n lakshitha
```

We checked the pods again.

```bash
kubectl get pods -n lakshitha -o wide
```

**After deletion:**

```text
NAME                         READY   STATUS    RESTARTS   AGE     IP               NODE                                            NOMINATED NODE   READINESS GATES
lakshitha-6fd945bbfd-48lfw   1/1     Running   0          89m     192.168.54.137   ip-192-168-52-198.ap-south-1.compute.internal   <none>           <none>
lakshitha-6fd945bbfd-vl9bl   1/1     Running   0          75s     192.168.43.60    ip-192-168-51-78.ap-south-1.compute.internal    <none>           <none>
postgres-795c958c4c-l4zsk    1/1     Running   0          3h24m   192.168.44.6     ip-192-168-51-78.ap-south-1.compute.internal    <none>           <none>
```

### Observations

| Condition | Observation |
| --- | --- |
| Before deletion | Two application pods and one database pod running. |
| After deletion | Kubernetes automatically created a replacement application pod. |
| Application recovery | Application accessible after recovery. |
| Claims data | All four claims survived. |

The claims survived because the data was stored in PostgreSQL rather than inside the application pods.

### PostgreSQL Pod Failure

Our PostgreSQL deployment does not use persistent storage.

To test database failure:

```bash
kubectl delete pod POSTGRES_POD_NAME -n lakshitha
kubectl get pods -n lakshitha -o wide
curl http://localhost:8080/claims
```

**Actual database failure result:**

> Pending — paste the actual API response after PostgreSQL pod deletion and recovery.

Without persistent storage, the previously stored claims are expected to be lost when the database pod is replaced.

PersistentVolume (PV) and PersistentVolumeClaim (PVC) help preserve data independently of the pod's lifecycle.

Kubernetes can recover failed pods, but it cannot automatically recover lost data.

## 9. Important Kubernetes Commands

| Command | Purpose |
| --- | --- |
| `kubectl get nodes` | Lists worker nodes. |
| `kubectl get namespaces` | Lists namespaces. |
| `kubectl get pods` | Lists pods. |
| `kubectl get pods -o wide` | Shows pod and node information. |
| `kubectl get deployments` | Lists deployments. |
| `kubectl get svc` | Lists Services. |
| `kubectl describe pod` | Displays pod details and events. |
| `kubectl logs` | Displays container logs. |
| `kubectl apply -f` | Applies YAML configuration. |
| `kubectl scale` | Changes replica count. |
| `kubectl expose` | Creates a Service. |
| `kubectl port-forward` | Provides temporary application access. |
| `kubectl delete pod` | Deletes a pod. |
| `kubectl exec` | Executes commands inside a container. |

## 10. Troubleshooting and Key Takeaways

| Issue | Solution |
| --- | --- |
| Application startup failure | Configured the Uvicorn command. |
| Database connection failure | Configured PostgreSQL and Secrets. |
| Pod remained Pending | Investigated worker node capacity. |
| Missing `httpx` library | Installed the required Python dependency. |
| Port already in use | Stopped the previous port-forwarding process. |

### Key Takeaways

I learned how to deploy a Dockerized application using AWS ECR and EKS, configure Kubernetes resources, connect applications to PostgreSQL and scale application replicas.

I also understood how Kubernetes self-healing works, why multiple replicas improve application availability and why persistent storage is important for databases.

This practical task helped me understand the complete process of moving a containerized application from a Docker image to a working Kubernetes deployment.

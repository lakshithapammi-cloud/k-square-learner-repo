\# Day 04 – Kubernetes Application Lifecycle Management



\## Objective



Understand how Kubernetes manages application deployment, rolling updates, rollbacks, scaling and self-healing using the ClaimDesk application.



\## 1. Environment Setup



\- AWS EC2 – Ubuntu virtual machines.

\- kmaster – Kubernetes control plane.

\- kworker – Kubernetes worker node.

\- kubeadm – Kubernetes cluster setup.

\- CRI-O – Container runtime.

\- Flannel – Pod networking.

\- Docker Hub – Container image registry.

\- PostgreSQL – Shared application database.



\## 2. Task 1 – Build and Push v1



Built the original ClaimDesk application as a Docker image, tested the GET and POST endpoints and pushed the image to Docker Hub.



```bash

docker build -t claimdesk:v1 .

docker tag claimdesk:v1 lakshitha14/claimdesk:v1

docker push lakshitha14/claimdesk:v1

```



The v1 application returns the original claim description.



\## 3. Task 2 – Build and Push v2



Modified the GET /claims endpoint to return the description in lowercase without modifying the database record.



```bash

docker build -t claimdesk:v2 .

docker tag claimdesk:v2 lakshitha14/claimdesk:v2

docker push lakshitha14/claimdesk:v2

```



\## 4. Task 3 – Kubernetes Deployment



Created a PostgreSQL Deployment, Kubernetes Secret, ClaimDesk Deployment with two replicas and a NodePort Service.



```bash

kubectl apply -f postgres.yaml

kubectl apply -f claim-deployment.yaml

kubectl apply -f claim-service.yaml

kubectl get deployments

kubectl get pods -o wide

kubectl get svc

```



The application uses port 8000 internally and NodePort 30080 for external access.



Both application replicas connect to the same PostgreSQL database.



The claimdesk-secret must be created before applying the Deployments. Database credentials are not committed to GitHub.



\## 5. Task 4 – Rolling Update



```bash

kubectl set image deployment/claimdeploy claimdesk=lakshitha14/claimdesk:v2

kubectl get pods -w

kubectl rollout status deployment/claimdeploy

kubectl get rs

```



Kubernetes gradually replaces v1 Pods with v2 Pods. The GET endpoint should return lowercase descriptions while retaining existing claim records.



\## 6. Task 5 – Rollback



```bash

kubectl rollout history deployment/claimdeploy

kubectl rollout undo deployment/claimdeploy

kubectl rollout status deployment/claimdeploy

kubectl get pods

```



Rollback restores the previous application version. The original claim description should return because the database record was never modified.



\## 7. Task 6 – Scaling



Scale up:



```bash

kubectl scale deployment claimdeploy --replicas=5

kubectl get pods

kubectl get deployments

```



Scale down:



```bash

kubectl scale deployment claimdeploy --replicas=1

kubectl get pods

kubectl get deployments

```



Scaling changes the number of application replicas based on requirements. PostgreSQL remains independent of application scaling.



\## 8. Task 7 – Self-Healing



Scale the application to three replicas.



```bash

kubectl scale deployment claimdeploy --replicas=3

kubectl get pods

```



\### Pod deletion



```bash

POD=$(kubectl get pods -l app=claimdeploy -o jsonpath='{.items\[0].metadata.name}')

kubectl delete pod "$POD"

kubectl get pods -w

```



The ReplicaSet controller creates a replacement Pod to maintain the desired replica count.



\### Container crash



```bash

POD=$(kubectl get pods -l app=claimdeploy -o jsonpath='{.items\[0].metadata.name}')

POD\_IP=$(kubectl get pod "$POD" -o jsonpath='{.status.podIP}')

curl -X POST "http://$POD\_IP:8000/admin/crash"

kubectl get pod "$POD" -w

```



The kubelet restarts the failed container inside the same Pod. The Pod name remains unchanged, but the restart count increases.



The crash endpoint was enabled for testing and should be disabled afterward.



```bash

kubectl set env deployment/claimdeploy ENABLE\_CRASH\_ENDPOINT=false

kubectl rollout status deployment/claimdeploy

```



\## 9. Key Learnings



| Concept | Purpose |

|---|---|

| Deployment | Manages application replicas and updates. |

| ReplicaSet | Maintains the desired number of Pods. |

| Service | Provides stable network access. |

| Secret | Separates sensitive configuration from application code. |

| Rolling Update | Gradually deploys a new version. |

| Rollback | Restores a previous version. |

| Scaling | Increases or decreases replicas. |

| Self-Healing | Automatically recovers from failures. |

| Readiness Probe | Checks whether the application can receive traffic. |

| Liveness Probe | Checks whether the application is alive. |



\## 10. Storage Limitation



PostgreSQL uses emptyDir storage for this lab. Claim records survive application Pod replacement, but deleting the PostgreSQL Pod itself causes data loss. Production deployments should use persistent storage.



\## 11. Evidence



The screenshots folder contains the practical execution evidence collected during the assignment.


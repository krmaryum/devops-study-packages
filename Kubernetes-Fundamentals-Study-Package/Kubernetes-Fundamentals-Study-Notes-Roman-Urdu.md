# Kubernetes Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- Kubernetes ka purpose samajh saken ge;
- control plane aur worker node components identify kar saken ge;
- desired state aur reconciliation explain kar saken ge;
- Pods, Deployments, ReplicaSets, Services aur Namespaces use kar saken ge;
- ConfigMaps, Secrets, probes aur resource controls samajh saken ge;
- PV, PVC aur StorageClass ka relationship samajh saken ge;
- rollout, scaling aur basic troubleshooting kar saken ge;
- RBAC, ServiceAccounts aur workload security ki basics apply kar saken ge.

## 1. Kubernetes kya hai?

Kubernetes containerized workloads aur services ko manage karne ka open-source platform hai. Yeh distributed applications ke liye framework provide karta hai.

Important capabilities:

- automated scheduling;
- desired-state management;
- failed workloads ko replace karna;
- scaling;
- service discovery aur load balancing;
- rolling updates aur rollback;
- configuration aur secrets integration;
- persistent storage integration.

Kubernetes container image build nahi karta. Image build tool image banata hai, registry usay store karti hai, aur Kubernetes us image ke containers ko schedule aur manage karta hai.

## 2. Cluster architecture

Kubernetes cluster ke do major parts hote hain:

```text
Control Plane + Worker Nodes
```

### Control-plane components

| Component | Kaam |
|---|---|
| `kube-apiserver` | Kubernetes API expose aur requests handle karta hai |
| `etcd` | Cluster state ka consistent key-value store |
| `kube-scheduler` | Unscheduled Pod ke liye node select karta hai |
| `kube-controller-manager` | Controllers run karta aur desired state reconcile karta hai |
| `cloud-controller-manager` | Supported cloud integration handle karta hai |

### Worker-node components

| Component | Kaam |
|---|---|
| `kubelet` | Assigned Pods ko specified state mein run karwata hai |
| Container runtime | Containers run karta hai |
| `kube-proxy` | Bohat se clusters mein Service networking implement karta hai |

CNI plugin Pod networking aur CSI driver storage integration ke liye use ho sakte hain.

Flow:

```text
kubectl → API Server → etcd / controllers / scheduler
                            ↓
                      Worker Node
                kubelet → runtime → Pod
```

## 3. Desired state aur reconciliation

Kubernetes declarative model use karta hai:

1. Aap desired state manifest mein define karte hain.
2. API server object validate aur store karta hai.
3. Controllers actual state observe karte hain.
4. Desired aur actual state ke difference ko kam karne ke liye action hota hai.
5. Yeh control loop continuously chalta rehta hai.

Misal: Deployment mein `replicas: 3` hain. Ek Pod delete ho jaye to controller replacement create karta hai.

## 4. Kubernetes manifest aur YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

| Field | Matlab |
|---|---|
| `apiVersion` | API group aur version |
| `kind` | Resource type |
| `metadata` | Name, namespace, labels, annotations |
| `spec` | Desired state |
| `status` | Current state jo system report karta hai |

YAML indentation ke liye spaces use karein, tabs nahi.

## 5. `kubectl` aur context

`kubectl` kubeconfig ke zariye API server se communicate karta hai.

```bash
kubectl version
kubectl cluster-info
kubectl config get-contexts
kubectl config current-context
kubectl config use-context CONTEXT
kubectl get nodes
```

Kisi change ya deletion se pehle context confirm karein:

```bash
kubectl config current-context
kubectl config view --minify
kubectl get namespace
```

Context aam tor par cluster, user aur default namespace combination hota hai.

## 6. Essential `kubectl` commands

```bash
kubectl get pods
kubectl get pods -A
kubectl get all -n NAMESPACE
kubectl get pod POD -o wide
kubectl describe pod POD
kubectl logs POD
kubectl logs -f POD
kubectl logs POD -c CONTAINER
kubectl exec -it POD -- sh
kubectl apply -f manifest.yaml
kubectl delete -f manifest.yaml
kubectl explain deployment.spec
kubectl api-resources
```

Labels se filter:

```bash
kubectl get pods -l app=web
```

## 7. Pod kya hai?

Pod Kubernetes ka smallest deployable unit hai. Is mein ek ya zyada tightly coupled containers ho sakte hain jo share karte hain:

- Pod IP aur network namespace;
- port space;
- Pod volumes;
- scheduling location aur lifecycle.

Most common model ek main application container per Pod hai. Multi-container Pod tab use karein jab containers tightly coupled hon.

Long-running production Pod ko direct manage karne ke bajaye Deployment, StatefulSet ya doosra controller use karein.

## 8. Deployment aur ReplicaSet

Deployment ReplicaSets ko manage karta aur Pods ke declarative updates deta hai.

```bash
kubectl create deployment web --image=nginx:1.27
kubectl get deployment,replicaset,pod
kubectl scale deployment web --replicas=3
kubectl set image deployment/web nginx=nginx:1.27-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
```

```text
Deployment → ReplicaSet → Pods
```

Managed Pod ko manually edit karke permanent change na karein. Deployment ke Pod template ko update karein.

## 9. Labels, selectors aur annotations

```yaml
metadata:
  labels:
    app: web
    environment: training
```

Labels resources ko organize aur select karte hain. Service selector Pod labels se match karta hai.

```bash
kubectl get pods -l app=web
kubectl label pod POD environment=training
```

Annotations non-identifying metadata ke liye hain; woh normal selection ke liye use nahi hotin.

## 10. Services

Pod IP replace ho sakti hai. Service stable network identity aur matching Pods tak traffic routing provide karti hai.

| Type | Use |
|---|---|
| `ClusterIP` | Internal cluster access; default |
| `NodePort` | Node par port expose karta hai |
| `LoadBalancer` | Supported environment mein external load balancer request |
| `ExternalName` | External DNS name mapping |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl get service
kubectl get endpointslices
kubectl describe service web
kubectl port-forward service/web 8080:80
```

Service ke endpoints na hon to selector, Pod labels, readiness aur target port check karein.

## 11. Namespaces

Namespaces names aur bohat si policies ko scope dete hain. Yeh organization mein help karte hain lekin automatically complete isolation nahi dete.

```bash
kubectl create namespace training
kubectl get pods -n training
kubectl config set-context --current --namespace=training
```

Nodes, PersistentVolumes aur StorageClasses cluster-scoped resources hain.

## 12. ConfigMaps aur Secrets

### ConfigMap

Non-confidential configuration ko image se separate karta hai:

```bash
kubectl create configmap app-config \
  --from-literal=APP_MODE=training
```

### Secret

Confidential data ke liye object hai:

```bash
kubectl create secret generic app-secret \
  --from-literal=DB_PASSWORD='replace-me'
```

Base64 encoding encryption nahi hoti. Secrets ko RBAC, encryption at rest, approved external secret workflow aur safe logging se protect karein.

ConfigMap aur Secret environment variables ya mounted files ke zariye Pod consume kar sakta hai.

## 13. Health probes

| Probe | Kaam |
|---|---|
| Startup | Slow app ko start hone ka waqt deta hai |
| Readiness | Decide karta hai Pod Service traffic receive kare ya nahi |
| Liveness | Unhealthy container restart trigger kar sakta hai |

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```

Bad liveness probe restart loop create kar sakti hai. Readiness fail hone se container restart nahi hota; Pod traffic endpoints se remove hota hai.

## 14. Resource requests aur limits

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- Request scheduler ko required capacity batati hai.
- Limit maximum usage constrain karti hai.
- Memory limit exceed ho to OOM kill ho sakta hai.
- CPU limit aam tor par throttle karti hai.

Real metrics aur tests se suitable values choose karein.

## 15. Volumes aur persistent storage

| Object | Kaam |
|---|---|
| Volume | Pod containers ko storage deta hai |
| PV | Cluster storage resource |
| PVC | Workload ki storage request |
| StorageClass | Storage class aur dynamic provisioning behavior |
| CSI driver | External storage integration |

Relationship:

```text
Pod → PVC → PV → Storage System
             ↑
       StorageClass dynamic provisioning kar sakti hai
```

PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

```bash
kubectl get pv,pvc
kubectl describe pvc app-data
```

Reclaim policy, access mode, backup, snapshot, zone aur deletion behavior samajhna zaroori hai.

## 16. Workload controllers

| Workload | Typical use |
|---|---|
| Deployment | Stateless app aur rolling update |
| StatefulSet | Stable identity ya ordered behavior |
| DaemonSet | Har ya selected node par ek Pod |
| Job | Run-to-completion task |
| CronJob | Scheduled Jobs |

Controller workload behavior ke mutabiq choose karein.

## 17. Scheduling basics

Scheduler unscheduled Pod ke liye suitable node select karta hai. Woh resources, constraints, affinity, taints, tolerations aur topology consider karta hai.

- `nodeSelector`: simple node label selection;
- node affinity: expressive placement;
- Pod affinity/anti-affinity: Pods ko saath ya alag rakhna;
- taints aur tolerations: node placement control;
- topology spread: Pods distribute karna.

Pod `Pending` ho to Events mein resources, taints, selectors, affinity aur PVC check karein.

## 18. Rolling update aur rollback

```bash
kubectl set image deployment/web nginx=nginx:1.27-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout restart deployment/web
```

Production run se pehle:

1. Context aur namespace confirm karein.
2. Manifest aur image review karein.
3. Capacity, probes aur dependencies check karein.
4. Approved workflow se apply karein.
5. Rollout status aur Events watch karein.
6. Service endpoints, logs aur app health verify karein.
7. Rollback plan ready rakhein.

## 19. Security fundamentals

1. Least-privilege RBAC use karein.
2. Workload ko dedicated ServiceAccount dein jab zarurat ho.
3. API credentials unnecessary mount na karein.
4. Non-root container use karein.
5. Privilege escalation aur unnecessary capabilities block karein.
6. Privileged Pods aur host namespaces avoid karein.
7. Read-only root filesystem consider karein.
8. Pod Security Standards apply karein.
9. NetworkPolicy se traffic restrict karein jab plugin support kare.
10. Secrets aur encryption at rest protect karein.
11. Image scan aur approved supply-chain policy follow karein.
12. Requests, limits aur quotas use karein.

```yaml
securityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
containers:
  - name: app
    image: example/app:1.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

## 20. RBAC aur ServiceAccounts

- ServiceAccount Pod process ko identity deta hai.
- Role namespace-scoped permissions define karta hai.
- ClusterRole cluster-scoped ya reusable permissions define karta hai.
- RoleBinding namespace mein permission grant karta hai.
- ClusterRoleBinding cluster-wide grant karta hai.

```bash
kubectl auth can-i get pods
kubectl auth can-i create deployments -n training
kubectl auth can-i --list -n training
```

Wildcards aur `cluster-admin` unnecessary grant na karein.

## 21. Troubleshooting workflow

```bash
kubectl config current-context
kubectl get namespace
kubectl get deployment,pod,service -n NAMESPACE -o wide
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE
kubectl logs POD -c CONTAINER --previous -n NAMESPACE
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

| Status | Kya check karein |
|---|---|
| `Pending` | Events, resources, taints, selectors, PVC |
| `ImagePullBackOff` | Image name/tag, registry, credentials, network |
| `CrashLoopBackOff` | Logs, previous logs, exit code, command, probes |
| `CreateContainerConfigError` | Missing ConfigMap, Secret, key ya volume |
| Running but not Ready | Readiness path, port, dependency, timeout |
| Service no endpoints | Selector, labels, readiness, target port |
| `kubectl` connect nahi | Kubeconfig, context, API, credentials, network |
| PVC Pending | StorageClass, provisioner, access mode, capacity |

## 22. Mini hands-on lab

`web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: training
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: training
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Run:

```bash
kubectl create namespace training
kubectl apply -f web.yaml
kubectl get deployment,pod,service -n training
kubectl rollout status deployment/web -n training
kubectl get endpointslices -n training
kubectl port-forward service/web 8080:80 -n training
```

Doosre terminal mein:

```bash
curl http://127.0.0.1:8080
```

Cleanup se pehle context confirm karein:

```bash
kubectl delete namespace training
```

Namespace delete karne se us ke namespaced resources bhi delete hote hain.

## 23. Interview quick review

**Pod kya hai?**  
Smallest deployable unit jismein tightly coupled containers network aur volumes share karte hain.

**Deployment aur Pod mein farq?**  
Pod workload instance hai; Deployment ReplicaSets aur Pods ka rollout aur scaling manage karta hai.

**Service kya karti hai?**  
Selected ready Pods ke liye stable discovery aur traffic routing.

**Readiness aur liveness mein farq?**  
Readiness traffic eligibility control karti hai; liveness restart trigger kar sakti hai.

**PV aur PVC mein farq?**  
PV storage resource hai; PVC workload ki storage request hai.

**Scheduler kya karta hai?**  
Unscheduled Pod ke liye suitable node select karta hai.

**Kubelet kya karta hai?**  
Node par assigned Pod containers ko specified state mein run karwata hai.

**Reconciliation kya hai?**  
Actual state ko declared desired state ke saath match karne ka continuous process.

## 24. Command cheat sheet

```bash
kubectl version
kubectl cluster-info
kubectl config current-context
kubectl get nodes
kubectl get pods -A
kubectl get all -n NAMESPACE
kubectl apply -f FILE
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE
kubectl logs POD --previous -n NAMESPACE
kubectl exec -it POD -- sh
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
kubectl scale deployment NAME --replicas=3
kubectl rollout status deployment/NAME
kubectl rollout undo deployment/NAME
kubectl get pv,pvc
kubectl auth can-i VERB RESOURCE
kubectl explain RESOURCE.spec
```

## Summary

```text
API Server requests accept karta hai
etcd state store karta hai
Controllers desired state reconcile karte hain
Scheduler node select karta hai
Kubelet Pod run karwata hai
Service Pods ko connect karti hai
PVC persistent storage request karti hai
```


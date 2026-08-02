# Kubernetes Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain why Kubernetes is used;
- identify control-plane and worker-node components;
- understand declarative desired state and reconciliation;
- work with Pods, Deployments, ReplicaSets, Services, and Namespaces;
- use labels, selectors, ConfigMaps, Secrets, and health probes;
- explain resource requests and limits;
- understand Volumes, PersistentVolumes, PersistentVolumeClaims, and StorageClasses;
- perform rollouts, scaling, inspection, logging, and basic troubleshooting;
- apply introductory RBAC, ServiceAccount, and Pod security practices;
- deploy and verify a small web application.

## 1. What is Kubernetes?

Kubernetes is an open-source platform for managing containerized workloads and services. It provides a framework for running distributed systems with capabilities such as:

- automated scheduling;
- desired-state management;
- self-healing and replacement of failed workloads;
- scaling;
- service discovery and load balancing;
- declarative configuration;
- rolling application updates and rollback;
- configuration and secret integration;
- persistent storage integration.

Kubernetes does not build application images. A container build tool creates images, a registry stores them, and Kubernetes schedules containers created from those images.

## 2. Cluster architecture

A Kubernetes cluster consists of a **control plane** and one or more **worker nodes**.

### Control-plane components

| Component | Purpose |
|---|---|
| `kube-apiserver` | Exposes the Kubernetes API and handles cluster requests |
| `etcd` | Consistent key-value store for cluster state |
| `kube-scheduler` | Selects suitable nodes for unscheduled Pods |
| `kube-controller-manager` | Runs controllers that reconcile actual and desired state |
| `cloud-controller-manager` | Integrates supported cloud-provider control logic when used |

### Worker-node components

| Component | Purpose |
|---|---|
| `kubelet` | Node agent that ensures assigned Pods and containers are running as specified |
| Container runtime | Runs containers, commonly through the Container Runtime Interface |
| `kube-proxy` | Implements part of the Service networking behavior on nodes in many clusters |

Clusters also normally use a **CNI network plugin** for Pod networking and a **CSI driver** for storage integration. Exact architecture varies by platform and distribution.

### Request flow

```text
kubectl → kube-apiserver → etcd / controllers / scheduler
                              ↓
                        worker node
                   kubelet → runtime → Pod
```

## 3. Desired state and reconciliation

Kubernetes commonly works declaratively:

1. You submit a resource definition describing the desired state.
2. The API server validates and stores it.
3. Controllers observe the desired state and current state.
4. Controllers take action to reduce the difference.
5. The process continues as conditions change.

Example: A Deployment specifies three replicas. If one Pod disappears, the control loop creates a replacement so the actual state returns to three replicas.

## 4. Kubernetes objects and YAML

Most manifests contain these fields:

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
          ports:
            - containerPort: 80
```

| Field | Meaning |
|---|---|
| `apiVersion` | API group and version |
| `kind` | Resource type |
| `metadata` | Name, namespace, labels, annotations, and other identity data |
| `spec` | Desired state |
| `status` | Current state reported by Kubernetes; normally managed by the system |

Use spaces, not tabs, for YAML indentation.

## 5. `kubectl` and cluster context

`kubectl` communicates with the Kubernetes API using kubeconfig information.

```bash
kubectl version
kubectl cluster-info
kubectl config get-contexts
kubectl config current-context
kubectl config use-context CONTEXT
kubectl get nodes
```

Before any change—especially deletion—confirm:

```bash
kubectl config current-context
kubectl config view --minify
kubectl get namespace
```

A context usually identifies a cluster, user, and default namespace combination.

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

Useful output options:

```bash
kubectl get pods -o wide
kubectl get deployment web -o yaml
kubectl get pods -o json
kubectl get pods -l app=web
```

## 7. Pods

A Pod is the smallest deployable unit Kubernetes creates and manages. A Pod contains one or more tightly coupled containers that share:

- a network namespace and Pod IP;
- port space;
- volumes defined for the Pod;
- a common lifecycle and scheduling location.

Most Pods contain one main application container. Multiple containers in the same Pod should be used when the containers are tightly coupled and need shared resources or lifecycle.

Avoid managing long-running production Pods directly. Use controllers such as Deployments, StatefulSets, or DaemonSets.

## 8. Deployments and ReplicaSets

A Deployment manages ReplicaSets and provides declarative updates for Pods, typically for stateless workloads.

```bash
kubectl create deployment web --image=nginx:1.27
kubectl get deployment,replicaset,pod
kubectl scale deployment web --replicas=3
kubectl set image deployment/web nginx=nginx:1.27-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
```

Relationship:

```text
Deployment → ReplicaSet → Pods
```

Do not manually edit or delete a managed Pod to make a persistent application change; update the controller's Pod template.

## 9. Labels, selectors, and annotations

Labels are key-value metadata used to organize and select resources:

```yaml
metadata:
  labels:
    app: web
    environment: training
```

```bash
kubectl get pods -l app=web
kubectl label pod POD environment=training
```

Selectors connect objects. A Service may select Pods using labels; a Deployment selector must match its Pod-template labels.

Annotations store non-identifying metadata such as tool information, descriptions, or change references. They are not normally used for selection.

## 10. Services

Pod IP addresses are replaceable. A Service provides a stable network identity and routes traffic to matching backend Pods.

Common Service types:

| Type | Purpose |
|---|---|
| `ClusterIP` | Internal cluster access; default type |
| `NodePort` | Exposes a port on each eligible node |
| `LoadBalancer` | Requests an external load balancer when supported |
| `ExternalName` | Maps a Service name to an external DNS name |

Example:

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
  type: ClusterIP
```

```bash
kubectl get service
kubectl get endpointslices
kubectl describe service web
kubectl port-forward service/web 8080:80
```

If a Service has no backends, verify its selector and the Pod labels, readiness, ports, and EndpointSlices.

## 11. Namespaces

Namespaces provide a scope for names and many policies. They help organize teams, applications, and environments, but do not automatically provide complete isolation.

```bash
kubectl create namespace training
kubectl get pods -n training
kubectl config set-context --current --namespace=training
```

Not every resource is namespaced. Nodes, PersistentVolumes, and StorageClasses are cluster-scoped.

## 12. ConfigMaps and Secrets

### ConfigMap

ConfigMaps separate non-confidential configuration from container images.

```bash
kubectl create configmap app-config \
  --from-literal=APP_MODE=training
kubectl get configmap app-config -o yaml
```

### Secret

Secrets are intended for confidential data, but base64 encoding is not encryption. Protect Secrets with RBAC, encryption at rest, restricted access, safe external secret workflows, and log discipline.

```bash
kubectl create secret generic app-secret \
  --from-literal=DB_PASSWORD='replace-me'
```

Pods can consume ConfigMaps and Secrets through environment variables or mounted files. Environment values usually do not update in an already-running process; mounted configuration has different update behavior and application reload may still be required.

## 13. Health probes

| Probe | Purpose |
|---|---|
| Startup probe | Allows slow-starting applications time to initialize |
| Readiness probe | Determines whether the Pod should receive Service traffic |
| Liveness probe | Detects when a container should be restarted |

Example:

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```

A poor liveness probe can create a restart loop. Readiness failure removes an endpoint from normal Service traffic but does not restart the container.

## 14. Resource requests and limits

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- **Requests** influence scheduling and reserve capacity expectations.
- **Limits** constrain resource usage where supported.
- A memory limit breach may result in an OOM kill.
- CPU limits throttle rather than normally terminating the container.

Use metrics and workload testing to select realistic values. Missing or incorrect requests can lead to poor scheduling and unstable nodes.

## 15. Volumes and persistent storage

Pod filesystem data is normally ephemeral unless stored through a volume designed for the required lifetime.

### Core objects

| Object | Purpose |
|---|---|
| Volume | Makes storage available to containers in a Pod |
| PersistentVolume (PV) | Cluster storage resource |
| PersistentVolumeClaim (PVC) | Workload request for storage |
| StorageClass | Describes storage classes and dynamic provisioning behavior |
| CSI driver | Integrates external storage systems |

Relationship:

```text
Pod → PVC → PV → Storage system
             ↑
        StorageClass may provision dynamically
```

PVC example:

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

Check binding:

```bash
kubectl get pv,pvc
kubectl describe pvc app-data
```

Understand reclaim policies, access modes, backups, snapshots, zone constraints, and deletion behavior before using persistent storage.

## 16. Other workload controllers

| Workload | Typical use |
|---|---|
| Deployment | Stateless application with rolling updates |
| StatefulSet | Workloads requiring stable identity or ordered behavior |
| DaemonSet | One Pod on all or selected nodes, such as agents |
| Job | Run-to-completion task |
| CronJob | Scheduled Jobs |

The choice depends on workload behavior, not merely the image being used.

## 17. Scheduling basics

The scheduler selects a node for an unscheduled Pod. Decisions consider available resources, constraints, affinity, taints and tolerations, topology, and policies.

Common tools:

- `nodeSelector` for simple label-based node selection;
- node affinity for expressive placement rules;
- Pod affinity/anti-affinity for co-location or separation;
- taints on nodes and tolerations on Pods;
- topology spread constraints for distribution.

If a Pod is `Pending`, inspect Events for insufficient resources, selector conflicts, untolerated taints, unavailable storage, or scheduling constraints.

## 18. Rolling updates and rollback

```bash
kubectl set image deployment/web nginx=nginx:1.27-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout restart deployment/web
```

Before production rollout:

1. Review the manifest and image reference.
2. Validate the target context and namespace.
3. Check capacity, disruption budgets, probes, and dependencies.
4. Apply through an approved delivery workflow.
5. Watch rollout status and Events.
6. Verify Service endpoints, logs, metrics, and application health.
7. Be prepared to pause or roll back.

## 19. Security fundamentals

1. Use least-privilege RBAC.
2. Give workloads dedicated ServiceAccounts when needed.
3. Avoid mounting API credentials unless required.
4. Run containers as non-root where possible.
5. Prevent privilege escalation and drop unnecessary capabilities.
6. Avoid privileged containers and host namespaces.
7. Use read-only root filesystems when feasible.
8. Apply Pod Security Standards appropriate to the environment.
9. Restrict traffic with NetworkPolicies when supported by the network plugin.
10. Protect Secrets and enable encryption at rest where required.
11. Scan and sign images according to organizational policy.
12. Set requests, limits, quotas, and appropriate admission controls.

Example security context:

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

Security settings must be tested against application requirements.

## 20. RBAC and ServiceAccounts

- A **ServiceAccount** gives an identity to processes running in Pods.
- A **Role** defines namespace-scoped permissions.
- A **ClusterRole** defines reusable cluster-scoped or namespace-applicable permissions.
- A **RoleBinding** grants a Role or ClusterRole within a namespace.
- A **ClusterRoleBinding** grants permissions cluster-wide.

Review authorization safely:

```bash
kubectl auth can-i get pods
kubectl auth can-i create deployments -n training
kubectl auth can-i --list -n training
```

Avoid broad wildcards and `cluster-admin` grants unless explicitly required and approved.

## 21. Troubleshooting workflow

Start with scope and state:

```bash
kubectl config current-context
kubectl get namespace
kubectl get deployment,pod,service -n NAMESPACE -o wide
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE
kubectl logs POD -c CONTAINER --previous -n NAMESPACE
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

| Symptom | Common checks |
|---|---|
| `Pending` | Events, resources, taints, selectors, affinity, PVC binding |
| `ImagePullBackOff` | Image name/tag, registry, credentials, network, rate limits |
| `CrashLoopBackOff` | Current and previous logs, exit code, command, config, probes, dependencies |
| `CreateContainerConfigError` | Missing ConfigMap/Secret/key, invalid volume or environment reference |
| Running but not Ready | Readiness probe, application port, dependency, path, timeout |
| Service has no endpoints | Selector, Pod labels, readiness, target port, EndpointSlices |
| Cannot connect with `kubectl` | Kubeconfig, context, API endpoint, credentials, network, certificates |
| PVC Pending | StorageClass, provisioner, capacity, access mode, topology |

Useful diagnostics:

```bash
kubectl get pod POD -o yaml
kubectl get endpointslices -l kubernetes.io/service-name=SERVICE
kubectl exec -it POD -- sh
kubectl debug pod/POD -it --image=busybox
kubectl top pod
kubectl top node
```

Availability of metrics and ephemeral debug containers depends on cluster configuration and permissions.

## 22. Mini hands-on lab

### `web.yaml`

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
            initialDelaySeconds: 3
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

### Run and verify

```bash
kubectl create namespace training
kubectl apply -f web.yaml
kubectl get deployment,pod,service -n training
kubectl rollout status deployment/web -n training
kubectl get endpointslices -n training
kubectl port-forward service/web 8080:80 -n training
```

In another terminal:

```bash
curl http://127.0.0.1:8080
```

Scale and inspect:

```bash
kubectl scale deployment web --replicas=3 -n training
kubectl get pods -l app=web -n training -o wide
kubectl describe deployment web -n training
```

Cleanup after verifying the correct context:

```bash
kubectl delete namespace training
```

Deleting a namespace deletes namespaced resources inside it. Confirm the target carefully.

## 23. Interview quick review

**What is a Pod?**  
The smallest deployable Kubernetes unit: one or more tightly coupled containers sharing network and storage context.

**Deployment versus Pod?**  
A Pod is a workload instance. A Deployment manages ReplicaSets and provides declarative scaling and rollout of Pods.

**What does a Service do?**  
It provides stable discovery and traffic routing to selected backend Pods.

**ConfigMap versus Secret?**  
ConfigMaps store non-confidential configuration; Secrets are intended for confidential data but still require strong protection.

**Request versus limit?**  
A request influences scheduling; a limit constrains resource use.

**Readiness versus liveness?**  
Readiness controls traffic eligibility; liveness can trigger a container restart.

**PV versus PVC?**  
A PV is a storage resource; a PVC is a workload's request for storage.

**What does the scheduler do?**  
It selects a suitable node for an unscheduled Pod; it does not run the container itself.

**What does the kubelet do?**  
It is the node agent responsible for ensuring assigned Pod containers run as specified.

**What is reconciliation?**  
Controllers repeatedly work to make actual cluster state match declared desired state.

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
kubectl rollout history deployment/NAME
kubectl rollout undo deployment/NAME
kubectl get pv,pvc
kubectl auth can-i VERB RESOURCE
kubectl explain RESOURCE.spec
```

## Official references

- [Kubernetes overview](https://kubernetes.io/docs/concepts/overview/)
- [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)


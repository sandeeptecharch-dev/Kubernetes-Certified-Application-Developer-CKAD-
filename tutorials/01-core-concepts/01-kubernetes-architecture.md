# Kubernetes architecture

[Back to the roadmap](../../README.md#phase-1-core-concepts)

**By the end you can:** name the parts of a cluster, say what each one does and where it runs, and look at them with `kubectl`.

Checked against the Kubernetes documentation on 30 December 2026. The command output comes from a three-node [kind](https://kind.sigs.k8s.io/) practice cluster running Kubernetes v1.37.

## The short version

- A **node** is a machine that runs your containers. A **cluster** is a group of nodes managed together.
- The **control plane** makes the decisions. The **worker nodes** run the applications.
- Everything goes through the **API server**, and the cluster's state is saved in **etcd**.
- You describe what you want. Kubernetes keeps comparing that with what is actually running, and fixes the difference.

## 1. Nodes and clusters

A node can be a physical server, a virtual machine, or even a container acting as a machine, which is how kind works.

One node is a single point of failure: if it goes down, so does everything on it. A cluster with several nodes gives you two things:

- **Availability:** copies of your application on other nodes keep serving users.
- **Capacity:** the work is shared between machines.

```mermaid
flowchart LR
    U([Users]) --> A1
    U --> A3
    subgraph C[Cluster]
        subgraph N1[Node 1]
            A1[App copy 1]
        end
        subgraph N2[Node 2: failed]
            A2[App copy 2]
        end
        subgraph N3[Node 3]
            A3[App copy 3]
        end
    end
    style N2 fill:#f8d7da,stroke:#b02a37,color:#58151c
    style A2 fill:#f8d7da,stroke:#b02a37,color:#58151c
```

> **Watch out:** several nodes do not protect an application that has only one copy. If its node fails, there is an outage until a replacement starts. That is why you will use Deployments with more than one replica.

## 2. Control plane and worker nodes

Someone has to remember which nodes belong to the cluster, watch their health, and replace work lost when a node fails. That is the job of the control plane.

```mermaid
flowchart TB
    K[kubectl] --> API
    subgraph CP[Control plane node]
        S[kube-scheduler] <--> API[kube-apiserver]
        CM[kube-controller-manager] <--> API
        E[(etcd)] <--> API
    end
    API <--> KL1
    API <--> KL2
    subgraph W1[Worker node 1]
        KL1[kubelet] --> R1[Container runtime]
        R1 --> P1[Pods]
    end
    subgraph W2[Worker node 2]
        KL2[kubelet] --> R2[Container runtime]
        R2 --> P2[Pods]
    end
```

All the arrows between components meet at the API server. The scheduler and the controllers do not talk to etcd or to the worker nodes directly.

### Control plane components

| Component | What it does | Think of it as |
| --- | --- | --- |
| `kube-apiserver` | Front end of the cluster. Checks and handles every request from users, tools and other components | Reception desk |
| `etcd` | Key-value store that holds all cluster data | The records room |
| `kube-scheduler` | Finds Pods that have no node yet and picks a suitable node for each | The planner |
| `kube-controller-manager` | Runs the controllers, which notice differences between the desired and actual state and act on them | The supervisors |

### Node components

| Component | What it does | Think of it as |
| --- | --- | --- |
| `kubelet` | Agent on each node. Makes sure the containers in its assigned Pods are running and healthy, and reports back to the API server | The site manager |
| Container runtime | Pulls images and runs containers, for example containerd or CRI-O | The machinery |
| `kube-proxy` | Maintains the network rules that make Services work. Some network plugins replace it | The switchboard |

Three details that are easy to miss:

- **The kubelet and the container runtime can run on control plane nodes too.** Tools such as kubeadm and kind run the control plane components themselves as Pods, so those nodes need both.
- **etcd does not run on every node.** It runs on the control plane nodes or on separate machines. Production clusters usually have three or more etcd members, so that losing one does not lose the data.
- **With several control plane nodes, only one scheduler and one controller manager are active at a time.** They elect a leader using Lease objects. The API servers can all serve requests together.

## 3. What happens when you create a Pod

A **Pod** is the smallest thing Kubernetes runs. It wraps one or more containers, and it has its own tutorial later in the roadmap.

```mermaid
sequenceDiagram
    actor You
    participant API as kube-apiserver
    participant E as etcd
    participant S as kube-scheduler
    participant K as kubelet
    participant R as Container runtime
    You->>API: kubectl run web --image=nginx
    API->>E: Save the Pod (no node yet)
    API-->>You: pod/web created
    S->>API: I see a Pod without a node. Use worker 1
    API->>E: Save the node choice
    K->>API: I see a Pod assigned to me
    K->>R: Pull the image and start the container
    K->>API: The Pod is Running
    API->>E: Save the status
```

`pod/web created` only means that the request was saved. The container may still fail to start, so always check with `kubectl get pods`.

### And when a node fails?

1. The kubelet stops sending heartbeats.
2. The node controller marks the node's `Ready` condition as `Unknown`, and `kubectl get nodes` shows `NotReady`.
3. By default, the Pods on it are evicted after about five more minutes.
4. If a Deployment or another controller owns those Pods, it creates replacements and the scheduler places them on healthy nodes.

A Pod created directly with `kubectl run` has no controller, so **nothing recreates it**.

## 4. Course terms and today's terms

The lesson uses some older names. You will still meet them in articles and older clusters.

| In the course | Today |
| --- | --- |
| Master, master node | **Control plane**, control plane node |
| Minion, slave | **Worker node**, or just node |
| Docker as the container runtime | Usually **containerd** or **CRI-O**. Kubernetes v1.24 removed dockershim, its built-in Docker Engine support. Docker Engine now needs the separate `cri-dockerd` adapter |
| Rocket (`rkt`) | Discontinued. The CNCF archived it in 2019 |
| `kubectl run hello-minikube` | `kubectl run` needs `--image`, and creates a **Pod**, not a Deployment |
| The scheduler places containers | It places **Pods** |

Images built with Docker still work, because containerd and CRI-O run the same standard image format. The next topic, Docker vs containerd, covers this properly.

## 5. Try it yourself

`kubectl` is the command line tool for talking to the API server. You need a running cluster for this part.

**Check which cluster you are connected to.** Do this first every time, especially if your computer can also reach a work cluster.

```bash
kubectl config current-context
```

**See the cluster's address.**

```bash
kubectl cluster-info
```

```text
Kubernetes control plane is running at https://127.0.0.1:46555
CoreDNS is running at https://127.0.0.1:46555/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

**List the nodes.**

```bash
kubectl get nodes
```

```text
NAME                               STATUS   ROLES           AGE   VERSION
multinodes-cluster-control-plane   Ready    control-plane   60d   v1.37.0
multinodes-cluster-worker          Ready    <none>          60d   v1.37.0
multinodes-cluster-worker2         Ready    <none>          60d   v1.37.0
```

`<none>` is normal for workers. The role is only a label, and kind does not set one on them.

**Find the container runtime.** Add `-o wide` and read the last column. On this cluster it shows `containerd://2.3.4`.

```bash
kubectl get nodes -o wide
```

**Find the components.**

```bash
kubectl get pods -n kube-system -o wide
```

Shortened output:

```text
NAME                                                       READY   STATUS    NODE
etcd-multinodes-cluster-control-plane                      1/1     Running   multinodes-cluster-control-plane
kube-apiserver-multinodes-cluster-control-plane            1/1     Running   multinodes-cluster-control-plane
kube-controller-manager-multinodes-cluster-control-plane   1/1     Running   multinodes-cluster-control-plane
kube-scheduler-multinodes-cluster-control-plane            1/1     Running   multinodes-cluster-control-plane
kube-proxy-4cb2n                                           1/1     Running   multinodes-cluster-worker2
kube-proxy-lftcw                                           1/1     Running   multinodes-cluster-control-plane
kube-proxy-whdvq                                           1/1     Running   multinodes-cluster-worker
```

The four control plane components are on one node, and `kube-proxy` is on all three. The kubelet is missing from the list because it runs as a service on the machine, not as a Pod. On a managed service such as EKS, GKE or AKS, you will not see the control plane Pods, because the provider runs them for you.

**Run a Pod and see where the scheduler put it.**

```bash
kubectl run web --image=nginx
kubectl get pod web -o wide
kubectl describe pod web
```

Look at the `Events` at the end of `describe`. You should see the story from section 3: scheduled, image pulled, container created and started.

**Clean up.**

```bash
kubectl delete pod web
```

## 6. Why this helps in the CKAD exam

The exam is about applications, not about building clusters. Knowing the architecture still tells you where to look when something is wrong:

| What you see | Likely area | First command |
| --- | --- | --- |
| `kubectl` says the connection was refused | API server, or the wrong context | `kubectl config current-context` |
| Pod stays `Pending` | The scheduler cannot find a suitable node | `kubectl describe pod <name>` |
| Pod shows `ImagePullBackOff` | The runtime cannot pull the image | `kubectl describe pod <name>` |
| Pod shows `CrashLoopBackOff` | The application keeps exiting | `kubectl logs <name> --previous` |
| Node is `NotReady` | The kubelet, the runtime or the network on that node | `kubectl describe node <name>` |

## 7. Check yourself

Answer from memory before you open each one.

<details>
<summary>1. Which component is the only one that reads and writes etcd directly?</summary>

The `kube-apiserver`. Everything else goes through it.
</details>

<details>
<summary>2. What is the difference between the scheduler and the kubelet?</summary>

The scheduler decides which node a Pod goes to. The kubelet on that node gets the containers running.
</details>

<details>
<summary>3. You create a single Pod with <code>kubectl run</code> and its node dies. Does it come back on another node?</summary>

No. No controller owns it, so nothing creates a replacement. Use a Deployment for that.
</details>

<details>
<summary>4. The scheduler stops working. What happens to Pods that are already running?</summary>

They keep running, because the kubelets look after them. New Pods stay `Pending` until the scheduler is back.
</details>

<details>
<summary>5. Why does <code>kubectl run hello-minikube</code> fail on a current version?</summary>

`--image` is required. `kubectl run hello-minikube --image=nginx` works, and creates a Pod.
</details>

## Read more

- [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/)
- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [`kubectl run` reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_run/)
- [CNCF archives the rkt project](https://www.cncf.io/blog/2019/08/16/cncf-archives-the-rkt-project/)

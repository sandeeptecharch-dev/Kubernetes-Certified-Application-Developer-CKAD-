# Kubernetes architecture

[Back to the roadmap](../../README.md#phase-1-core-concepts) | [PDF version](01-kubernetes-architecture.pdf)

**By the end you can:** name the parts of a cluster, say what each one does and where it runs, and look at them with `kubectl`.

Checked against the Kubernetes documentation on 30 December 2026. The command output comes from a three-node [kind](https://kind.sigs.k8s.io/) practice cluster running Kubernetes v1.37. The dark-background slides are from the Udemy course.

## The short version

- A **node** is a machine that runs your containers. A **cluster** is a group of nodes managed together.
- The **control plane** makes the decisions. The **worker nodes** run the applications.
- Everything goes through the **API server**, and the cluster's state is saved in **etcd**.
- You describe what you want. Kubernetes keeps comparing that with what is actually running, and fixes the difference.

## 1. Nodes and clusters

### Node

![A node with two applications running on it](images/01-node.png)

The large box is a **node**: a machine that runs your applications. It can be a physical server, a virtual machine, or even a container acting as a machine, which is how kind works.

The two icons inside it are applications running in containers. The small wheel in the corner is the Kubernetes logo, showing that Kubernetes is installed on the machine.

### When the only node fails

![The same node shown in red because it has failed](images/01-node-failed.png)

Red means the node has failed. Both applications were on it, so both are down. One node is a **single point of failure**.

### Cluster

![A cluster of three nodes with the middle one failed](images/01-cluster.png)

The outer box is a **cluster**: a group of nodes managed together. The middle node has failed, but copies of the application on the other two are still running. Several nodes give you two things:

- **Availability:** the other copies keep serving users.
- **Capacity:** the work is shared between machines.

> **Watch out:** several nodes do not protect an application that has only one copy. If its node fails, there is an outage until a replacement starts. That is why you will use Deployments with more than one replica.

## 2. Control plane and worker nodes

### Who manages the cluster?

![A master with arrows to three worker nodes](images/01-control-plane-and-workers.png)

Someone has to remember which nodes belong to the cluster, watch their health, and replace work lost when a node fails. That is the job of the **master**, now called the **control plane**.

The dashed arrows show it managing the three worker nodes. It has no application icon because, in most clusters, ordinary applications are kept off control plane nodes.

### The six components

![Six components around a circle labelled Kube](images/01-components.png)

Installing Kubernetes means installing these six parts. The slide shows them as equals, but they belong to two groups:

- **Control plane:** API server, etcd, scheduler and controller.
- **Every node:** kubelet and container runtime.

### Where each component runs

![Components on the master and on the worker node](images/01-master-vs-worker.png)

The arrow between `kube-apiserver` and `kubelet` is the link between the two sides. The kubelet reports the health of its node and learns which Pods it should run.

The Docker whale, `rkt` and CRI-O on the right are examples of container runtimes. Section 5 explains what has changed there.

The next diagram adds what the slide leaves out: how the parts talk to each other.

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
| `kube-controller-manager` | Runs the controllers, which notice differences between the desired and actual state and act on them. See [section 3](#3-controllers-in-detail) | The supervisors |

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

## 3. Controllers in detail

The course calls controllers the brain behind orchestration. They are the reason Kubernetes repairs itself.

### What a controller does

A **controller** is a loop that never stops. It looks after one kind of object and repeats three steps:

```mermaid
flowchart LR
    O["Observe<br/>What is running now?"] --> D["Compare<br/>Is it what was asked for?"]
    D -->|Yes| O
    D -->|No| A["Act<br/>Ask the API server for a change"]
    A --> O
```

A room thermostat works the same way. You set 22 degrees, which is the **desired state**. It measures the room, which is the **current state**, and turns the heating on or off to close the gap.

In Kubernetes, the desired state is usually in an object's `spec`, and the current state is reported in its `status`.

### Controller and controller manager

These two names are easy to mix up:

- A **controller** is one loop with one job, such as looking after nodes.
- The **`kube-controller-manager`** is the single program that runs the built-in controllers together. This is the "controller" box on the slides.

Clusters in a cloud often also have a `cloud-controller-manager`, which handles work such as creating the provider's load balancers. A practice cluster on your own computer does not need one.

### The controllers worth knowing

| Controller | What it watches | What it does |
| --- | --- | --- |
| Node | Nodes and their heartbeats | Marks a silent node as unhealthy, which leads to its Pods being evicted |
| Deployment | Deployments | Creates and scales ReplicaSets, and performs rolling updates |
| ReplicaSet | ReplicaSets and their Pods | Keeps the requested number of Pods in existence |
| DaemonSet | DaemonSets and nodes | Keeps one Pod on each matching node, for example `kube-proxy` |
| StatefulSet | StatefulSets and their Pods | Keeps Pods with stable names and storage |
| Job | Jobs and their Pods | Runs Pods until a task is complete |
| CronJob | CronJobs | Creates Jobs on a schedule |
| EndpointSlice | Services and Pods | Keeps the list of Pod addresses behind each Service up to date |
| ServiceAccount | Namespaces | Makes sure each namespace has a `default` ServiceAccount |

You do not need to memorise this. Most of these objects have their own topic later in the roadmap.

### Example: a Pod disappears

You asked for three copies of an application, and one Pod is deleted:

```mermaid
sequenceDiagram
    participant RS as ReplicaSet controller
    participant API as kube-apiserver
    participant S as kube-scheduler
    participant K as kubelet
    API->>RS: A Pod was deleted
    Note over RS: Wanted 3, found 2
    RS->>API: Create 1 Pod
    API->>S: A new Pod has no node
    S->>API: Use worker 2
    API->>K: A Pod is assigned to you
    K->>API: The Pod is Running
    Note over RS: Wanted 3, found 3
```

The controller did not start a container, and it did not choose the node. It only asked the API server for a new Pod. The scheduler and the kubelet did the rest.

### Controllers work in chains

When you create a Deployment, two controllers share the work:

```mermaid
flowchart LR
    Y[You] -->|create| D[Deployment]
    D -->|Deployment controller creates| R[ReplicaSet]
    R -->|ReplicaSet controller creates| P[Pods]
```

This is why deleting a Pod or a ReplicaSet that belongs to a Deployment does not remove the application. The controller above it creates it again. Delete the Deployment instead.

### Example: a node fails

1. The kubelet stops sending heartbeats.
2. The node controller marks the node's `Ready` condition as `Unknown`, and `kubectl get nodes` shows `NotReady`.
3. By default, the Pods on it are evicted after about five more minutes.
4. If a Deployment or another controller owns those Pods, it creates replacements and the scheduler places them on healthy nodes.

A Pod created directly with `kubectl run` has no controller, so **nothing recreates it on another node**.

### If the controller manager stops

Applications that are already running keep running, but the cluster stops repairing itself. A deleted Pod is not replaced, scaling a Deployment has no effect, and a failed node is not dealt with.

## 4. What happens when you create a Pod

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

## 5. Course terms and today's terms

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

## 6. Try it yourself

![The three kubectl commands from the lesson](images/01-kubectl.png)

`kubectl` is the command line tool for talking to the API server. The slide shows three commands: run an application, show the cluster's address, and list its nodes. The first one now also needs `--image`.

You need a running cluster for this part.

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

Look at the `Events` at the end of `describe`. You should see the story from section 4: scheduled, image pulled, container created and started.

**Clean up.** Nothing brings this Pod back, because no controller owns it.

```bash
kubectl delete pod web
```

**Now watch a controller at work.** Create a Deployment with three copies:

```bash
kubectl create deployment web --image=nginx --replicas=3
kubectl get deployment,replicaset,pods -l app=web
```

You should see the chain from section 3: one Deployment, one ReplicaSet and three Pods. Copy the name of one Pod and check who owns it. Look for the `Controlled By` line:

```bash
kubectl describe pod <pod-name>
```

Delete that Pod, then list the Pods again:

```bash
kubectl delete pod <pod-name>
kubectl get pods -l app=web
```

There are three again, and one has a new name and a low `AGE`. The ReplicaSet controller replaced it.

**Clean up.** Delete the Deployment, not the Pods.

```bash
kubectl delete deployment web
```

## 7. Why this helps in the CKAD exam

The exam is about applications, not about building clusters. Knowing the architecture still tells you where to look when something is wrong:

| What you see | Likely area | First command |
| --- | --- | --- |
| `kubectl` says the connection was refused | API server, or the wrong context | `kubectl config current-context` |
| Pod stays `Pending` | The scheduler cannot find a suitable node | `kubectl describe pod <name>` |
| Pod shows `ImagePullBackOff` | The runtime cannot pull the image | `kubectl describe pod <name>` |
| Pod shows `CrashLoopBackOff` | The application keeps exiting | `kubectl logs <name> --previous` |
| Node is `NotReady` | The kubelet, the runtime or the network on that node | `kubectl describe node <name>` |

## 8. Check yourself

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

<details>
<summary>6. What is the difference between a controller and the controller manager?</summary>

A controller is one loop that looks after one kind of object. The `kube-controller-manager` is the program that runs the built-in controllers together.
</details>

<details>
<summary>7. You delete a Pod that belongs to a Deployment. Which controller replaces it, and which component starts the container?</summary>

The ReplicaSet controller asks for a new Pod. After the scheduler picks a node, the kubelet there gets the container running through the container runtime.
</details>

## Read more

- [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/)
- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [`kubectl run` reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_run/)
- [CNCF archives the rkt project](https://www.cncf.io/blog/2019/08/16/cncf-archives-the-rkt-project/)

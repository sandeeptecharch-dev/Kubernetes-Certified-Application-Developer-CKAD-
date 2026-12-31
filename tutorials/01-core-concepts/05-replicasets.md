# ReplicationController and ReplicaSet

[Back to the roadmap](../../README.md#phase-1-core-concepts) | [PDF version](05-replicasets.pdf)

**By the end you can:** explain how Kubernetes keeps a fixed number of Pods running, write both YAML files from memory, scale in three ways, and say why you normally use a Deployment instead.

Checked against the Kubernetes documentation on 31 December 2026. The command output comes from a real Kubernetes v1.37 control plane with simulated nodes, so the objects, counts and errors are real but no nginx process ran. On your kind cluster the random name endings and ages will differ, and Pods take longer to start and stop. The slide is from the Udemy course.

## The short version

- A **ReplicaSet** keeps a chosen number of identical Pods running. If one disappears, it creates another.
- **ReplicationController** is the older object for the same job. Know it, but do not use it for new work.
- A ReplicaSet finds its Pods by **label**, using a required `selector`. That is the main difference in the YAML.
- Changing the image in a ReplicaSet does **not** update the Pods that are already running. **Deployments** solve that, by managing ReplicaSets for you.
- `kubectl scale` changes the cluster, **not your YAML file**.

## 1. The words you need first

| Term | Simple meaning |
| --- | --- |
| **Pod** | The smallest thing Kubernetes runs: one or more containers that share a network address |
| **Replica** | One of several identical copies of a Pod |
| **Label** | A key and value attached to an object, such as `type: front-end` |
| **Selector** | A search for labels, such as "all Pods with `type=front-end`" |
| **Desired state** | What you asked for: "3 Pods" |
| **Current state** | What exists now: "2 Pods" |
| **Controller** | A loop that compares the two and acts until they match |
| **Pod template** | The Pod description inside a ReplicaSet, used to stamp out new Pods |

## 2. Why we need it

If you create a single Pod and its node fails, or someone deletes the Pod, nothing brings it back. Your application is down until a person notices.

A replica controller gives you three things:

- **High availability:** a lost Pod is replaced. This is useful even with `replicas: 1`.
- **Capacity:** more Pods can share more work, spread over several nodes.
- **Easy scaling:** you change one number.

> **Watch out:** a ReplicaSet does not send traffic to its Pods. A **Service** does that. The ReplicaSet provides the copies, and the Service spreads requests across them. They work together only because both select the same labels.

**An analogy from your own work.** If you have run Laravel queue workers with Supervisor, you have written `numprocs=3`. Supervisor keeps three workers alive on **one server**. A ReplicaSet does the same for Pods across a **whole cluster**.

**What restarts what?**

| What fails | Who fixes it | How |
| --- | --- | --- |
| The process in a container crashes | The kubelet on that node | Restarts the container in the **same** Pod |
| The Pod is deleted or evicted | The ReplicaSet | Creates a **new** Pod with a new name and IP address |
| The whole node stops responding | The ReplicaSet, after the Pods are evicted | Creates new Pods on other nodes. By default this takes about 5 minutes |

So a Pod in `CrashLoopBackOff` is not replaced by the ReplicaSet. The Pod still exists, so it still counts.

## 3. How it works inside

The ReplicaSet controller is part of `kube-controller-manager`, on the control plane. It never starts containers itself. It only creates and deletes Pod objects through the API server.

```mermaid
flowchart TB
    A["You: replicas = 3"] --> B[(API server)]
    B --> C{"ReplicaSet controller:<br/>how many Pods match<br/>my selector?"}
    C -->|Too few| D["Create Pods<br/>from the template"]
    C -->|Too many| E["Delete the extra Pods"]
    C -->|Exactly 3| F["Do nothing"]
    D --> G["The scheduler picks a node,<br/>the kubelet starts the Pod"]
    D --> B
    E --> B
```

This comparison is called **reconciliation**. It runs whenever something changes, and never "finishes". Most of Kubernetes works this way.

## 4. ReplicationController: the original

Save this as `rc-definition.yml`:

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: myapp-rc
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  template:
    metadata:
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
        - name: nginx-container
          image: nginx:1.28
```

Read it as **two documents, one inside the other**. The outer part describes the controller. Everything under `template` is a Pod definition without `apiVersion` and `kind`.

There is no `selector`. A ReplicationController copies the template's labels and uses them. You can set a selector yourself, but only as plain `key: value` pairs.

**Where it is used in production:** mostly in old clusters and old tutorials. The Kubernetes documentation recommends a Deployment instead.

## 5. ReplicaSet: the replacement

Save this as `replicaset-definition.yml`. The rest of the tutorial uses it:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myapp-replicaset
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      type: front-end
  template:
    metadata:
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
        - name: nginx-container
          image: nginx:1.28
```

| Part | What it does |
| --- | --- |
| `apiVersion: apps/v1` | ReplicaSet belongs to the `apps` group. ReplicationController is in the core group, written `v1` |
| `metadata.labels` | Labels on the ReplicaSet itself. They do **not** affect which Pods it owns |
| `spec.replicas` | How many Pods you want. The default is 1 |
| `spec.selector` | Which Pods belong to it. **Required**, and cannot be changed later |
| `spec.template` | How to build a new Pod |
| `spec.template.metadata.labels` | Labels each new Pod gets. They **must** satisfy the selector |

The same labels appear in up to three places. Only the last two have to agree:

```mermaid
flowchart LR
    M["metadata.labels<br/>describe the ReplicaSet"]
    S["spec.selector.matchLabels<br/>type: front-end"] <-->|must match| T["spec.template.metadata.labels<br/>app: myapp, type: front-end"]
    T -->|copied to| P["Every new Pod"]
```

### Why does it need a selector if it has a template?

Because it can also manage Pods it did not create. If matching Pods with no owner already exist, the ReplicaSet **adopts** them and creates only the missing ones. You will see this in step 8.

### Selectors that say more

This is what a ReplicationController cannot do. Replace `matchLabels` with `matchExpressions`:

```yaml
  selector:
    matchExpressions:
      - key: type
        operator: In
        values: [front-end, web]
```

The operators are `In`, `NotIn`, `Exists` and `DoesNotExist`. If you use both `matchLabels` and `matchExpressions`, a Pod must satisfy all of them.

## 6. Side by side

| | ReplicationController | ReplicaSet | Deployment |
| --- | --- | --- | --- |
| **apiVersion** | `v1` | `apps/v1` | `apps/v1` |
| **Short name** | `rc` | `rs` | `deploy` |
| **Selector** | Optional, copied from the template | Required | Required |
| **Selector types** | `key: value` only | `matchLabels` and `matchExpressions` | Same as ReplicaSet |
| **Replaces lost Pods** | Yes | Yes | Yes, through its ReplicaSet |
| **Scaling** | Yes | Yes | Yes |
| **Rolling update and rollback** | No | No | **Yes** |
| **Use it for new work** | No | Rarely directly | **Yes** |

## 7. The commands on the slide

![Slide with the create, get, delete, replace and scale commands](images/05-replicaset-commands.png)

| Command | What it does |
| --- | --- |
| `kubectl create -f replicaset-definition.yml` | Creates the object. Fails if it already exists |
| `kubectl get replicaset` | Lists ReplicaSets. `kubectl get rs` is shorter |
| `kubectl delete replicaset myapp-replicaset` | Deletes the ReplicaSet **and its Pods** |
| `kubectl replace -f replicaset-definition.yml` | Overwrites the live object with your file. Fails if it does not exist |
| `kubectl scale --replicas=6 -f replicaset-definition.yml` | Changes the number in the cluster. The file stays the same |

### Correct this before you type it

The slide shows `-replicas=6` with **one** dash. `kubectl` needs **two**:

```bash
kubectl scale -replicas=6 -f replicaset-definition.yml
```

```text
error: unknown shorthand flag: 'r' in -replicas=6
See 'kubectl scale --help' for usage.
```

One dash is for single-letter options such as `-f`. Full words need two, as in `--replicas`.

### Three ways to scale

| Way | File updated? | Good for |
| --- | --- | --- |
| Edit `replicas` in the file, then `kubectl replace -f` or `kubectl apply -f` | **Yes** | Real projects, where the file is in Git |
| `kubectl scale --replicas=6 -f replicaset-definition.yml` | No | Quick changes when you have the file |
| `kubectl scale --replicas=6 replicaset myapp-replicaset` | No | Quick changes and the exam |

`kubectl edit rs myapp-replicaset` also works. It opens the live object in an editor, and does not change your file either.

> **`replace` or `apply`?** `replace` needs the object to exist and overwrites it. `apply` creates or updates, and is the usual choice in real projects. If you start with `create` and later use `apply`, you get a harmless warning about a missing annotation.

## 8. Try it yourself

### Step 0: check where you are

Your computer also has an AWS EKS context, and these commands change things. Check first:

```bash
kubectl config current-context
```

Continue only if it shows your kind cluster, such as `kind-multinodes-cluster`. If not, list the contexts and switch:

```bash
kubectl config get-contexts
```

```bash
kubectl config use-context kind-multinodes-cluster
```

Then make a separate practice namespace and use it by default:

```bash
kubectl create namespace rs-lab
```

```bash
kubectl config set-context --current --namespace=rs-lab
```

### Step 1: the ReplicationController

```bash
kubectl create -f rc-definition.yml
```

```bash
kubectl get replicationcontroller
```

```text
NAME       DESIRED   CURRENT   READY   AGE
myapp-rc   3         3         3       2s
```

`DESIRED` is what you asked for, `CURRENT` is how many Pods exist, and `READY` is how many can serve traffic.

See the selector it filled in for you:

```bash
kubectl get rc myapp-rc -o jsonpath='{.spec.selector}'
```

```text
{"app":"myapp","type":"front-end"}
```

Remove it before you continue, so that only one controller is in the namespace:

```bash
kubectl delete rc myapp-rc
```

### Step 2: the ReplicaSet

```bash
kubectl create -f replicaset-definition.yml
```

```bash
kubectl get rs -o wide
```

```text
NAME               DESIRED   CURRENT   READY   AGE   CONTAINERS        IMAGES       SELECTOR
myapp-replicaset   3         3         3       2s    nginx-container   nginx:1.28   type=front-end
```

```bash
kubectl get pods --show-labels
```

```text
NAME                     READY   STATUS    RESTARTS   AGE   LABELS
myapp-replicaset-fztzb   1/1     Running   0          2s    app=myapp,type=front-end
myapp-replicaset-jg7vp   1/1     Running   0          2s    app=myapp,type=front-end
myapp-replicaset-khflv   1/1     Running   0          2s    app=myapp,type=front-end
```

Each Pod is named after the ReplicaSet, with a random ending.

### Step 3: delete a Pod and watch it come back

Use one of your own Pod names:

```bash
kubectl delete pod myapp-replicaset-fztzb
```

```bash
kubectl get pods
```

```text
NAME                     READY   STATUS    RESTARTS   AGE
myapp-replicaset-4mcdb   1/1     Running   0          1s
myapp-replicaset-jg7vp   1/1     Running   0          4s
myapp-replicaset-khflv   1/1     Running   0          4s
```

It is a **new** Pod, not the old one restarted: new name, new age, new IP address. Anything saved only inside the old Pod is gone.

### Step 4: scale, and see the file disagree

```bash
kubectl scale --replicas=6 -f replicaset-definition.yml
```

```bash
kubectl get rs
```

```text
NAME               DESIRED   CURRENT   READY   AGE
myapp-replicaset   6         6         6       6s
```

```bash
grep replicas: replicaset-definition.yml
```

```text
  replicas: 3
```

The cluster says 6 and the file says 3. Now send the file again:

```bash
kubectl replace -f replicaset-definition.yml
```

```bash
kubectl get rs
```

```text
NAME               DESIRED   CURRENT   READY   AGE
myapp-replicaset   3         3         3       7s
```

Three Pods were removed. Section 9 shows this happening in production.

**Which Pods go first when scaling down?** Pods that are not running or ready yet go first. After that, Kubernetes considers the `controller.kubernetes.io/pod-deletion-cost` annotation, which nodes hold more of the replicas, and which Pods are newer. Do not depend on a particular Pod surviving.

### Step 5: try to add an extra Pod

Create a Pod by hand with a matching label:

```bash
kubectl run extra --image=nginx:1.28 --labels=type=front-end
```

```bash
kubectl describe rs myapp-replicaset
```

The last event explains where it went:

```text
  Normal  SuccessfulDelete  1s    replicaset-controller  Deleted pod: extra
```

The ReplicaSet adopted it, counted four Pods, and removed one. This is why unrelated applications must not share the same labels.

### Step 6: take a Pod out to examine it

Change the label on one Pod, using your own Pod name:

```bash
kubectl label pod myapp-replicaset-jg7vp type=debug --overwrite
```

```bash
kubectl get pods --show-labels
```

```text
NAME                     READY   STATUS    RESTARTS   AGE   LABELS
myapp-replicaset-jg7vp   1/1     Running   0          11s   app=myapp,type=debug
myapp-replicaset-khflv   1/1     Running   0          11s   app=myapp,type=front-end
myapp-replicaset-l6hcc   1/1     Running   0          7s    app=myapp,type=front-end
myapp-replicaset-zhtgs   1/1     Running   0          2s    app=myapp,type=front-end
```

The ReplicaSet let it go and made a replacement. The old Pod still runs, so you can inspect it. If a Service selects the label you changed, the Pod also stops receiving traffic. This is a very useful trick in production. Nothing manages that Pod now, so delete it when you finish:

```bash
kubectl delete pod myapp-replicaset-jg7vp
```

### Step 7: change the image, and see nothing happen

```bash
kubectl set image rs/myapp-replicaset nginx-container=nginx:1.29
```

```bash
kubectl get pods -o 'custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image'
```

```text
NAME                     IMAGE
myapp-replicaset-khflv   nginx:1.28
myapp-replicaset-l6hcc   nginx:1.28
myapp-replicaset-zhtgs   nginx:1.28
```

The template changed, but the running Pods did not. A template is only used to make **new** Pods. Delete one Pod and list them again:

```text
NAME                     IMAGE
myapp-replicaset-l6hcc   nginx:1.28
myapp-replicaset-xwzc7   nginx:1.29
myapp-replicaset-zhtgs   nginx:1.28
```

Two versions now run side by side. To update them all, you must delete the old Pods yourself:

```bash
kubectl delete pods -l type=front-end
```

Deleting them all at once can cause downtime. This gap is the reason Deployments exist.

### Step 8: delete the ReplicaSet but keep its Pods

```bash
kubectl delete rs myapp-replicaset --cascade=orphan
```

```bash
kubectl get rs,pods
```

```text
NAME                         READY   STATUS    RESTARTS   AGE
pod/myapp-replicaset-68gnj   1/1     Running   0          2s
pod/myapp-replicaset-fphxq   1/1     Running   0          2s
pod/myapp-replicaset-m5g5m   1/1     Running   0          2s
```

The Pods have no owner now. Create the ReplicaSet again and list everything:

```bash
kubectl create -f replicaset-definition.yml
```

```bash
kubectl get rs,pods
```

```text
NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/myapp-replicaset   3         3         3       1s

NAME                         READY   STATUS    RESTARTS   AGE
pod/myapp-replicaset-68gnj   1/1     Running   0          3s
pod/myapp-replicaset-fphxq   1/1     Running   0          3s
pod/myapp-replicaset-m5g5m   1/1     Running   0          3s
```

Same Pod names: it **adopted** them instead of creating new ones. They also still run `nginx:1.29`, although the file says `1.28`. A ReplicaSet counts Pods. It does not check that they match the template.

### Step 9: see a Deployment do it properly

```bash
kubectl create deployment web --image=nginx:1.28 --replicas=3
```

```bash
kubectl set image deployment/web nginx=nginx:1.29
```

```bash
kubectl get rs -l app=web
```

```text
NAME             DESIRED   CURRENT   READY   AGE
web-689b9bdbdd   3         3         3       5s
web-6f9bcdc979   0         0         0       7s
```

The Deployment made a **second ReplicaSet** for the new image and moved the Pods across step by step. It keeps the old one at 0, so that it can roll back.

```mermaid
flowchart TB
    D["Deployment: web"] --> N["New ReplicaSet<br/>nginx:1.29, 3 Pods"]
    D --> O["Old ReplicaSet<br/>nginx:1.28, 0 Pods"]
    N --> P1[Pod] & P2[Pod] & P3[Pod]
```

If you scale that ReplicaSet directly, the Deployment sets it back to 3. Always change the object at the top.

### Step 10: clean up

This deletes the whole practice namespace and everything in it:

```bash
kubectl delete namespace rs-lab
```

```bash
kubectl config set-context --current --namespace=default
```

## 9. A real production scenario

> This scenario is my own example. The application is invented, and the output comes from running the same steps on the test cluster.

**The situation.** `checkout-api` runs with 3 replicas. A sale starts, the Pods cannot keep up, and the engineer on call scales to 6:

```bash
kubectl scale --replicas=6 deployment/checkout-api
```

```text
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
checkout-api   6/6     6            6           3s
```

The site recovers. Two hours later a developer merges a small image change, and the pipeline runs `kubectl apply -f checkout.yml`. The site slows down again, and the new image gets the blame.

### Find the cause

```bash
kubectl get events --sort-by=.metadata.creationTimestamp | grep -i scaled
```

Shortened output:

```text
Scaled up replica set checkout-api-7d8d967fc5 from 0 to 3
Scaled up replica set checkout-api-7d8d967fc5 from 3 to 6
Scaled down replica set checkout-api-7d8d967fc5 from 6 to 3
```

The image was fine. The file in Git still said `replicas: 3`, so the release **cut the capacity in half**. This is the same thing you saw in step 4.

Running `kubectl diff` before the release would have shown it:

```bash
kubectl diff -f checkout.yml
```

```text
-  replicas: 6
+  replicas: 3
...
-      - image: nginx:1.28
+      - image: nginx:1.29
```

### Fix it

1. **Now:** scale back to 6.
2. **The same day:** put `replicas: 6` in Git. An emergency `kubectl scale` is only finished when the file agrees.
3. **Long term:** let a **HorizontalPodAutoscaler** (HPA) choose the number from the load, and stop keeping `replicas` in the file.

> **Watch out in step 3:** if you just delete the `replicas` line and run `kubectl apply`, Kubernetes goes back to the default. On the test cluster the Deployment dropped from 6 Pods to **1**. First remove the line from the saved record with `kubectl apply edit-last-applied deployment/checkout-api`, and then from your file.

### Other problems you will meet

| What you see | Likely cause | Where to look |
| --- | --- | --- |
| `CURRENT` stays below `DESIRED` | Pods cannot be created: a quota, a missing service account or an admission rule | Events in `kubectl describe rs` |
| `CURRENT` is right, `READY` is low | Pods exist but are unhealthy: image, crash or readiness probe | `kubectl describe pod`, `kubectl logs` |
| Pods are `Pending` | No node has enough free CPU or memory | Events in `kubectl describe pod` |
| You delete Pods and they return | A controller owns them | `kubectl describe pod`, line `Controlled By` |
| Scaling a ReplicaSet does not last | A Deployment owns it | Scale the Deployment |

## 10. Common YAML errors

These are real messages from v1.37.

**Wrong `apiVersion`.** `ReplicaSet` with `v1` instead of `apps/v1`:

```text
error: resource mapping not found for name: "myapp-replicaset" namespace: "" from "STDIN":
no matches for kind "ReplicaSet" in version "v1"
```

**Labels do not match.** The selector asks for a label that the template does not have:

```text
The ReplicaSet "myapp-replicaset" is invalid: spec.template.metadata.labels: Invalid value:
{"app":"myapp","type":"front-end"}: `selector` does not match template `labels`
```

**No selector.** The error for a ReplicaSet includes:

```text
* spec.selector: Required value
```

**Changing the selector later.** Delete the ReplicaSet and create it again instead:

```text
spec.selector: Invalid value: {"matchLabels":{"type":"web"}}: field is immutable
```

## 11. For the exam and interviews

### In the CKAD exam

- Look up the version and short name with `kubectl api-resources | grep -i replica`, and fields with `kubectl explain rs.spec`.
- There is no `kubectl create replicaset` command. Generate a Deployment and change it:

```bash
kubectl create deployment web --image=nginx:1.28 --replicas=3 --dry-run=client -o yaml > rs.yaml
```

In `rs.yaml`, change `kind` to `ReplicaSet` and delete the `strategy` line. If you leave it, you get `unknown field "spec.strategy"`.

- To fix a ReplicaSet with a wrong image: correct the image, then **delete the old Pods**. Forgetting the second part is a common mistake.
- After every change, run `kubectl get rs` and compare `DESIRED` with `READY`.

### Interview questions

**"What is the difference between a ReplicationController and a ReplicaSet?"**
They do the same job. ReplicaSet is the newer one, in `apps/v1`. Its selector is required and supports set-based rules such as `In` and `NotIn`. In practice I use a Deployment, which manages ReplicaSets.

**"What happens if I change the image in a ReplicaSet?"**
Only Pods created afterwards use it. Existing Pods keep the old image until they are replaced. A Deployment handles that with a rolling update.

**"How does a ReplicaSet know which Pods are its own?"**
It uses the selector to find matching Pods, and records itself in each Pod's `ownerReferences`. It adopts matching Pods that have no controller, and leaves alone those that belong to another one.

**"One Pod behaves strangely in production. How do you investigate without losing it?"**
Change its label so that it no longer matches the ReplicaSet and the Service. A replacement starts, traffic stops going to the old Pod, and I can examine it.

**"When would you use a ReplicaSet directly?"**
Almost never. The documentation mentions custom update tools, or applications that never need updating.

**For a senior role**, talk about who owns the replica count. For example: "Git, a person and an autoscaler should not all set `replicas`. I choose one owner. With an HPA, the field does not belong in the manifest."

## 12. Check yourself

Answer from memory before you open each one.

<details>
<summary>1. Which <code>apiVersion</code> does each object use?</summary>

ReplicationController uses `v1`. ReplicaSet uses `apps/v1`.
</details>

<details>
<summary>2. A ReplicaSet wants 3 Pods, and 2 matching Pods without an owner already exist. How many does it create?</summary>

One. It adopts the other two.
</details>

<details>
<summary>3. What is wrong with <code>kubectl scale -replicas=6 -f replicaset-definition.yml</code>?</summary>

It needs two dashes: `--replicas=6`.
</details>

<details>
<summary>4. You scale to 6 with <code>kubectl scale -f</code>, then run <code>kubectl replace</code> with the same file, which says 3. How many Pods do you have?</summary>

Three. `scale` did not change the file.
</details>

<details>
<summary>5. You fixed a wrong image in a ReplicaSet, but the Pods still show <code>ImagePullBackOff</code>. Why?</summary>

They were made from the old template. Delete them, and the ReplicaSet creates new ones with the correct image.
</details>

<details>
<summary>6. How do you delete a ReplicaSet but keep its Pods running?</summary>

`kubectl delete rs myapp-replicaset --cascade=orphan`
</details>

<details>
<summary>7. All 3 Pods are in <code>CrashLoopBackOff</code>. Will the ReplicaSet create more?</summary>

No. The Pods exist, so the count is correct. The kubelet keeps restarting the containers. Read the logs to find the cause.
</details>

## Read more

- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [ReplicationController](https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Moving to an HPA without losing replicas](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#migrating-deployments-and-statefulsets-to-horizontal-autoscaling)

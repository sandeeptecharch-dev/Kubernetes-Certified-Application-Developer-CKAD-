# Docker vs containerd

[Back to the roadmap](../../README.md#phase-1-core-concepts) | [PDF version](02-docker-vs-containerd.pdf)

**By the end you can:** explain how Docker, containerd and runc fit together, say why Kubernetes dropped dockershim, and choose the right tool (`docker`, `ctr`, `nerdctl` or `crictl`) on a node.

Checked against the Kubernetes, containerd and Docker documentation on 30 December 2026. Command output comes from a [kind](https://kind.sigs.k8s.io/) practice cluster running Kubernetes v1.37 with containerd 2.3.4, unless it is marked as an example. The slides are from the Udemy course.

## The short version

- **Docker** is a complete toolbox for developers: build, run, network and share containers. **containerd** is the part inside it that manages running containers and images.
- Kubernetes only needs that inner part. Its kubelet talks to containerd directly, through an interface called **CRI**.
- Kubernetes v1.24 removed **dockershim**, the adapter that let it use Docker Engine. **Images built with Docker still work**, because they follow the shared **OCI** standard.
- On a Kubernetes node, troubleshoot with **`crictl`**. `ctr` is for debugging containerd itself, and `nerdctl` is a Docker-like command line for containerd.

## 1. The words you need first

| Term | Simple meaning |
| --- | --- |
| **Process** | A running program, such as `php-fpm` or `node server.js` |
| **Container** | A process that Linux isolates from the others and gives its own files. It shares the host's kernel, so it is not a virtual machine |
| **Namespace (Linux)** | The kernel feature that limits what a process can *see*: its own process list, network and files |
| **cgroup** | The kernel feature that limits what a process can *use*: CPU and memory |
| **Image** | A read-only package with the application, its libraries and its settings. A container is started from it |
| **Registry** | A server that stores images, such as Docker Hub or Amazon ECR |
| **Daemon** | A program that runs in the background and waits for requests. The `d` in `dockerd` and `containerd` stands for it |
| **Socket** | A file that programs on the same machine use to talk to each other, such as `/run/containerd/containerd.sock` |
| **API** | The set of requests a program accepts. **gRPC** is one common way to send them |

> **Watch out:** "namespace" has three meanings in this topic. Linux namespaces isolate processes, Kubernetes namespaces group objects such as Pods, and containerd namespaces separate the containers of different clients. They are unrelated.

## 2. How we got here

### Docker first, then Kubernetes

Containers existed before Docker, but Docker made them easy: one command to build, one to run. Other tools such as Rocket (`rkt`) appeared, and Docker became the most widely used.

Kubernetes was then created to manage containers across many machines, and at first it was built around Docker. As it grew, users wanted other runtimes too. Adding special code for each one would not scale, so in v1.5 Kubernetes introduced a standard plug: the **Container Runtime Interface (CRI)**.

### Dockershim: the temporary adapter

![rkt connects to CRI, while Kubernetes reaches Docker through dockershim](images/02-dockershim.png)

Read the slide from the bottom:

- **Kubernetes** has the orange **CRI** plug on top of it. A runtime that speaks CRI, shown here as `rkt`, connects straight to it.
- **Docker** is older than CRI and never learned to speak it. The purple path goes around the plug and through **dockershim**, a translator kept inside Kubernetes.
- The blue boxes under Docker (CLI, API, build, volumes, auth, security) show that Docker is a **set of tools**, not only a runtime.
- **containerd** sits on its own in the middle because it was split out of Docker as a separate project.
- **imagespec** and **runtimespec** are the two OCI standards. See [section 3](#3-the-building-blocks).

### Kubernetes v1.24: the adapter is removed

![containerd connects directly to CRI, and dockershim is gone in v1.24](images/02-v1-24.png)

Two things changed. The purple dockershim path is gone, removed in **v1.24** (2022). And containerd now has its own line into CRI, so Kubernetes can use it without the rest of Docker.

| When | What happened |
| --- | --- |
| 2013 | Docker is released |
| 2014 | Kubernetes is announced |
| 2015 | The Open Container Initiative (OCI) is formed, and Docker gives it `runc` |
| 2016 | CRI arrives in Kubernetes v1.5 |
| 2017 | Docker gives containerd to the CNCF, the foundation that also hosts Kubernetes |
| 2019 | containerd reaches "graduated" status. The CNCF archives `rkt` |
| 2020 | Kubernetes v1.20 announces that dockershim is deprecated |
| 2022 | Kubernetes v1.24 removes dockershim |

### What to correct from the lesson

| The lesson says or suggests | More accurate today |
| --- | --- |
| A runtime works with Kubernetes if it follows the OCI standards | It must implement **CRI**. OCI is a separate standard for images and for starting containers. A runtime needs both, for different reasons |
| `rkt` is one of the CRI runtimes | `rkt` is discontinued. The usual choices are **containerd** and **CRI-O** |
| Support for Docker was removed | *Built-in* support was removed. Docker Engine still works through a separate adapter, **cri-dockerd** |
| Images built before the removal keep working | So do images you build with Docker **today** |
| `crictl` tries the dockershim socket first | That entry is gone. It tries containerd, CRI-O, then cri-dockerd, and relying on this default is deprecated |
| `nerdctl` supports "namespaces in Kubernetes" | These are **containerd** namespaces. Kubernetes keeps all its containers in one, called `k8s.io` |
| You will use `nerdctl` a lot more | On Kubernetes nodes you will mostly use **`crictl`**. `nerdctl` is often not installed there |

## 3. The building blocks

One analogy runs through this section: **a restaurant**. An order comes in, a kitchen cooks it, and somebody watches the stove.

```mermaid
flowchart TB
    CLI["docker CLI<br/>what you type"] -->|Docker API| D["dockerd<br/>build, networks, volumes"]
    D -->|gRPC| C["containerd<br/>images and container lifecycle"]
    C --> S["containerd-shim<br/>stays beside the container"]
    S --> R["runc<br/>creates it, then exits"]
    R --> P["Your container<br/>a Linux process"]
```

### Docker

- **What:** a platform for building, sharing and running containers.
- **Why:** before it, you had to combine several Linux features by hand. Docker turned that into a few friendly commands.
- **How:** the `docker` command sends your request to a background service, which does the work.
- **Analogy:** the whole restaurant: menu, waiters, manager and kitchen.
- **Example:** `docker build -t shop-api .` packages a Laravel application, and `docker run shop-api` starts it.
- **In production:** mostly on developer laptops and in CI pipelines, and on single servers with Docker Compose.

### Docker Engine and dockerd

- **What:** **Docker Engine** is the server product: the `dockerd` daemon, its API and the `docker` command. **`dockerd`** is the daemon itself.
- **Why:** something has to stay running after your command ends, to manage networks, volumes, builds and restarts.
- **How:** it listens on `/var/run/docker.sock`. It handles the Docker features itself and passes the container work to containerd.
- **Analogy:** the restaurant manager, who takes the order and organises everything but does not cook.
- **Example:** `docker version` shows the `Client` and the `Server` separately, because they are two programs.
- **In production:** anyone who can write to `docker.sock` effectively has root access to the machine. Be very careful about mounting it into a container.

### Container runtime

- **What:** the software that runs containers. The name is used for two levels:
  - **High-level runtime:** pulls images, prepares storage and manages the lifecycle. Examples: containerd, CRI-O.
  - **Low-level runtime:** makes the kernel calls that create one container. Example: `runc`.
- **Why:** the kernel has no "container" button. Something must combine namespaces, cgroups and a file system.
- **How:** the high-level runtime prepares everything, then calls the low-level one.
- **Analogy:** the head chef plans the dish, and a cook lights the stove.
- **Example:** `kubectl get nodes -o wide` shows the high-level runtime in the last column, such as `containerd://2.3.4`.
- **In production:** every Kubernetes node needs one.

### containerd

- **What:** a high-level container runtime. It began inside Docker and is now an independent, graduated CNCF project.
- **Why:** Docker and Kubernetes both need the same core job done. A small shared component avoids building it twice.
- **How:** it runs as a daemon. It pulls and unpacks images, tracks containers, and starts a shim for them. Its built-in CRI plugin answers Kubernetes.
- **Analogy:** the kitchen. It can serve the restaurant (Docker) or take orders straight from a delivery company (Kubernetes).
- **Example:** on a practice node, `crictl version` reports `RuntimeName: containerd`.
- **In production:** the usual runtime on managed services such as EKS, GKE and AKS.

![The containerd README with its architecture diagram](images/02-containerd-readme.png)

The README says containerd is meant to be **embedded in a larger system**, not used directly by people. That explains why its own tool is so basic. The boxes in the diagram are:

| Box | What it does |
| --- | --- |
| **GRPC** | The API that Docker, the kubelet and the command line tools connect to |
| **Metrics** | Numbers for monitoring tools such as Prometheus |
| **Content** | Stores the downloaded image data |
| **Snapshot** | Stacks image layers into the file system a container sees |
| **Diff** | Works out and applies the changes between layers |
| **Images** | Remembers which image name points to which content |
| **Containers** | The *description* of each container: image, settings, labels |
| **Tasks** | The *running process* of a container |
| **Events** | Announces changes, such as "this task exited" |
| **Runtimes** | The shims and `runc`, which do the low-level work |
| **OS** | The Linux or Windows host underneath |

The useful difference is **container versus task**: in containerd, a container can exist as a description without a running task.

### containerd-shim

- **What:** a small helper process that sits between containerd and running containers. Its full name on Linux is usually `containerd-shim-runc-v2`.
- **Why:** if containers belonged directly to containerd, restarting or upgrading it would stop them all.
- **How:** it asks `runc` to create the container, keeps its input and output open, and reports the exit code. It stays for as long as the container does.
- **Analogy:** the cook who watches one stove, so the head chef can take a break and the food still cooks.
- **Example:** this is a real process tree from a practice node, shortened. The shim's parent is process 1, not containerd, and one shim holds the whole Pod.

```text
    PID    PPID COMMAND
    142       1 /usr/local/bin/containerd
    646       1 /usr/local/bin/containerd-shim-runc-v2 -namespace k8s.io -id 6cf974616daa5...
    718     646  \_ /pause
   1017     646  \_ nginx: master process nginx -g daemon off;
```

- **In production:** it lets you restart containerd without stopping your Pods. `/pause` is a tiny container that Kubernetes adds to each Pod to hold its shared network.

### runc

- **What:** a small command line program that creates and starts containers. It is the reference implementation of the OCI runtime standard.
- **Why:** it puts the difficult kernel work in one well-tested place that everyone can share.
- **How:** it reads a `config.json`, creates the namespaces and cgroups, starts your process, and then **exits**.
- **Analogy:** the person who lights the stove and leaves.
- **Example:** `runc` does not appear in the process tree above, because it has already finished.
- **In production:** you rarely run it yourself, but you must patch it, because a security hole in it can let a container escape to the host. Alternatives such as gVisor and Kata Containers add stronger isolation.

### OCI (Open Container Initiative)

- **What:** an organisation that publishes open container standards. The lesson covers two:
  - **Image spec:** how an image must be packaged.
  - **Runtime spec:** how a container must be described and started.
  - A third, the **distribution spec**, covers how registries send and receive images.
- **Why:** without it, a Docker image would only run on Docker.
- **How:** tools agree on the same file formats, so any of them can build an image and any other can run it.
- **Analogy:** a standard recipe format that every kitchen can read.
- **Example:** you build with Docker, store in Amazon ECR, and run with containerd.
- **In production:** you can change the build tool or the runtime without rebuilding your images.

### CRI (Container Runtime Interface)

- **What:** the API that the kubelet uses to talk to a container runtime.
- **Why:** Kubernetes needs one way to say "start this Pod" to any runtime.
- **How:** it is a gRPC API over a local socket, with two parts: `RuntimeService` for Pods and containers, and `ImageService` for images.
- **Analogy:** a standard order form. Any kitchen that can read the form can take the order.
- **Example:** `crictl version` shows `RuntimeApiVersion: v1`. Current Kubernetes needs CRI v1, and without it the node does not register.
- **In production:** it is why you can choose containerd or CRI-O without changing your YAML.

**OCI and CRI in one picture.** They work on opposite sides of the runtime:

```mermaid
flowchart LR
    K[kubelet] -->|CRI: run this Pod| C[containerd or CRI-O]
    C -->|OCI runtime spec: create this container| R[runc]
    I[(Registry)] -->|OCI image spec: this is the image| C
```

## 4. How a container starts

### With Docker

You run `docker run -d -p 8080:80 nginx`:

```mermaid
sequenceDiagram
    actor You
    participant D as dockerd
    participant C as containerd
    participant S as containerd-shim
    participant R as runc
    You->>D: docker run nginx
    D->>D: Pull the image if it is missing
    D->>D: Prepare the network and volumes
    D->>C: Create and start the container
    C->>S: Start a shim
    S->>R: Create the container
    R-->>S: Process started, runc exits
    S-->>C: Running
    C-->>D: Running
    D-->>You: Container ID
```

Depending on its image store setting, `dockerd` pulls the image with its own code or through containerd. [Section 6](#6-docker-images-and-containerd-images) explains the two stores.

### With Kubernetes

You run `kubectl run web --image=nginx`, and the scheduler has picked a node:

```mermaid
sequenceDiagram
    participant API as kube-apiserver
    participant K as kubelet
    participant C as containerd
    participant N as CNI plugin
    participant S as shim and runc
    API->>K: A Pod is assigned to you
    K->>C: RunPodSandbox
    C->>N: Give the Pod an IP address
    C->>S: Start the pause container
    K->>C: PullImage nginx
    K->>C: CreateContainer
    K->>C: StartContainer
    C->>S: Start nginx in the same Pod
    K->>API: The Pod is Running
```

- **RunPodSandbox** creates the Pod's shared environment. This is why `crictl` can list Pods and Docker cannot.
- A **CNI plugin** is the add-on that gives Pods their network.
- **PullImage** is where `ImagePullBackOff` comes from. **StartContainer** and what follows is where `CrashLoopBackOff` comes from.

### How the kubelet finds the runtime

The kubelet has one setting for it: the path of the runtime's socket. On the practice node, `/var/lib/kubelet/config.yaml` contains:

```yaml
cgroupDriver: systemd
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
```

| Runtime | Usual socket |
| --- | --- |
| containerd | `unix:///run/containerd/containerd.sock` |
| CRI-O | `unix:///var/run/crio/crio.sock` |
| Docker Engine with cri-dockerd | `unix:///run/cri-dockerd.sock` |

On most Linux systems `/var/run` is a link to `/run`, so both spellings reach the same file.

> **Production tip:** the kubelet and the runtime must use the same **cgroup driver**, the component that applies CPU and memory limits. On hosts that use systemd, choose `systemd`. A mismatch makes nodes unstable, and the cause is hard to spot.

## 5. Why Kubernetes dropped dockershim

### The two paths compared

**Before v1.24, with Docker:**

```mermaid
flowchart LR
    K1[kubelet] --> DS[dockershim] --> DD[dockerd] --> C1[containerd] --> R1[shim and runc]
```

**Now, with containerd:**

```mermaid
flowchart LR
    K2[kubelet] -->|CRI| C2[containerd] --> R2[shim and runc]
```

Docker was already using containerd underneath. Removing the two middle steps changed the route, not the thing that runs your containers.

**Why it was removed:**

- **Maintenance:** Kubernetes developers had to maintain special code for one product.
- **Unused features:** Kubernetes does not need Docker's build, Compose, networks or volumes. It has its own networking and storage.
- **New features:** work such as cgroup v2 and user namespaces was happening in the CRI runtimes.

**Why containerd is a good fit:** it speaks CRI, has fewer moving parts, and was already proven inside Docker.

### Does Docker still work with Kubernetes?

| Question | Answer |
| --- | --- |
| Can I build images with Docker and run them on Kubernetes? | **Yes.** Nothing changes in your Dockerfile or pipeline |
| Can I use Docker on my laptop? | **Yes** |
| Can kind use Docker? | **Yes.** Docker runs the "nodes", and each node runs containerd inside |
| Can Docker Engine be the runtime of a node? | **Yes, with cri-dockerd**, which you install and maintain yourself |
| Can the kubelet talk to Docker Engine without an adapter? | **No**, not since v1.24 |

## 6. Docker images and containerd images

**There is no difference in the image itself.** Both tools use the OCI format, and containerd also accepts Docker's older, very similar format. The same image has the same ID in both. On the practice computer:

```text
docker images on the computer:   nginx   c05939e13a61
crictl images on a node:         nginx   c05939e13a616
```

`crictl` shows one more character of the same ID. With Docker's newer image store, Docker can show a different kind of ID for the same image. Compare digests (`sha256:...`) when you need certainty.

**What differs is where the image is stored:**

- Docker has its own store. New installations of Docker Engine 29 and later use containerd's image store by default. Upgraded ones keep the older store until you change it.
- Inside containerd, each client has its own **containerd namespace**: Docker uses `moby`, Kubernetes uses `k8s.io`, and `ctr` uses `default`.

So an image you build with Docker on a node is **not visible to Kubernetes**, even if the two share one containerd. Push it to a registry. On kind, load it into the nodes:

```bash
kind load docker-image shop-api:1.0 --name multinodes-cluster
```

> **Watch out:** with the tag `latest`, or no tag, Kubernetes tries to pull the image every time (`imagePullPolicy: Always`). A locally loaded image then fails with `ImagePullBackOff`. Use a real tag such as `1.0`.

## 7. Docker and containerd side by side

| Area | Docker | containerd |
| --- | --- | --- |
| **Purpose** | Full platform for people: build, run, share | Runtime for other software to use |
| **Architecture** | `docker` → `dockerd` → containerd → shim → `runc` | containerd → shim → `runc` |
| **Container lifecycle** | Friendly commands, restart policies, Compose | Core actions only. On Kubernetes, the kubelet decides when to restart |
| **Image management** | Builds, tags, pulls and pushes | Pulls, stores and pushes. Building needs another tool, such as BuildKit |
| **Networking and storage** | Its own networks and volumes | Left to the client. On Kubernetes, CNI plugins and volumes |
| **Kubernetes integration** | Needs cri-dockerd | Direct |
| **CRI support** | No | Yes, built in |
| **CLI tools** | `docker` | `ctr`, `nerdctl`, `crictl` |
| **Production usage** | Laptops, CI, single servers | Kubernetes nodes |
| **Performance** | One more daemon on the machine | Fewer steps and less overhead |
| **Security** | `docker.sock` gives root-level control. Rootless mode exists | No Docker API on the node, so less to attack. Its socket is just as powerful |
| **Troubleshooting** | `docker ps`, `docker logs` | `kubectl` first, then `crictl` on the node |

**The differences that matter most:**

- **Performance:** your application runs at the same speed, because `runc` and the kernel do the same work in both. containerd saves some memory and start-up work around the container. It will not make slow PHP code faster.
- **Security:** containerd is not magically safer. The gain is having fewer components to patch and protect. Pod security settings, trusted images and updates matter more.
- **Lifecycle:** by default, stopping `dockerd` also stops its containers, unless you turn on its `live-restore` option. Containers under containerd keep running while it restarts.
- **Image building:** a Kubernetes node should not build images. Build in CI, push to a registry, and let nodes only pull.

## 8. The command line tools

### ctr

`ctr` comes with containerd. Its own documentation says it is only for debugging containerd. It is unfriendly in ways that catch people out:

```bash
ctr images pull docker.io/library/redis:alpine
ctr run docker.io/library/redis:alpine redis
```

- You must write the **full image address**, including `docker.io/library/` and the tag.
- `ctr run` also needs a **name** for the container, here `redis`.
- It only shows the `default` containerd namespace. For Kubernetes containers, add `-n k8s.io`.
- It does not use the registry settings of the CRI plugin, so a pull can work for the kubelet and fail in `ctr`, or the other way round.

### nerdctl

![Features of nerdctl](images/02-nerdctl-features.png)

`nerdctl` is the friendly option: a Docker-like command line from the containerd project, installed separately. It supports Compose files, and can use newer containerd features:

| Feature | What it means |
| --- | --- |
| **Encrypted images** | Only someone with the key can read the image contents |
| **Lazy pulling** | The container starts before the whole image has downloaded. It needs a special image format or storage plugin |
| **P2P image distribution** | Machines share images with each other, through IPFS, instead of all using one registry |
| **Signing and verifying** | Proves who published an image and that it has not changed, using a tool such as cosign |

Some of these need extra components to be installed first.

![Docker commands with their nerdctl versions](images/02-nerdctl-commands.png)

In most cases you replace the word `docker` with `nerdctl`. In the last line, `-p 80:80` connects port 80 of the machine to port 80 of the container, and `-d` runs it in the background.

To see Kubernetes containers, choose the right containerd namespace:

```bash
nerdctl --namespace k8s.io ps
```

### crictl

![crictl works with any CRI runtime](images/02-crictl-overview.png)

`crictl` comes from the Kubernetes community. It speaks **CRI**, so it sees the node the way the kubelet does and works with containerd, CRI-O and cri-dockerd. Treat the `rkt` box as history.

The slide says "not to create containers ideally". The kubelet manages the Pods on its node and removes ones it does not recognise, so anything you create by hand can disappear. Use `crictl` to **look**, and `kubectl` to **change**.

![Common crictl commands](images/02-crictl-commands.png)

| Command | What it does |
| --- | --- |
| `crictl pull busybox` | Downloads an image through CRI. A good test of registry access from that node |
| `crictl images` | Lists the images on this node |
| `crictl ps -a` | Lists containers. `-a` includes stopped ones, which is where crashed containers are |
| `crictl exec -i -t <id> ls` | Runs a command in a running container |
| `crictl logs <id>` | Shows a container's output |
| `crictl pods` | Lists Pods. Docker has no equivalent |

You can shorten the ID to its first few characters.

### Docker commands and their crictl versions

![Read-only docker and crictl commands compared](images/02-docker-vs-crictl-debug.png)

These commands only read information or connect to a container, and most have the same name. The last column lists Docker options that `crictl` does not have. For images, use `crictl inspecti` instead of `inspect`. For Pods, there is also `crictl inspectp`.

![Docker and crictl commands that make changes](images/02-docker-vs-crictl-changes.png)

These commands change things, so avoid them on a production node. Two rows look more alike than they are:

- **`create` and `run`** need JSON or YAML files that describe the Pod and the container. `crictl run nginx` does not work.
- **`stop`** kills the container at once by default, because its timeout is 0. `docker stop` normally waits 10 seconds. Use `crictl stop --timeout 10 <id>` for a gentler stop.

These tables are from an older version of the Kubernetes documentation, which has since removed the page. Use `crictl --help` for the current list.

### Connect crictl to the right runtime

![Two ways to set the crictl endpoint](images/02-crictl-endpoints.png)

`crictl` needs to know which socket to use. The slide shows an option and an environment variable. The first socket in its list, `dockershim.sock`, no longer exists. There are three ways to set the right one:

```bash
# 1. For one command
crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps

# 2. For this terminal session
export CONTAINER_RUNTIME_ENDPOINT=unix:///run/containerd/containerd.sock

# 3. For good, in a file. Best on real nodes
cat /etc/crictl.yaml
```

```text
runtime-endpoint: unix:///run/containerd/containerd.sock
```

Without a setting, `crictl` tries a list of sockets, which is slower and deprecated.

### Which tool should I use?

![Summary of ctr, nerdctl and crictl](images/02-cli-summary.png)

| | `docker` | `ctr` | `nerdctl` | `crictl` |
| --- | --- | --- | --- | --- |
| **Made by** | Docker | containerd | containerd | Kubernetes |
| **Purpose** | General use | Debug containerd | General use | Debug a Kubernetes node |
| **Works with** | Docker Engine | containerd | containerd | Any CRI runtime |
| **Builds images** | Yes | No | Yes, with BuildKit | No |
| **Knows about Pods** | No | No | No | Yes |
| **Use it when** | You develop or build | containerd itself is misbehaving | You want Docker's commands without Docker | A Pod or node has a problem |

```mermaid
flowchart TB
    Q{What do you need?} -->|Change or check an application| K[kubectl]
    Q -->|Look inside a node| CR[crictl]
    Q -->|Build an image| D[docker or nerdctl]
    Q -->|Debug containerd itself| CT[ctr -n k8s.io]
```

## 9. Try it yourself

These commands only read information. You need Docker and a running kind cluster.

### Part A: Docker, on your computer

**Check the versions.**

```bash
docker version
```

Shortened output:

```text
Client:
 Version:           29.1.3
Server:
 Engine:
  Version:          29.10.0
 containerd:
  Version:          v2.4.2
 runc:
  Version:          1.5.3
```

This is section 3 in one screen: the client, `dockerd` (Engine), containerd and `runc` are separate programs with separate versions. If `Server` is missing, the daemon is not running or you do not have permission to reach it.

**See the settings.** Look for `Storage Driver`, `Cgroup Driver`, `Default Runtime` and `Live Restore Enabled`.

```bash
docker info
```

**List the containers.**

```bash
docker ps
```

Shortened output:

```text
CONTAINER ID   IMAGE                  STATUS      NAMES
05b60b3a8145   kindest/node:v1.37.0   Up 2 days   multinodes-cluster-worker
aae378df4bec   kindest/node:v1.37.0   Up 2 days   multinodes-cluster-control-plane
4f2efa916120   kindest/node:v1.37.0   Up 2 days   multinodes-cluster-worker2
```

You see the three **nodes**, but none of the Pods. Docker does not know about them, because they belong to the containerd *inside* each node.

**List the images.** These are only the images in Docker's own store.

```bash
docker images
```

### Part B: containerd, inside a node

**Open a shell on a node.** With kind, a node is a container, so this works:

```bash
docker exec -it multinodes-cluster-worker2 bash
```

On a cloud node you would use SSH or your provider's session tool, and put `sudo` before the commands. Run the rest of this part inside the node.

**Check the versions.**

```bash
containerd --version
```

```bash
ctr version
```

`containerd --version` only reads the program file. `ctr version` also asks the running daemon, so it proves that containerd is answering.

**Ask through CRI.**

```bash
crictl version
```

```text
Version:  0.1.0
RuntimeName:  containerd
RuntimeVersion:  v2.3.4
RuntimeApiVersion:  v1
```

**Check the runtime's health.** The output is long. The important part is `conditions`:

```bash
crictl info | grep -A 14 '"conditions"'
```

```text
    "conditions": [
      {
        "message": "",
        "reason": "",
        "status": true,
        "type": "RuntimeReady"
      },
      {
        "message": "",
        "reason": "",
        "status": true,
        "type": "NetworkReady"
      },
```

If `NetworkReady` is `false`, the CNI plugin is the first suspect, and the node usually shows `NotReady`.

**List containers.**

```bash
crictl ps
```

Shortened output:

```text
CONTAINER       STATE     NAME              ATTEMPT   POD
0b1ae2d07e4ce   Running   nginx-container   5         nginx-deployment-b6575f867-5k2hp
0571b0dc7669d   Running   kube-proxy        24        kube-proxy-4cb2n
```

Here are the Pods that `docker ps` could not see. `ATTEMPT` counts how many times the container was recreated in its Pod, so a high number can mean crashes. Here it comes from restarting the computer.

**List Pods and images.**

```bash
crictl pods
```

```bash
crictl images
```

**See the containerd namespace trap for yourself.**

```bash
ctr containers ls
```

```text
CONTAINER    IMAGE    RUNTIME
```

It looks empty. Now ask for the namespace Kubernetes uses:

```bash
ctr -n k8s.io containers ls
```

All the containers appear, including the `pause` ones that `crictl ps` hides.

**Find the shims.** Compare the result with the process tree in section 3.

```bash
ps -eo pid,ppid,args --forest
```

Type `exit` to leave the node.

### Which commands help with Kubernetes problems?

| Command | Useful for Kubernetes troubleshooting? |
| --- | --- |
| `kubectl describe`, `kubectl logs` | **Always start here** |
| `crictl ps -a`, `crictl logs`, `crictl inspect` | **Yes**, when `kubectl` cannot reach the node |
| `crictl info`, `crictl pods` | **Yes**, for runtime and network health |
| `crictl images`, `crictl pull` | **Yes**, for image problems on one node |
| `ctr -n k8s.io ...` | Rarely, when containerd itself is suspect |
| `docker ps`, `docker images` | **No**, not on a containerd node. Useful for kind, to see the nodes |

## 10. A real production scenario

> The outline for this tutorial stopped at "Take an", so this scenario is my choice. The outputs in this section are examples, not captured from a cluster.

**The situation.** Your team runs a Laravel service called `payments-api`. The nodes have just moved from an old Docker-based version to containerd. After the move, one Pod keeps restarting. A colleague connects to the node, runs `docker ps`, gets `command not found`, and says "the containers are gone".

They are not gone. The tool is wrong for this node.

### Step 1: start with kubectl

```bash
kubectl get pods -n payments
```

```text
NAME                            READY   STATUS             RESTARTS   AGE
payments-api-7c9d8b6f5d-x2k4p   0/1     CrashLoopBackOff   6          9m
```

```bash
kubectl describe pod payments-api-7c9d8b6f5d-x2k4p -n payments
```

```bash
kubectl logs payments-api-7c9d8b6f5d-x2k4p -n payments --previous
```

`CrashLoopBackOff` already tells you a lot: the image was pulled and the container started, so **containerd did its job**. The application is exiting. `--previous` shows the output of the attempt that crashed. Most of the time you can stop here.

### Step 2: if kubectl cannot help, go to the node

Sometimes `kubectl logs` fails because the API server cannot reach the kubelet, or the node is `NotReady`. Connect to the node and look directly:

```bash
crictl ps -a --name payments-api
```

```text
CONTAINER       STATE    NAME           ATTEMPT   POD
9f2c41d7a8b3e   Exited   payments-api   6         payments-api-7c9d8b6f5d-x2k4p
```

```bash
crictl logs --tail 20 9f2c41d7a8b3e
```

```text
SQLSTATE[HY000] [2002] Connection refused (Host: 127.0.0.1, Port: 3306)
```

```bash
crictl inspect 9f2c41d7a8b3e | grep -E '"(exitCode|reason)"'
```

```text
    "exitCode": 1,
    "reason": "Error",
```

| Exit code | Usual meaning |
| --- | --- |
| 0 | Finished normally. A server should not do this |
| 1 | The application reported an error |
| 126 or 127 | The command cannot be run, or was not found |
| 137 | Killed, often because it used too much memory (`OOMKilled`) |
| 143 | Asked to stop, and did |

### Step 3: find the cause and fix it in the right place

The application is trying to reach MySQL on `127.0.0.1`, which is Laravel's usual default. Inside a Pod, that address means the Pod itself. The `DB_HOST` setting is missing.

Fix the Deployment, **not the container**:

```bash
kubectl set env deployment/payments-api DB_HOST=mysql.payments.svc.cluster.local -n payments
```

In a real project, make the same change in Git, so that the next release does not undo it. Restarting or editing the container with `crictl` would achieve nothing, because the kubelet would start it again with the same settings.

### Step 4: if the whole node is unhealthy

When every Pod on one node has trouble, work down the chain from section 4:

```bash
systemctl status kubelet containerd
```

```bash
crictl info
```

```bash
journalctl -u kubelet --since "10 min ago"
```

```bash
journalctl -u containerd --since "10 min ago"
```

| What you find | Likely cause |
| --- | --- |
| `crictl` cannot connect | containerd is stopped, or the endpoint is wrong |
| `NetworkReady` is `false` | The CNI plugin is missing or broken |
| Image pull errors | Registry login, DNS or firewall on that node |
| The kubelet reports an unknown CRI service | containerd's CRI plugin is turned off |

For the last row, look for `disabled_plugins = ["cri"]` in `/etc/containerd/config.toml`. The containerd package from Docker's repository has shipped with that line, because Docker does not need CRI.

### What else breaks when nodes leave Docker

| Old habit | What happens | Do this instead |
| --- | --- | --- |
| Pods or CI agents mount `/var/run/docker.sock` | The socket is missing, so builds fail | Use a tool that needs no Docker daemon, such as BuildKit or Buildah |
| Registry mirrors and settings in Docker's `daemon.json` | containerd ignores that file | Configure containerd's registry settings, and use `imagePullSecrets` for logins |
| A log collector expects Docker's JSON logs | The log format is different | Set the collector to the CRI format |
| Node scripts call `docker` | `command not found` | Use `crictl` |
| Images built directly on the node | Kubernetes cannot find them | Build in CI and push to a registry |

## 11. For the exam and interviews

### In the CKAD exam

- Runtimes are background knowledge. Most tasks use `kubectl`.
- **Building images is in the curriculum**, so practise `docker build`, `docker tag`, `docker save` and `docker push`. Phase 2 of the roadmap covers this.
- Inspecting nodes with `crictl` is more a topic for the administrator exam, the CKA.

### Interview questions

**"What is the difference between Docker and containerd?"**
Docker is a full platform for building and running containers. containerd is the runtime inside it, and also works alone. Kubernetes only needs the runtime, so it uses containerd directly through CRI.

**"Kubernetes removed Docker. Do we have to rebuild our images?"**
No. Only dockershim was removed. Images follow the OCI standard, so containerd runs them unchanged. I would check for `docker.sock` mounts, node scripts and log collectors instead.

**"What is the difference between CRI and OCI?"**
CRI is how the kubelet talks to the runtime. OCI defines the image format and how a low-level runtime starts a container.

**"What happens to running containers if containerd restarts?"**
They keep running, because the shim holds them. While containerd is down, the kubelet cannot start new ones.

**"How would you move a cluster from Docker to containerd?"**
Find what depends on Docker first. Then change one node at a time: cordon and drain it, switch the runtime, check it with `crictl info`, and allow Pods back. On a managed service, add a new node group and move the work across.

**For a senior role**, explain the trade-off as well as the definition. For example: "cri-dockerd buys time for a team with hard Docker dependencies, but it is one more component to patch, so I would treat it as a temporary step."

## 12. Check yourself

Answer from memory before you open each one.

<details>
<summary>1. Put these in order: runc, containerd, dockerd, shim, docker CLI.</summary>

docker CLI, dockerd, containerd, shim, runc.
</details>

<details>
<summary>2. Which of them does a containerd-based Kubernetes node not need?</summary>

The docker CLI and `dockerd`. The kubelet talks to containerd directly.
</details>

<details>
<summary>3. Why do images built with Docker run on containerd?</summary>

Both use the OCI image format, and containerd also accepts Docker's older format.
</details>

<details>
<summary>4. You run <code>ctr containers ls</code> on a busy node and see nothing. Why?</summary>

`ctr` looks in the `default` containerd namespace. Kubernetes uses `k8s.io`, so run `ctr -n k8s.io containers ls`.
</details>

<details>
<summary>5. Why should you not create containers with <code>crictl</code> on a cluster node?</summary>

The kubelet does not recognise them and can remove them. Create Pods with `kubectl`.
</details>

<details>
<summary>6. You built an image with Docker on your computer, and your kind Pod shows <code>ImagePullBackOff</code>. What did you miss?</summary>

The node's containerd has a separate image store. Load the image with `kind load docker-image`, and use a tag other than `latest`.
</details>

<details>
<summary>7. A company still wants Docker Engine as its node runtime. Is it possible?</summary>

Yes, with the cri-dockerd adapter, which it must install and maintain itself.
</details>

<details>
<summary>8. A Pod shows <code>CrashLoopBackOff</code>. Is the container runtime the first suspect?</summary>

No. The container started, so the runtime worked. Check the application with `kubectl logs --previous`.
</details>

## Read more

- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Dockershim removal FAQ](https://kubernetes.io/blog/2022/02/17/dockershim-faq/)
- [Check whether dockershim removal affects you](https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/check-if-dockershim-removal-affects-you/)
- [Debugging Kubernetes nodes with crictl](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)
- [crictl documentation](https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/crictl.md)
- [Getting started with containerd](https://github.com/containerd/containerd/blob/main/docs/getting-started.md)
- [nerdctl](https://github.com/containerd/nerdctl)
- [containerd image store with Docker Engine](https://docs.docker.com/engine/storage/containerd/)

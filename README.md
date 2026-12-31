# Kubernetes-Certified-Application-Developer-CKAD-
Kubernetes Certified Application Developer (CKAD) 

## Learning roadmap

This roadmap follows the order of the Udemy course. Tick a box when you can do the topic from memory, not just when you have watched the video.

**For each topic:** watch the lesson, do the lab without the solution, then watch the solution only if you got stuck. Redo any lab you needed help with a few days later.

### Exam at a glance

Checked on 30 December 2026. Check the [official exam page](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/) again before you book.

| Item | Detail |
| --- | --- |
| Format | Online, proctored, hands-on tasks on the command line |
| Duration | 2 hours |
| Passing score | 66% |
| Kubernetes version | v1.37 |
| Retake | One included |
| Practice exam | Two Killer.sh simulator attempts, 36 hours each (not included with CKAD-SINGLE registrations) |

| Exam domain | Weight | Main phases |
| --- | --- | --- |
| Application Environment, Configuration and Security | 25% | 2, 8 |
| Application Design and Build | 20% | 1, 2, 3, 5, 7 |
| Application Deployment | 20% | 1, 5, 9 |
| Services and Networking | 20% | 1, 6 |
| Application Observability and Maintenance | 15% | 4, 8 |

### Progress tracker

Effort is a rough guide to the size of each phase compared with the others. Fill in target dates that suit you, and move them whenever you need to.

| Phase | Focus | Effort | Target date | Done |
| --- | --- | --- | --- | --- |
| 1 | Core concepts | Large | | |
| 2 | Configuration | Large | | |
| 3 | Multi-container Pods | Small | | |
| 4 | Observability | Small | | |
| 5 | Pod design | Medium | | |
| 6 | Services and networking | Medium | | |
| 7 | State persistence | Medium | | |
| 8 | Security | Large | | |
| 9 | Exam topics to add | Medium | | |
| 10 | Exam practice | Large | | |

### Phase 1: Core concepts

**Goal:** create and inspect the basic objects quickly, using commands instead of writing YAML from scratch.

- [ ] Kubernetes architecture ([tutorial](tutorials/01-core-concepts/01-kubernetes-architecture.md))
- [ ] Docker vs containerd, and the Docker deprecation note ([tutorial](tutorials/01-core-concepts/02-docker-vs-containerd.md))
- [ ] YAML basics
- [ ] Pods: create with YAML, edit (demo, lab)
- [ ] Lab access and course setup
- [ ] ReplicationController and ReplicaSets (lab) ([tutorial](tutorials/01-core-concepts/05-replicasets.md))
- [ ] Deployments (lab)
- [ ] Namespaces (lab)
- [ ] Services and ClusterIP (lab)
- [ ] Imperative commands (lab)
- [ ] Formatting `kubectl` output, and `kubectl explain`

**Ready to move on when:** you can create a Deployment and expose it with a Service in a chosen namespace without looking anything up.

### Phase 2: Configuration

**Goal:** control how a container is built, configured, secured and scheduled.

- [ ] Define, build and modify container images (lab)
- [ ] Commands and arguments in Docker and Kubernetes (lab)
- [ ] Editing Pods and Deployments
- [ ] Environment variables
- [ ] ConfigMaps (lab)
- [ ] Secrets (lab), and encrypting Secret data at rest (demo)
- [ ] Docker security, then security contexts (lab)
- [ ] Resource requirements: requests and limits (lab)
- [ ] Service accounts (lab)
- [ ] Taints and tolerations (lab)
- [ ] Node selectors
- [ ] Node affinity (lab), and how it compares with taints and tolerations

**Ready to move on when:** you can write one Pod that uses a ConfigMap, a Secret, a security context, resource limits and a service account.

### Phase 3: Multi-container Pods

**Goal:** know when containers belong in the same Pod.

- [ ] Multi-container Pods and design patterns (lab)
- [ ] Init containers (lab)

**Ready to move on when:** you can build a Pod with an init container and a sidecar that share a volume.

### Phase 4: Observability

**Goal:** find out why an application is unhealthy.

- [ ] Readiness probes and liveness probes (lab)
- [ ] Container logging (lab)
- [ ] Monitoring and debugging applications (lab)

**Ready to move on when:** you can diagnose a broken Pod using `describe`, `logs`, `events` and `top`.

### Phase 5: Pod design

**Goal:** release new versions safely and run batch work.

- [ ] Labels, selectors and annotations (lab)
- [ ] Updating a Deployment, rolling updates and rollbacks (lab)
- [ ] Blue/green and canary deployments (lab)
- [ ] Jobs and CronJobs (lab)

**Ready to move on when:** you can roll out a bad image, roll it back, and split traffic for a canary using labels.

### Phase 6: Services and networking

**Goal:** control traffic into and between applications.

- [ ] Network policies: concepts, then developing your own (lab)
- [ ] Ingress networking and the Ingress article (labs 1 and 2)
- [ ] The rewrite-target option

**Ready to move on when:** you can write a policy that allows traffic from one app only, and an Ingress that routes two paths to two Services.

### Phase 7: State persistence

**Goal:** keep data when Pods are replaced.

- [ ] Docker storage and volume driver plugins
- [ ] Volumes in Kubernetes
- [ ] Persistent Volumes, Persistent Volume Claims, and using PVCs in Pods (quiz, lab)
- [ ] Storage classes (lab)
- [ ] StatefulSets, headless Services and storage in StatefulSets

The course includes a note on optional topics just before storage classes. Read it first to decide how deep to go on the last two items.

**Ready to move on when:** you can create a PVC, mount it in a Pod, delete the Pod and show that the data is still there.

### Phase 8: Security

**Goal:** understand how a request to the cluster is authenticated, authorized and admitted, and how Kubernetes is extended.

- [ ] Security primitives and authentication, including the basic authentication article and updates
- [ ] KubeConfig (lab)
- [ ] API groups and authorization
- [ ] Role-based access control (lab)
- [ ] Cluster roles (lab)
- [ ] Admission controllers (lab)
- [ ] Validating and mutating admission controllers (lab)
- [ ] API versions and deprecations (lab)
- [ ] Custom Resource Definitions (lab)
- [ ] Custom controllers and the Operator Framework

**Ready to move on when:** you can give a service account limited access and prove it with `kubectl auth can-i`.

### Phase 9: Exam topics to add

The official curriculum names the first four of these, but they do not appear by name in the course topic list this roadmap was built from. Check whether a later course section or another lesson covers them. If not, use the linked docs.

- [ ] [Helm](https://helm.sh/docs/intro/using_helm/): find, install, upgrade, roll back and uninstall a chart
- [ ] [Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/): bases, overlays and `kubectl apply -k`
- [ ] [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/): when to use one instead of a Deployment
- [ ] [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/), together with [limit ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)
- [ ] Useful extra: [startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) and [`kubectl debug`](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)

### Phase 10: Exam practice

**Goal:** solve tasks accurately under time pressure.

- [ ] Redo every lab you needed the solution for
- [ ] Practise finding examples quickly in the [resources allowed in the exam](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed#certified-kubernetes-administrator-cka-and-certified-kubernetes-application-developer-ckad)
- [ ] Read the [official exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/tips-cka-and-ckad)
- [ ] Take the first Killer.sh attempt with a 2-hour timer, then review every mistake
- [ ] Revise your weakest exam domain
- [ ] Take the second Killer.sh attempt

### Commands to practise from day one

```bash
# Generate YAML instead of writing it by hand
kubectl run web --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml

# Expose, configure and update
kubectl expose deployment web --port=80
kubectl create configmap app-config --from-literal=MODE=dev
kubectl set image deployment/web nginx=nginx:alpine
kubectl rollout undo deployment/web

# Look up fields and investigate problems
kubectl explain pod.spec.containers.livenessProbe
kubectl describe pod web
kubectl logs web --previous
kubectl get events --sort-by=.metadata.creationTimestamp

# Work in one namespace without typing -n each time
kubectl config set-context --current --namespace=dev
```

### References

- [Official CKAD curriculum (PDF)](https://github.com/cncf/curriculum/blob/master/CKAD_Curriculum.pdf)
- [Linux Foundation exam FAQ](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

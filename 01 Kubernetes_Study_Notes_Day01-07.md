# Kubernetes Zoom Class: Study Notes, Days 01 to 07

**Session title:** Kubernetes class, AI Summary Day-01 to Day-07 (the summaries carry no formal course name)
**Scope:** Production YAML, architecture, lab build, kubectl, Pods, YAML, resources and QoS, Deployments, Services, scaling and deployment strategies

> [!NOTE]
> **How to read this:** Callouts marked **Correction** flag places where the AI summary is oversimplified or inaccurate. In an exam or interview, use the corrected version.

---

## Contents

- [📌 One-Page Overview](#-one-page-overview)
- [1. Kubernetes Background and OpenShift](#1-kubernetes-background-and-openshift)
- [2. Cluster Roles and Core Components](#2-cluster-roles-and-core-components)
- [3. How a Workload Starts](#3-how-a-workload-starts)
- [4. Stacked vs External etcd](#4-stacked-vs-external-etcd)
- [5. Lab Network and Gateway](#5-lab-network-and-gateway)
- [6. Install, Initialize and Join](#6-install-initialize-and-join)
- [7. Exploring the Cluster](#7-exploring-the-cluster)
- [8. Pods: Creation, Multi-Container and Deletion](#8-pods-creation-multi-container-and-deletion)
- [9. Imperative vs Declarative, YAML and `apply`](#9-imperative-vs-declarative-yaml-and-apply)
- [10. Labels and Selectors](#10-labels-and-selectors)
- [11. Requests, Limits and QoS](#11-requests-limits-and-qos)
- [12. Metrics Server](#12-metrics-server)
- [13. Deployments and ReplicaSets](#13-deployments-and-replicasets)
- [14. Services, Endpoints and kube-proxy](#14-services-endpoints-and-kube-proxy)
- [15. Troubleshooting Service Networking](#15-troubleshooting-service-networking)
- [16. Scaling: Manual and HPA](#16-scaling-manual-and-hpa)
- [17. Deployment Strategies](#17-deployment-strategies)
- [18. YAML in Four Tiers](#18-yaml-in-four-tiers)
- [🚀 Next Steps & Class Questions](#-next-steps--class-questions)

---

## 📌 One-Page Overview

### Top 5 Core Takeaways

1. The **control plane** decides and records; **worker nodes** run the workloads, and everything talks through the **API server**.
2. You declare **desired state** in YAML, and controllers keep working to make the actual state match it.
3. **Requests** drive scheduling, **limits** cap usage, and together they set the Pod's **QoS class**.
4. Run applications through **Deployments** and reach them through **Services**, because Pods are disposable and their IPs change.
5. **HPA** changes the number of replicas based on metrics, while the **deployment strategy** controls how a new version reaches users.

### Key Commands / Concepts Cheat Sheet

| Task | Command / Concept |
|---|---|
| Create control plane | `sudo kubeadm init --apiserver-advertise-address=<ip> --pod-network-cidr=<cidr>` |
| New worker join command | `kubeadm token create --print-join-command` |
| Node overview | `kubectl get nodes -o wide` |
| Node detail | `kubectl describe node <name>` |
| Resource types / CRDs | `kubectl api-resources`, `kubectl get crds` |
| Built-in docs | `kubectl explain pod.spec.containers` |
| Quick Pod | `kubectl run nginx --image=nginx` |
| Declarative change | `kubectl apply -f file.yaml` |
| Preview a change | `kubectl diff -f file.yaml` |
| Logs (multi-container) | `kubectl logs <pod> -c <container>` |
| Filter by label | `kubectl get pods -l 'env in (dev,test)'` |
| Usage metrics | `kubectl top nodes`, `kubectl top pods` |
| Service check | `kubectl describe svc <name>`, `kubectl get endpointslices` |
| Manual scale | `kubectl scale deployment <name> --replicas=5` |
| Autoscaling | `kubectl get hpa`, `kubectl describe hpa <name>` |
| Rollout control | `kubectl rollout status / history / undo deployment/<name>` |

### Topic Map

```mermaid
mindmap
  root((Kubernetes))
    Foundations
      Architecture
      etcd topology
    Lab
      Gateway NAT
      kubeadm and CRI-O
      Calico
    Workloads
      Pods
      YAML and apply
      Labels
      QoS
    Operations
      Metrics
      Deployments
      Services
      Scaling
      Release strategies
```

---

## 1. Kubernetes Background and OpenShift

**Kubernetes (K8s)** is an open-source **container orchestrator**: it decides where containers run, restarts failed ones, scales them and connects them.

**Analogy:** containers are musicians, and Kubernetes is the conductor who makes sure the right players are on stage.

- **Origin:** Google built internal orchestrators called **Borg** and later **Omega**, and their lessons shaped Kubernetes.
- **Open source:** Google released it in 2014 and donated it to the **CNCF** in 2015, giving it vendor-neutral governance.
- **Name:** Greek for **helmsman**. The project's internal codename referenced a Star Trek character (Seven of Nine), a nod to Borg.
- **Why it matters:** the same API works on laptops, data centres and clouds.

| Aspect | Kubernetes | OpenShift |
|---|---|---|
| What it is | Upstream orchestrator | Red Hat platform built on Kubernetes |
| Dashboard / monitoring | Add them yourself | Included |
| CLI | `kubectl` | `oc` (also accepts `kubectl`-style commands) |
| Security defaults | More open | Stricter by default |
| Learn order | First | Second |

> [!TIP]
> **Key Insight:** OpenShift is Kubernetes plus opinions and tooling. Learn the engine before the car.

### A. Diagram

```mermaid
flowchart TD
  B[Borg] --> O[Omega]
  O --> K[Kubernetes open sourced 2014]
  K --> C[Donated to CNCF 2015]
  K --> OS[OpenShift builds on it]
```

### B. Blueprint Card

```text
+--------------------------------------------------+
| KUBERNETES AT A GLANCE                           |
| Lineage : Borg -> Omega -> Kubernetes            |
| Steward : CNCF (since 2015)                      |
| Meaning : Helmsman                               |
| Stack   : OpenShift = Kubernetes + platform tools|
+--------------------------------------------------+
```

### Active Recall

1. Why learn Kubernetes before OpenShift?
2. Your company wants built-in monitoring and a web console with vendor support. Which fits?

<details><summary>Click to reveal answers</summary>

1. OpenShift's core is Kubernetes, so its resources and commands rest on the same concepts.
2. OpenShift.

</details>

---

## 2. Cluster Roles and Core Components

A **cluster** is a set of machines (**nodes**). You send instructions to the **control plane**, and it coordinates the workers so you do not manage each one by hand.

**Analogy:** an airport. The control tower (control plane) directs, and the runways (workers) do the flying.

| Component | Runs on | Job | Analogy |
|---|---|---|---|
| **kube-apiserver** | Control plane | Front door for all cluster communication | Reception desk |
| **etcd** | Control plane or external | Key-value store of all cluster state | Official ledger |
| **kube-scheduler** | Control plane | Picks a node for each unassigned Pod | Seat allocator |
| **kube-controller-manager** | Control plane | Loops that enforce desired state | Thermostat |
| **kubelet** | Every node | Runs assigned Pods, reports health | Site supervisor |
| **Container runtime** | Every node | Pulls images, runs containers (CRI-O here) | Engine |
| **kube-proxy** | Every node | Programs Service routing rules | Route table manager |
| **CNI plugin** | Every node | Pod IPs and Pod-to-Pod networking (Calico here) | Cabling and IPAM |

- **Only the API server talks to etcd.** Every other component goes through the API server.
- **Back up etcd regularly**, and test the restore.

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save /var/backups/etcd.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

> [!WARNING]
> **Correction:** The scheduler does not simply pick the node with the most free resources. It first **filters** out unsuitable nodes, then **scores** the rest. One default score favours less *requested* (not less *used*) capacity.

> [!TIP]
> **Key Insight:** Controllers run a loop: observe, compare with desired state, act, repeat.

### A. Diagram

```mermaid
flowchart TD
  U[kubectl] --> A[API server]
  A <--> E[(etcd)]
  S[Scheduler] <--> A
  C[Controller manager] <--> A
  A <--> K[kubelet on worker]
  A <--> P[kube-proxy on worker]
  K --> R[CRI-O runtime]
  R --> Pod[Pods]
```

### B. Blueprint Card

```text
+------------------ CONTROL PLANE ------------------+
|  [API SERVER] <--> [ETCD]                         |
|   ^       ^                                       |
|  [SCHEDULER] [CONTROLLER MANAGER]                 |
+-----------------------|---------------------------+
                        | HTTPS
        +---------------+---------------+
        |           WORKER NODE         |
        | kubelet | kube-proxy | CRI-O  |
        |      [Pod] [Pod] [Pod]        |
        +-------------------------------+
```

<img width="839" height="700" alt="image" src="https://github.com/user-attachments/assets/f210651d-ee12-49b8-9214-05e15f3fafee" />


### Active Recall

1. A Deployment wants 3 Pods but only 2 exist. Who notices?
2. Which component is the only one that reads and writes etcd directly?
3. What does the kubelet report?

<details><summary>Click to reveal answers</summary>

1. A controller (the ReplicaSet controller) in the controller manager.
2. The API server.
3. Node health and capacity, plus the status of Pods on that node.

</details>

---

## 3. How a Workload Starts

1. You run `kubectl` on your machine, which sends a request to the API server.
2. The API server performs **authentication** (who are you?), **authorization** (what may you do?) and **admission control** (is this object acceptable, or should it be modified?).
3. The object is stored in etcd. The Pod is **Pending**.
4. The **scheduler** selects a node and records the assignment through the API server.
5. That node's **kubelet** sees the assignment.
6. The **runtime** pulls the image, and the **CNI** wires up the Pod network and assigns an IP.
7. Containers start, and the kubelet reports status back.
8. **kube-proxy** programs rules so Services can reach the Pod.

| Tool | Purpose |
|---|---|
| `kubeadm` | Create, join and upgrade the cluster (infrastructure level) |
| `kubectl` | Talk to the API server to manage resources |

> [!TIP]
> **Key Insight:** Components do not push work to each other directly. They **watch** the API server and react.

### A. Diagram

```mermaid
sequenceDiagram
  participant U as kubectl
  participant A as API server
  participant E as etcd
  participant S as Scheduler
  participant K as kubelet
  participant R as Runtime and CNI
  U->>A: Create Pod
  A->>A: AuthN, AuthZ, admission
  A->>E: Store (Pending)
  S->>A: Bind Pod to node
  A-->>K: Watch event
  K->>R: Set up network, pull image, start
  K->>A: Status Running
```

### B. Blueprint Card

```text
REQUEST -> CHECK -> STORE -> SCHEDULE -> NETWORK + PULL -> RUN -> REPORT
kubectl    API      etcd     scheduler    CNI + CRI-O      node   kubelet
```

### Active Recall

1. A Pod stays `Pending`. Which step has most likely not completed?
2. What is the difference between authentication and authorization?

<details><summary>Click to reveal answers</summary>

1. Scheduling. Check `kubectl describe pod` events for insufficient CPU or memory, taints or affinity rules.
2. Authentication proves identity. Authorization decides permitted actions.

</details>

---

## 4. Stacked vs External etcd

| Aspect | Stacked etcd | External etcd |
|---|---|---|
| Location | On control-plane nodes | Separate etcd cluster |
| Complexity | Simpler | More machines and certificates |
| Failure coupling | Losing a node loses API server and an etcd member together | Failures are isolated |
| Use | Learning, and many HA production clusters | Larger or stricter production setups |

- **Quorum:** a majority of members, `floor(n/2) + 1`, must agree.
- **Ports:** `2379` for client traffic, `2380` for member-to-member (peer) traffic.
- **Class plan:** start stacked, move to external later.

| Members | Quorum | Failures tolerated |
|---|---|---|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

> [!WARNING]
> **Correction:** Stacked etcd is not only for labs. With **three or more control-plane nodes** it is a valid HA design and the kubeadm default topology. A **single** manager is the real single point of failure.

> [!TIP]
> **Key Insight:** Use odd numbers. A fourth member adds cost but no extra fault tolerance.

### A. Diagram

```mermaid
flowchart TD
  subgraph Stacked
    M1[Control plane 1 plus etcd]
    M2[Control plane 2 plus etcd]
    M3[Control plane 3 plus etcd]
  end
  subgraph External
    CP[Control plane nodes] -->|port 2379| E1[etcd 1]
    E1 <-->|port 2380| E2[etcd 2]
    E2 <-->|port 2380| E3[etcd 3]
  end
```

### B. Blueprint Card

```text
STACKED : [API + etcd] [API + etcd] [API + etcd]

EXTERNAL: [API] [API] ---2379---> [etcd]<-2380->[etcd]<-2380->[etcd]

RULE    : 3 members survive 1 loss, 5 survive 2
```

### Active Recall

1. A 3-member etcd cluster loses 2 members. What happens?
2. Which port does the API server use to reach etcd?

<details><summary>Click to reveal answers</summary>

1. Quorum is lost, so writes stop. Running containers keep running, but the cluster cannot be changed reliably.
2. 2379.

</details>

---

## 5. Lab Network and Gateway

Four VMs from the same **Ubuntu Server 26.04** ISO. Only the gateway faces the internet.

| VM | Adapters | Internal IP | RAM / CPU |
|---|---|---|---|
| Gateway | NAT (DHCP) + host-only (static) | 10.0.0.199 | 2 GB / 2 |
| Manager | Host-only | 10.0.0.101 | 4 GB+ / 2 |
| Worker 1 | Host-only | 10.0.0.1 | 2 to 3 GB / 2 |
| Worker 2 | Host-only | 10.0.0.2 | 2 to 3 GB / 2 |

- Manager and workers use `10.0.0.199` as their **default gateway**.
- If the hypervisor NAT gives no internet, try **bridged** mode on the external adapter.
- During OS install, confirm the **mirror test passes**, then take a **snapshot**.
- A hosted **playground** is an option if your laptop lacks resources. **EKS** is not in the syllabus.

> [!CAUTION]
> **Production Alert:** Hypervisors often reserve `.1` on a host-only subnet for the host adapter. Check before giving Worker 1 `10.0.0.1`.

> [!NOTE]
> **Your lab differs from the class:** your gateway is `10.0.0.2`, your manager `10.0.0.130` and your workers `.131` / `.132`. Keep your addressing: the class's Worker 2 IP would collide with your gateway.

### Gateway Configuration

Check real interface names first with `ip -br a`.

```bash
PUB=enp0s3   # internet-facing: change to yours
PRIV=enp0s8  # internal: change to yours

echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-gateway.conf
sudo sysctl --system

sudo iptables -t nat -A POSTROUTING -o $PUB -j MASQUERADE
sudo iptables -A FORWARD -i $PRIV -o $PUB -j ACCEPT
sudo iptables -A FORWARD -i $PUB -o $PRIV -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

sudo apt install -y iptables-persistent
sudo netfilter-persistent save
```

Static IP example for a node (`/etc/netplan/01-lab.yaml`):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses: [10.0.0.101/24]
      routes:
        - to: default
          via: 10.0.0.199
      nameservers:
        addresses: [8.8.8.8]
```

> [!TIP]
> **Key Insight:** Naming a VM "gateway" does nothing. **Forwarding plus NAT** makes it one, and it must stay powered on while nodes need the internet.

### A. Diagram

```mermaid
flowchart TD
  I((Internet)) --- G[Gateway 10.0.0.199]
  G --- N{{Host-only 10.0.0.0/24}}
  N --- M[Manager .101]
  N --- W1[Worker 1 .1]
  N --- W2[Worker 2 .2]
```

### B. Blueprint Card

```text
INTERNET -- [NAT NIC | GATEWAY | HOST-ONLY NIC 10.0.0.199]
                                     |
                 +-------------------+------------------+
              MANAGER .101      WORKER1 .1         WORKER2 .2
CHECKLIST: ip_forward=1 | MASQUERADE | rules saved | snapshot
```

### Active Recall

1. Nodes can ping the gateway but not the internet. Name two things to check.
2. Why do NAT rules vanish after a reboot?

<details><summary>Click to reveal answers</summary>

1. `ip_forward`, the MASQUERADE rule, interface names, FORWARD policy, and the node's default route.
2. iptables rules live in memory until saved, for example with `iptables-persistent`.

</details>

---

## 6. Install, Initialize and Join

### Prerequisites (all cluster nodes)

- Linux, at least **2 GB RAM** and **2 CPUs** (the CPU minimum matters on the control plane).
- Full network connectivity, **unique hostname**, IP, MAC and `product_uuid`.
- Required ports free and open, such as `6443` for the API server.
- **Swap disabled**, which is the kubeadm default expectation.

```bash
sudo swapoff -a                          # temporary
sudo sed -i '/\sswap\s/ s/^/#/' /etc/fstab   # permanent

printf 'overlay\nbr_netfilter\n' | sudo tee /etc/modules-load.d/k8s.conf
sudo modprobe overlay && sudo modprobe br_netfilter
printf 'net.ipv4.ip_forward=1\nnet.bridge.bridge-nf-call-iptables=1\n' | sudo tee /etc/sysctl.d/k8s.conf
sudo sysctl --system
```

### Install CRI-O and Kubernetes 1.36 (all nodes)

```bash
V=v1.36
sudo apt-get update && sudo apt-get install -y curl gpg
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/$V/deb/Release.key |
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes.gpg] https://pkgs.k8s.io/core:/stable:/$V/deb/ /" |
  sudo tee /etc/apt/sources.list.d/kubernetes.list

curl -fsSL https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$V/deb/Release.key |
  sudo gpg --dearmor -o /etc/apt/keyrings/cri-o.gpg
echo "deb [signed-by=/etc/apt/keyrings/cri-o.gpg] https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$V/deb/ /" |
  sudo tee /etc/apt/sources.list.d/cri-o.list

sudo apt-get update
sudo apt-get install -y cri-o kubelet kubeadm kubectl   # workers may omit kubectl
sudo apt-mark hold cri-o kubelet kubeadm kubectl
sudo systemctl enable --now crio kubelet
```

> [!TIP]
> **Key Insight:** Packages only **prepare** a machine. `kubeadm init` creates the cluster.

### Initialize (manager only)

```bash
sudo kubeadm init \
  --apiserver-advertise-address=10.0.0.101 \
  --pod-network-cidr=172.17.0.0/16

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/calico.yaml
```

> [!CAUTION]
> **Production Alert:** `172.17.0.0/16` is Docker's default bridge range. It works if Docker is absent, but pick a non-overlapping CIDR in real environments.

> [!CAUTION]
> **Production Alert:** `admin.conf` grants **full cluster access**. Never share it or commit it to Git.

| Network | Meaning | Lab example |
|---|---|---|
| **Underlay** | Real network between nodes | 10.0.0.0/24 |
| **Overlay** | Pod network built on top | 172.17.0.0/16 |

### Join Workers and Verify

```bash
# manager
kubeadm token create --print-join-command
# worker: run the printed command with sudo
sudo kubeadm join 10.0.0.101:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
# manager
kubectl get nodes
kubectl get pods -n kube-system
```

- Join tokens expire after **24 hours** by default.
- Nodes show `NotReady` until the CNI is working.
- Class task: share a screenshot of Ready nodes and Running Pods in the WhatsApp group.

### A. Diagram

```mermaid
flowchart TD
  P[Prepare all nodes] --> I[Install CRI-O and tools]
  I --> Init[kubeadm init on manager]
  Init --> Cfg[Copy kubeconfig]
  Cfg --> CNI[Apply Calico]
  CNI --> J[kubeadm join on workers]
  J --> V{All Ready?}
  V -->|Yes| Done[Cluster usable]
  V -->|No| T[Check kubelet logs and CNI Pods]
```

### B. Blueprint Card

```text
ALL NODES : swap off -> modules/sysctl -> CRI-O + kubelet + kubeadm
MANAGER   : init -> kubeconfig -> Calico
WORKERS   : join
VERIFY    : get nodes (Ready) | get pods -n kube-system (Running)
DEBUG     : journalctl -u kubelet -f
```

### Active Recall

1. The join command from yesterday morning fails today. What do you do?
2. Nodes are `NotReady` right after `init`. Most likely cause?

<details><summary>Click to reveal answers</summary>

1. If older than 24 hours, run `kubeadm token create --print-join-command`.
2. No CNI plugin installed yet.

</details>

---

## 7. Exploring the Cluster

```bash
kubectl get nodes -o wide          # IPs, OS, kernel, runtime
kubectl describe node <node>       # labels, conditions, capacity, allocatable
kubectl api-resources              # types, short names, API version, namespaced?
kubectl get crds | grep calico     # filter custom resources
kubectl get crds > crds.txt        # save to a file
kubectl explain pod.spec.containers
kubectl -n kube-system get cm kubeadm-config -o yaml   # podSubnet, etcd settings
```

- **Labels** identify and group objects. **Annotations** hold extra metadata that selectors cannot use.
- **Native resources** ship with Kubernetes. **CRDs** (CustomResourceDefinitions) add new types, often through plugins.
- **Node conditions:** `Ready`, `MemoryPressure`, `DiskPressure`, `PIDPressure`.
- **`kubectl explain`** shows fields and whether they are required. If a Pod field is immutable, delete and recreate the Pod.
- An **etcd Pod** in `kube-system` indicates local etcd. With external etcd there is none.

> [!WARNING]
> **Correction:** Annotations are not only "for humans". Tools and controllers read them constantly.

### Capacity vs Allocatable

```text
Allocatable = Capacity - kube-reserved - system-reserved - eviction threshold
```

| Term | Meaning |
|---|---|
| **Capacity** | Total machine resources |
| **Allocatable** | What Pods may request |
| **Reserved** | OS, kubelet and runtime overhead |
| **Eviction threshold** | Safety margin that triggers Pod eviction |
| **Pod overhead** | Extra cost of the Pod sandbox (set by a RuntimeClass), counted in scheduling |

> [!WARNING]
> **Correction:** The "80%" eviction level was a class example. The default hard threshold for memory is `memory.available<100Mi`. Workloads *consume* allocatable; they are not a reservation subtracted from it.

### Access from the Gateway

```bash
# install kubectl on the gateway (same pkgs.k8s.io repo), then:
mkdir -p ~/.kube
scp user@10.0.0.101:~/.kube/config ~/.kube/config
chmod 600 ~/.kube/config
kubectl get nodes
kubectl config get-contexts       # one file can hold several clusters
```

### A. Diagram

```mermaid
flowchart TD
  Cap[Capacity] --> R1[minus system reserved]
  R1 --> R2[minus kube reserved]
  R2 --> R3[minus eviction threshold]
  R3 --> Al[Allocatable for Pods]
  Admin[Gateway kubectl plus kubeconfig] -->|HTTPS 6443| API[API server]
```

### B. Blueprint Card

```text
+------------- NODE CAPACITY -------------+
| system | kube | eviction | ALLOCATABLE  |
+-----------------------------------------+
GATEWAY ACCESS = kubectl + kubeconfig + route to :6443 (no SSH needed)
```

### Active Recall

1. A 4 GiB node cannot schedule 4 GiB of requests. Why?
2. What two things does the gateway need to manage the cluster?

<details><summary>Click to reveal answers</summary>

1. Allocatable is smaller than capacity.
2. `kubectl` and a valid kubeconfig (plus network reachability to the API server).

</details>

---

## 8. Pods: Creation, Multi-Container and Deletion

A **Pod** is the smallest deployable unit. Containers run inside it, and the **Pod** owns the IP.

**Analogy:** a Pod is a flat, and containers are flatmates sharing one address and one set of ports.

```bash
kubectl run nginx --image=nginx --port=80
kubectl get pod nginx -w
kubectl get pod nginx -o wide     # Pod IP and node
curl <pod-ip>                     # works from a cluster machine
kubectl describe pod nginx        # events: what Kubernetes did
kubectl logs nginx                # output: what the application did
```

| | `describe` events | `logs` |
|---|---|---|
| Answers | How did Kubernetes handle it? | What is the app saying? |
| Use for | Pending, image pull errors | Crashes, app errors |

- Usual practice is **one container per Pod** and one main process per container.
- Containers in a Pod share the **IP**, so they cannot bind the same port.
- Images are pulled **one at a time** by default.
- **Separate Pods** let Nginx scale without also scaling the database. **Affinity** can still place them on the same node.
- Multi-container Pods suit tightly coupled helpers, such as **sidecars**.

### Deletion Lifecycle

1. You delete the Pod, and the API server sets a deletion timestamp (`Terminating`).
2. In parallel, the Pod is removed from Service endpoints, so new traffic stops.
3. The kubelet runs any `preStop` hook, then has the runtime send **SIGTERM**.
4. The process gets a **grace period** (default **30 s**, `terminationGracePeriodSeconds`).
5. If still running, it gets **SIGKILL**.
6. The network is torn down, the IP released, and the object removed.

> [!CAUTION]
> **Production Alert:** Endpoint updates and SIGTERM happen **concurrently**, so a few requests can still arrive. A short `preStop` sleep helps. It counts inside the grace period.

### A. Diagram

```mermaid
flowchart TD
  D[Delete Pod] --> T[Marked Terminating]
  T --> EP[Removed from endpoints]
  T --> PS[preStop hook]
  PS --> ST[SIGTERM]
  ST --> Q{Exited in grace period?}
  Q -->|Yes| C[Release IP and remove]
  Q -->|No| K[SIGKILL]
  K --> C
```

### B. Blueprint Card

```text
CREATE : Pending -> ContainerCreating -> Running
DELETE : Running -> Terminating -> preStop -> SIGTERM -(30s)-> SIGKILL -> gone
POD    : 1 IP | shared ports | 1+ containers
```

### Active Recall

1. Two containers in one Pod both listen on port 80. What happens?
2. An app needs 60 s to drain connections. What do you change?
3. What does the kubelet do when a Pod is deleted?

<details><summary>Click to reveal answers</summary>

1. The second cannot bind the port and typically fails.
2. Raise `terminationGracePeriodSeconds` above 60 and handle SIGTERM in the app.
3. It runs hooks, stops containers with SIGTERM (then SIGKILL if needed), cleans up and reports completion.

</details>

---

## 9. Imperative vs Declarative, YAML and `apply`

| | Imperative | Declarative |
|---|---|---|
| You say | "Do this now" | "This is what should exist" |
| Example | `kubectl run`, `kubectl scale` | `kubectl apply -f` |
| History | Hard to track | Git reviewable |
| Best for | Learning, quick tests | Production |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app.kubernetes.io/name: web
spec:
  containers:
    - name: nginx
      image: nginx:1.29
    - name: helper
      image: busybox:1.37
      command: ["sh", "-c", "while true; do date; sleep 10; done"]
---
apiVersion: v1
kind: Pod
metadata:
  name: cache
spec:
  containers:
    - name: redis
      image: redis:8
```

```bash
kubectl apply -f pods.yaml
kubectl logs web -c helper
kubectl get pod web -o yaml       # live object
kubectl delete -f pods.yaml       # deletes EVERYTHING in the file
kubectl run web --image=nginx --dry-run=client -o yaml > pod.yaml
```

| | `kubectl create -f` | `kubectl apply -f` |
|---|---|---|
| New object | Creates | Creates |
| Existing object | Fails with "already exists" | Updates permitted fields |
| Records last-applied | No (unless `--save-config`) | Yes, in an annotation |

**How `apply` decides:** a **three-way comparison** between your new file, the **last applied** configuration and the **live object**. That is how it knows you removed a field on purpose, while leaving Kubernetes-added values (node, IP, status) alone.

**GitOps:** tools such as **Argo CD** compare Git with the cluster and can restore drift (when self-heal is enabled).

> [!TIP]
> **Key Insight:** Git is the source of truth; the cluster is its running copy.

> [!CAUTION]
> **Production Alert:** Do not mix `kubectl edit` or `scale` with `apply`. The next apply can silently overwrite the manual change.

### A. Diagram

```mermaid
flowchart TD
  G[YAML in Git] --> A[kubectl apply or Argo CD]
  L[Last applied] --> M{Compare}
  V[Live object] --> M
  A --> M
  M --> P[Patch cluster]
```

### B. Blueprint Card

```text
NEW FILE + LAST-APPLIED + LIVE OBJECT => PATCH
create = one-time birth     apply = ongoing care
---    = separates resources inside one file
```

### Active Recall

1. How does `kubectl apply` handle a change to a YAML file?
2. You ran `create -f`, edited the file and ran `create -f` again. Result?

<details><summary>Click to reveal answers</summary>

1. It compares the file with the last applied and live configurations, then patches the changes that are allowed. Immutable field changes are rejected.
2. An "already exists" error.

</details>

---

## 10. Labels and Selectors

**Labels** are key-value tags. **Selectors** find objects by those tags. **Analogy:** luggage tags that let you pull every bag for one flight.

```yaml
metadata:
  labels:
    app.kubernetes.io/name: mysql
    app.kubernetes.io/instance: mysql-prod
    app.kubernetes.io/version: "8.4"
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: shop
    app.kubernetes.io/managed-by: helm
    environment: prod
```

```bash
kubectl get pods --show-labels
kubectl get pods -L environment                 # label as a column
kubectl get pods -l environment=prod            # equality
kubectl get pods -l environment!=prod           # inequality
kubectl get pods -l 'environment in (dev,qa)'   # set based
kubectl delete pods -l client=acme
```

> [!CAUTION]
> **Production Alert:** Run the same selector with `get` **before** `delete`. A broad selector can remove far more than intended.

### A. Diagram

```mermaid
flowchart TD
  S[Selector env=prod] --> P1[Pod A env=prod matched]
  S --> P2[Pod B env=prod matched]
  S -.-> P3[Pod C env=dev ignored]
```

### B. Blueprint Card

```text
LABEL    : key=value on an object
SELECTOR : =   !=   in   notin   exists
USED BY  : kubectl filters | Services | ReplicaSets | affinity
```

### Active Recall

1. How can labels be used to select Pods for deletion?
2. Which selector matches both `dev` and `qa`?

<details><summary>Click to reveal answers</summary>

1. `kubectl delete pods -l key=value`, after previewing with `kubectl get pods -l key=value`.
2. `environment in (dev,qa)`.

</details>

---

## 11. Requests, Limits and QoS

- **Request:** what the scheduler **reserves** for the container.
- **Limit:** the **ceiling** the container may use.

**Analogy:** request is your booked seat; limit is how far you may stretch.

| QoS class | How it is assigned | Under node pressure | Suits |
|---|---|---|---|
| **BestEffort** | No requests or limits anywhere | Usually evicted first | Dev, test, non-urgent jobs |
| **Burstable** | At least one request or limit, but not Guaranteed | Usually next | Variable, important apps |
| **Guaranteed** | Every container has CPU and memory limits, and requests equal them | Usually last | Mission-critical, time-sensitive |

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"   # memory request = limit, CPU flexible (still Burstable)
```

| | Memory | CPU |
|---|---|---|
| Type | Non-compressible | Compressible |
| Over limit | **OOMKilled**, exit **137**, container restarted per `restartPolicy` | **Throttled**, not killed |
| Symptom | Restarts, `CrashLoopBackOff` | Higher latency |

- The **scheduler checks requests, not limits**.
- CPU limits can throttle even when the node has idle CPU.
- The instructor's rule of thumb is a limit-to-request ratio of about **1x to 2x**, to avoid over-packing nodes.

> [!WARNING]
> **Correction:** Eviction order is not decided by QoS class alone. The kubelet considers whether usage exceeds requests, then Pod priority, then how far above the request it is. QoS order is a good approximation. QoS class is also different from **PriorityClass**.

> [!WARNING]
> **Correction:** An **OOMKilled** container restarts on the **same node**; it is not rescheduled. An **evicted** Pod is replaced only if a controller owns it, and the replacement may stay `Pending` if no node fits.

### A. Diagram

```mermaid
flowchart TD
  Q{Any requests or limits?} -->|No| BE[BestEffort]
  Q -->|Yes| G{CPU and memory limits equal requests everywhere?}
  G -->|Yes| GU[Guaranteed]
  G -->|No| BU[Burstable]
```

### B. Blueprint Card

```text
REQUEST -> scheduling       LIMIT -> runtime ceiling
MEMORY over -> KILL (137)   CPU over -> SLOW (throttle)
EVICT  : BestEffort -> Burstable -> Guaranteed  (typical)
```

### Active Recall

1. What does the scheduler use to choose a node?
2. What happens when a container exceeds its memory limit?
3. Requests 200m/256Mi, limits 200m/512Mi. Which QoS class?

<details><summary>Click to reveal answers</summary>

1. Resource **requests**, plus constraints such as affinity, taints and topology rules.
2. It is OOM killed (reason `OOMKilled`, exit code 137) and restarted according to the restart policy.
3. Burstable, because memory request and limit differ.

</details>

---

## 12. Metrics Server

**Metrics Server** is an add-on that gathers current CPU and memory use from kubelets. It powers `kubectl top` and resource-based HPA.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl top nodes
kubectl top pods
kubectl describe pod <pod> | grep -A5 "Last State"
```

- Without it: `Metrics API not available`.
- The install manifest sets a **15-second** metric resolution.
- It is **not** a monitoring history system. Use something like Prometheus for that.

> [!CAUTION]
> **Production Alert:** `latest` is convenient for a lab; pin a version elsewhere. On kubeadm labs with self-signed kubelet certificates, you may need `--kubelet-insecure-tls`. Do not use that flag in production.

### A. Diagram

```mermaid
flowchart TD
  K[kubelets] --> M[Metrics Server]
  M --> A[Metrics API]
  A --> T[kubectl top]
  A --> H[HPA]
```

### B. Blueprint Card

```text
kubelet -> metrics-server (15s) -> metrics.k8s.io -> top / HPA
```

### Active Recall

1. How often does Metrics Server collect metrics?
2. `kubectl top` fails on a new cluster. Why?

<details><summary>Click to reveal answers</summary>

1. Every 15 seconds with the standard manifest.
2. Metrics Server is not installed or not healthy.

</details>

---

## 13. Deployments and ReplicaSets

A bare Pod has no replacement, scaling, upgrades or rollback. A **Deployment** manages **ReplicaSets**, and a ReplicaSet keeps the requested number of Pods running.

| | ReplicaSet | Deployment |
|---|---|---|
| Keeps replica count | Yes | Through its ReplicaSet |
| Rolling upgrade | No | Yes |
| Rollback | No | Yes |
| Create it yourself? | Rarely | Yes |

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}       # must match the selector
    spec:
      containers:
        - name: nginx
          image: nginx:1.29
          ports: [{containerPort: 80}]
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits:   {cpu: 200m, memory: 128Mi}
```

- **Naming:** `web` → ReplicaSet `web-<hash>` → Pod `web-<hash>-<suffix>`.
- `replicas` can be `1` or even `0` (app switched off, definition kept).

### A. Diagram

```mermaid
flowchart TD
  D[Deployment web] --> RS[ReplicaSet web-hash]
  RS --> P1[Pod]
  RS --> P2[Pod]
  RS --> P3[Pod]
  P2 -.deleted.-> N[ReplicaSet creates replacement]
```

### B. Blueprint Card

```text
DEPLOYMENT (versions, rollout, rollback)
   └─ REPLICASET (count = 3)
        └─ POD  POD  POD   (disposable)
```

### Active Recall

1. How does a ReplicaSet differ from a Deployment?
2. You delete one Pod of a 3-replica Deployment. Result?

<details><summary>Click to reveal answers</summary>

1. A ReplicaSet maintains Pod count. A Deployment manages ReplicaSets and adds rollouts and rollbacks.
2. The ReplicaSet creates a replacement with a new name and usually a new IP.

</details>

---

## 14. Services, Endpoints and kube-proxy

Pod IPs change. A **Service** gives a **stable virtual IP and DNS name** and forwards to Pods that match its selector. **Analogy:** a company switchboard number that stays the same while staff change.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector: {app: web}
  ports:
    - port: 80          # clients connect here
      targetPort: 80    # app listens here
      nodePort: 30080   # external port on every node
```

| Type | Reachable from | Address |
|---|---|---|
| **ClusterIP** (default) | Inside cluster | `<cluster-ip>:port` |
| **NodePort** | Inside and outside | `<node-ip>:30000-32767` |

**Flow when Pods change:**

1. The **EndpointSlice controller** records the IPs and ports of ready matching Pods.
2. **kube-proxy** on each node watches the API server for Services and EndpointSlices.
3. kube-proxy programs the node kernel (**iptables** in this class).
4. The kernel sends each new connection to a backend.

> [!WARNING]
> **Correction:** The controller manager does not notify kube-proxy. kube-proxy **watches the API server** itself. Traffic also does not pass *through* the kube-proxy process in iptables mode.

> [!IMPORTANT]
> **Exam Alert:** In iptables mode, backend selection is **random**, not round-robin. Other proxy modes can behave differently.

There can be a brief delay between a Pod terminating and every node updating its rules. A `preStop` hook covers that gap.

### A. Diagram

```mermaid
flowchart TD
  SVC[Service and selector] --> ES[EndpointSlice]
  ES --> A[API server]
  A -->|watch| KP[kube-proxy on each node]
  KP --> IPT[iptables rules]
  C[Client] --> IPT
  IPT --> P1[Pod 1]
  IPT --> P2[Pod 2]
```

### B. Blueprint Card

```text
CLIENT -> nodeIP:30080 -> ClusterIP:80 (port) -> PodIP:80 (targetPort)
SELECTOR app=web  ==  POD LABEL app=web  ==  RS SELECTOR app=web
```

### Active Recall

1. Why should clients use a Service instead of a Pod IP?
2. What is the difference between `port` and `targetPort`?

<details><summary>Click to reveal answers</summary>

1. Pod IPs change on replacement; the Service address stays stable and tracks healthy backends.
2. `port` is where clients reach the Service. `targetPort` is where the application listens in the Pod.

</details>

---

## 15. Troubleshooting Service Networking

```bash
kubectl get pods -o wide --show-labels
kubectl describe svc web            # selector, endpoints, port, targetPort
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl run tmp --rm -it --image=busybox:1.37 -- wget -qO- http://web:80
```

| Symptom | Likely cause |
|---|---|
| No endpoints | Selector does not match labels, or Pods are not Ready |
| Endpoints present, connection refused | Wrong `targetPort`, or app not listening |
| Works by ClusterIP, fails by name | Cluster DNS problem |
| Works inside, fails outside | Not NodePort, or firewall blocks it |

> [!TIP]
> **Key Insight:** Walk the chain: **Pod → labels → selector → endpoints → ports → client**.

> [!CAUTION]
> **Production Alert:** `containerPort` in YAML is informational. What matters is the port the application really listens on.

### A. Diagram

```mermaid
flowchart TD
  S[Cannot reach app] --> P{Pods Running and Ready?}
  P -->|No| F1[Check describe and logs]
  P -->|Yes| E{Endpoints listed?}
  E -->|No| F2[Fix selector or labels]
  E -->|Yes| T{targetPort correct?}
  T -->|No| F3[Fix targetPort]
  T -->|Yes| F4[Check client port, DNS, policy, firewall]
```

### B. Blueprint Card

```text
1. PODS?  2. LABELS = SELECTOR?  3. ENDPOINTS?  4. targetPort?  5. port?
```

### Active Recall

1. What should you check first if a Service has no endpoints?
2. Endpoints exist but you get "connection refused". Why might that be?

<details><summary>Click to reveal answers</summary>

1. That the Service selector matches the Pod labels in the same namespace, then Pod readiness.
2. `targetPort` does not match the listening port, or the app listens only on localhost.

</details>

---

## 16. Scaling: Manual and HPA

**Scale out** adds Pods; **scale in** removes them.

```bash
kubectl scale deployment web --replicas=5   # imperative: YAML now drifts
# declarative: edit replicas in YAML, then
kubectl apply -f deployment.yaml
```

New Pods join the Service automatically once Ready. On scale-in, newer Pods are generally removed first, although readiness and node spread also influence the choice.

### Horizontal Pod Autoscaler

HPA needs a **target workload**, **metrics**, a **target value**, and **min / max replicas**.

```text
desiredReplicas = ceil( currentReplicas x currentMetric / targetMetric )
Example: 3 replicas at 90% with a 50% target -> ceil(5.4) = 6
```

| Default | Value |
|---|---|
| Sync period | ~15 s |
| Tolerance | 10% |
| Scale-down stabilization | 300 s |
| Scale-up stabilization | 0 s |

- CPU **utilization** is calculated against **requests**, not limits. No request means no utilization figure.
- Metric can be CPU or memory, depending on what actually rises with load.
- With multiple policies, the default `selectPolicy: Max` picks the one allowing the **bigger change**. `Min` and `Disabled` also exist.
- `periodSeconds` can be at most **1800**.
- Tolerance has a cluster-wide controller-manager setting; newer releases also allow it per HPA.

> [!WARNING]
> **Correction:** The 300 s window applies to **scale-down** by default. It does not make HPA ignore short spikes on scale-up.

The class behaviour (50% CPU target is an illustrative value):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: web}
  minReplicas: 3
  maxReplicas: 15
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 50}
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies: [{type: Pods, value: 1, periodSeconds: 30}]
    scaleDown:
      stabilizationWindowSeconds: 15
      policies: [{type: Pods, value: 1, periodSeconds: 20}]
```

> [!CAUTION]
> **Production Alert:** When HPA manages a Deployment, remove `replicas` from the applied YAML, or each apply fights the autoscaler. Follow the official migration steps to avoid a sudden drop in Pods.

### A. Diagram

```mermaid
flowchart TD
  M[Metrics Server] --> H[HPA calculates]
  H --> Q{Outside tolerance?}
  Q -->|No| W[Do nothing]
  Q -->|Yes| B[Apply behavior policies]
  B --> D[Update Deployment replicas]
```

### B. Blueprint Card

```text
METRIC -> FORMULA -> TOLERANCE -> STABILIZATION/POLICY -> min..max
MANUAL: scale (drifts) | edit YAML + apply (synced)
```

### Active Recall

1. 4 replicas, 30% load, 60% target. Desired count?
2. HPA shows `<unknown>` for CPU. Name two causes.
3. Why is scaling not instantaneous?

<details><summary>Click to reveal answers</summary>

1. ceil(4 x 30/60) = 2, subject to `minReplicas` and stabilization.
2. Metrics Server missing or unhealthy; no CPU request on the containers.
3. Metrics are sampled periodically, policies add delay, and new Pods need time to become Ready.

</details>

---

## 17. Deployment Strategies

| Strategy | Downtime | Traffic control | Extra capacity | Notes |
|---|---|---|---|---|
| **Recreate** | Yes | None | None | Dev/test, or when versions cannot coexist |
| **RollingUpdate** | No, if probes are right | Limited | Small | Default; both versions serve briefly |
| **Blue-green** | No | All-at-once switch | About 2x | Fast rollback by switching selector |
| **Canary** | No | Percentage based | Small | Watch metrics, then increase |
| **A/B** | No | Rule based (URL, headers, user-agent) | Varies | Tests user behaviour |

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

```bash
kubectl set image deployment/web nginx=nginx:1.30   # lab demo; use YAML in production
kubectl rollout status deployment/web
kubectl rollout undo deployment/web
# blue-green cutover
kubectl patch svc web -p '{"spec":{"selector":{"version":"green"}}}'
```

> [!WARNING]
> **Correction:** A **basic canary** needs no extra tool: run two Deployments behind one Service and vary replica counts. **Precise** percentages or header routing need something like Istio, Linkerd or a Gateway API implementation.

> [!TIP]
> **Key Insight:** Without **readiness probes**, a rolling update can send traffic to Pods that are not ready.

### A. Diagram

```mermaid
flowchart TD
  N[New version] --> R{Choose strategy}
  R --> RC[Recreate: stop all, then start]
  R --> RU[Rolling: replace gradually]
  R --> BG[Blue-green: switch selector]
  R --> CA[Canary: small share first]
```

### B. Blueprint Card

```text
RECREATE   : v1 v1 v1 -> (gap) -> v2 v2 v2
ROLLING    : v1 v1 v1 -> v2 v1 v1 -> v2 v2 v1 -> v2 v2 v2
BLUE-GREEN : [v1 live][v2 idle] -> switch -> [v1 idle][v2 live]
CANARY     : 90% v1 / 10% v2 -> 50/50 -> 100% v2
```

### Active Recall

1. You need instant rollback and can afford double capacity. Which strategy?
2. Two app versions cannot share a database schema. What is risky about rolling updates?

<details><summary>Click to reveal answers</summary>

1. Blue-green.
2. Both versions run together during the rollout. Use backward-compatible migrations or accept downtime with Recreate.

</details>

---

## 18. YAML in Four Tiers

One nginx web app, four levels. Each file is complete and uses its own namespace, and every section is explained in comments.

| Tier | File | Namespace | Adds |
|---|---|---|---|
| 1. Production grade | `k8s/1-production/app.yaml` | `web-prod` | Replicas, rolling update, probes, resources, Service, PDB |
| 2. Best practice | `k8s/2-best-practice/app.yaml` | `web-bp` | Labels, ServiceAccount, ConfigMap, startup probe, spread, preStop, HPA |
| 3. Hardened | `k8s/3-hardened/app.yaml` | `web-hard` | Restricted Pod Security, securityContext, NetworkPolicy, quota, limits |
| 4. Security tested | `k8s/4-security-tested/app.yaml` | `web-sec` | Scan fixes: high UID, pull Always, ephemeral storage, PDB eviction policy |

### Static Scan Results (25 December 2026)

Scanners: `kubeconform` (schema, Kubernetes 1.36.0), `checkov` 3.4.17, `kube-linter` 0.8.3 (default checks).

| Tier (`app.yaml`) | Schema | Checkov passed | Checkov failed | kube-linter findings |
|---|---|---|---|---|
| 1. Production | Valid | 77 | 13 | 4 |
| 2. Best practice | Valid | 81 | 12 | 3 |
| 3. Hardened | Valid | 90 | 3 | 1 |
| 4. Security tested | Valid | 92 | 1 | 0 |

> [!IMPORTANT]
> **What "security tested" means here:** static manifest scans only. The YAML has **not** been applied to a live cluster, and the container image has **not** been vulnerability-scanned. Run `verify.sh` below and an image scanner before trusting it.

> [!NOTE]
> **Open finding (CKV_K8S_43):** the image uses a tag, not a digest. Get the digest from your registry and use `image: name:tag@sha256:<digest>`. The test client also lacks probes and a digest because it is a throwaway Pod.

> [!CAUTION]
> **Before real production:** add TLS through an Ingress or Gateway, admit its namespace in the ingress NetworkPolicy, and add monitoring and backups. HPA needs Metrics Server.

### Tier 1: Production Grade

<details><summary>Show <code>k8s/1-production/app.yaml</code></summary>

```yaml
# TIER 1 - PRODUCTION GRADE: stays available
# Apply:  kubectl apply -f k8s/1-production/app.yaml
# Each tier has its own namespace, so tiers can be compared side by side.
# --- NAMESPACE ----------------------------------------------------------
# A separate scope for names, quotas and policies.
apiVersion: v1
kind: Namespace
metadata:
  name: web-prod
---
# --- DEPLOYMENT ---------------------------------------------------------
# Manages ReplicaSets, which keep the Pods running.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: web-prod
spec:
  replicas: 3                  # survive the loss of one Pod
  revisionHistoryLimit: 5      # old ReplicaSets kept for rollback
  # Rolling update: add one new Pod first, never drop below desired count.
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  # Which Pods belong to this Deployment (immutable after creation).
  selector:
    matchLabels:
      app.kubernetes.io/name: web
  # --- Pod template: every replica is built from this -------------------
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web      # must match the selector
    spec:
      containers:
        - name: nginx
          # Unprivileged nginx listens on 8080. Pin a digest (@sha256:...)
          # from your own registry before real production use.
          image: docker.io/nginxinc/nginx-unprivileged:1.30-alpine
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          # Requests drive scheduling; limits cap usage. Memory request equals
          # limit to avoid surprises; CPU may burst (Burstable QoS).
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 200m
              memory: 128Mi
          # Readiness: controls whether the Pod receives Service traffic.
          readinessProbe:
            httpGet: {path: /, port: http}
            periodSeconds: 5
          # Liveness: restarts a hung container.
          livenessProbe:
            httpGet: {path: /, port: http}
            initialDelaySeconds: 10
            periodSeconds: 10
---
# --- SERVICE ------------------------------------------------------------
# Stable internal address. ClusterIP exposes nothing outside the cluster;
# publish through an Ingress or Gateway with TLS.
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: web-prod
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: web
  ports:
    - name: http
      port: 80                 # clients connect here
      targetPort: http         # named container port (8080)
---
# --- POD DISRUPTION BUDGET ----------------------------------------------
# A node drain must leave at least 2 Pods running.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: web-prod
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web
```

</details>

### Tier 2: Best Practice

<details><summary>Show <code>k8s/2-best-practice/app.yaml</code></summary>

```yaml
# TIER 2 - BEST PRACTICE: maintainable and scalable
# Apply:  kubectl apply -f k8s/2-best-practice/app.yaml
# Each tier has its own namespace, so tiers can be compared side by side.
# --- NAMESPACE ----------------------------------------------------------
# A separate scope for names, quotas and policies.
apiVersion: v1
kind: Namespace
metadata:
  name: web-bp
---
# --- SERVICE ACCOUNT ----------------------------------------------------
# Own identity instead of "default". nginx never calls the Kubernetes API,
# so no token is mounted into the Pod.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web
  namespace: web-bp
automountServiceAccountToken: false
---
# --- CONFIGMAP ----------------------------------------------------------
# Configuration lives outside the image.
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: web-bp
data:
  default.conf: |
    server {
      listen 8080;              # above 1024, so no root needed
      server_tokens off;        # do not advertise the nginx version
      location = /healthz { access_log off; return 200 "ok\n"; }
      location / { root /usr/share/nginx/html; index index.html; }
    }
---
# --- DEPLOYMENT ---------------------------------------------------------
# Manages ReplicaSets, which keep the Pods running.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: web-bp
  # Recommended labels: used for filtering, ownership and tooling.
  labels:
    app.kubernetes.io/name: web
    app.kubernetes.io/component: frontend
    app.kubernetes.io/part-of: demo-shop
    app.kubernetes.io/managed-by: kubectl
spec:
  # No replicas field: the HPA below owns the count.
  revisionHistoryLimit: 5      # old ReplicaSets kept for rollback
  # Rolling update: add one new Pod first, never drop below desired count.
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  # Which Pods belong to this Deployment (immutable after creation).
  selector:
    matchLabels:
      app.kubernetes.io/name: web
  # --- Pod template: every replica is built from this -------------------
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web      # must match the selector
    spec:
      serviceAccountName: web
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 30
      # Spread replicas across nodes. Soft rule, so a two-worker lab
      # can still schedule every Pod.
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: web
      containers:
        - name: nginx
          # Unprivileged nginx listens on 8080. Pin a digest (@sha256:...)
          # from your own registry before real production use.
          image: docker.io/nginxinc/nginx-unprivileged:1.30-alpine
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          # Requests drive scheduling; limits cap usage. Memory request equals
          # limit to avoid surprises; CPU may burst (Burstable QoS).
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 200m
              memory: 128Mi
          # Startup probe: gives a slow start time before liveness applies.
          startupProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 2
            failureThreshold: 30
          # Readiness: controls whether the Pod receives Service traffic.
          readinessProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 5
          # Liveness: restarts a hung container.
          livenessProbe:
            httpGet: {path: /healthz, port: http}
            initialDelaySeconds: 10
            periodSeconds: 10
          # Wait so endpoint removal can propagate before SIGTERM.
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          volumeMounts:
            - name: config
              mountPath: /etc/nginx/conf.d
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: web-config
---
# --- SERVICE ------------------------------------------------------------
# Stable internal address. ClusterIP exposes nothing outside the cluster;
# publish through an Ingress or Gateway with TLS.
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: web-bp
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: web
  ports:
    - name: http
      port: 80                 # clients connect here
      targetPort: http         # named container port (8080)
---
# --- POD DISRUPTION BUDGET ----------------------------------------------
# A node drain must leave at least 2 Pods running.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: web-bp
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web
---
# --- HORIZONTAL POD AUTOSCALER (needs Metrics Server) -------------------
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: web-bp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization        # percentage of the CPU request
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # avoid flapping
```

</details>

### Tier 3: Hardened

<details><summary>Show <code>k8s/3-hardened/app.yaml</code></summary>

```yaml
# TIER 3 - HARDENED: least privilege
# Apply:  kubectl apply -f k8s/3-hardened/app.yaml
# Each tier has its own namespace, so tiers can be compared side by side.
# --- NAMESPACE ----------------------------------------------------------
# A separate scope for names, quotas and policies.
apiVersion: v1
kind: Namespace
metadata:
  name: web-hard
  labels:
    # Pod Security Admission: the API server rejects Pods that break the
    # "restricted" profile; warn and audit report the same violations.
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
---
# --- SERVICE ACCOUNT ----------------------------------------------------
# Own identity instead of "default". nginx never calls the Kubernetes API,
# so no token is mounted into the Pod.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web
  namespace: web-hard
automountServiceAccountToken: false
---
# --- CONFIGMAP ----------------------------------------------------------
# Configuration lives outside the image.
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: web-hard
data:
  default.conf: |
    server {
      listen 8080;              # above 1024, so no root needed
      server_tokens off;        # do not advertise the nginx version
      location = /healthz { access_log off; return 200 "ok\n"; }
      location / { root /usr/share/nginx/html; index index.html; }
    }
---
# --- DEPLOYMENT ---------------------------------------------------------
# Manages ReplicaSets, which keep the Pods running.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: web-hard
  # Recommended labels: used for filtering, ownership and tooling.
  labels:
    app.kubernetes.io/name: web
    app.kubernetes.io/component: frontend
    app.kubernetes.io/part-of: demo-shop
    app.kubernetes.io/managed-by: kubectl
spec:
  # No replicas field: the HPA below owns the count.
  revisionHistoryLimit: 5      # old ReplicaSets kept for rollback
  # Rolling update: add one new Pod first, never drop below desired count.
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  # Which Pods belong to this Deployment (immutable after creation).
  selector:
    matchLabels:
      app.kubernetes.io/name: web
  # --- Pod template: every replica is built from this -------------------
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web      # must match the selector
    spec:
      serviceAccountName: web
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 30
      # Spread replicas across nodes. Soft rule, so a two-worker lab
      # can still schedule every Pod.
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: web
      enableServiceLinks: false      # no Service env variables injected
      # Pod-level security: non-root user and default syscall filter.
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        runAsGroup: 101
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nginx
          # Unprivileged nginx listens on 8080. Pin a digest (@sha256:...)
          # from your own registry before real production use.
          image: docker.io/nginxinc/nginx-unprivileged:1.30-alpine
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          # Requests drive scheduling; limits cap usage. Memory request equals
          # limit to avoid surprises; CPU may burst (Burstable QoS).
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 200m
              memory: 128Mi
          # Startup probe: gives a slow start time before liveness applies.
          startupProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 2
            failureThreshold: 30
          # Readiness: controls whether the Pod receives Service traffic.
          readinessProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 5
          # Liveness: restarts a hung container.
          livenessProbe:
            httpGet: {path: /healthz, port: http}
            initialDelaySeconds: 10
            periodSeconds: 10
          # Wait so endpoint removal can propagate before SIGTERM.
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          # Container-level security: no escalation, no capabilities,
          # read-only image filesystem.
          securityContext:
            allowPrivilegeEscalation: false
            privileged: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: config
              mountPath: /etc/nginx/conf.d
              readOnly: true
            - name: tmp              # the only writable path
              mountPath: /tmp
      volumes:
        - name: config
          configMap:
            name: web-config
        - name: tmp
          emptyDir:
            sizeLimit: 64Mi
---
# --- SERVICE ------------------------------------------------------------
# Stable internal address. ClusterIP exposes nothing outside the cluster;
# publish through an Ingress or Gateway with TLS.
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: web-hard
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: web
  ports:
    - name: http
      port: 80                 # clients connect here
      targetPort: http         # named container port (8080)
---
# --- POD DISRUPTION BUDGET ----------------------------------------------
# A node drain must leave at least 2 Pods running.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: web-hard
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web
---
# --- HORIZONTAL POD AUTOSCALER (needs Metrics Server) -------------------
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: web-hard
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization        # percentage of the CPU request
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # avoid flapping
---
# --- RESOURCE QUOTA -----------------------------------------------------
# Caps what the whole namespace can consume.
apiVersion: v1
kind: ResourceQuota
metadata:
  name: web-quota
  namespace: web-hard
spec:
  hard:
    pods: "20"
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 2Gi
---
# --- LIMIT RANGE --------------------------------------------------------
# Default requests and limits for containers that declare none.
apiVersion: v1
kind: LimitRange
metadata:
  name: web-defaults
  namespace: web-hard
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 50m, memory: 64Mi}
      default: {cpu: 200m, memory: 128Mi}
---
# --- NETWORK POLICY 1: deny everything by default (Calico enforces) -----
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: web-hard
spec:
  podSelector: {}                # every Pod in the namespace
  policyTypes: [Ingress, Egress]
---
# --- NETWORK POLICY 2: labelled clients may reach web on 8080 -----------
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-allow-ingress
  namespace: web-hard
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: web
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: web
      ports:
        - {protocol: TCP, port: 8080}
---
# --- NETWORK POLICY 3: those clients may call web and cluster DNS -------
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: client-allow-egress
  namespace: web-hard
spec:
  podSelector:
    matchLabels:
      access: web
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: web
      ports:
        - {protocol: TCP, port: 8080}
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
```

</details>

### Tier 4: Security Tested

<details><summary>Show <code>k8s/4-security-tested/app.yaml</code></summary>

```yaml
# TIER 4 - SECURITY TESTED: hardened plus fixes for static scan findings
# Apply:  kubectl apply -f k8s/4-security-tested/app.yaml
# Each tier has its own namespace, so tiers can be compared side by side.
# --- NAMESPACE ----------------------------------------------------------
# A separate scope for names, quotas and policies.
apiVersion: v1
kind: Namespace
metadata:
  name: web-sec
  labels:
    # Pod Security Admission: the API server rejects Pods that break the
    # "restricted" profile; warn and audit report the same violations.
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
---
# --- SERVICE ACCOUNT ----------------------------------------------------
# Own identity instead of "default". nginx never calls the Kubernetes API,
# so no token is mounted into the Pod.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web
  namespace: web-sec
automountServiceAccountToken: false
---
# --- CONFIGMAP ----------------------------------------------------------
# Configuration lives outside the image.
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: web-sec
data:
  default.conf: |
    server {
      listen 8080;              # above 1024, so no root needed
      server_tokens off;        # do not advertise the nginx version
      location = /healthz { access_log off; return 200 "ok\n"; }
      location / { root /usr/share/nginx/html; index index.html; }
    }
---
# --- DEPLOYMENT ---------------------------------------------------------
# Manages ReplicaSets, which keep the Pods running.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: web-sec
  # Recommended labels: used for filtering, ownership and tooling.
  labels:
    app.kubernetes.io/name: web
    app.kubernetes.io/component: frontend
    app.kubernetes.io/part-of: demo-shop
    app.kubernetes.io/managed-by: kubectl
spec:
  # No replicas field: the HPA below owns the count.
  revisionHistoryLimit: 5      # old ReplicaSets kept for rollback
  # Rolling update: add one new Pod first, never drop below desired count.
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  # Which Pods belong to this Deployment (immutable after creation).
  selector:
    matchLabels:
      app.kubernetes.io/name: web
  # --- Pod template: every replica is built from this -------------------
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web      # must match the selector
    spec:
      serviceAccountName: web
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 30
      # Spread replicas across nodes. Soft rule, so a two-worker lab
      # can still schedule every Pod.
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: web
      enableServiceLinks: false      # no Service env variables injected
      # Pod-level security: non-root user and default syscall filter.
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nginx
          # Unprivileged nginx listens on 8080. Pin a digest (@sha256:...)
          # from your own registry before real production use.
          image: docker.io/nginxinc/nginx-unprivileged:1.30-alpine
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 8080
          # Requests drive scheduling; limits cap usage. Memory request equals
          # limit to avoid surprises; CPU may burst (Burstable QoS).
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
              ephemeral-storage: 32Mi
            limits:
              cpu: 200m
              memory: 128Mi
              ephemeral-storage: 128Mi
          # Startup probe: gives a slow start time before liveness applies.
          startupProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 2
            failureThreshold: 30
          # Readiness: controls whether the Pod receives Service traffic.
          readinessProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 5
          # Liveness: restarts a hung container.
          livenessProbe:
            httpGet: {path: /healthz, port: http}
            initialDelaySeconds: 10
            periodSeconds: 10
          # Wait so endpoint removal can propagate before SIGTERM.
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          # Container-level security: no escalation, no capabilities,
          # read-only image filesystem.
          securityContext:
            allowPrivilegeEscalation: false
            privileged: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: config
              mountPath: /etc/nginx/conf.d
              readOnly: true
            - name: tmp              # the only writable path
              mountPath: /tmp
      volumes:
        - name: config
          configMap:
            name: web-config
        - name: tmp
          emptyDir:
            sizeLimit: 64Mi
---
# --- SERVICE ------------------------------------------------------------
# Stable internal address. ClusterIP exposes nothing outside the cluster;
# publish through an Ingress or Gateway with TLS.
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: web-sec
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: web
  ports:
    - name: http
      port: 80                 # clients connect here
      targetPort: http         # named container port (8080)
---
# --- POD DISRUPTION BUDGET ----------------------------------------------
# A node drain must leave at least 2 Pods running.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: web-sec
spec:
  minAvailable: 2
  unhealthyPodEvictionPolicy: AlwaysAllow   # broken Pods must not block a drain
  selector:
    matchLabels:
      app.kubernetes.io/name: web
---
# --- HORIZONTAL POD AUTOSCALER (needs Metrics Server) -------------------
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: web-sec
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization        # percentage of the CPU request
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # avoid flapping
---
# --- RESOURCE QUOTA -----------------------------------------------------
# Caps what the whole namespace can consume.
apiVersion: v1
kind: ResourceQuota
metadata:
  name: web-quota
  namespace: web-sec
spec:
  hard:
    pods: "20"
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 2Gi
    requests.ephemeral-storage: 1Gi
    limits.ephemeral-storage: 2Gi
---
# --- LIMIT RANGE --------------------------------------------------------
# Default requests and limits for containers that declare none.
apiVersion: v1
kind: LimitRange
metadata:
  name: web-defaults
  namespace: web-sec
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 50m, memory: 64Mi, ephemeral-storage: 32Mi}
      default: {cpu: 200m, memory: 128Mi, ephemeral-storage: 128Mi}
---
# --- NETWORK POLICY 1: deny everything by default (Calico enforces) -----
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: web-sec
spec:
  podSelector: {}                # every Pod in the namespace
  policyTypes: [Ingress, Egress]
---
# --- NETWORK POLICY 2: labelled clients may reach web on 8080 -----------
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-allow-ingress
  namespace: web-sec
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: web
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: web
      ports:
        - {protocol: TCP, port: 8080}
---
# --- NETWORK POLICY 3: those clients may call web and cluster DNS -------
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: client-allow-egress
  namespace: web-sec
spec:
  podSelector:
    matchLabels:
      access: web
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: web
      ports:
        - {protocol: TCP, port: 8080}
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
```

</details>

### Runtime Security Tests

<details><summary>Show <code>test-client.yaml</code></summary>

```yaml
# Throwaway client used by verify.sh. It meets the "restricted" profile too.
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: web-sec
  labels:
    access: web                      # NetworkPolicy admits this label
spec:
  automountServiceAccountToken: false
  restartPolicy: Never
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: client
      image: docker.io/library/busybox:1.37
      command: ["sleep", "600"]
      imagePullPolicy: Always
      resources:                     # required by the namespace quota
        requests: {cpu: 10m, memory: 16Mi, ephemeral-storage: 16Mi}
        limits: {cpu: 50m, memory: 32Mi, ephemeral-storage: 32Mi}
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: {drop: ["ALL"]}
```

</details>

<details><summary>Show <code>verify.sh</code></summary>

```bash
#!/usr/bin/env bash
# Runtime security tests. Run from the repo root against a lab cluster.
set -u
NS=web-sec
D=k8s/4-security-tested
pass() { echo "PASS: $1"; }
fail() { echo "FAIL: $1"; FAILED=1; }
FAILED=0

kubectl apply -f $D/app.yaml
kubectl -n $NS rollout status deploy/web --timeout=180s || exit 1
kubectl apply -f $D/test-client.yaml
kubectl -n $NS wait --for=condition=Ready pod/client --timeout=120s || exit 1

# 1. Allowed client can reach the Service
kubectl -n $NS exec client -- wget -qO- -T 5 http://web/healthz | grep -q ok \
  && pass "labelled client reaches web" || fail "labelled client blocked"

# 2. Same client without the label is blocked by NetworkPolicy
kubectl -n $NS label pod client access- >/dev/null; sleep 5
kubectl -n $NS exec client -- wget -qO- -T 5 http://web/healthz >/dev/null 2>&1 \
  && fail "unlabelled client reached web" || pass "unlabelled client blocked"

# 3. Container is non-root
[ "$(kubectl -n $NS exec deploy/web -- id -u)" != "0" ] \
  && pass "runs as non-root" || fail "runs as root"

# 4. Root filesystem is read-only
kubectl -n $NS exec deploy/web -- awk '$2=="/"{print $4}' /proc/mounts | grep -q '^ro' \
  && pass "read-only root filesystem" || fail "filesystem writable"

# 5. No API token mounted
kubectl -n $NS exec deploy/web -- ls /var/run/secrets/kubernetes.io/serviceaccount >/dev/null 2>&1 \
  && fail "token mounted" || pass "no service account token"

# 6. Admission rejects a privileged Pod
kubectl -n $NS run bad --image=busybox:1.37 --privileged --dry-run=server >/dev/null 2>&1 \
  && fail "privileged Pod accepted" || pass "privileged Pod rejected"

kubectl delete -f $D/test-client.yaml --wait=false
exit $FAILED
```

</details>

```bash
bash k8s/4-security-tested/verify.sh
```

### Reproduce the Scans

```bash
pip install checkov==3.4.17
checkov -d k8s --framework kubernetes --compact
kube-linter lint k8s/4-security-tested/app.yaml
kubeconform -strict -summary -kubernetes-version 1.36.0 k8s/*/*.yaml
```

---

## 🚀 Next Steps & Class Questions

### Answers to Questions Listed in the Summaries

| Day | Question | Short answer |
|---|---|---|
| 04 | What does the kubelet do when a Pod is deleted? | Runs `preStop`, stops containers (SIGTERM, then SIGKILL after grace), cleans up, reports back. |
| 04 | How does `kubectl apply` handle a YAML change? | Three-way comparison, then patches permitted fields. |
| 04 | How can labels select Pods for deletion? | `kubectl delete pods -l key=value`, previewed with `get` first. |
| 05 | What does the scheduler use to choose a node? | Requests plus placement constraints, never limits. |
| 05 | What happens when memory exceeds the limit? | OOMKilled, exit 137, restart per policy. |
| 05 | How often does Metrics Server collect? | Every 15 s with the standard manifest. |
| 06 | ReplicaSet vs Deployment? | Count only, versus rollout management on top. |
| 06 | Why a Service, not a Pod IP? | Stable address while Pods change. |
| 06 | First check for no endpoints? | Selector vs Pod labels, then readiness. |

### Follow-Up: Next Class (Deployment Strategy Labs, Monday)

Prepare by doing this:

1. Deploy `web` with 3 replicas and a readiness probe.
2. Run a rolling update while curling the Service in a loop, then roll it back.
3. Build blue and green Deployments and switch the Service selector.
4. Try a replica-ratio canary (9 stable, 1 new).
5. Predict what each request will hit **before** you run it.

```bash
while true; do curl -s http://<node-ip>:30080 | grep title; sleep 0.5; done
```

### Revision Checklist

- [ ] Draw the control plane and Pod creation flow from memory
- [ ] Explain quorum for 3 and 5 etcd members
- [ ] Rebuild the lab from a snapshot
- [ ] Classify three Pod specs by QoS
- [ ] Break a Service selector and fix it
- [ ] Calculate an HPA replica count by hand
- [ ] Compare all deployment strategies in one minute

# 1. Kind — Your Own Kubernetes Cluster on a Laptop

> **Playlist video 3 — Kind and Minikube setup**
> Before this: *1. What is Kubernetes?* and *2. Kubernetes architecture*.
> After this: [2. Minikube](../2.minikube/), then [3. Kubernetes Basics](../3.kubernetes%20basics/).

By the end of this folder you will have a **real, working Kubernetes cluster
running on your own machine**, and you will understand what every line of the
config file does. No cloud account. No credit card. No bill at the end of the month.

---

## Table of contents

1. [Why a local cluster](#1-why-a-local-cluster)
2. [What you need before you start](#2-what-you-need-before-you-start)
3. [Install the three tools](#3-install-the-three-tools)
4. [What Kind actually is](#4-what-kind-actually-is)
5. [The files in this folder](#5-the-files-in-this-folder)
6. [Create your first cluster](#6-create-your-first-cluster)
7. [Look inside the cluster](#7-look-inside-the-cluster)
8. [Create the real 3-node cluster](#8-create-the-real-3-node-cluster)
9. [kubeconfig and contexts](#9-kubeconfig-and-contexts)
10. [The other way: Minikube](#10-the-other-way-minikube)
11. [Kind vs Minikube — which one we use](#11-kind-vs-minikube--which-one-we-use)
12. [Stop and delete a cluster](#12-stop-and-delete-a-cluster)
13. [When things go wrong](#13-when-things-go-wrong)
14. [Command cheat sheet](#14-command-cheat-sheet)

---

## 1. Why a local cluster

A Kubernetes cluster is normally a group of **real servers**. In a company those
servers sit in a data centre and cost real money.

To learn Kubernetes you do not need real servers. You need something that
*behaves* exactly like them. That is what a local cluster gives you:

| Real cloud cluster | Local cluster (Kind / Minikube) |
| --- | --- |
| Many physical or virtual machines | Containers pretending to be machines |
| Costs money every hour | Free |
| Takes minutes to create | Takes about 30 seconds |
| Scary to break | **Made** to be broken — delete and recreate |

That last row is the important one. You are going to deliberately break things in
this playlist. A local cluster means a broken cluster costs you one command and
thirty seconds.

---

## 2. What you need before you start

### Hardware

| | Minimum | Comfortable |
| --- | --- | --- |
| CPU cores | 2 | 4 |
| RAM | 4 GB free | 8 GB free |
| Free disk space | 20 GB | 40 GB |

If you only have 4 GB free, use [`kind-single-node.yaml`](./kind-single-node.yaml)
instead of the 3-node cluster. Everything in the playlist still works, you just
cannot watch Pods move between nodes.

### A container runtime

Kind builds your cluster **out of containers**, so you need something that can run
containers first. Pick one and make sure it is running:

- **Docker Desktop** — the usual choice, works on Mac, Windows and Linux
- **OrbStack** — Mac only, lighter and faster than Docker Desktop
- **Podman** — works, but pass `KIND_EXPERIMENTAL_PROVIDER=podman`
- **Colima** — Mac/Linux, command line only

Check it is alive before you go any further:

```bash
docker info
```

If that prints a wall of text, you are good. If it says *"cannot connect to the
Docker daemon"*, your container runtime is not started yet — open Docker Desktop
(or run `colima start`) and try again.

> **This is the number one reason `kind create cluster` fails.** No Docker, no Kind.

---

## 3. Install the three tools

| Tool | What it is |
| --- | --- |
| **kubectl** | The remote control for any Kubernetes cluster. You will type this thousands of times. |
| **kind** | Builds a cluster out of Docker containers. |
| **minikube** | Another way to build a local cluster. We install it to compare. |

### macOS (Homebrew)

```bash
brew install kubectl kind minikube
```

### Linux

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
sudo install -o root -g root -m 0755 kind /usr/local/bin/kind

# minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Windows (winget)

```powershell
winget install -e --id Kubernetes.kubectl
winget install -e --id Kubernetes.kind
winget install -e --id Kubernetes.minikube
```

### Check all three installed

```bash
kubectl version --client
kind --version
minikube version
```

Three version numbers printed means you are ready.

---

## 4. What Kind actually is

**Kind** stands for **K**ubernetes **IN** **D**ocker.

Here is the whole idea in one picture:

```
         YOUR LAPTOP
┌───────────────────────────────────────────────┐
│                                               │
│   Docker                                      │
│   ┌─────────────┐ ┌──────────┐ ┌──────────┐   │
│   │ container   │ │ container│ │ container│   │
│   │             │ │          │ │          │   │
│   │  pretends   │ │ pretends │ │ pretends │   │
│   │  to be the  │ │ to be a  │ │ to be a  │   │
│   │ CONTROL     │ │  WORKER  │ │  WORKER  │   │
│   │  PLANE      │ │  NODE    │ │  NODE    │   │
│   └─────────────┘ └──────────┘ └──────────┘   │
│          ↑                                    │
│      kubectl talks to this one                │
└───────────────────────────────────────────────┘
```

In a real cluster each node is a separate machine. In Kind **each node is just a
Docker container** running on your laptop. Kubernetes itself cannot tell the
difference — it is the genuine, unmodified Kubernetes, which is exactly why it is
good for learning.

You can prove it. After you create a cluster, run:

```bash
docker ps
```

and you will literally see your "nodes" sitting there as containers.

---

## 5. The files in this folder

| File | Nodes | Use it when |
| --- | --- | --- |
| [`kind-single-node.yaml`](./kind-single-node.yaml) | 1 | You are low on RAM, or you just want the fastest possible cluster. |
| [`kind-setup.yaml`](./kind-setup.yaml) | 3 | **The main cluster for this playlist.** 1 control plane + 2 workers. |
| [`kind-ingress-ready.yaml`](./kind-ingress-ready.yaml) | 3 | Later, from video 23, when we need real HTTP traffic from your browser. |

Every file is commented line by line — open them and read along, they are part of
the lesson, not just something to copy.

### Reading a cluster config

Open [`kind-single-node.yaml`](./kind-single-node.yaml). Ignoring the comments, the
whole file is four lines:

```yaml
kind: Cluster                       # what kind of thing this file describes
apiVersion: kind.x-k8s.io/v1alpha4  # which version of the format
nodes:                              # the list of machines to build
  - role: control-plane             # ...just one, doing everything
```

Three of those four lines are the same in **every** Kind config you will ever
write. The only part you really change is the `nodes:` list.

Now open [`kind-setup.yaml`](./kind-setup.yaml). Same file, but the list is longer:

```yaml
nodes:
  - role: control-plane   # the brain
  - role: worker          # muscle
  - role: worker          # muscle
```

That is it. You just described a 3-machine cluster in three lines.

> **`control-plane` vs `worker`** — the control plane is the brain we drew in
> video 2: API server, scheduler, controller manager and etcd. Workers are where
> *your* Pods actually run. On a single-node cluster one container does both jobs.

---

## 6. Create your first cluster

Start small. From inside this folder:

```bash
kind create cluster --name k8s-learn --config kind-single-node.yaml
```

Three things to notice in that command:

- `--name k8s-learn` — give every cluster a name. Without it, Kind calls it `kind`,
  and you will get confused the moment you have two.
- `--config kind-single-node.yaml` — the file describing what to build.
- It takes about 30 seconds the first time you run it, because Docker has to
  download the node image. After that it is much faster.

You will see output like this:

```
Creating cluster "k8s-learn" ...
 ✓ Ensuring node image (kindest/node:v1.34.0)
 ✓ Preparing nodes
 ✓ Writing configuration
 ✓ Starting control-plane
 ✓ Installing CNI
 ✓ Installing StorageClass
Set kubectl context to "kind-k8s-learn"
```

That last line matters. Kind did not just build a cluster — it also **pointed
kubectl at it** for you. You can start typing `kubectl` commands immediately.

---

## 7. Look inside the cluster

### Is it alive?

```bash
kubectl cluster-info
```

This tells you where the API server is listening. If this works, kubectl and your
cluster are talking to each other.

### What machines do I have?

```bash
kubectl get nodes
```

```
NAME                      STATUS   ROLES           AGE   VERSION
k8s-learn-control-plane   Ready    control-plane   45s   v1.34.0
```

`STATUS: Ready` is what you want. If it says `NotReady` for the first 20–30
seconds that is normal — the networking plugin is still starting. Wait and run
it again.

### What is Kubernetes running for itself?

```bash
kubectl get pods -A
```

`-A` means **all namespaces**. You have not deployed anything yet, but you will
still see a list of Pods. These are the parts of Kubernetes itself, running as
Pods inside your cluster:

| Pod | Its job |
| --- | --- |
| `kube-apiserver` | The front door. Everything, including kubectl, talks to this. |
| `etcd` | The database. Stores the entire desired state of the cluster. |
| `kube-scheduler` | Decides which node each new Pod should run on. |
| `kube-controller-manager` | Watches reality and fixes it to match the desired state. |
| `kube-proxy` | Makes Service networking work on each node. |
| `coredns` | The cluster's own DNS. Lets Pods find each other by name. |
| `kindnet` | Kind's networking plugin (CNI) — gives every Pod an IP address. |
| `local-path-provisioner` | Creates storage on demand. We use this at video 18. |

This is the architecture from chapter 2 of the course, now actually running. Nothing
here was installed by you — Kubernetes brought up its own components the moment the
cluster was created.

---

## 8. Create the real 3-node cluster

The single-node cluster proved everything works. Now build the one we actually use
for the rest of the playlist:

```bash
kind create cluster --name k8s-playlist --config kind-setup.yaml
```

```bash
kubectl get nodes
```

```
NAME                          STATUS   ROLES           AGE   VERSION
k8s-playlist-control-plane    Ready    control-plane   50s   v1.34.0
k8s-playlist-worker           Ready    <none>          35s   v1.34.0
k8s-playlist-worker2          Ready    <none>          35s   v1.34.0
```

Three nodes. `ROLES` is `<none>` for workers — that is normal, not an error.

Want to see the Docker containers behind them?

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"
```

> **Notice:** you now have **two** clusters on your laptop at the same time
> (`k8s-learn` and `k8s-playlist`). Kind is perfectly happy with that. The next
> section is about telling kubectl which one you mean.

---

## 9. kubeconfig and contexts

This is the part most beginners skip, and then lose an hour wondering why their
commands are going to the wrong cluster. Five minutes here saves you that hour.

### What is a kubeconfig?

`kubectl` is just a remote control. It needs to know:

1. **Where** the cluster is (the API server address)
2. **Who** you are (your certificate or token)
3. **Which** cluster to use *right now*

All of that lives in one file: `~/.kube/config`.

### What is a context?

A **context** is one saved combination of *cluster + user + default namespace*.
Think of it as a bookmark. One bookmark per cluster.

Kind names its contexts `kind-<your cluster name>`, so you now have
`kind-k8s-learn` and `kind-k8s-playlist`.

### The four commands you need

```bash
# Which cluster am I pointing at RIGHT NOW?
kubectl config current-context

# Show me every cluster I know about (* marks the active one)
kubectl config get-contexts

# Switch to a different cluster
kubectl config use-context kind-k8s-playlist

# List the clusters Kind itself created
kind get clusters
```

> **Build the habit now:** before you run any command that *changes* something, run
> `kubectl config current-context` first. In this playlist a mistake deletes a test
> Pod. At work, the same mistake deletes production.

### Old clusters leave their bookmark behind

Deleting a cluster does **not** always remove its context. Run
`kubectl config get-contexts` after a while and you will see names for clusters
that no longer exist. Pointing at one gives you `connection refused` on every
command, which is confusing the first time it happens.

Clean them out:

```bash
kubectl config delete-context <old-context-name>
kubectl config delete-cluster <old-cluster-name>
kubectl config unset users.<old-user-name>
```

Make it easy on yourself with a shell alias — add this to `~/.zshrc` or `~/.bashrc`:

```bash
alias kctx='kubectl config current-context'
alias kubectl-ctx='kubectl config get-contexts'
```

---

## 10. The other way: Minikube

Minikube does the same job as Kind with a different approach. Where Kind always
uses containers, Minikube can use a container **or** a real virtual machine.

### Start it

```bash
# single node, using Docker as the driver
minikube start --driver=docker --profile=mk-learn

# or a 3-node cluster, to match our Kind setup
minikube start --nodes 3 --driver=docker --profile=mk-learn
```

`--profile` is Minikube's version of `--name`. Use it for the same reason.

### Its everyday commands

```bash
minikube profile list          # all your minikube clusters
minikube status                # is it running?
minikube dashboard             # a web UI, built in
minikube addons list           # ingress, metrics-server, etc.
minikube addons enable ingress # one command, no YAML
minikube stop                  # pause it, keep everything
minikube delete                # destroy it
```

### Minikube's genuinely nice extras

- **`minikube dashboard`** — a graphical view of the cluster with one command.
- **`minikube addons enable ingress`** — installs an Ingress controller for you.
  With Kind you install it yourself (we do that in video 23).
- **`minikube service <name>`** — opens a NodePort Service straight in your browser.
- **`minikube tunnel`** — makes `LoadBalancer` Services actually get an IP address.

---

## 11. Kind vs Minikube — which one we use

> **Decision for this playlist: we use Kind.**
> It starts faster, multi-node is one line of YAML, and because it is pure Docker
> it behaves the same on every machine — which matters when you are following along
> with a video.
>
> **If you prefer Minikube, use it.** Everything from video 4 onward is plain
> Kubernetes and works identically. Only the *cluster creation* command differs.
> Where the networking differs, this README and the later ones will say so.

### The comparison

| | **Kind** | **Minikube** |
| --- | --- | --- |
| What a node is | A Docker container | A container **or** a real VM |
| Start time | ~30 seconds | ~60–90 seconds |
| Multi-node | Add a line to the YAML | `--nodes 3` |
| Built-in dashboard | No | Yes |
| Built-in addons | No | Yes (ingress, metrics-server…) |
| Config style | A YAML file you keep in Git | Command-line flags |
| RAM used | Lower | Higher (especially with a VM) |

### The networking differences — read this part

This is where beginners get stuck, so here it is plainly. These three differences
come back later in the playlist.

**1. Reaching your app from a browser**

| | Kind | Minikube |
| --- | --- | --- |
| `kubectl port-forward` | ✅ works | ✅ works |
| NodePort on localhost | ❌ only if you mapped the port when creating the cluster | ✅ `minikube service <name>` |
| `LoadBalancer` Service | ⏳ stays `<pending>` forever unless you install `cloud-provider-kind` | ✅ `minikube tunnel` gives it an IP |

`kubectl port-forward` works everywhere, so that is what we use for most videos.

**2. Ports must be decided up front (Kind only)**

You cannot open a port on a running Kind cluster. Docker fixes a container's ports
when it is created. That is exactly why
[`kind-ingress-ready.yaml`](./kind-ingress-ready.yaml) exists — when we reach
Ingress at video 23, you delete the cluster and recreate it from that file. Knowing
this now saves you confusion later.

**3. NetworkPolicies do nothing by default (Kind only)**

Kind's default networking plugin, `kindnet`, **accepts NetworkPolicy objects but
does not enforce them.** Your "deny all traffic" policy will apply cleanly and then
block absolutely nothing — which looks like your policy is wrong when it is not.
We deal with this properly in video 25 by installing Calico or Cilium.

---

## 12. Stop and delete a cluster

### Kind: delete

```bash
kind delete cluster --name k8s-learn
```

Gone in a couple of seconds. Everything inside it — Pods, data, config — is gone
with it. Recreate it any time from the YAML file in this folder. **That is the
whole point of keeping the config in Git.**

### Kind: pause without deleting

Kind has no `stop` command, but since the nodes are just containers you can stop
them yourself and start them again later:

```bash
# pause
docker stop $(docker ps -q --filter "label=io.x-k8s.kind.cluster=k8s-playlist")

# resume (give it a minute to settle)
docker start $(docker ps -aq --filter "label=io.x-k8s.kind.cluster=k8s-playlist")
```

### Minikube

```bash
minikube stop --profile=mk-learn     # pause, keep everything
minikube delete --profile=mk-learn   # destroy it
minikube delete --all                # destroy every profile
```

### Tidy up before you move on

Keep only the playlist cluster:

```bash
kind delete cluster --name k8s-learn
minikube delete --profile=mk-learn
kind get clusters                    # should show only k8s-playlist
```

---

## 13. When things go wrong

| What you see | What it means | Fix |
| --- | --- | --- |
| `cannot connect to the Docker daemon` | Docker is not running | Start Docker Desktop / `colima start` |
| Cluster creation hangs on *"Preparing nodes"* | Pulling the node image on a slow connection | Wait. First run only. |
| Node stuck `NotReady` | CNI still starting | Wait 30s. Still stuck → `kubectl describe node <name>` |
| `port is already allocated` | Something already uses port 80/443 | Stop it, or change `hostPort` in the config |
| `connection refused` on every kubectl command | Pointing at a deleted cluster | `kubectl config get-contexts`, then `use-context` |
| Commands hit the wrong cluster | Wrong context | `kubectl config use-context kind-k8s-playlist` |
| A context listed for a cluster you deleted | Kind does not always clean the context up | `kubectl config delete-context <name>` |
| Everything is slow / nodes keep dying | Not enough RAM for Docker | Raise Docker's memory limit, or use the single-node config |
| `LoadBalancer` stuck `<pending>` | Normal on Kind | Use `port-forward`, or `minikube tunnel` on Minikube |

**The universal fix.** A local cluster is disposable. If it is broken and you
cannot see why, do not spend an hour on it:

```bash
kind delete cluster --name k8s-playlist
kind create cluster --name k8s-playlist --config kind-setup.yaml
```

Thirty seconds, and you are back to a known-good cluster. This is a habit worth
building — it is why we keep the config in a file instead of typing flags.

---

## 14. Command cheat sheet

```bash
# ---- create ----
kind create cluster --name k8s-playlist --config kind-setup.yaml
kind create cluster --name k8s-learn    --config kind-single-node.yaml

# ---- look around ----
kind get clusters                       # clusters Kind made
kubectl cluster-info                    # is the API server reachable?
kubectl get nodes                       # my machines
kubectl get nodes -o wide               # ...with IPs and OS info
kubectl get pods -A                     # everything running, all namespaces
docker ps                               # the containers behind the nodes

# ---- which cluster am I on? ----
kubectl config current-context
kubectl config get-contexts
kubectl config use-context kind-k8s-playlist

# ---- clean up ----
kind delete cluster --name k8s-learn
kind delete cluster --name k8s-playlist

# ---- minikube equivalents ----
minikube start --nodes 3 --driver=docker --profile=mk-learn
minikube status  --profile=mk-learn
minikube stop    --profile=mk-learn
minikube delete  --profile=mk-learn
```

---

## What you should be able to do now

- [ ] Explain why a local cluster is enough to learn Kubernetes
- [ ] Say what Kind is doing under the hood (nodes = Docker containers)
- [ ] Read a Kind config file and know what every line does
- [ ] Create a 1-node and a 3-node cluster from a file
- [ ] Prove the cluster is healthy with `get nodes` and `get pods -A`
- [ ] Name the system Pods and what each one does
- [ ] Check which cluster kubectl is pointing at, and switch between clusters
- [ ] Delete a cluster and rebuild it from the YAML

**Next up — [2. Minikube](../2.minikube/):** the other way to build a local cluster,
and why this playlist sticks with Kind.

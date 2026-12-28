# 3. Kubernetes Basics

> **Before this:** [1. Kind](../1.kind/) or [2. Minikube](../2.minikube/) — you need a working cluster.
> **After this:** *Kubernetes YAML explained*.

This is where Kubernetes stops being a diagram and becomes something you can touch.
By the end you will have created clusters, namespaces, Deployments, ReplicaSets and
Pods — **without writing a single line of YAML.**

### Why no YAML yet?

Because commands teach faster. `kubectl create deployment my-app --image=nginx` is
one line, works instantly, and lets you *see* what a Deployment does before worrying
about how to describe one in a file.

We learn the ideas here with commands, and learn to write them down properly in the
next chapter. In that order, YAML feels like writing down something you already
understand — instead of magic text copied from the internet.

---

## What this chapter covers

| # | Part | What you will understand |
| --- | --- | --- |
| 1 | [How kubectl commands are shaped](#part-1--how-kubectl-commands-are-shaped) | Every command follows one pattern. Learn the pattern, not 100 commands. |
| 2 | [What a cluster is — and running two at once](#part-2--what-a-cluster-is--and-running-two-at-once) | A cluster is a self-contained world. You can have several and switch between them. |
| 3 | [Deleting a cluster](#part-3--deleting-a-cluster) | Clusters are disposable. Deleting one is normal, not scary. |
| 4 | [Namespaces](#part-4--namespaces) | Folders inside a cluster. |
| 5 | [Deployments](#part-5--deployments) | What you actually create to run an app. |
| 6 | [ReplicaSets](#part-6--replicasets) | The thing the Deployment quietly made for you. |
| 7 | [Pods](#part-7--pods) | The smallest unit — and proof that self-healing is real. |

Parts 5, 6 and 7 work **top-down**. You create a Deployment first, then work
*downwards* to discover what it built underneath. That is the opposite of most
tutorials, and it is a better way round: you meet each layer at the moment you need
it, instead of memorising three words up front.

---

## Before you start

**Docker (or your container runtime) is running:**

```bash
docker info
```

**You have a cluster, and kubectl is pointed at it:**

```bash
kind get clusters
kubectl config current-context
kubectl get nodes
```

All nodes should say `Ready`. If you do not have a cluster yet, go back to
[chapter 1](../1.kind/) and create one — it takes under a minute.

**Your kubeconfig has no dead entries:**

```bash
kubectl config get-contexts
```

If you see contexts for clusters that no longer exist, tidy them up first, otherwise
the list gets confusing in Part 2:

```bash
kubectl config delete-context <old-name>
```

> Everything below assumes the 3-node cluster from chapter 1. A single-node cluster
> works too — you will just see all Pods land on the same node in Part 5.

---

## Part 1 — How kubectl commands are shaped

Most people think learning Kubernetes means memorising hundreds of commands. It does
not. There is one pattern and about six words.

### 1.1 The pattern

```
kubectl  <verb>  <resource type>  <name>  <options>
         what     what kind of     which    extra
         to do    thing            one      details
```

Every command you will ever type is that pattern filled in:

```bash
kubectl get pods
kubectl get pods my-app-12345
kubectl describe pod my-app-12345
kubectl delete pod my-app-12345
```

Four completely different commands, one shape. Once you see the shape, you are not
memorising commands any more — you are filling in blanks.

### 1.2 The verbs worth knowing

There are many. These are the ones used daily:

| Verb | What it does | Think of it as |
| --- | --- | --- |
| `get` | List things, briefly | "show me" |
| `describe` | Everything about one thing, including recent events | "tell me more" |
| `create` | Make something new | "make this" |
| `delete` | Remove something | "remove this" |
| `logs` | Print what a container printed | "what did it say?" |
| `exec` | Run a command inside a container | "let me in" |
| `scale` | Change how many copies are running | "more of these" |
| `apply` | Make reality match a file | *next chapter* |

Eight words cover most of day-to-day Kubernetes. This chapter uses six of them.

### 1.3 Check the cluster is there

```bash
kubectl cluster-info
```

```
Kubernetes control plane is running at https://127.0.0.1:PORT
CoreDNS is running at https://127.0.0.1:PORT/api/v1/namespaces/kube-system/...
```

This is kubectl saying: *I found a cluster, I can talk to it, and here is where it
lives.*

### 1.4 Four ways to see the same thing

This is the most useful habit in Part 1. One command, four views:

```bash
# the normal, readable view
kubectl get nodes

# more columns - IPs, OS, kernel version
kubectl get nodes -o wide

# absolutely everything Kubernetes knows, as YAML
kubectl get nodes -o yaml

# watch it live, updating as things change (Ctrl+C to stop)
kubectl get pods -w
```

`-o yaml` prints a wall of text, and you are not meant to read all of it. But notice
it exists — in the next chapter you learn to *write* that, and it stops looking
frightening.

`-w` is the one people forget. Instead of running `get pods` over and over, run it
once and watch things change in real time.

### 1.5 Short names save your fingers

```bash
kubectl api-resources
```

That prints a long table of everything your cluster understands. Look at the
`SHORTNAMES` column:

| Full name | Short | What you will actually type |
| --- | --- | --- |
| `pods` | `po` | `kubectl get po` |
| `deployments` | `deploy` | `kubectl get deploy` |
| `replicasets` | `rs` | `kubectl get rs` |
| `namespaces` | `ns` | `kubectl get ns` |
| `services` | `svc` | `kubectl get svc` |
| `nodes` | `no` | `kubectl get no` |

There is also a `NAMESPACED` column. Keep it in mind — it matters in Part 4.

### 1.6 The two commands that end every argument

```bash
kubectl get --help
kubectl explain pod
```

You do not need to remember flags and fields. You need to remember that `--help` and
`explain` exist. Experienced people use them every week.

> **You should now be able to**
> - Break any command into verb, type, name and options
> - Name five verbs
> - Switch between `-o wide`, `-o yaml` and `-w`
> - Find a short name with `api-resources`

---

## Part 2 — What a cluster is — and running two at once

### 2.1 What a cluster actually is

A **cluster** is one complete, self-contained Kubernetes world: a control plane (the
brain) plus worker nodes (the muscle), with its own database, its own applications,
and its own everything.

```
      CLUSTER A                          CLUSTER B
 ┌──────────────────────┐          ┌──────────────────────┐
 │  control plane       │          │  control plane       │
 │  ┌────────────────┐  │          │  ┌────────────────┐  │
 │  │ its own etcd   │  │          │  │ its own etcd   │  │
 │  └────────────────┘  │          │  └────────────────┘  │
 │  worker  worker      │          │  worker              │
 │                      │          │                      │
 │  its own namespaces  │          │  its own namespaces  │
 │  its own apps        │          │  its own apps        │
 └──────────────────────┘          └──────────────────────┘

          These two know NOTHING about each other.
```

Two clusters on the same laptop are as separate as two servers on different
continents. Nothing in one can see anything in the other. The rest of this part
proves it.

### 2.2 Look at the cluster you have

```bash
kind get clusters
kubectl get nodes
```

```
NAME                         STATUS   ROLES           AGE   VERSION
k8s-playlist-control-plane   Ready    control-plane   ...   v1.34.0
k8s-playlist-worker          Ready    <none>          ...   v1.34.0
k8s-playlist-worker2         Ready    <none>          ...   v1.34.0
```

**Three nodes.** Remember that number for step 2.5.

### 2.3 Create a second cluster

```bash
kind create cluster --name k8s-test
```

Notice there is **no config file**. Without `--config`, Kind builds a plain
single-node cluster. That is useful here: it is quicker, and the different node count
makes the two clusters obviously different.

```bash
kind get clusters
```

```
k8s-playlist
k8s-test
```

Two clusters. Same laptop. Both running right now.

### 2.4 Contexts: how kubectl knows where to send things

```bash
kubectl config get-contexts
```

```
CURRENT   NAME                CLUSTER             AUTHINFO            NAMESPACE
          kind-k8s-playlist   kind-k8s-playlist   kind-k8s-playlist
*         kind-k8s-test       kind-k8s-test       kind-k8s-test
```

kubectl is one remote control for many clusters. A **context** is a saved channel:
cluster, user, and default namespace. The `*` marks the channel you are on.

Notice Kind switched you to the new cluster the moment it finished building it. That
is convenient, and it is also exactly how people end up running commands against a
cluster they did not mean to.

```bash
kubectl config current-context
```

Make that a habit before anything that changes something. Here the worst case is
deleting a test Pod. In a job, the worst case is production.

### 2.5 Proving they are separate

You are on `k8s-test`. Count the nodes:

```bash
kubectl get nodes
```

```
NAME                     STATUS   ROLES           AGE   VERSION
k8s-test-control-plane   Ready    control-plane   40s   v1.34.0
```

**One node.** Now switch back:

```bash
kubectl config use-context kind-k8s-playlist
kubectl get nodes
```

**Three nodes.** Same command, different answer. kubectl did not change — where it
was pointing changed. That is what a context is.

### 2.6 Proving it with something you made

Node counts could be a coincidence. Make something instead. You are on
`k8s-playlist`:

```bash
kubectl create namespace only-in-playlist
kubectl get namespaces
```

`only-in-playlist` is in the list. Now switch and look again:

```bash
kubectl config use-context kind-k8s-test
kubectl get namespaces
```

**It is not there.** It was created thirty seconds ago and it is nowhere to be seen —
because it is in the other cluster. Two separate worlds.

Switch back and clean up:

```bash
kubectl config use-context kind-k8s-playlist
kubectl delete namespace only-in-playlist
```

### 2.7 Why anyone would want two clusters

This is not a party trick. Real reasons:

- **dev / staging / production** — the normal setup at any company
- **Testing a Kubernetes upgrade** before touching the real one
- **Different customers** kept completely apart
- **Trying something destructive** without risking your real work

At work you will have a context for dev and a context for production sitting in the
same list, one line apart. That is why `current-context` is a habit worth building.

> **You should now be able to**
> - Say what a cluster contains
> - Create a second cluster with one command
> - List contexts and read the `*`
> - Switch between clusters
> - Explain why something made in one is invisible in the other

---

## Part 3 — Deleting a cluster

New people treat clusters as precious. Local clusters are disposable, and that is a
feature, not a compromise.

### 3.1 Delete the test cluster

Check where you are first:

```bash
kubectl config current-context
```

Then:

```bash
kind delete cluster --name k8s-test
```

```
Deleting cluster "k8s-test" ...
Deleted nodes: ["k8s-test-control-plane"]
```

Two seconds. Everything in it is gone — namespaces, apps, data, all of it. That is
fine, because it can be rebuilt with one command.

### 3.2 Confirm what is left

```bash
kind get clusters
kubectl config get-contexts
```

Only `k8s-playlist` should remain.

> **If the old context is still listed**, Kind did not tidy it up. That happens. A
> context is just a bookmark, and deleting a cluster does not always delete the
> bookmark. A bookmark pointing at nothing gives you `connection refused` on every
> command, which is confusing the first time:
>
> ```bash
> kubectl config delete-context kind-k8s-test
> ```

### 3.3 Make sure you are on a working cluster

Deleting the active cluster can leave you pointed at nothing, so check before
carrying on:

```bash
kubectl config use-context kind-k8s-playlist
kubectl get nodes
```

Three nodes, all `Ready`. Do not continue until you see that.

### 3.4 The mindset worth keeping

For the rest of this playlist: **if your cluster is broken and you cannot see why
within a couple of minutes, delete it and make a new one.** Thirty seconds. Do not
spend an hour repairing something you can replace — that is exactly why the cluster
is described in a file instead of typed as flags.

> **You should now be able to**
> - Delete a cluster by name
> - Check what is left with `kind get clusters`
> - Clean up a leftover context
> - Treat a local cluster as replaceable

---

## Part 4 — Namespaces

A namespace is a folder inside your cluster. That is the whole idea — but there is
one important thing it is *not*, covered in 4.8.

### 4.1 What is already there

```bash
kubectl get namespaces
```

```
NAME                 STATUS   AGE
default              Active   ...
kube-node-lease      Active   ...
kube-public          Active   ...
kube-system          Active   ...
local-path-storage   Active   ...
```

| Namespace | What lives there |
| --- | --- |
| `default` | Where your things go if you do not say otherwise |
| `kube-system` | **Kubernetes itself** — API server, scheduler, DNS |
| `kube-public` | Readable by anyone, rarely used |
| `kube-node-lease` | Node heartbeats. Ignore it. |
| `local-path-storage` | Kind's storage component |

Kubernetes keeps its own parts in `kube-system` so they do not get mixed up with
yours. You get `default` for free.

### 4.2 Why they exist

```bash
kubectl get pods -A
```

Thirteen or so Pods, and you have not deployed anything. Now imagine a real company:
three teams, four apps each, dev and staging in the same cluster. Hundreds of Pods in
one list. Namespaces are how that stays usable.

### 4.3 Create one

```bash
kubectl create namespace dev
kubectl get namespaces
```

`dev` appears. One command.

### 4.4 Put something in it

```bash
kubectl create deployment web --image=nginx -n dev
```

> Deployments are Part 5. For now, treat this as *something to put in a folder* — the
> details come shortly.

```bash
# nothing in default
kubectl get pods

# but it is in dev
kubectl get pods -n dev
```

Same command, one flag's difference. `-n` means *look in this folder*.

### 4.5 The three ways to choose a namespace

| Flag | Meaning |
| --- | --- |
| *(nothing)* | the current namespace, usually `default` |
| `-n dev` | just the `dev` namespace |
| `-A` | **every** namespace |

```bash
kubectl get pods -A
```

The `web` Pod now sits in the list next to Kubernetes' own Pods, and the `NAMESPACE`
column means something.

### 4.6 Stop typing `-n` every time

```bash
# check where you are
kubectl config current-context

# make dev the default for this context
kubectl config set-context --current --namespace=dev

# now plain commands look in dev
kubectl get pods

# and it is saved in the context
kubectl config get-contexts
```

The `NAMESPACE` column now says `dev`.

A context is cluster **plus namespace**. You just changed half your bookmark. This
saves a lot of typing, and causes a lot of confusion when you forget you did it — so
put it back:

```bash
kubectl config set-context --current --namespace=default
kubectl get pods
```

Empty again. Nothing was deleted; you are just looking in a different folder.

### 4.7 Deleting a namespace, and what goes with it

```bash
kubectl get all -n dev
```

That shows the Deployment, its ReplicaSet and its Pod.

```bash
kubectl delete namespace dev
kubectl get pods -n dev
```

```
No resources found in dev namespace.
```

**Deleting a namespace deletes everything inside it.** The Deployment was never
deleted directly — the folder went, and it went with it. This is the fastest way to
clean up after yourself, and the fastest way to ruin an afternoon. Read the namespace
name twice before pressing enter.

### 4.8 What namespaces are NOT

This is the most valuable paragraph in Part 4.

**Namespaces organise. They do not isolate.** By default, a Pod in `dev` can talk to
a Pod in `production` over the network with no problem at all. Nothing is blocked.
Stopping that traffic needs NetworkPolicies, which is a much later chapter.

For now: namespaces are folders, not walls.

### 4.9 Not everything lives in a namespace

Remember the `NAMESPACED` column from 1.5:

```bash
kubectl api-resources --namespaced=false
```

Nodes, Namespaces themselves, PersistentVolumes. A node is a machine, and a machine
cannot be in a folder — anything belonging to the whole cluster has no namespace.

> **You should now be able to**
> - List namespaces and say what `kube-system` is for
> - Create one and put something in it
> - Use `-n` and `-A`
> - Change the default namespace on your context, and change it back
> - Say what deleting a namespace takes with it
> - **Say why namespaces are not a security boundary**

---

## Part 5 — Deployments

A Deployment is what you actually create to run an application.

### 5.1 Create one

Start from a clean spot:

```bash
kubectl config current-context
kubectl get all
```

Then:

```bash
kubectl create deployment my-app --image=nginx
```

```
deployment.apps/my-app created
```

One line. You did not say which machine to use, how to start it, or what to do if it
crashes. You said *what you want running*, and Kubernetes works out the rest. That
difference is the whole point of Kubernetes.

### 5.2 Look at it

```bash
kubectl get deployments
```

```
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
my-app   1/1     1            1           15s
```

| Column | Meaning |
| --- | --- |
| `READY` | how many are running / how many you asked for |
| `UP-TO-DATE` | how many are the newest version |
| `AVAILABLE` | how many are actually usable right now |

`1/1` means: you asked for one, one is running. Those two numbers are the whole
philosophy — what you want, and what you have.

### 5.3 Scale it

```bash
kubectl scale deployment my-app --replicas=3
kubectl get deployments
```

```
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
my-app   3/3     3            3           60s
```

You did not start two more copies. You changed a number from 1 to 3, and something
else did the work. Part 6 is about who.

### 5.4 See where the copies landed

```bash
kubectl get pods -o wide
```

Look at the `NODE` column — the three copies are spread across your worker nodes. You
never said a word about machines; the scheduler decided.

> This is why chapter 1 built a cluster with two workers. On a single-node cluster all
> three Pods sit on the same node, and the point is much harder to see.

### 5.5 Describe it

```bash
kubectl describe deployment my-app
```

Scroll to the bottom, to **Events**. Events are a diary of what Kubernetes did and
when. When something is broken, this is the first place to look — before the logs.

### 5.6 Something you did not ask for

```bash
kubectl get all
```

```
NAME                          READY   STATUS    RESTARTS   AGE
pod/my-app-xxxxxxxxxx-aaaaa   1/1     Running   0          2m
pod/my-app-xxxxxxxxxx-bbbbb   1/1     Running   0          60s
pod/my-app-xxxxxxxxxx-ccccc   1/1     Running   0          60s

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-app   3/3     3            3           2m

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/my-app-xxxxxxxxxx   3         3         3       2m
```

You created **one** thing. There are **three** kinds of thing on screen. You never
asked for a ReplicaSet — so where did it come from?

> **You should now be able to**
> - Create a Deployment with one command
> - Read `READY`, `UP-TO-DATE` and `AVAILABLE`
> - Scale it
> - Find Events with `describe`

---

## Part 6 — ReplicaSets

### 6.1 The answer

```bash
kubectl get replicasets
```

```
NAME                DESIRED   CURRENT   READY   AGE
my-app-xxxxxxxxxx   3         3         3       3m
```

The Deployment made it. **A Deployment does not run Pods** — it manages a ReplicaSet,
and the ReplicaSet runs the Pods.

### 6.2 The chain

```
        YOU
         │  kubectl create deployment my-app --image=nginx
         ▼
   ┌───────────────┐
   │  DEPLOYMENT   │   "I handle versions and updates"
   └───────┬───────┘
           │ creates and owns
           ▼
   ┌───────────────┐
   │  REPLICASET   │   "I keep exactly 3 Pods alive. That is my only job."
   └───────┬───────┘
           │ creates and owns
           ▼
   ┌───────┬───────┬───────┐
   │ POD   │ POD   │ POD   │   "We run the actual container"
   └───────┴───────┴───────┘
```

| Layer | Its one job |
| --- | --- |
| **Deployment** | Handles *change* — new versions, rollouts, rollbacks |
| **ReplicaSet** | Handles *count* — keep exactly N Pods alive |
| **Pod** | Handles *running* — one instance of your container |

Each layer does one job, which is why there are three of them. The ReplicaSet has no
idea what version your app is; it only counts. The Deployment does not count Pods; it
makes new ReplicaSets when things change.

### 6.3 Where the strange name comes from

```bash
kubectl get rs
```

The name is `my-app-` plus a random-looking string. That suffix is a fingerprint of
the Pod template — the recipe. Change the recipe and the fingerprint changes, so you
get a **new** ReplicaSet.

That is exactly how rolling updates and rollbacks work, and it gets a chapter of its
own later. For now, just notice the name is not random — it means something.

### 6.4 Every object knows its parent

```bash
kubectl describe rs
```

Look for `Controlled By: Deployment/my-app`.

Now for a Pod:

```bash
kubectl get pods
kubectl describe pod <one-pod-name>
```

Look for `Controlled By: ReplicaSet/my-app-xxxxxxxxxx`.

The chain is not just a diagram — it is written inside the objects themselves.

### 6.5 Watch the ReplicaSet do its job

```bash
kubectl scale deployment my-app --replicas=2
kubectl get rs
kubectl get pods
```

```
NAME                DESIRED   CURRENT   READY   AGE
my-app-xxxxxxxxxx   2         2         2       5m
```

You told the Deployment. The Deployment told the ReplicaSet. The ReplicaSet removed a
Pod. Nobody touched a Pod directly.

Scale back up for the next part:

```bash
kubectl scale deployment my-app --replicas=3
```

### 6.6 Why you never create one yourself

You now know what a ReplicaSet is, and you will almost never make one. Always create
a Deployment: you get the ReplicaSet for free, plus versioning and rollbacks that a
bare ReplicaSet cannot give you.

Knowing it is there still matters — when something is wrong, `kubectl get rs` is
often where the answer is.

> **You should now be able to**
> - Say the chain: Deployment → ReplicaSet → Pods
> - Say what each layer is responsible for
> - Find `Controlled By` with `describe`
> - Explain why you create Deployments, not ReplicaSets

---

## Part 7 — Pods

### 7.1 What a Pod is

```bash
kubectl get pods
```

A **Pod** is the smallest thing Kubernetes runs. It wraps one container — sometimes a
few that must live together — and gives them a shared IP address and shared storage.

Kubernetes does not run containers. It runs Pods, and Pods contain containers. Almost
always one container per Pod.

### 7.2 Look inside one

```bash
kubectl get pods -o wide
```

Look at `IP` and `NODE` — every Pod has its own IP address and lives on a specific
machine.

```bash
kubectl describe pod <pod-name>
```

| Section | Why it matters |
| --- | --- |
| `Node:` | which machine it is on |
| `Status:` | `Running`, `Pending`, `CrashLoopBackOff`… |
| `Controlled By:` | its ReplicaSet — the chain again |
| `Containers:` | the image and its state |
| `Events:` | pulled, created, started — or why it failed |

When a Pod misbehaves, the answer is in Events at the bottom of `describe` about 90%
of the time.

### 7.3 Talk to the container

```bash
# what has it printed?
kubectl logs <pod-name>

# get a shell inside it
kubectl exec -it <pod-name> -- sh
```

Inside the container:

```sh
ls
hostname
exit
```

`hostname` prints the Pod's name — you are genuinely inside the thing that is
running.

### 7.4 Self-healing, demonstrated

This is the part worth doing carefully.

Open a **second terminal** and start a watch there:

```bash
kubectl get pods -w
```

Leave it running where you can see it. In your first terminal, pick a Pod and kill
it:

```bash
kubectl get pods
kubectl delete pod <pod-name>
```

Watch the second terminal. The Pod goes `Terminating`, and a **new Pod with a new
name** appears and goes `Running` — within seconds.

```bash
kubectl get pods
```

Three Pods again. One has a different name and a much younger `AGE`.

You deleted it. You did not replace it. The ReplicaSet noticed it had two Pods when
it was told to keep three, and fixed it. Nobody was paged, nobody woke up. That is
self-healing, and it is why people put up with how complicated Kubernetes is.

### 7.5 A Pod with no parent

Now the opposite case — this is what makes the last step mean something.

```bash
kubectl run lonely-pod --image=nginx
kubectl get pods
```

`kubectl run` makes a bare Pod. No Deployment, no ReplicaSet, nothing watching it.

```bash
kubectl describe pod lonely-pod
```

There is **no `Controlled By:` line**. Now delete it:

```bash
kubectl delete pod lonely-pod
kubectl get pods
```

**It does not come back.** Gone permanently.

Same command as before, completely different outcome — because nothing was
responsible for it. This is why you create Deployments and not Pods. A Pod on its own
has nobody looking after it.

### 7.6 Deleting the Deployment

```bash
kubectl delete deployment my-app
kubectl get all
```

Everything goes — Deployment, ReplicaSet, and all three Pods. That is **cascading
deletion**: delete the parent and the children go too, because Kubernetes knows who
owns whom.

### 7.7 The whole chapter in one line

You create a Deployment. It makes a ReplicaSet. That makes Pods. The Pods run your
containers. If one dies, the ReplicaSet makes another.

And you did all of that without writing a single file. Next chapter, you write it
down.

> **You should now be able to**
> - Say what a Pod is and what it wraps
> - Read `describe` output, especially Events
> - Use `logs` and `exec`
> - **Delete a managed Pod and explain why it came back**
> - **Delete a bare Pod and explain why it did not**
> - Explain cascading deletion

---

## Cleaning up

To remove everything this chapter created and get back to a clean cluster:

```bash
# make sure you are on the right cluster
kubectl config use-context kind-k8s-playlist

# back to the default namespace
kubectl config set-context --current --namespace=default

# remove what this chapter created
kubectl delete deployment --all
kubectl delete pod --all
kubectl delete namespace dev only-in-playlist --ignore-not-found

# remove the second cluster, if it is still around
kind delete cluster --name k8s-test

# confirm
kind get clusters          # only k8s-playlist
kubectl get all            # only the kubernetes service
kubectl get ns             # only the built-in ones
```

If the cluster itself ends up in a strange state, do not debug it — replace it:

```bash
kind delete cluster --name k8s-playlist
kind create cluster --name k8s-playlist --config "../1.kind/kind-setup.yaml"
```

---

## Command cheat sheet

```bash
# ---- the shape ----
# kubectl <verb> <resource type> <name> <options>

# ---- looking around ----
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl get pods -w
kubectl api-resources
kubectl explain pod
kubectl get --help

# ---- clusters ----
kind get clusters
kind create cluster --name k8s-test
kind delete cluster --name k8s-test

# ---- contexts: which cluster and namespace ----
kubectl config current-context
kubectl config get-contexts
kubectl config use-context kind-k8s-playlist
kubectl config delete-context <old-name>
kubectl config set-context --current --namespace=dev

# ---- namespaces ----
kubectl get namespaces
kubectl create namespace dev
kubectl get pods -n dev
kubectl get pods -A
kubectl api-resources --namespaced=false
kubectl delete namespace dev

# ---- deployments ----
kubectl create deployment my-app --image=nginx
kubectl get deployments
kubectl describe deployment my-app
kubectl scale deployment my-app --replicas=3
kubectl delete deployment my-app

# ---- replicasets ----
kubectl get rs
kubectl describe rs

# ---- pods ----
kubectl get pods -o wide
kubectl describe pod <name>
kubectl logs <name>
kubectl exec -it <name> -- sh
kubectl delete pod <name>
kubectl run lonely-pod --image=nginx     # a Pod with no parent

# ---- see everything at once ----
kubectl get all
kubectl get all -n dev
```

---

## Chapter checklist

- [ ] Break any kubectl command into verb, type, name and options
- [ ] Switch output with `-o wide`, `-o yaml` and `-w`
- [ ] Say what a cluster contains, and run two at the same time
- [ ] Switch between clusters, and explain why they cannot see each other
- [ ] Delete a cluster without worrying
- [ ] Create a namespace, work inside it, and delete it
- [ ] Say why namespaces are folders and **not** walls
- [ ] Create and scale a Deployment
- [ ] Draw the chain: Deployment → ReplicaSet → Pods, and say what each layer does
- [ ] Delete a managed Pod and explain why a new one appears
- [ ] Delete a bare Pod and explain why nothing replaces it
- [ ] Explain cascading deletion

---

## What comes next

Everything in this chapter was typed by hand. That is great for learning and no good
for real work — nobody can review a command you typed last Tuesday, and you cannot
keep it in Git.

**Next: Kubernetes YAML explained.** We take this exact Deployment and write it down
in a file. Everything on screen will already be familiar, because you built it by
hand first.

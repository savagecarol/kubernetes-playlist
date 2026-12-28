# 2. Minikube — The Other Way to Run Kubernetes Locally

> **Playlist video 3 — Kind and Minikube setup** (second half)
> Before this: [1. Kind](../1.kind/) — read that one first.
> After this: [3. Kubernetes Basics](../3.kubernetes%20basics/).

In the last folder we built a cluster with **Kind**. This folder covers **Minikube**,
the other tool people use for a local cluster.

> **Heads up before you read:** this playlist continues with **Kind**. You do *not*
> have to install Minikube to follow along. This folder exists for two reasons:
>
> 1. **You will meet it everywhere.** Most Kubernetes tutorials on the internet start
>    with `minikube start`. You should know what that command does.
> 2. **Sometimes it is the better choice.** There are real situations where Minikube
>    wins, and they are listed at the end.
>
> If you are happy with Kind, read this folder once for understanding, then move on.

There are **no YAML files in this folder** — and that is a lesson in itself. Minikube
is configured with **command-line flags**, not a config file. That difference matters
more than it sounds, and we come back to it in [section 11](#11-minikube-vs-kind).

---

## Table of contents

1. [What Minikube is](#1-what-minikube-is)
2. [What you need before you start](#2-what-you-need-before-you-start)
3. [Install it](#3-install-it)
4. [Drivers — the one idea you must understand](#4-drivers--the-one-idea-you-must-understand)
5. [Start your first cluster](#5-start-your-first-cluster)
6. [Profiles — running more than one cluster](#6-profiles--running-more-than-one-cluster)
7. [Look inside the cluster](#7-look-inside-the-cluster)
8. [Addons — Minikube's best feature](#8-addons--minikubes-best-feature)
9. [Reaching your app from your browser](#9-reaching-your-app-from-your-browser)
10. [Stop, pause and delete](#10-stop-pause-and-delete)
11. [Minikube vs Kind](#11-minikube-vs-kind)
12. [When you should pick Minikube](#12-when-you-should-pick-minikube)
13. [When things go wrong](#13-when-things-go-wrong)
14. [Command cheat sheet](#14-command-cheat-sheet)

---

## 1. What Minikube is

Minikube builds a **single-machine Kubernetes cluster on your computer**. Same goal
as Kind, different approach.

Remember what Kind does: every node is a Docker container. Minikube is more flexible —
it can build your node as a Docker container **or** as a full virtual machine.

```
                  KIND                              MINIKUBE
         ┌────────────────────┐          ┌──────────────────────────┐
         │   always Docker    │          │  Docker container   OR   │
         │     containers     │          │  a real virtual machine  │
         └────────────────────┘          └──────────────────────────┘
                  │                                    │
                  ▼                                    ▼
         ┌────────────────────┐          ┌──────────────────────────┐
         │  real Kubernetes   │          │     real Kubernetes      │
         └────────────────────┘          └──────────────────────────┘
```

Both give you genuine, unmodified Kubernetes. Your Pods, Deployments and Services
behave identically. The difference is only in *how the machine underneath is made*,
and in the convenience tools wrapped around it.

Minikube is also the **older** of the two and is run by the Kubernetes project
itself, which is why so many tutorials use it.

---

## 2. What you need before you start

### Hardware

| | Minimum | Comfortable |
| --- | --- | --- |
| CPU cores | 2 | 4 |
| RAM free | 4 GB | 8 GB |
| Free disk space | 20 GB | 40 GB |

Minikube asks for a little more than Kind, especially if you use a virtual machine
driver, because a VM reserves its memory up front instead of sharing it.

### Something to build the machine with

You need at least one **driver** installed (drivers are explained next). The easiest
is the one you already have from the Kind lesson:

- **Docker** — Docker Desktop, OrbStack or Colima

If Docker is running, you have everything you need.

---

## 3. Install it

### macOS

```bash
brew install minikube
```

### Linux

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64
```

### Windows

```powershell
winget install -e --id Kubernetes.minikube
```

### Check it worked

```bash
minikube version
```

> **You still need kubectl.** Minikube builds the cluster; kubectl drives it.
> If you did the [Kind lesson](../1.kind/) you already have it.
>
> If you do not, Minikube can lend you its own copy:
> ```bash
> minikube kubectl -- get pods -A
> ```
> Note the `--`. Everything after it is passed to kubectl. It works, but it is
> clumsy to type — install kubectl properly instead.

---

## 4. Drivers — the one idea you must understand

If you only remember one thing from this folder, make it this.

A **driver** is *what Minikube uses to build the machine your cluster runs on*.
Pick a driver and you have picked how heavy, how fast and how isolated your cluster is.

| Driver | What it builds | Platform | Notes |
| --- | --- | --- | --- |
| `docker` | A Docker container | Mac / Linux / Windows | **The default and the one to use.** Fastest, lightest. |
| `podman` | A Podman container | Mac / Linux | For people who do not use Docker. |
| `qemu` | A real virtual machine | Mac / Linux | Heavier, but properly isolated. |
| `vfkit` | A real virtual machine | Mac (Apple Silicon) | Apple's own virtualisation. |
| `hyperv` | A real virtual machine | Windows Pro/Enterprise | Needs Hyper-V turned on. |
| `virtualbox` | A real virtual machine | Mac / Linux / Windows | Works everywhere, slowest. |
| `none` | **Nothing** — installs onto the machine itself | Linux only | Dangerous on a laptop. Changes your actual system. |

Choose one explicitly so you always know what you are getting:

```bash
minikube start --driver=docker
```

### Container driver or VM driver?

```
  CONTAINER DRIVER (docker)              VM DRIVER (qemu, virtualbox…)
  ─────────────────────────              ────────────────────────────
  Starts in ~60 seconds                  Starts in ~2–3 minutes
  Shares your computer's kernel          Has its own kernel
  Uses memory only as needed             Reserves all its memory up front
  Lighter                                Heavier
  Good enough for 99% of learning        Better isolation
```

**Use `docker` unless you have a specific reason not to.** A VM driver is worth it
when you need to test something the shared kernel will not let you do, or when you
want a cluster that genuinely cannot touch the rest of your machine.

### Saving your preferences

Tired of typing the same flags? Minikube remembers defaults for you:

```bash
minikube config set driver docker
minikube config set memory 4096
minikube config set cpus 2

minikube config view     # see what you have saved
```

After that, plain `minikube start` uses those values. **This is Minikube's answer
to a config file** — the settings live in Minikube's own folder on your machine
rather than in a file you can commit to Git. Keep that in mind; it comes up again
in [section 11](#11-minikube-vs-kind).

---

## 5. Start your first cluster

```bash
minikube start --driver=docker --profile=mk-learn
```

Reading that command:

- `--driver=docker` — build the node as a Docker container
- `--profile=mk-learn` — the name of this cluster (Minikube calls names *profiles*)

Give it about a minute the first time. You will see output like:

```
😄  [mk-learn] minikube v1.xx.x on Darwin
✨  Using the docker driver based on user configuration
👍  Starting "mk-learn" primary control-plane node in "mk-learn" cluster
🚜  Pulling base image ...
🔥  Creating docker container (CPUs=2, Memory=4000MB) ...
🐳  Preparing Kubernetes v1.xx.x on Docker ...
🔎  Verifying Kubernetes components...
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "mk-learn" cluster
```

That last line is the same favour Kind did for you — **kubectl is already pointed at
the new cluster**, so you can start working immediately.

### Useful start-time flags

```bash
# give it more resources
minikube start --cpus=4 --memory=8192

# pick an exact Kubernetes version (handy for matching a tutorial)
minikube start --kubernetes-version=v1.34.0

# build a multi-node cluster
minikube start --nodes=3

# use a networking plugin that actually enforces NetworkPolicies
minikube start --cni=calico
```

> **That last one is genuinely useful later.** At video 25 we work with
> NetworkPolicies, and the default networking in both Kind and Minikube accepts your
> policies while enforcing nothing. Minikube can fix that with a single flag at start
> time. On Kind we install Calico or Cilium ourselves.

---

## 6. Profiles — running more than one cluster

A **profile** is Minikube's word for *a named cluster*. It is the same idea as
`--name` in Kind.

If you leave `--profile` out, your cluster is called `minikube`. That is fine until
you want a second one, so get into the habit of naming them.

```bash
minikube profile list          # every cluster you have, and its status
minikube profile mk-learn      # make this one the default for later commands
```

Once you set a default profile, you can drop `--profile` from your commands. Until
then, add it to every command — otherwise you are talking to the cluster named
`minikube` without meaning to.

### Which cluster is kubectl pointing at?

Exactly as in the Kind lesson, your cluster's **context** is how kubectl knows where
to send commands. Minikube names the context after the profile:

```bash
kubectl config get-contexts        # * marks the active one
kubectl config current-context
kubectl config use-context mk-learn
```

If a context ever gets out of step with reality, Minikube can rewrite it:

```bash
minikube update-context --profile=mk-learn
```

> **Kind contexts are prefixed, Minikube contexts are not.** A Kind cluster named
> `k8s-playlist` gives you the context `kind-k8s-playlist`. A Minikube profile named
> `mk-learn` gives you the context `mk-learn`. Small detail, easy to trip on when
> both tools are installed.

---

## 7. Look inside the cluster

### Minikube's own health check

```bash
minikube status --profile=mk-learn
```

```
mk-learn
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Four green lights. This command is Minikube-specific and tells you about the
*machine*, not the cluster — it is the first thing to run when something feels wrong.

### Then the normal Kubernetes commands

From here on, nothing is Minikube-specific. These are the same commands from the
Kind lesson, because this is the same Kubernetes:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

You will see the same system Pods you saw on Kind — `etcd`, `kube-apiserver`,
`kube-scheduler`, `kube-controller-manager`, `kube-proxy`, `coredns` — plus
`storage-provisioner`, which is Minikube's equivalent of Kind's
`local-path-provisioner`.

> **This is the point of the whole video.** Two completely different tools, the same
> Kubernetes underneath. Everything you learn from video 4 onward works on either.

### Extras Kind does not have

```bash
minikube ip --profile=mk-learn      # the node's IP address
minikube ssh --profile=mk-learn     # get a shell inside the node
minikube logs --profile=mk-learn    # logs from the machine itself
```

`minikube ssh` is a nice teaching tool — it drops you *inside* the node so you can
see the containers running there with your own eyes.

### Adding nodes later

Minikube can grow a running cluster, which Kind cannot:

```bash
minikube node add --profile=mk-learn
minikube node list --profile=mk-learn
```

With Kind, changing the number of nodes means deleting the cluster and recreating it
from the YAML file. This is a genuine Minikube advantage.

---

## 8. Addons — Minikube's best feature

An **addon** is an extra piece of software that Minikube can install into your
cluster with one command. No YAML to find, no install guide to follow.

```bash
minikube addons list                            # what is available
minikube addons enable ingress                  # turn one on
minikube addons disable ingress                 # turn it off
```

The ones that matter for this playlist:

| Addon | What it gives you | We need it at |
| --- | --- | --- |
| `storage-provisioner` | Creates storage on demand (on by default) | Video 18 — Storage |
| `metrics-server` | Makes `kubectl top` and autoscaling work | Video 17 — HPA |
| `ingress` | An NGINX Ingress controller, ready to use | Video 23 — Ingress |
| `dashboard` | A web UI for the cluster | Any time |
| `registry` | A container registry inside the cluster | Advanced |

### Why this is a big deal

On Kind, turning on metrics-server or an Ingress controller means finding the right
install command and applying someone else's YAML. On Minikube it is one line.

**But there is a trade-off, and it is worth saying out loud:** the easy path hides
the work. When you run `minikube addons enable ingress`, you do not see what was
installed or how it was wired up. In this playlist we install these things the manual
way on Kind — slower, but you will understand what an Ingress controller actually
*is* instead of just knowing the command that summons one.

Use addons when you want to get on with the lesson. Install things by hand when the
lesson *is* the thing.

### The dashboard

```bash
minikube dashboard --profile=mk-learn
```

Opens a graphical view of your whole cluster in your browser. It is genuinely nice
for a first look around — you can click through namespaces, Pods and Deployments and
see the shape of things.

Add `--url` to print the address instead of opening a browser:

```bash
minikube dashboard --url --profile=mk-learn
```

> Look at the dashboard once, early, to build a mental picture. Then close it and use
> kubectl. Every job you will ever do uses kubectl; almost none of them have a
> dashboard sitting there.

---

## 9. Reaching your app from your browser

This is where Minikube is clearly friendlier than Kind, so it is worth understanding
even if you stay on Kind.

Your app runs **inside** the cluster. Your browser lives **outside** it. Something
has to connect the two. There are three ways.

### Way 1 — `kubectl port-forward` (works everywhere)

```bash
kubectl port-forward service/my-app 8080:80
```

Then open `http://localhost:8080`. This works identically on Minikube, Kind, and a
real cloud cluster. **This is what we use for most of the playlist**, precisely
because it is the same everywhere.

### Way 2 — `minikube service` (Minikube only)

```bash
minikube service my-app --profile=mk-learn           # opens your browser
minikube service my-app --url --profile=mk-learn     # just print the address
```

Minikube works out the address of a NodePort Service and opens it for you. On Kind
there is no equivalent — you must map the port when you *create* the cluster, which
is exactly why [`kind-ingress-ready.yaml`](../1.kind/kind-ingress-ready.yaml) exists.

### Way 3 — `minikube tunnel` (Minikube only)

```bash
minikube tunnel --profile=mk-learn
```

This one solves a specific, confusing problem.

A `LoadBalancer` Service normally asks the cloud provider for a public IP address.
On your laptop there is no cloud provider, so the Service sits at `<pending>`
forever — on **both** tools, by default. `minikube tunnel` pretends to be that cloud
provider and hands out a real, reachable IP.

Two things to know:

- It **runs in the foreground** and must stay open. Leave it in its own terminal tab.
- It may **ask for your password**, because binding low ports needs permission.

> On Kind, the equivalent is installing `cloud-provider-kind` yourself. Same result,
> more steps.

---

## 10. Stop, pause and delete

Minikube gives you three different ways to put a cluster down, and they are not the
same thing.

```bash
# PAUSE - freeze Kubernetes, stop it using CPU, keep everything in memory
minikube pause --profile=mk-learn
minikube unpause --profile=mk-learn

# STOP - shut the machine down, keep all your data on disk
minikube stop --profile=mk-learn
minikube start --profile=mk-learn     # comes back with everything intact

# DELETE - destroy it completely
minikube delete --profile=mk-learn
```

| Command | Machine | Your data | Restart time |
| --- | --- | --- | --- |
| `pause` | still running | kept | instant |
| `stop` | shut down | kept | ~30 seconds |
| `delete` | gone | **gone** | full rebuild |

`pause` is handy when your laptop fan spins up during a long call and you want the
cluster back afterwards exactly as it was.

### Clearing everything out

```bash
minikube delete --all              # every profile
minikube delete --all --purge      # every profile AND saved config and cached images
```

Use `--purge` when you want a genuinely clean start — it removes the `~/.minikube`
folder, including the settings you saved with `minikube config set` and several
gigabytes of cached images.

---

## 11. Minikube vs Kind

Both tools do the same job well. Here is the honest comparison.

| | **Kind** | **Minikube** |
| --- | --- | --- |
| What a node is | Always a Docker container | A container **or** a real VM |
| Start time | ~30–45 seconds | ~60–90 seconds |
| Memory used | Lower | Higher (much higher with a VM) |
| How you configure it | **A YAML file** | **Command-line flags** |
| Multi-node | Lines in the YAML, set at creation | `--nodes 3`, and you can add more later |
| Built-in dashboard | No | Yes |
| Built-in addons | No | Yes — ingress, metrics-server, registry… |
| Reaching a NodePort | Must be planned at creation time | `minikube service` |
| `LoadBalancer` Services | Install `cloud-provider-kind` | `minikube tunnel` |
| Choosing a CNI | Install it yourself | `--cni=calico` at start |
| Shell into a node | `docker exec` | `minikube ssh` |
| Mainly used for | CI pipelines, testing Kubernetes itself | Learning, local development |

### Why this playlist uses Kind

Three reasons, in order of importance:

**1. The cluster is a file you can commit.** This is the real one. A Kind cluster is
described by [`kind-setup.yaml`](../1.kind/kind-setup.yaml) — a file sitting in this
repository that you can read, change, and hand to someone else. Minikube's equivalent
is a list of flags you typed once and a settings folder on your own machine. Nobody
can clone that.

That also makes Kind a better fit for the way Kubernetes is actually used: you
describe what you want in a file, and the tool makes it so. Learning that habit on
day one is worth more than a dashboard.

**2. It is faster and lighter.** You will delete and recreate your cluster many times
in this playlist. Thirty seconds beats ninety, every single time.

**3. It behaves the same on every machine.** Minikube's behaviour shifts with the
driver you picked. When you are following a video, you want your screen to match the
screen you are watching.

### When Minikube would have been the better pick

Being fair to it — Minikube wins when:

- You want a **web dashboard** to look around in.
- You want **Ingress or metrics-server working in one command** instead of installing
  them yourself.
- You need a **real VM**, not a container, for stronger isolation.
- You want to **add nodes to a cluster that already exists**.
- You are following a **tutorial written for Minikube** and want the commands to match.
- `minikube tunnel` would save you an afternoon of `LoadBalancer` confusion.

---

## 12. When you should pick Minikube

Short version: **if you are following this playlist, use Kind.** Everything from
video 4 onward is plain Kubernetes and runs on either tool — only the cluster
creation command changes.

Switch to Minikube if any of these are true for you:

- Docker will not run properly on your machine, but a VM will
- You want the dashboard while you are still finding your feet
- You are on Windows without Docker Desktop but with Hyper-V
- You are working through other tutorials that assume Minikube

Where a later video depends on something that differs between the two tools, that
video's README will say so and give you both commands.

---

## 13. When things go wrong

| What you see | What it means | Fix |
| --- | --- | --- |
| `Unable to pick a default driver` | No driver installed, or Docker is not running | Start Docker, or pass `--driver=` explicitly |
| Start hangs on *"Pulling base image"* | Slow download, first run only | Wait. It is cached afterwards. |
| `Exiting due to RSRC_INSUFFICIENT_CORES` | Driver has fewer than 2 CPUs | Raise Docker Desktop's CPU limit |
| `Insufficient memory` | Not enough RAM given to the driver | Raise Docker's memory, or `--memory=2048` |
| Everything is slow | VM driver on a small machine | Switch to `--driver=docker` |
| `LoadBalancer` stuck `<pending>` | No cloud provider on a laptop | Run `minikube tunnel` in another tab |
| kubectl talks to the wrong cluster | Wrong context | `kubectl config use-context <profile>` |
| Cluster is running but kubectl cannot reach it | Context is stale | `minikube update-context --profile=<name>` |
| `minikube service` opens a dead page | The Pods behind it are not ready | `kubectl get pods` and check |
| Broken in a way you cannot explain | — | `minikube delete` and start again |

**Same rule as the Kind lesson:** a local cluster is disposable. If it is broken and
the reason is not obvious within a few minutes, delete it and build a new one. Do not
spend an hour repairing something you can replace in ninety seconds.

---

## 14. Command cheat sheet

```bash
# ---- create ----
minikube start --driver=docker --profile=mk-learn
minikube start --nodes=3 --driver=docker --profile=mk-learn
minikube start --kubernetes-version=v1.34.0 --profile=mk-learn
minikube start --cni=calico --profile=mk-learn

# ---- defaults, so you stop retyping flags ----
minikube config set driver docker
minikube config set memory 4096
minikube config view

# ---- profiles (clusters) ----
minikube profile list
minikube profile mk-learn

# ---- look around ----
minikube status --profile=mk-learn
minikube ip --profile=mk-learn
minikube ssh --profile=mk-learn
minikube logs --profile=mk-learn
minikube node list --profile=mk-learn

# ---- plain kubernetes, same as everywhere ----
kubectl cluster-info
kubectl get nodes
kubectl get pods -A

# ---- which cluster am I on? ----
kubectl config current-context
kubectl config get-contexts
kubectl config use-context mk-learn
minikube update-context --profile=mk-learn

# ---- addons ----
minikube addons list
minikube addons enable ingress
minikube addons enable metrics-server
minikube dashboard --profile=mk-learn

# ---- reaching your app ----
kubectl port-forward service/my-app 8080:80
minikube service my-app --url --profile=mk-learn
minikube tunnel --profile=mk-learn

# ---- add a node to a running cluster ----
minikube node add --profile=mk-learn

# ---- shut it down ----
minikube pause   --profile=mk-learn
minikube unpause --profile=mk-learn
minikube stop    --profile=mk-learn
minikube delete  --profile=mk-learn
minikube delete  --all --purge
```

---

## What you should be able to do now

- [ ] Explain what Minikube is and how it differs from Kind
- [ ] Explain what a driver is, and why `docker` is the sensible default
- [ ] Start a cluster with a named profile, and switch between profiles
- [ ] Check cluster health with `minikube status` and then with kubectl
- [ ] Turn an addon on, and say what the trade-off of using addons is
- [ ] Name the three ways to reach an app from your browser, and which works everywhere
- [ ] Tell the difference between `pause`, `stop` and `delete`
- [ ] Say why this playlist uses Kind — and when you would choose Minikube instead

---

## Where we go from here

You have now seen both tools and you know they produce the same Kubernetes. From the
next video onward we stop talking about *building* clusters and start *using* one.

**We continue with Kind**, using
[`kind-setup.yaml`](../1.kind/kind-setup.yaml) from the previous folder:

```bash
kind create cluster --name k8s-playlist --config kind-setup.yaml
```

If you prefer Minikube, start your cluster your way — then follow along exactly the
same. Everything from here is plain Kubernetes.

**Next up — [3. Kubernetes Basics](../3.kubernetes%20basics/):** learning to drive
the cluster you just built.

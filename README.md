# Kubernetes — From an Empty Laptop to a Running Cluster

This repository holds the notes, config files and commands that go with my
**Kubernetes YouTube playlist** — 30 videos that take you from "I have never
touched Kubernetes" to deploying, scaling and debugging a real application.

Each folder is one chapter. Every chapter has a README you can read on its own,
whether you watched the video or landed here from a search. Nothing is hidden in
a video and left out of the text.

> **Watch the playlist:** _<!-- add your playlist link here -->_

---

## What is in here right now

| Chapter | What it covers | Files |
|---|---|---|
| **[1. Kind](./1.kind/)** | Install `kubectl`, `kind` and Docker. Build a real 3-node Kubernetes cluster on your own machine and understand every line of the config that made it. | README + 3 YAML files |
| **[2. Minikube](./2.minikube/)** | The other way to run Kubernetes locally — drivers, profiles, addons — and an honest comparison so you know which one to pick and why this playlist picks Kind. | README |
| **[3. Kubernetes Basics](./3.kubernetes%20basics/)** | How `kubectl` commands are shaped. Running two clusters at once and switching between them. Namespaces, Deployments, ReplicaSets and Pods — all without writing any YAML. | README |

More chapters are added as the videos go out.

---

## Start here

If you are completely new, do these three things in order:

1. **[Chapter 1 — Kind](./1.kind/)**
   Install the tools and get a cluster running. This is the only chapter where
   you install things, so it is the longest. Everything after it is quick.

2. **[Chapter 2 — Minikube](./2.minikube/)** *(optional, but worth reading)*
   You do not need Minikube to follow this playlist. Read it anyway, because
   almost every other Kubernetes tutorial on the internet starts with
   `minikube start`, and you should know what that command does.

3. **[Chapter 3 — Kubernetes Basics](./3.kubernetes%20basics/)**
   Now actually use the cluster. Create things, break things, watch Kubernetes
   put them back.

---

## What you need

| | |
|---|---|
| **A machine** | macOS, Linux or Windows. 4 GB of free RAM is enough to start; 8 GB is comfortable. |
| **Docker** | Kind runs Kubernetes nodes as Docker containers, so Docker has to be running first. |
| **A terminal** | Any terminal. Nothing here depends on a particular shell. |
| **No cloud account** | Everything in this playlist runs on your own laptop. There is no bill at the end of the month. |

Chapter 1 walks through installing all of it, on all three operating systems.

---

## The full playlist

Thirty videos, in order. Links point at the chapter folder where that topic lives.

**Getting started**

1. What is Kubernetes?
2. Kubernetes architecture
3. Kind and Minikube setup — [1. Kind](./1.kind/) · [2. Minikube](./2.minikube/)
4. kubectl basics — [3. Kubernetes Basics](./3.kubernetes%20basics/)
5. Your first Pod
6. Kubernetes YAML explained
7. Labels, selectors and namespaces

**Running applications**

8. ReplicaSets and self-healing
9. Deployments explained
10. Services explained
11. Deploy your first complete application
12. ConfigMaps
13. Secrets
14. Rolling updates and rollbacks

**Keeping applications healthy**

15. Readiness, liveness and startup probes
16. CPU and memory requests and limits
17. Horizontal Pod Autoscaling

**Storage and other workloads**

18. Storage — volumes, PVs, PVCs and StorageClasses
19. StatefulSets and headless Services
20. Jobs and CronJobs
21. DaemonSets

**Networking and security**

22. Kubernetes networking and DNS
23. Ingress and Gateway API
24. ServiceAccounts and RBAC
25. Security contexts and NetworkPolicies
26. Scheduling controls

**Operating a cluster**

27. Helm basics
28. Monitoring and logging
29. Kubernetes troubleshooting lab
30. End-to-end Kubernetes project

From video 11 onwards the playlist builds **one application** — a frontend, a
backend and a datastore — and keeps adding to it. You are not learning from a
fresh unrelated example every time; you are growing something you already
understand.

---

## How a chapter is laid out

Every chapter README follows the same shape, so you always know where to look:

- **A short intro** — what you will be able to do by the end.
- **Numbered sections** — read top to bottom the first time.
- **Commands in copyable blocks** — with the output you should expect, so you
  can tell straight away whether it worked.
- **"When things go wrong"** — a table of the errors people actually hit, and
  what each one means.
- **A cheat sheet** — every command from the chapter in one block, for later.
- **A checklist** — what you should be able to do before moving on.

Where a chapter has YAML files, the README links to each one and explains it
line by line. The files are plain Kubernetes manifests: copy them, change them,
break them.

---

## A note on the folder numbers

Folder numbers are **chapter numbers, not video numbers.**

Chapters 1 and 2 both belong to video 3, because one video covered Kind and
Minikube together. The folders are split because they are two different tools
and you will want to look them up separately later.

Each chapter README says at the top which video it belongs to, and links to the
chapter before and after it.

---

## Using these files

Everything here is free to use. Clone it, copy commands out of it, change the
YAML, use it to teach someone else.

```bash
git clone https://github.com/savagecarol/kubernetes-playlist.git
cd kubernetes-playlist
```

If something does not work on your machine, or a step is unclear, open an issue
and tell me which chapter and which step. That feedback makes the next video
better.

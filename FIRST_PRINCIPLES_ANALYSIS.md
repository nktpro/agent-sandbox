# Agent Sandbox: First Principles Analysis

## The Problem

AI agents need to **execute code**. Code execution requires a **runtime environment** — a process with a filesystem, network stack, and compute resources. But agents are ephemeral, stateless request-response cycles, while runtime environments are stateful, long-lived processes. Something has to bridge this gap.

## Why Existing Kubernetes Primitives Don't Fit

You *can* use raw Pods, Deployments, or StatefulSets. But managing them for agent runtimes creates a cascade of problems every team solves ad-hoc:

### 1. Identity
An agent needs to reach its sandbox over the network. A Pod IP is ephemeral and changes on restart. You need a Service. But a Deployment creates *multiple* Pods behind a Service. You need exactly **one Pod per sandbox** with a **stable DNS name**. No native Kubernetes workload does this cleanly for a singleton.

### 2. State
If the Pod dies, the filesystem is gone. You need PVCs. But then you need to wire the PVC to the Pod template, name them consistently, and ensure they survive Pod restarts. StatefulSet does this — but StatefulSets are designed for *replica sets* (databases, caches), not one-shot agent environments. The abstraction doesn't fit.

### 3. Lifecycle
An agent session has a clear lifespan. When the agent is done, the sandbox should expire. If the user walks away, it should auto-delete after a timeout. Kubernetes has no native concept of "this workload should self-destruct at time T." You'd need an external process to garbage-collect.

### 4. Pause/Resume
Between agent interactions, you want to stop paying for compute but keep the storage. This means scaling to 0 replicas while retaining PVCs, then scaling back to 1 when needed. The Sandbox CRD makes `replicas: 0` a first-class pause mechanism.

### 5. Warm Pools
Cold-starting a container (pull image, init filesystem, install deps) takes seconds to minutes. For interactive agent use, that's unacceptable. You need pre-warmed Pods sitting in a pool, ready to be "adopted" by a Sandbox instantly. This is a completely novel concept with no Kubernetes primitive equivalent.

## What Agent Sandbox Actually Is

A **Kubernetes-native workload controller** that provides a single abstraction — the `Sandbox` CRD — purpose-built for the semantics of **isolated, stateful, singleton compute environments**.

The core reconciliation loop (`controllers/sandbox_controller.go`):

```
Reconcile(sandbox) →
  1. Check if expired → clean up or delete
  2. Reconcile PVCs (persistent storage)
  3. Reconcile Pod (create, adopt from warm pool, or scale to 0)
  4. Reconcile Service (headless, stable DNS: name.namespace.svc.cluster.local)
  5. Compute Ready condition
  6. Update status
```

Three child resources (Pod, Service, PVCs), one parent (Sandbox), one reconciliation loop.

## The Extension Layer

The core Sandbox CRD is low-level (you specify the full Pod spec). Extensions add operational abstractions:

- **SandboxTemplate** — Platform teams define approved sandbox configurations. End users don't write Pod specs.
- **SandboxClaim** — Users request a sandbox *from a template*, like PVC claims storage from a StorageClass. Separation of concerns.
- **SandboxWarmPool** — Pre-provisions Pods matching a template. When a claim comes in, the controller adopts an already-running Pod instead of cold-starting. Key to sub-second provisioning.

## Target Use Cases

- Code interpreters for LLM agents (Python runtimes, Jupyter)
- Browser automation sandboxes (headless Chrome)
- VS Code remote development environments
- LangChain/ADK agent tool execution

## One Sentence

**Agent Sandbox turns Kubernetes into a sandbox-as-a-service platform by providing a purpose-built CRD that manages the complete lifecycle of isolated, single-instance compute environments — something no existing Kubernetes primitive was designed to do.**

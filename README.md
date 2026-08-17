# ⚡ LoomDispatch

[![Java](https://img.shields.io/badge/Java-21%2B-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2%2B-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Gradle](https://img.shields.io/badge/Gradle-8.x-02303A?style=flat&logo=gradle&logoColor=white)](https://gradle.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A high-throughput, multi-node distributed task scheduler and job execution engine built on **Java 21+ Virtual Threads (Project Loom)**, **Spring Boot**, and **PostgreSQL / Redis**.

**LoomDispatch** is designed to orchestrate $100{,}000+$ concurrent I/O-bound workloads (such as webhook dispatches, third-party API polling, database sweeps, and event processing) using clean, imperative concurrency patterns instead of complex reactive chains.

---

## 🎯 Architectural Highlights

* **Virtual Threads by Default:** Harnesses `Executors.newVirtualThreadPerTaskExecutor()` to eliminate OS platform thread constraints, scaling seamlessly to massive concurrency over a minimal set of carrier threads.
* **Imperative Simplicity:** Write straightforward, synchronous-style blocking code with standard call stacks and readable exceptions—bypassing the debugging friction and cognitive load of reactive streams (WebFlux / RxJava).
* **Zero Carrier Thread Pinning:** Replaces synchronized blocks with `java.util.concurrent.locks.ReentrantLock` around I/O-bound critical sections, guaranteeing carrier threads safely unmount during network and socket waits.
* **Structured Concurrency:** Employs `StructuredTaskScope` (JEP 453) to govern multi-step batch tasks with deterministic child thread lifecycles and automatic short-circuit cancellation.
* **Resource Guardrails & Backpressure:** Throttles outbound connections and guards HikariCP database connection pools from starvation using explicit `Semaphore` pooling and `Atomic` state trackers.
* **Distributed Mutex & Queue:** Persistent queue backed by PostgreSQL and Redis with distributed locking (Redlock / DB advisory locks) to prevent race conditions and duplicate executions across multi-node clusters.

---

## 🏗️ System Architecture

[ External Triggers / Clients ]
│
▼
[ LoomDispatch REST Gateway ]
│
▼
[ Distributed Task Queue (PostgreSQL / Redis) ] ── (Distributed Mutex)
│
▼
[ Virtual Thread Dispatch Engine ]
├── Worker VT 1 ── [ StructuredTaskScope ] ──> Webhook Dispatch / I/O
├── Worker VT 2 ── [ Semaphore Guard ]     ──> Downstream API Polling
└── Worker VT N ── [ ReentrantLock ]       ──> State Persistence

---

## 🛠️ Tech Stack

* **Language:** Java 21+ (configured with `--enable-preview` for Structured Concurrency)
* **Build Tool:** Gradle 8.x
* **Framework:** Spring Boot 3.2+
* **Persistence & Caching:** PostgreSQL, Redis
* **Concurrency Core:** Project Loom (Virtual Threads, `StructuredTaskScope`, `ReentrantLock`)
* **HTTP Client:** `java.net.http.HttpClient`

---

## 📋 Concurrency Patterns & Design Matrix

| Requirement / Challenge | Traditional Approach | LoomDispatch Approach |
| :--- | :--- | :--- |
| **I/O Scaling** | OS Thread Pools (High RAM, context-switch overhead) or Reactive WebFlux | Lightweight Virtual Threads ($100\text{k}+$ threads mapped over CPU carrier threads) |
| **Carrier Thread Pinning** | Legacy `synchronized` blocks | Strict `java.util.concurrent.locks.ReentrantLock` |
| **Batch Task Lifecycles** | Complex `CompletableFuture` cancellation cascades | `StructuredTaskScope` with scoped error propagation |
| **Database Pool Starvation** | Unbounded thread pool saturation | Explicit `Semaphore` throttle guards around DB/I/O call boundaries |
| **In-Memory Thread Safety** | Coarse-grained locks | `ConcurrentHashMap` atomic operations (`computeIfAbsent`, `compute`) |

---

## 🚀 Getting Started

### Prerequisites
* **JDK 21** or later installed with `JAVA_HOME` configured
* **Docker & Docker Compose** (for local PostgreSQL & Redis)

### 1. Clone the Repository
```bash
git clone [https://github.com/NguyenTienDat377/LoomDispatch.git](https://github.com/NguyenTienDat377/LoomDispatch.git)
cd LoomDispatch

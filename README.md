# Data: The Heart of Technology

**Quick Pocket Guide for Interviews**

> A practical map of the data journey across 26 technology domains, with 10 interview questions per topic and real-world examples from Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable technology.

## How to Use This Guide

- Start with **[The Data Lifecycle](#the-data-lifecycle)**.
- Use **[Topic Index](#topic-index)** to jump to any domain.
- Read **Question → Answer** as a 30-second interview response.
- Use the **[Application Index](#application-index)** to compare the same concepts across real products.
- Follow **[Reference Links](#reference-links)** for deeper official documentation.

## The Data Lifecycle

```mermaid
flowchart LR
  A[Create / Capture] --> B[Process]
  B --> C[Store]
  C --> D[Transfer]
  D --> E[Secure]
  E --> F[Analyze]
  F --> G[Use / Automate]
  G --> H[Feedback Loop]
  H --> A
```

**Core idea:** every digital system creates data, transforms it, moves it, protects it, derives insight, and uses that insight to improve the next action.

## Topic Index

| # | Topic | # | Topic |
|---:|---|---:|---|
| 1 | [Devices and Hardware](#1-devices-and-hardware) | 14 | [Data Engineering](#14-data-engineering) |
| 2 | [Operating Systems](#2-operating-systems) | 15 | [Analytics and Business Intelligence](#15-analytics-and-business-intelligence) |
| 3 | [Application Ecosystem](#3-the-application-ecosystem) | 16 | [Multimedia and Digital Content](#16-multimedia-and-digital-content) |
| 4 | [Frontend Engineering](#4-frontend-engineering) | 17 | [Software Testing and Quality](#17-software-testing-and-quality) |
| 5 | [Backend Engineering](#5-backend-engineering) | 18 | [Observability and Monitoring](#18-observability-and-monitoring) |
| 6 | [Databases and Storage](#6-databases-and-storage) | 19 | [Distributed Systems](#19-distributed-systems) |
| 7 | [Infrastructure](#7-infrastructure) | 20 | [Software Architecture](#20-software-architecture) |
| 8 | [Cloud Computing](#8-cloud-computing) | 21 | [Automation and Robotics](#21-automation-and-robotics) |
| 9 | [AI and Machine Learning](#9-ai-and-machine-learning) | 22 | [Blockchain and Web3](#22-blockchain-and-web3) |
| 10 | [Quantum Computing](#10-quantum-computing) | 23 | [Digital Business and E-commerce](#23-digital-business-and-e-commerce) |
| 11 | [DevOps and Platform Engineering](#11-devops-and-platform-engineering) | 24 | [Research and Emerging Technology](#24-research-and-emerging-technology) |
| 12 | [Cybersecurity and Privacy](#12-cybersecurity-and-privacy) | 25 | [Healthcare](#25-healthcare) |
| 13 | [Networking and Communication](#13-networking-and-communication) | 26 | [Banking and Finance](#26-banking-and-finance) |

## Application Index

| Application | Dominant data | Typical architecture pattern | Key concern |
|---|---|---|---|
| [Amazon](#amazon) | Orders, inventory, browsing and payment data | Event-driven microservices | Consistency and fraud prevention |
| [YouTube](#youtube) | Views, watch time, uploads and recommendations | Stream processing and object storage | Scale and personalization |
| [GitHub](#github) | Repositories, commits, issues and actions data | APIs, distributed storage and queues | Reliability and access control |
| [Google Maps](#google-maps) | Location, traffic, imagery and route data | Geospatial storage and real-time streams | Privacy and low-latency routing |
| [Netflix](#netflix) | Playback, catalog, CDN and viewing data | Microservices, Kafka-style streams and CDNs | Availability and bandwidth |
| [Wearables](#wearables) | Heart rate, activity, sleep and location | Sensors → edge → mobile → cloud | Battery, privacy and health accuracy |

---

## 1. Devices and Hardware

**Core concepts:** Computers, smartphones, tablets, IoT, sensors, wearables, cameras, smart TVs, vehicles and robotics.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is an embedded system? | A computer dedicated to a specific function, usually inside a larger product. |
| 2 | What is the difference between sensor and actuator? | A sensor observes physical signals; an actuator performs a physical action. |
| 3 | What is edge computing? | Computing close to where data is captured to reduce latency and bandwidth use. |
| 4 | How does hardware generate data? | Sensors, cameras and user inputs convert physical or digital events into bits. |
| 5 | What is latency? | The time between an event and its response. |
| 6 | What is bandwidth? | The amount of data that can move per unit time. |
| 7 | Why is sampling important? | It determines how accurately continuous data is represented in a digital system. |
| 8 | What is sensor fusion? | Combining inputs from multiple sensors to improve accuracy or context. |
| 9 | What is the CPU/GPU/TPU difference? | CPUs handle general work, GPUs parallel workloads and TPUs tensor operations. |
| 10 | How should wearable sensor data be protected? | Use encryption, least-privilege access, anonymization and clear consent. |

**Example:** A wearable combines heart-rate, acceleration and sleep sensors, then sends only useful summaries to the cloud.

```python
def steps_from_acceleration(samples):
    # A real implementation would filter noise and use a validated pedometer model.
    threshold = 1.1
    peaks = [x for i, x in enumerate(samples) if i > 0 and x > threshold and samples[i - 1] <= threshold]
    return len(peaks)
```

**References:** [Wearables](#wearables) · [Networking](#13-networking-and-communication) · [Healthcare](#25-healthcare)

---

## 2. Operating Systems

**Core concepts:** Windows, Linux, macOS, Android, iOS, Unix-like systems, embedded OS and real-time OS.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is an operating system? | Software that manages hardware, processes, memory, files and device access. |
| 2 | What is a process? | An instance of a running program with its own execution state. |
| 3 | What is a thread? | A unit of concurrent execution inside a process. |
| 4 | What is virtual memory? | A memory abstraction that gives processes isolated address spaces and paging support. |
| 5 | What is a file system? | The OS structure for organizing, locating and protecting persistent data. |
| 6 | What is a system call? | A controlled interface through which a process requests OS services. |
| 7 | What is scheduling? | Deciding which ready process or thread runs on a CPU and for how long. |
| 8 | What is an interrupt? | A hardware or software signal that temporarily redirects processor execution. |
| 9 | What makes an OS real-time? | Predictable, bounded response time for time-critical operations. |
| 10 | Why are containers not virtual machines? | Containers share a host OS kernel; VMs virtualize complete operating-system environments. |

**Example:** Android manages wearable notifications and sensors; Linux runs most of the cloud infrastructure beneath consumer applications.

**References:** [Linux](https://www.kernel.org/doc/html/latest/) · [Android](https://source.android.com/) · [Containers](https://docs.docker.com/get-started/)

---

## 3. The Application Ecosystem

**Core concepts:** Web, mobile, desktop, enterprise, SaaS, gaming and e-commerce applications.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a native application? | An app built for a specific platform using its SDK and runtime. |
| 2 | What is a web application? | A browser-hosted app whose logic executes on servers and/or in the browser. |
| 3 | What is SaaS? | Software centrally hosted and delivered as a subscription service. |
| 4 | What is a PWA? | A web app that offers app-like installation, caching and offline behavior. |
| 5 | What is an API contract? | The agreed request, response and error behavior exposed to consumers. |
| 6 | What is backward compatibility? | Preserving support for older clients when a system changes. |
| 7 | What is a tenant in SaaS? | An isolated customer organization sharing or partitioning a common platform. |
| 8 | What is feature flagging? | Runtime control that enables or disables behavior without a separate deployment. |
| 9 | What is progressive enhancement? | Building a usable baseline first, then adding richer capabilities when supported. |
| 10 | What connects applications end to end? | Data contracts, APIs, events and shared identity models. |

**References:** [MDN Web Apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) · [Google Maps](#google-maps) · [Netflix](#netflix)

---

## 4. Frontend Engineering

**Core concepts:** HTML, CSS, JavaScript, React, Angular, Vue.js, UI/UX and accessibility.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What happens on a browser render? | HTML defines structure, CSS layout and styling, and JavaScript behavior and data updates. |
| 2 | What is virtual DOM? | A lightweight UI representation used to calculate and apply efficient DOM updates. |
| 3 | What is state management? | Coordinated storage and update rules for changing application data. |
| 4 | What is accessibility? | Designing interfaces usable by people with varying sensory, motor or cognitive abilities. |
| 5 | What is responsive design? | Adapting layout and behavior to different screen sizes and input modes. |
| 6 | What is hydration? | Activating server-rendered HTML with client-side framework behavior. |
| 7 | What is a content security policy? | A browser policy that restricts allowed sources of scripts, styles and other resources. |
| 8 | Why debounce search input? | It reduces requests and UI churn while a user is still typing. |
| 9 | What is lazy loading? | Deferring resources until they are needed. |
| 10 | How does frontend data stay correct? | Use typed contracts, loading/error states, validation and optimistic or server-confirmed updates. |

```javascript
const search = debounce(async (query) => {
  const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
  if (!response.ok) throw new Error("Search failed");
  return response.json();
}, 300);
```

**References:** [MDN](https://developer.mozilla.org/) · [React](https://react.dev/) · [WAI](https://www.w3.org/WAI/)

---

## 5. Backend Engineering

**Core concepts:** Node.js, Python, Java, PHP, .NET, APIs, microservices and business logic.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is REST? | An architectural style using resource URLs and standard HTTP semantics. |
| 2 | What is an idempotent operation? | An operation that can be repeated with the same result and no duplicate side effects. |
| 3 | Why use HTTP status 429? | To tell a client it exceeded a rate limit and should retry later. |
| 4 | What is a microservice? | A small independently deployable service owned around a bounded business capability. |
| 5 | What is business logic? | Rules that implement the organization's actual operations and decisions. |
| 6 | What is authentication vs authorization? | Authentication proves identity; authorization decides permitted actions. |
| 7 | What is pagination? | Splitting ordered result sets into bounded pages. |
| 8 | What is gRPC used for? | High-performance typed service-to-service communication using HTTP/2 and Protocol Buffers. |
| 9 | How are timeouts handled? | Set bounded deadlines, fail safely and apply retries only to safe operations. |
| 10 | What makes an API robust? | Validation, versioning, consistent errors, idempotency and observability. |

```python
@app.post("/orders")
async def create_order(order: Order, idempotency_key: str = Header(...)):
    existing = await store.find_by_key(idempotency_key)
    if existing:
        return existing
    return await store.create(order, idempotency_key)
```

**References:** [REST API tutorial](https://restfulapi.net/) · [gRPC](https://grpc.io/docs/) · [Amazon](#amazon)

---

## 6. Databases and Storage

**Core concepts:** SQL, MySQL, MongoDB, PostgreSQL, NoSQL, Redis, data lakes and data warehouses.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is ACID? | Atomicity, consistency, isolation and durability for database transactions. |
| 2 | SQL vs NoSQL? | SQL uses structured schemas and joins; NoSQL offers flexible models optimized for specific access patterns. |
| 3 | What is indexing? | Metadata that accelerates queries while adding storage and write cost. |
| 4 | What is normalization? | Organizing tables to reduce redundancy and update anomalies. |
| 5 | What is denormalization? | Repeating or combining data deliberately to improve read performance. |
| 6 | What is a transaction? | One logical unit of database operations that succeeds or fails together. |
| 7 | What is database sharding? | Partitioning data across nodes to scale storage or throughput. |
| 8 | What is replication? | Maintaining copies of data for availability or read scaling. |
| 9 | When should Redis be used? | Caching, short-lived state, counters, queues or low-latency lookups. |
| 10 | Data lake vs warehouse? | A lake stores broad raw data cheaply; a warehouse organizes curated analytical data. |

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at DESC);

SELECT id, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

**References:** [PostgreSQL](https://www.postgresql.org/docs/) · [MongoDB](https://www.mongodb.com/docs/) · [Redis](https://redis.io/docs/)

---

## 7. Infrastructure

**Core concepts:** Servers, networking, CPU, RAM, storage, virtualization, containers and data centers.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is virtualization? | Abstracting physical resources into software-managed virtual machines or devices. |
| 2 | What is a container? | A process-isolated, package-defined runtime sharing a host OS kernel. |
| 3 | What is autoscaling? | Automatically changing capacity based on demand or health signals. |
| 4 | What is a load balancer? | A service that distributes requests among healthy instances. |
| 5 | What is high availability? | Designing systems to remain usable during component failures. |
| 6 | What is fault tolerance? | Continuing service, possibly with degraded capacity, after failures. |
| 7 | What is capacity planning? | Predicting resources needed to meet service goals. |
| 8 | What is a data center? | A purpose-built facility containing compute, storage and network infrastructure. |
| 9 | What is infrastructure as code? | Defining infrastructure declaratively and managing it through version control. |
| 10 | What is an availability zone? | A separately powered and networked location within a cloud region. |

**References:** [Terraform](https://developer.hashicorp.com/terraform/docs) · [Kubernetes](https://kubernetes.io/docs/) · [AWS Cloud](https://aws.amazon.com/architecture/)

---

## 8. Cloud Computing

**Core concepts:** AWS, Azure, GCP, serverless, cloud storage, managed databases and hybrid cloud.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What are IaaS, PaaS and SaaS? | IaaS supplies infrastructure, PaaS supplies a platform and SaaS supplies complete applications. |
| 2 | What is public cloud? | Shared infrastructure delivered over standardized cloud services. |
| 3 | What is private cloud? | Cloud-style infrastructure dedicated to one organization. |
| 4 | What is hybrid cloud? | Coordinated use of public and private cloud or on-premises environments. |
| 5 | What is serverless? | A model where providers manage servers and scale functions or services per demand. |
| 6 | What is managed database? | A database whose backups, patching, scaling and operations are provider-managed. |
| 7 | What is object storage? | Scalable key-addressed storage for files and blobs with rich metadata. |
| 8 | What is cloud elasticity? | Rapidly increasing or decreasing resources with changing demand. |
| 9 | What is a region? | A geographic set of cloud infrastructure locations. |
| 10 | How do you control cloud cost? | Budget limits, rightsizing, autoscaling, lifecycle policies and tagging. |

**References:** [AWS](https://docs.aws.amazon.com/) · [Azure](https://learn.microsoft.com/azure/) · [Google Cloud](https://cloud.google.com/docs)

---

## 9. AI and Machine Learning

**Core concepts:** LLMs, generative AI, NLP, computer vision, predictive analysis and recommendations.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is machine learning? | Software that learns patterns from data rather than following only explicit rules. |
| 2 | Supervised vs unsupervised learning? | Supervised learns labeled outcomes; unsupervised finds structure without outcome labels. |
| 3 | What is overfitting? | A model fits training noise and fails to generalize to unseen data. |
| 4 | What is a baseline model? | A simple reference that a more complex model must outperform. |
| 5 | What is a confusion matrix? | A table comparing predicted and actual classes. |
| 6 | What is precision vs recall? | Precision is correctness among positive predictions; recall is coverage of actual positives. |
| 7 | What is an embedding? | A numeric vector representing semantic or structural similarity. |
| 8 | What is RAG? | Retrieval-augmented generation combines relevant external information with an LLM response. |
| 9 | Why monitor model drift? | Real-world data and relationships change, reducing model quality over time. |
| 10 | What are AI safety controls? | Data governance, evaluation, access controls, human review and abuse monitoring. |

```python
from sklearn.metrics import precision_score, recall_score

precision = precision_score(y_true, y_pred)
recall = recall_score(y_true, y_pred)
print({"precision": precision, "recall": recall})
```

**References:** [scikit-learn](https://scikit-learn.org/stable/) · [ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [Recommendations](#amazon)

---

## 10. Quantum Computing

**Core concepts:** Qubits, superposition, entanglement, quantum algorithms, simulation and quantum machine learning.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a qubit? | A quantum two-level system whose state can exist as an amplitude combination. |
| 2 | What is superposition? | A qubit state represented as weighted combinations of basis states. |
| 3 | What is entanglement? | A joint quantum state whose parts cannot be fully described independently. |
| 4 | How does quantum speed come from? | Interference and quantum state structure, not simply parallel trial counting. |
| 5 | What is Shor's algorithm? | A quantum algorithm for factoring integers in polynomial time. |
| 6 | What is Grover's algorithm? | A quantum search approach that provides quadratic speedup for unstructured search. |
| 7 | What is quantum decoherence? | Loss of quantum coherence caused by interaction with the environment. |
| 8 | What is a quantum gate? | A reversible operation that changes qubit amplitudes. |
| 9 | What is quantum error correction? | Encoding logical qubits across multiple physical qubits to detect and repair errors. |
| 10 | What is a practical near-term quantum use? | Niche optimization, simulation and research workloads rather than universal acceleration. |

**References:** [Microsoft Quantum](https://learn.microsoft.com/azure/quantum/) · [IBM Quantum](https://quantum.cloud.ibm.com/docs)

---

## 11. DevOps and Platform Engineering

**Core concepts:** Git, GitHub, CI/CD, Docker, Kubernetes, Terraform and developer platforms.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is CI? | Automatically building and testing every proposed change. |
| 2 | What is CD? | Safely automating deployment to environments or production. |
| 3 | What is the value of Git? | It records changes, supports collaboration and enables review and rollback. |
| 4 | What is Infrastructure as Code? | Version-controlled, repeatable infrastructure provisioning. |
| 5 | What is a Docker image? | A packaged, immutable set of application files and runtime configuration. |
| 6 | What is Kubernetes used for? | Scheduling containers and managing deployment, scaling and health. |
| 7 | What is a deployment strategy? | A controlled rollout such as canary, blue-green or rolling updates. |
| 8 | What is trunk-based development? | Frequent integration into a shared branch using small changes and feature flags. |
| 9 | What is a golden path? | A secure, supported, repeatable pattern for developers to build and ship services. |
| 10 | How should secrets be managed? | In a dedicated secret manager, with rotation and no values in Git or logs. |

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: dotnet build
      - run: dotnet test --no-build
```

**References:** [GitHub Docs](https://docs.github.com/) · [Docker](https://docs.docker.com/) · [Kubernetes](https://kubernetes.io/docs/) · [GitHub](#github)

---

## 12. Cybersecurity and Privacy

**Core concepts:** Encryption, IAM, authentication, authorization, privacy and threat detection.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is confidentiality? | Preventing unauthorized disclosure of information. |
| 2 | What is integrity? | Preventing unauthorized or accidental alteration of data. |
| 3 | What is availability? | Keeping systems and data usable when required. |
| 4 | Encryption at rest vs in transit? | Rest protects stored data; transit protects data crossing a network. |
| 5 | What is symmetric encryption? | One shared secret key encrypts and decrypts data. |
| 6 | What is asymmetric encryption? | A public/private key pair provides encryption or signatures. |
| 7 | What is MFA? | Multiple independent proofs of identity, such as password and authenticator. |
| 8 | What is least privilege? | Granting only the permissions required for a task. |
| 9 | What is threat modeling? | A structured process for identifying assets, threats and mitigations. |
| 10 | What makes data processing private? | Data minimization, purpose limitation, consent, retention limits and access auditing. |

```mermaid
flowchart LR
  U[User] -->|Credentials + MFA| I[IAM]
  I -->|Short-lived token| A[Authorized API]
  A -->|Decrypt only if permitted| D[(Encrypted Data)]
  A --> L[(Audit Log)]
```

**References:** [OWASP](https://owasp.org/) · [NIST Cybersecurity](https://csrc.nist.gov/) · [Google Maps](#google-maps)

---

## 13. Networking and Communication

**Core concepts:** Internet, Wi-Fi, Bluetooth, 5G, DNS, HTTP and TCP/IP.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What does DNS do? | Maps human-readable names to network destinations. |
| 2 | TCP vs UDP? | TCP provides ordered reliable delivery; UDP provides low-overhead datagrams. |
| 3 | What does HTTP use TCP for? | Reliable request/response transport, though HTTP/3 uses UDP-based QUIC. |
| 4 | What is a port? | A transport endpoint that identifies a service or application stream. |
| 5 | What is a CDN? | A geographically distributed cache and delivery network for content. |
| 6 | What is TLS? | Cryptographic negotiation and protection for data in transit. |
| 7 | What is WebSocket used for? | Persistent bidirectional communication after an HTTP upgrade. |
| 8 | What is Bluetooth suited for? | Short-range low-power device and sensor communication. |
| 9 | What is 5G's key benefit? | Higher bandwidth and lower-latency cellular connectivity. |
| 10 | How do retries affect networks? | They improve transient recovery but require backoff and duplicate protection. |

```python
import socket

host = "example.com"
print(socket.getaddrinfo(host, 443, type=socket.SOCK_STREAM)[0][4])
```

**References:** [Cloudflare Learning](https://www.cloudflare.com/learning/) · [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) · [Netflix](#netflix)

---

## 14. Data Engineering

**Core concepts:** ETL, ELT, data pipelines, streaming, Kafka, data quality and integration.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is ETL? | Extract data, transform it, then load the result into a target. |
| 2 | What is ELT? | Extract and load raw data first, then transform in the target platform. |
| 3 | What is batch processing? | Processing bounded datasets on scheduled or triggered intervals. |
| 4 | What is stream processing? | Processing continuously arriving events, often with time semantics. |
| 5 | What is Kafka used for? | Durable publish-subscribe event streaming between producers and consumers. |
| 6 | What is a data contract? | An agreement between data producers and consumers on schema and semantics. |
| 7 | What is data lineage? | The recorded origin and transformations of a data asset. |
| 8 | What is data quality? | Fitness for purpose across completeness, accuracy, freshness and consistency. |
| 9 | What is exactly-once processing? | Ensuring an operation has one final effect despite retries or failures. |
| 10 | What is an SLA/SLO? | SLA is a contractual promise; SLO is an internal service objective. |

```python
def transform(raw_event):
    if not raw_event.get("user_id"):
        raise ValueError("user_id is required")
    return {
        "user_id": raw_event["user_id"],
        "event_type": raw_event["event"],
        "event_time": raw_event["timestamp"],
    }
```

**References:** [Apache Kafka](https://kafka.apache.org/documentation/) · [dbt](https://docs.getdbt.com/) · [YouTube](#youtube)

---

## 15. Analytics and Business Intelligence

**Core concepts:** Reports, dashboards, Power BI, Tableau, KPIs and business intelligence.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a KPI? | A measurable indicator selected to assess progress toward a business goal. |
| 2 | What is a metric? | A quantitative measurement that may or may not be used as a strategic KPI. |
| 3 | What is a dashboard? | A compact visual view of selected metrics, filters and trends. |
| 4 | What is descriptive analytics? | Understanding what has happened. |
| 5 | What is diagnostic analytics? | Investigating why something happened. |
| 6 | What is predictive analytics? | Estimating likely future outcomes from data. |
| 7 | What is prescriptive analytics? | Recommending actions based on predictions and constraints. |
| 8 | What is a funnel analysis? | Measuring progression through sequential stages. |
| 9 | What is a cohort? | A group sharing a starting characteristic or time window. |
| 10 | Why can dashboards be misleading? | Aggregation hides populations, and inconsistent definitions or baselines distort interpretation. |

**Example:** Amazon analyzes conversion funnels; Netflix measures retention and viewing hours; YouTube compares watch-time cohorts.

**References:** [Power BI](https://learn.microsoft.com/power-bi/) · [Tableau](https://help.tableau.com/) · [Analytics](#application-index)

---

## 16. Multimedia and Digital Content

**Core concepts:** Images, video, audio, animation, streaming, graphics, 3D and AR/VR.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is transcoding? | Converting media into another format, resolution or bitrate. |
| 2 | What is adaptive bitrate streaming? | Switching quality based on current network and device conditions. |
| 3 | Lossy vs lossless media? | Lossy reduces size with quality loss; lossless preserves all source data. |
| 4 | What is a codec? | An encoder/decoder that compresses and decompresses media. |
| 5 | What is a container format? | A wrapper that stores video, audio, subtitles and metadata. |
| 6 | What is a CDN used for? | Delivering media from caches close to viewers. |
| 7 | What is buffering? | Temporarily storing incoming media to keep playback smooth. |
| 8 | What is DRM? | Controls that restrict access, copying or use of protected media. |
| 9 | What is AR vs VR? | AR overlays digital content onto reality; VR creates an immersive virtual environment. |
| 10 | Why is perceptual quality important? | Compression should optimize human-visible or audible quality, not only file size. |

```mermaid
flowchart LR
  U[Upload] --> T[Transcode]
  T --> V1[480p]
  T --> V2[720p]
  T --> V3[1080p]
  V1 --> C[CDN]
  V2 --> C
  V3 --> C
  C --> P[Adaptive Player]
```

**References:** [YouTube](#youtube) · [Netflix](#netflix) · [FFmpeg](https://ffmpeg.org/documentation.html)

---

## 17. Software Testing and Quality

**Core concepts:** Unit, integration, system, performance, security and automation testing.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is unit testing? | Testing an isolated function or component. |
| 2 | What is integration testing? | Verifying interaction between components or services. |
| 3 | What is end-to-end testing? | Exercising a user journey through the complete system. |
| 4 | What is the test pyramid? | A strategy favoring many fast unit tests, fewer integration tests and few E2E tests. |
| 5 | What is a flaky test? | A test with unstable outcomes unrelated to a consistent code defect. |
| 6 | What is load testing? | Measuring behavior under expected request volume. |
| 7 | What is stress testing? | Finding failure points beyond normal load. |
| 8 | What is mutation testing? | Changing code intentionally to verify whether tests detect defects. |
| 9 | What is shift-left testing? | Moving quality and security checks earlier in development. |
| 10 | What is a quality gate? | An enforced release condition based on tests or risk thresholds. |

```python
def calculate_total(items):
    return sum(item["price"] * item["quantity"] for item in items)

def test_calculate_total():
    items = [{"price": 10, "quantity": 2}, {"price": 5, "quantity": 1}]
    assert calculate_total(items) == 25
```

**References:** [OWASP Testing](https://owasp.org/www-project-web-security-testing-guide/) · [GitHub](#github)

---

## 18. Observability and Monitoring

**Core concepts:** Logs, metrics, traces, alerts, telemetry, Splunk, Grafana and Prometheus.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | Monitoring vs observability? | Monitoring reports known indicators; observability helps investigate unknown failures. |
| 2 | What are the three telemetry pillars? | Logs, metrics and distributed traces. |
| 3 | What is a metric? | A numeric measurement over time, often with labels. |
| 4 | What is structured logging? | Event records with machine-readable fields and consistent schemas. |
| 5 | What is distributed tracing? | Following one request across multiple services with a shared trace identity. |
| 6 | What is a service-level indicator? | A quantitative service metric such as latency or error rate. |
| 7 | What is an SLO? | A target for an SLI over a defined period. |
| 8 | What is an error budget? | Allowed unreliability calculated from the SLO. |
| 9 | Alert vs dashboard? | Alerts notify when action is needed; dashboards support exploration and review. |
| 10 | How avoid alert fatigue? | Alert on user impact, reduce duplicate signals and define actionable runbooks. |

**References:** [OpenTelemetry](https://opentelemetry.io/docs/) · [Prometheus](https://prometheus.io/docs/) · [Grafana](https://grafana.com/docs/)

---

## 19. Distributed Systems

**Core concepts:** Microservices, distributed databases, message queues and event-driven systems.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a distributed system? | Independently managed components communicating over a network to achieve one result. |
| 2 | What is CAP? | A trade-off among consistency, availability and partition tolerance in a partitioned system. |
| 3 | What is a message queue? | A broker-mediated channel that transfers work or events between services. |
| 4 | What is an event? | A durable fact that something happened, such as `OrderPlaced`. |
| 5 | What is eventual consistency? | Replicas converge if updates stop and no new changes conflict. |
| 6 | What is a distributed transaction? | A coordinated transaction spanning services or databases. |
| 7 | Why prefer sagas? | They model compensating local transactions without a fragile distributed lock. |
| 8 | What is a circuit breaker? | It stops repeated calls to a failing dependency and allows recovery testing. |
| 9 | What is leader election? | Selecting one component to coordinate a task among peers. |
| 10 | What is a partial failure? | One component, dependency or region fails while the rest of the system remains active. |

```mermaid
flowchart LR
  O[Order API] -->|OrderPlaced| Q[(Event Bus)]
  Q --> P[Payment]
  Q --> I[Inventory]
  Q --> N[Notification]
  P -->|PaymentCompleted| Q
  I -->|InventoryReserved| Q
```

**References:** [Kafka](https://kafka.apache.org/documentation/) · [Amazon](#amazon) · [Netflix](#netflix)

---

## 20. Software Architecture

**Core concepts:** System design, design patterns, domain-driven design, integration and APIs.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a design pattern? | A reusable solution shape for a recurring software problem. |
| 2 | What is separation of concerns? | Splitting responsibilities so each component has a clear purpose. |
| 3 | What is a bounded context? | A domain boundary with its own vocabulary and consistent model. |
| 4 | What is domain-driven design? | Designing around business domains and collaboration with domain experts. |
| 5 | What is a monolith? | An application deployed as one primary executable unit. |
| 6 | When do microservices fit? | When independent scale, deployment or team ownership outweighs distributed-system cost. |
| 7 | What is an API gateway? | A front door for routing, authentication, limits and protocol concerns. |
| 8 | What is CQRS? | Separating read and write models when their requirements differ significantly. |
| 9 | What is event sourcing? | Storing state changes as an append-only event history. |
| 10 | What makes an architecture good? | It satisfies present requirements and constraints while permitting safe future change. |

**References:** [Microsoft Architecture Center](https://learn.microsoft.com/azure/architecture/) · [AWS Architecture](https://aws.amazon.com/architecture/)

---

## 21. Automation and Robotics

**Core concepts:** RPA, industrial automation, autonomous systems and smart manufacturing.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is RPA? | Software bots that perform repetitive rule-based work through user interfaces or APIs. |
| 2 | What is industrial automation? | Using control systems and machines to operate industrial processes. |
| 3 | What is a digital twin? | A dynamic digital representation linked to a real asset or process. |
| 4 | What is closed-loop control? | Using sensor feedback to continuously adjust an actuator. |
| 5 | What is an autonomous system? | A system that senses, reasons and acts toward goals with limited human intervention. |
| 6 | What is a robot? | A programmable machine that perceives or moves and acts in the physical world. |
| 7 | What is SLAM? | Simultaneous localization and mapping for a moving system. |
| 8 | What is human-in-the-loop? | Keeping human judgment in decisions that require approval or handling uncertainty. |
| 9 | What is PLC? | A rugged industrial controller for monitoring inputs and operating actuators. |
| 10 | Why are fail-safe states critical? | A malfunction must place people, equipment and processes in a safe condition. |

**References:** [ROS](https://docs.ros.org/) · [Industrial IoT](https://www.iso.org/automation.html)

---

## 22. Blockchain and Web3

**Core concepts:** Distributed ledgers, smart contracts, digital assets and decentralized applications.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a blockchain? | An append-only linked data structure agreed on by a distributed consensus process. |
| 2 | What is a smart contract? | Deterministic code deployed to a blockchain that executes rules from transactions. |
| 3 | What is a distributed ledger? | A shared replicated record maintained under a defined consensus protocol. |
| 4 | Public vs private blockchain? | Public ledgers allow open participation; private ledgers restrict participants. |
| 5 | What is consensus? | A protocol that helps nodes agree on ledger state despite faults or adversaries. |
| 6 | What is proof of work? | Consensus that requires computational evidence for proposal validity. |
| 7 | What is proof of stake? | Consensus where participants validate based on locked economic stake. |
| 8 | What is an NFT? | A blockchain record representing a uniquely identified asset or right. |
| 9 | What is gas? | A fee or resource model for compensating computation and storage. |
| 10 | When should blockchain not be used? | When a trusted database, centralized control or cheap mutable updates are sufficient. |

**References:** [Ethereum](https://ethereum.org/developers/docs/) · [Hyperledger](https://www.hyperledger.org/learn)

---

## 23. Digital Business and E-commerce

**Core concepts:** Amazon, payments, banking, ERP, CRM, supply chains and logistics.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is e-commerce? | Buying, selling or operating transactions through digital channels. |
| 2 | What is ERP? | Integrated planning software for finance, operations and resources. |
| 3 | What is CRM? | Systems for managing customer relationships and sales interactions. |
| 4 | What is inventory accuracy? | Alignment between physical stock and recorded stock. |
| 5 | What is payment orchestration? | Routing transactions across gateways, methods and fraud controls. |
| 6 | What is marketplace architecture? | A platform connecting buyers and third-party sellers with shared catalog and payment rules. |
| 7 | What is demand forecasting? | Predicting future product demand to guide inventory and staffing. |
| 8 | What is cart abandonment? | A shopper exits after adding items but before completing purchase. |
| 9 | What is supply-chain traceability? | Tracking products, custody and data across suppliers and logistics. |
| 10 | Which data is most sensitive? | Identity, account, payment, location and purchase history require strongest controls. |

**References:** [Amazon](#amazon) · [Stripe Docs](https://docs.stripe.com/) · [Google Maps](#google-maps)

---

## 24. Research and Emerging Technology

**Core concepts:** Edge computing, digital twins, spatial computing, bioinformatics and future technologies.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is edge computing? | Processing close to devices or users to reduce latency and transport. |
| 2 | What is a digital twin? | A live or predictive digital model tied to an operational physical system. |
| 3 | What is spatial computing? | Technology that integrates digital information with physical space and context. |
| 4 | What is bioinformatics? | Computational methods for storing and analyzing biological data. |
| 5 | What is an emerging technology? | A developing capability with uncertain maturity and material future potential. |
| 6 | What is technology radar? | A map for assessing whether technologies are adopt, trial, assess or hold. |
| 7 | Why prototype emerging tech? | To test feasibility and risk before scaling uncertain assumptions. |
| 8 | What is reproducible research? | Study methods and data that others can rerun and verify. |
| 9 | What is responsible innovation? | Considering societal, environmental and ethical impacts before deployment. |
| 10 | How are hype and evidence distinguished? | Use measurable pilots, peer review and total-cost analysis rather than press claims. |

**References:** [wearables](#wearables) · [Digital twins](https://learn.microsoft.com/azure/digital-twins/) · [NIST](https://www.nist.gov/)

---

## 25. Healthcare

**Core concepts:** Patient records, medical images, prescriptions, clinical workflows and interoperability.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is an electronic health record? | A digital patient record shared by authorized clinical systems. |
| 2 | What is interoperability? | The ability for systems to exchange and meaningfully use information. |
| 3 | What is FHIR? | A standard for exchanging healthcare resources using web APIs. |
| 4 | Why are medical images large? | High-resolution clinical studies contain many detailed slices or frames. |
| 5 | What is a DICOM image? | A medical imaging object with pixel data and structured metadata. |
| 6 | How should health data be protected? | Apply role-based access, encryption, audit logs and strict retention policies. |
| 7 | What is differential privacy? | A method for releasing aggregate insights while limiting individual disclosure. |
| 8 | What is clinical decision support? | Software that provides relevant evidence or alerts to clinicians. |
| 9 | Why is human review required for AI diagnosis? | Models can produce false positives or negatives and lack full clinical context. |
| 10 | What does wearable health data add? | Continuous trends outside clinical visits, with caveats about accuracy and noise. |

```mermaid
flowchart LR
  W[Wearable] -->|Encrypted summary| P[Phone]
  P -->|FHIR API| E[EHR]
  E --> C[Clinician Dashboard]
  C -->|Review / Prescription| E
```

**References:** [FHIR](https://hl7.org/fhir/) · [DICOM](https://www.dicomstandard.org/) · [Wearables](#wearables)

---

## 26. Banking and Finance

**Core concepts:** Transactions, accounts, credit scores, payments, fraud, ledgers and compliance.

| # | Interview question | Pocket answer |
|---:|---|---|
| 1 | What is a ledger? | A record of financial accounts and all transactions affecting balances. |
| 2 | What is double-entry accounting? | Every transaction balances debits and credits. |
| 3 | What is idempotency in payments? | Retrying a payment does not charge or credit a customer twice. |
| 4 | What is fraud detection? | Identifying unusual or prohibited transactions using rules and models. |
| 5 | What is a credit score? | A statistical estimate of credit risk based on permitted financial attributes. |
| 6 | What is AML? | Anti-money-laundering controls that detect and report suspicious activity. |
| 7 | What is KYC? | Knowing and verifying a customer's identity. |
| 8 | What is reconciliation? | Matching internal records with external statements or payment providers. |
| 9 | Why is auditability essential? | Regulators and investigators must trace who changed what and why. |
| 10 | How is a payment made safe? | Encrypt data, tokenize cards, limit access, reconcile transactions and monitor anomalies. |

```python
def transfer(accounts, from_id, to_id, amount):
    if amount <= 0:
        raise ValueError("Amount must be positive")
    if accounts[from_id]["balance"] < amount:
        raise ValueError("Insufficient funds")
    accounts[from_id]["balance"] -= amount
    accounts[to_id]["balance"] += amount
    return accounts
```

**References:** [Stripe](https://docs.stripe.com/) · [PCI DSS](https://www.pcisecuritystandards.org/) · [Amazon](#amazon)

---

## Real-World Application Spotlights

### Amazon

**Data flow:** Browse → search → cart → order → payment → fulfillment → delivery → review.

```mermaid
flowchart LR
  C[Customer] --> S[Search / Catalog]
  S --> K[Cart]
  K --> O[Order Service]
  O --> P[Payment + Fraud]
  O --> I[Inventory]
  I --> L[Logistics]
  L --> C
```

**Interview angle:** emphasize inventory consistency, payments, recommendations, event-driven fulfillment and fraud controls.

### YouTube

**Data flow:** Upload → transcode → CDN → playback → watch telemetry → recommendation model.

**Interview angle:** emphasize massive object storage, streaming at scale, recommendation signals, watch-time metrics and abuse detection.

### GitHub

**Data flow:** Git push → repository storage → CI trigger → tests → artifacts → deployment status.

**Interview angle:** emphasize distributed Git workflows, immutable artifacts, permissions, auditability and CI/CD scalability.

### Google Maps

**Data flow:** Map tiles + user location → routing engine → traffic streams → turn-by-turn route.

**Interview angle:** emphasize geospatial indexing, real-time data, privacy, GPS uncertainty and route recomputation.

### Netflix

**Data flow:** Catalog → transcoding → CDN → device playback → telemetry → ranking and capacity planning.

**Interview angle:** emphasize adaptive streaming, microservices, event streams, CDN resilience and recommendation quality.

### Wearables

**Data flow:** Sensor → edge filter → phone sync → encrypted cloud → health or fitness insight.

**Interview angle:** emphasize battery life, sampling, sensor accuracy, consent, data minimization and health interoperability.

## Reference Links

### Standards and Foundations

- [HTTP / MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [TCP/IP — IETF](https://www.ietf.org/)
- [SQL / ISO](https://www.iso.org/standard/76583.html)
- [OWASP](https://owasp.org/)
- [NIST](https://www.nist.gov/)
- [W3C Accessibility](https://www.w3.org/WAI/)

### Platforms and Tools

- [GitHub Docs](https://docs.github.com/)
- [Docker Docs](https://docs.docker.com/)
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [Terraform Docs](https://developer.hashicorp.com/terraform/docs)
- [Apache Kafka](https://kafka.apache.org/documentation/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Redis](https://redis.io/docs/)

### Cloud and AI

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Microsoft Azure](https://learn.microsoft.com/azure/)
- [Google Cloud](https://cloud.google.com/docs)
- [scikit-learn](https://scikit-learn.org/stable/)
- [Microsoft Quantum](https://learn.microsoft.com/azure/quantum/)
- [IBM Quantum](https://quantum.cloud.ibm.com/docs)

### Domain Standards

- [FHIR](https://hl7.org/fhir/)
- [DICOM](https://www.dicomstandard.org/)
- [PCI DSS](https://www.pcisecuritystandards.org/)
- [Ethereum Developer Docs](https://ethereum.org/developers/docs/)
- [Open Geospatial Consortium](https://www.ogc.org/)

---

**Last review:** 2026-12-18

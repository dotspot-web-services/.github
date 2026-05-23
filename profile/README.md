# DotSpot Tech Services 🌐

Welcome to the official engineering home of **DotSpot Tech Services**. We build highly available, scalable, and decentralized microservice ecosystems tailored for modern SaaS products and enterprise APIs.

[Website](https://dotspot.tech) • [Contact Support](mailto:johnmba.se@dotspot.tech)

---

### 🏗️ Architecture Overview

The DotSpot ecosystem runs on a **cloud-native, decoupled microservices architecture** engineered for peak performance, fault isolation, and seamless scaling.

```mermaid
graph TD
    %% Define Styles
    classDef service fill:#2374BB,stroke:#fff,stroke-width:2px,color:#fff;
    classDef db fill:#f9f,stroke:#333,stroke-width:1px;

    Gateway[API Gateway / Ingress <br> GraphQL / REST] --> Auth[Auth Engine <br> Identity]
    Gateway --> Geo[Geofencing <br> Location]
    Gateway --> SaaS[SaaS Core <br> Business]

    Auth --> DB1[(PostgreSQL)]
    Geo --> DB2[(Redis)]
    SaaS --> DB3[(PostgreSQL)]

    %% Apply Styles
    class Gateway,Auth,Geo,SaaS service;
    class DB1,DB2,DB3 db;
```

#### Core Components:
* **Centralized Identity & Auth:** Secure, token-based authentication service governing access across all organizational platforms.
* **Geofencing Location Services:** High-throughput geospatial tracking and location-aware API layers.
* **Core SaaS Engines:** The central business logic driving our public-facing web applications.
* **Public & Internal APIs:** High-performance REST and GraphQL endpoints linking our web applications and internal tools.

---

### 🛠️ Global Engineering Stack

Our teams leverage a standardized, bleeding-edge stack to maintain deployment speed and system reliability:

* **Backend Engines:** Python (`FastAPI`, `Django`, `Flask`), `GraphQL`
* **Infrastructure & Orchestration:** `Kubernetes`, `Google Kubernetes Engine (GKE)`, `Docker`
* **Data & Caching Layers:** `PostgreSQL`, `Redis` (with exploration into `Cassandra` and `MongoDB` for distributed big data workloads)
* **Frontend Foundations:** Modern JavaScript, HTML5, CSS3

---

### 📂 Repository Directory


| Repository | Description | Status |
| :--- | :--- | :--- |
| `📦 gateway-service` | GraphQL Ingress and API Gateway routing for all subservices. | 🟢 Active |
| `📦 auth-service` | Centralized user identity management, OAuth2, and authorization token engines. | 🟢 Active |
| `📦 geo-service` | Microservice dedicated to core geofencing features and spatial analytics. | 🟡 In Development |
| `📦 corporate-web` | The primary public-facing organization website and user dashboard frontend. | 🟢 Active |

---

### 🤝 Contributing & Collaboration

We believe in open-source collaboration, specifically where robust software systems meet emerging domains like **bioinformatics, intelligent automation, and environmental tech**.

1. **Fork** the target repository.
2. **Create a branch** for your feature (`git checkout -b feature/AmazingFeature`).
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`).
4. **Push to the branch** (`git push origin feature/AmazingFeature`).
5. **Open a Pull Request** targeting our `main` or `develop` branch.

---

### 📬 Engineering Contact

For partnership opportunities, security vulnerabilities, or infrastructure queries, reach out directly to our engineering lead:

* **Email:** [johnmba.se@dotspot.tech](mailto:johnmba.se@dotspot.tech)
* **Organization Admin:** [@johnmba](https://github.com)

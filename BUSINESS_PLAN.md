# TransitOps — Technical Architecture

## 1. Overview

TransitOps ingests high-frequency location and sensor data from vehicles, turns it into operational intelligence (on-time performance, maintenance risk, route efficiency), and surfaces it to dispatchers, maintenance planners, and passengers.

Design goals:

- **Real-time first** — vehicle position updates and alerts reach dispatchers in under 3 seconds.
- **Horizontally scalable ingestion** — must handle fleets from 50 to 50,000+ vehicles without redesign.
- **Offline-tolerant edge** — onboard units buffer data through tunnels/dead zones and replay on reconnect.
- **Modular services** — fleet tracking, maintenance, routing, and notifications evolve independently.

## 2. System context

```mermaid
flowchart LR
    V[Vehicle onboard unit\nGPS + OBD-II + sensors] -- MQTT --> IB[IoT Broker]
    D[Driver mobile app] -- HTTPS --> GW
    P[Passenger apps / signage] -- HTTPS --> GW
    OPS[Dispatcher web console] -- HTTPS/WebSocket --> GW
    GW[API Gateway] --> SVC
    IB --> ING[Ingestion Service]
    ING --> SVC

    subgraph SVC[Core Services]
        FT[Fleet Tracking]
        RO[Route Optimization]
        PM[Predictive Maintenance]
        AN[Analytics & Reporting]
        NT[Notifications & Alerts]
        SCH[Scheduling]
    end

    SVC --> DATA[(Data Platform)]
    SVC --> EXT[External Integrations\nMaps · Payments · SMS/Push]
```

## 3. Component architecture

```mermaid
flowchart TB
    subgraph Edge
        OBU[Onboard Unit\nGPS / accelerometer / OBD-II\nlocal buffer + store-and-forward]
    end

    subgraph Ingestion
        MQTT[MQTT Broker\ne.g. EMQX / AWS IoT Core]
        STREAM[Stream Processor\nKafka + Flink]
    end

    subgraph Services["Microservices (containerized)"]
        FTS[Fleet Tracking Service]
        MTS[Maintenance Service]
        RTS[Routing & Optimization Service]
        ANS[Analytics Service]
        NTS[Notification Service]
        SCS[Scheduling Service]
        AUTH[Auth & Identity Service]
    end

    subgraph Data["Data Platform"]
        TSDB[(TimescaleDB\nGPS + telemetry time series)]
        RDB[(PostgreSQL\nfleet, routes, drivers, config)]
        CACHE[(Redis\nlive vehicle state cache)]
        OBJ[(Object storage\ntrip logs, reports)]
        DWH[(Analytics warehouse\ne.g. BigQuery/Snowflake)]
    end

    subgraph Clients
        WEBUI[Dispatcher Console\nReact + WebSocket]
        MOBILE[Driver App]
        PAX[Passenger App / Signage]
    end

    OBU -- MQTT --> MQTT --> STREAM
    STREAM --> FTS
    STREAM --> MTS
    STREAM --> TSDB
    FTS --> CACHE
    FTS --> RDB
    MTS --> RDB
    RTS --> RDB
    SCS --> RDB
    ANS --> DWH
    ANS --> TSDB
    NTS --> PAX
    NTS --> MOBILE

    WEBUI -- REST/WebSocket --> FTS
    WEBUI --> MTS
    WEBUI --> RTS
    WEBUI --> ANS
    AUTH --> WEBUI
    AUTH --> MOBILE
```

## 4. Data flow — real-time vehicle tracking

```mermaid
sequenceDiagram
    participant OBU as Onboard Unit
    participant MQTT as IoT Broker
    participant STREAM as Stream Processor
    participant FTS as Fleet Tracking Service
    participant CACHE as Redis
    participant WS as Dispatcher Console

    OBU->>MQTT: Publish position (every 2-5s)
    MQTT->>STREAM: Forward message
    STREAM->>STREAM: Validate, dedupe, enrich (map-match to route)
    STREAM->>FTS: Emit enriched position event
    FTS->>CACHE: Update live vehicle state
    FTS->>WS: Push update (WebSocket)
    FTS-->>STREAM: Emit "off-route" / "late" event if thresholds breached
    STREAM-->>FTS: Trigger alert pipeline
```

## 5. Predictive maintenance pipeline

```mermaid
flowchart LR
    T[Telemetry: engine temp, battery voltage,\nbrake wear sensors, fault codes] --> FE[Feature Store]
    FE --> MODEL[ML Model\nfailure-risk scoring]
    MODEL --> RISK[Risk-ranked vehicle list]
    RISK --> MTS[Maintenance Service]
    MTS --> WO[Work order created]
    WO --> WEBUI[Maintenance planner dashboard]
```

## 6. Technology stack

| Layer | Technology | Rationale |
|---|---|---|
| Edge / onboard unit | Linux-based telematics gateway (e.g. Android Automotive/embedded Linux), local SQLite buffer | Store-and-forward when connectivity drops |
| Messaging | MQTT (EMQX or AWS IoT Core) | Lightweight pub/sub built for constrained devices |
| Stream processing | Apache Kafka + Flink (or Kafka Streams) | High-throughput enrichment, windowed aggregation, anomaly detection |
| Microservices | Node.js/TypeScript or Go, containerized | Independent scaling per service; small, testable units |
| Time-series storage | TimescaleDB (Postgres extension) | Efficient storage/query of GPS + sensor time series |
| Relational storage | PostgreSQL | Fleet, route, driver, and configuration data |
| Cache | Redis | Sub-second reads for "current vehicle state" |
| Analytics warehouse | Snowflake / BigQuery | Historical reporting, BI, ridership trend analysis |
| Front end | React (dispatcher console), React Native (driver/passenger apps) | Shared component patterns, strong ecosystem |
| API layer | GraphQL or REST via API Gateway (Kong/AWS API Gateway) | Single entry point, auth, rate limiting |
| Auth | OAuth2/OIDC (e.g. Auth0 or Keycloak) | Role-based access for dispatchers, drivers, admins |
| Infra | Kubernetes (EKS/GKE/AKS), Terraform | Portable across cloud providers, infra as code |
| Observability | Prometheus + Grafana, OpenTelemetry | Service health, latency SLOs, alerting |

## 7. Deployment topology

```mermaid
flowchart TB
    subgraph Region["Primary Region"]
        LB[Load Balancer]
        subgraph K8S["Kubernetes Cluster"]
            NS1["Namespace: ingestion"]
            NS2["Namespace: core-services"]
            NS3["Namespace: web"]
        end
        PGPRIMARY[(Postgres/Timescale\nPrimary)]
        REDISPRIM[(Redis Cluster)]
    end
    subgraph DR["Secondary Region (DR)"]
        PGREPLICA[(Postgres/Timescale\nRead Replica)]
    end
    LB --> K8S
    K8S --> PGPRIMARY
    K8S --> REDISPRIM
    PGPRIMARY -. async replication .-> PGREPLICA
```

- Multi-AZ within the primary region; async cross-region replication for disaster recovery.
- Blue/green deploys per microservice; ingestion path is the highest-availability tier (target 99.9%).
- Autoscaling on the stream-processing and ingestion tiers keyed to messages/sec, not just CPU.

## 8. Security & compliance considerations

- Onboard units authenticate via short-lived certificates (mutual TLS to the MQTT broker).
- Role-based access control: dispatcher, maintenance planner, driver, agency admin, read-only auditor.
- PII (driver identity, passenger payment data) isolated from operational telemetry stores; encrypted at rest and in transit.
- Audit log of all schedule/route changes and manual dispatcher overrides.
- Data retention policy configurable per agency to meet local public-records/transit-authority requirements.

## 9. Scalability notes

- Ingestion and stream processing scale horizontally by partitioning on `vehicle_id`.
- Live state served from Redis, not the primary database, to keep dispatcher-console reads fast under load.
- Analytics queries run against the warehouse (batch-loaded), never against operational Postgres, to avoid contention.
- Designed to support 50–50,000 vehicles by scaling Kafka partitions, Kubernetes node pools, and Redis cluster shards — no architectural rewrite required between those tiers.

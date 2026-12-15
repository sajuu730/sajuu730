# Sajid Manzoor

**Backend Software Engineer | Java · Spring Boot · Distributed Systems & Reliability**

My professional focus is backend development, distributed services, safe deployment, event-driven architecture and operational reliability. My background combines software development and production support.

[![GitHub](https://img.shields.io/badge/GitHub-sajuu730-181717?logo=github)](https://github.com/sajuu730)

## Featured engineering projects

### 1. Kafka Connect Ops Guardian — Featured project
[![CI](https://github.com/sajuu730/kafka-connect-ops-guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/sajuu730/kafka-connect-ops-guardian/actions/workflows/ci.yml)

A Spring Boot service for monitoring Kafka Connect distributed clusters and coordinating guarded task recovery.
- Polls connector and task status through the Connect REST API
- Detects failed tasks and classifies common failure signatures
- Optional task restart guarded by rolling-window limits and cooldown
- Prometheus metrics and structured incident webhook delivery
- Docker and Kubernetes deployment examples

**Stack:** Java 21, Spring Boot, Kafka Connect REST API, Micrometer, Prometheus, Docker, Kubernetes.

[Repository](https://github.com/sajuu730/kafka-connect-ops-guardian) · [Architecture](https://github.com/sajuu730/kafka-connect-ops-guardian/blob/main/docs/architecture.md) · [Configuration](https://github.com/sajuu730/kafka-connect-ops-guardian/blob/main/docs/configuration.md)

### 2. Kafka Connect Toolkit
[![CI](https://github.com/sajuu730/kafka-connect-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/sajuu730/kafka-connect-toolkit/actions/workflows/ci.yml)

A Java 17 multi-module project with a custom REST source connector and JDBC sink connector.
- Incremental source offsets and stable-ID checkpointing
- HTTP pagination, bounded retries and rate-limit handling
- JDBC batching, transactions, upsert and malformed-record DLQ reporting
- Docker Compose integration environment with Kafka, Schema Registry, MySQL, Prometheus and Grafana

**Stack:** Java 17, Kafka Connect 3.8.1, Maven, Testcontainers, Docker, MySQL, Prometheus, Grafana.

[Repository](https://github.com/sajuu730/kafka-connect-toolkit) · [Architecture](https://github.com/sajuu730/kafka-connect-toolkit/blob/main/docs/architecture.md) · [Operations guide](https://github.com/sajuu730/kafka-connect-toolkit/blob/main/docs/operations.md)

### 3. Production Support Intelligence

Incident-management REST API with severity-based SLAs, DRI ownership, activity history, rule-based log diagnostics and Prometheus monitoring.

**Stack:** Java 21, Spring Boot, PostgreSQL, Flyway, Docker, Prometheus.

[Repository](https://github.com/sajuu730/production-support-intelligence)

## Project verification

- [Guardian CI runs](https://github.com/sajuu730/kafka-connect-ops-guardian/actions)
- [Toolkit CI runs](https://github.com/sajuu730/kafka-connect-toolkit/actions)
- [Production Support CI runs](https://github.com/sajuu730/production-support-intelligence/actions)

Review the latest completed run and each project's documented limitations before interpreting the demo results.

## Technical skills

| Area | Technologies |
|---|---|
| Languages | Java, Python, C++, SQL |
| Streaming | Apache Kafka, Kafka Connect, Avro, Schema Registry |
| Backend | Spring Boot, REST APIs, JDBC |
| Reliability | Retries, backoff, idempotent writes, DLQ, health monitoring |
| DevOps | AWS, Docker, Docker Compose, Kubernetes, GitHub Actions, Maven |
| Observability | Prometheus, Grafana, Micrometer, JMX |

## Certification and education

- AWS Certified Cloud Practitioner
- Bachelor of Computer Applications — Amar Singh College, Cluster University (2018–2021)
- Azure hands-on practice: AKS, Azure Functions and Cosmos DB basics

## Engineering interests

Distributed systems · Event-driven architecture · Resilient integrations · Backend reliability · Cloud-native services

## Connect

- [Portfolio](https://sajuu730.github.io/sajuu_portfolio/) · [LinkedIn](https://linkedin.com/in/sajidmanzoor730)
- GitHub: [@sajuu730](https://github.com/sajuu730)

---

*The repositories document implemented behavior, automated test coverage, and known limitations. CI badges reflect the latest workflow status; they are not production-readiness certifications.*

## Reviewing the projects

Use the linked repository documentation and CI history to distinguish implemented behavior from planned improvements. Start with the architecture and configuration before running the local demos.

**How to verify:** Keep the workload attached to every metric when comparing the featured projects. An HTTP health-probe benchmark, a finite connector transfer and a completed assignment run measure different paths; their rates are not interchangeable.

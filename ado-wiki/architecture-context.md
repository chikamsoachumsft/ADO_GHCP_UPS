# Architecture Context — UPS Package Tracking Platform

> **Purpose**: Provide technical context so that requirements analysis, estimation, and code generation account for real system constraints.

---

## System Landscape

```
┌─────────────────────────────────────────────────────────────────┐
│                        Customer Devices                         │
│       (ups.com / My Choice App / Enterprise Portals)           │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTPS (TLS 1.3)
┌──────────────────────────▼──────────────────────────────────────┐
│                     API Gateway (Kong)                           │
│              (Rate Limiting, Auth, Load Balancing)              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│               Tracking Platform (Core)                          │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│   │ Tracking API │  │ Event Proc.  │  │ Notification │         │
│   │  (REST/GQL)  │  │  (Kafka)     │  │  Service     │         │
│   └──────────────┘  └──────┬───────┘  └──────────────┘         │
│                            │                                     │
│   Azure Kubernetes Service (AKS)                                 │
│   Multi-region: East US, West US, EU West                        │
└────────────────────────────┬─────────────────────────────────────┘
                             │
        ┌────────────────────┼───────────────────────┐
        │                    │                       │
┌───────▼──────┐   ┌────────▼────────┐   ┌──────────▼────────┐
│ Package DB   │   │  ORION          │   │  DIAD Backend     │
│ (Cosmos DB)  │   │  (Route Engine) │   │  (Mobile API)     │
│              │   │                 │   │                   │
│ Multi-region │   │  On-prem +      │   │  Azure App Svc    │
│ Write-ahead  │   │  Cloud hybrid   │   │  (Premium v3)     │
└──────────────┘   └─────────────────┘   └───────────────────┘
```

## Key Architecture Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Event streaming | Apache Kafka (Azure Event Hubs) | High throughput for scan events (500K+ events/sec peak) |
| Package database | Cosmos DB (multi-region, strong consistency) | Global reads, partition by tracking number |
| Tracking API | REST + GraphQL | REST for partners, GraphQL for internal apps |
| Mobile backend | Azure App Service | Auto-scale for driver app traffic patterns |
| Route engine | Hybrid (on-prem + cloud) | Legacy ORION on-prem, new ML models in cloud |
| Notifications | Azure Communication Services + SendGrid | Multi-channel (SMS, email, push) |
| Caching | Azure Redis Cache | Tracking lookups cached 30s (hot packages) |

## Integration Points

| System | Protocol | Auth | Notes |
|--------|----------|------|-------|
| DIAD (Driver Handheld) | REST over LTE/WiFi | mTLS + device cert | Offline-first, sync when connected |
| Sort Hub Scanners | MQTT → Kafka | Network-level (private VLAN) | High-volume, low-latency |
| Partner APIs (Quantum View) | REST | OAuth 2.0 + API key | Rate limited: 100 req/sec/customer |
| Customs/Brokerage | EDI 214/990 | AS2 | Batch processing, 15-min intervals |
| USPS (SurePost handoff) | REST + SFTP | OAuth 2.0 | Daily manifest files + real-time scan |
| My Choice App | GraphQL | JWT (Auth0) | Real-time via WebSocket subscriptions |

## Non-Functional Requirements (Baseline)

| Aspect | Requirement |
|--------|-------------|
| Availability | 99.99% (tracking API), 99.95% (other services) |
| Latency | <200ms p99 (tracking lookup), <30s (scan-to-visibility) |
| Throughput | 500K scan events/sec peak (Dec holiday), 50K API req/sec |
| Data retention | 18 months active, 7 years archive (regulatory) |
| Recovery | RPO: 0 (no data loss), RTO: <5 min (failover) |
| Security | SOC 2 Type II, PCI DSS (payment data), GDPR (EU shipments) |
| Scale | 25M+ packages/day (peak season: 40M+) |

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend (web) | React, Next.js |
| Frontend (mobile) | React Native (customer), native Android (DIAD) |
| API layer | .NET 8 (Tracking API), Node.js (BFF), Kong (gateway) |
| Event processing | Kafka (Event Hubs), Azure Functions (processors) |
| Data stores | Cosmos DB (tracking), SQL Server (operations), Redis (cache) |
| ML/AI | Azure ML, Databricks (forecasting, ETA prediction) |
| Infrastructure | AKS, App Service, Azure Functions |
| Observability | Datadog (APM), Azure Monitor, PagerDuty (alerting) |
| CI/CD | GitHub Actions, ArgoCD (K8s deployments) |

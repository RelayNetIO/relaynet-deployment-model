# relaynet-deployment-model

Production-tested deployment configurations for RelayNet enterprise messaging infrastructure.

## Overview

This repository contains reference implementations for deploying RelayNet across various infrastructure patterns. Each configuration is production-tested and includes:

- Infrastructure as Code (Terraform/Pulumi)
- Monitoring setup (Prometheus/Grafana)
- Operational runbooks
- Security hardening guides

## Deployment Patterns

### 1. Single-Region Production

**Use case**: Startups, single-region workloads, development

```
┌─────────────────────────────────────────────────────────────┐
│                     Kubernetes Cluster                       │
│                                                              │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   │
│   │  RelayNet    │   │  RelayNet    │   │  RelayNet    │   │
│   │  Node 1      │   │  Node 2      │   │  Node 3      │   │
│   │  (Stateful)  │   │  (Stateful)  │   │  (Stateful)  │   │
│   └──────┬───────┘   └──────┬───────┘   └──────┬───────┘   │
│          │                  │                  │            │
│          └──────────────────┼──────────────────┘            │
│                             │                              │
│                    ┌────────┴────────┐                     │
│                    │  Load Balancer  │                     │
│                    │  (Layer 4)      │                     │
│                    └─────────────────┘                     │
└─────────────────────────────────────────────────────────────┘
```

**Configuration**:
- 3-node cluster minimum
- Persistent volumes (SSD)
- NetworkPolicy for intra-cluster
- PodDisruptionBudget for availability

**Files**: `patterns/single-region/`

### 2. Multi-Region Active-Active

**Use case**: Global applications, low-latency requirements, compliance

```
        ┌─────────────────┐
        │   Global DNS    │
        │  (Geo-routing)  │
        └────────┬────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
    ▼            ▼            ▼
┌───────┐   ┌───────┐   ┌───────┐
│us-east│◄─►│us-west│◄─►│eu-west│
│   1   │   │   2   │   │   1   │
└───┬───┘   └───┬───┘   └───┬───┘
    │           │           │
    └───────────┼───────────┘
                │
         ┌──────┴──────┐
         │ Cross-Region│
         │ Replication │
         └─────────────┘
```

**Configuration**:
- 3 regions minimum
- Sub-100ms inter-region latency
- Conflict-free replicated data types
- Automated failover

**Files**: `patterns/multi-region-active/`

### 3. Hybrid Cloud

**Use case**: Gradual cloud migration, data sovereignty, cost optimization

```
┌──────────────────┐         ┌──────────────────┐
│   On-Premise     │   VPN   │    AWS VPC       │
│   Data Center    │◄───────►│   (us-east-1)    │
│                  │         │                  │
│  ┌────────────┐  │         │  ┌────────────┐  │
│  │ RelayNet   │  │         │  │ RelayNet   │  │
│  │ (Primary)  │  │         │  │ (Replica)  │  │
│  └────────────┘  │         │  └────────────┘  │
└──────────────────┘         └──────────────────┘
```

**Configuration**:
- Primary on-premise
- Replica in cloud
- VPN/private connectivity
- Async replication

**Files**: `patterns/hybrid-cloud/`

### 4. Financial Services Hardened

**Use case**: Trading platforms, audit requirements, regulatory compliance

```
┌────────────────────────────────────────────────────────────┐
│                     DMZ Network                             │
│  ┌──────────────┐        ┌──────────────┐                 │
│  │   Ingress    │        │   Egress     │                 │
│  │   Gateway    │        │   Gateway    │                 │
│  └──────┬───────┘        └──────┬───────┘                 │
└─────────┼───────────────────────┼──────────────────────────┘
          │                       │
          ▼                       ▼
┌────────────────────────────────────────────────────────────┐
│                  Internal Network                           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              RelayNet Cluster                         │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐              │  │
│  │  │ Node 1  │  │ Node 2  │  │ Node 3  │              │  │
│  │  │(Encrypt)│  │(Encrypt)│  │(Encrypt)│              │  │
│  │  └────┬────┘  └────┬────┘  └────┬────┘              │  │
│  │       └─────────────┼─────────────┘                   │  │
│  │                     │                                 │  │
│  │              ┌──────┴──────┐                         │  │
│  │              │ Audit Log   │                         │  │
│  │              │ (WORM)      │                         │  │
│  │              └─────────────┘                         │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

**Configuration**:
- End-to-end encryption
- Immutable audit logs
- Network segmentation
- Dedicated compliance monitoring

**Files**: `patterns/financial-hardened/`

## Quick Start

### Prerequisites

- Kubernetes 1.28+
- kubectl configured
- Terraform 1.5+ (for IaC)
- Helm 3.12+

### Deploy Single-Region

```bash
cd patterns/single-region/kubernetes/

# Review configuration
cat values.yaml

# Deploy
helm install relaynet ./relaynet-chart

# Verify
kubectl get pods -n relaynet
kubectl logs -n relaynet -l app=relaynet
```

### Deploy with Terraform

```bash
cd patterns/single-region/terraform/

# Initialize
terraform init

# Plan
terraform plan

# Apply
terraform apply
```

## Monitoring Setup

Each deployment includes:

- **Prometheus**: Metrics collection
- **Grafana**: Dashboards
- **AlertManager**: Operational alerts
- **Jaeger**: Distributed tracing

**Access dashboards**:
```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000
# Open http://localhost:3000
```

## Security Hardening

See `security/` for:

- Network policies
- Pod security standards
- RBAC configurations
- Secret management
- TLS setup

## Operational Runbooks

See `runbooks/` for:

- Scaling procedures
- Backup/restore
- Disaster recovery
- Troubleshooting

## Cost Estimates

| Pattern | Nodes | Monthly Cost (AWS) |
|---------|-------|-------------------|
| Single-region | 3 | $450 |
| Multi-region | 9 | $1,350 |
| Hybrid | 6 | $900 |
| Financial | 6+ | $1,200+ |

*Based on m6i.2xlarge instances, includes storage and network*

## Contributing

Adding a new deployment pattern?

1. Create directory: `patterns/{pattern-name}/`
2. Include: README, IaC files, values.yaml
3. Document: Cost, prerequisites, operational notes
4. Test: Must deploy cleanly to fresh cluster

## Support

- [Documentation](https://relaynet.io/docs/deployment)
- [GitHub Issues](https://github.com/RelayNetIO/relaynet-deployment-model/issues)
- [Enterprise Support](https://relaynet.io/enterprise)

## License

Apache 2.0 - See [LICENSE](LICENSE)
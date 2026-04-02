# Milestone 2: OpenShift Virtualization Multi-VM Deployment

## Overview

Deploy 7 OpenShift Virtualization VMs with secondary network connectivity for internal cluster communication.

## Architecture

```mermaid
flowchart TB
    subgraph cluster["AWS OpenShift Cluster (OVN-Kubernetes)"]
        subgraph primary_net["Primary Network (Pod Network) - External Access / Services"]
            direction LR
        end
        
        subgraph vms["Virtual Machines"]
            direction LR
            primary["Primary VM<br/>Validation/Testing"]
            mongo0["MongoDB-0<br/>Primary"]
            mongo1["MongoDB-1<br/>Secondary"]
            mongo2["MongoDB-2<br/>Secondary"]
            nats0["NATS-0"]
            nats1["NATS-1"]
            nats2["NATS-2"]
        end
        
        subgraph secondary_net["Secondary Network (Layer 2 Overlay - 192.168.100.0/24)<br/>Internal Cluster Communication"]
            direction LR
        end
    end
    
    primary_net --- primary
    primary_net --- mongo0
    primary_net --- mongo1
    primary_net --- mongo2
    primary_net --- nats0
    primary_net --- nats1
    primary_net --- nats2
    
    primary --- secondary_net
    mongo0 --- secondary_net
    mongo1 --- secondary_net
    mongo2 --- secondary_net
    nats0 --- secondary_net
    nats1 --- secondary_net
    nats2 --- secondary_net
```

## VM Inventory

| VM Name | Purpose | Primary NIC | Secondary NIC | Memory | CPU | Root Disk | Data Disk |
|---------|---------|-------------|---------------|--------|-----|-----------|-----------|
| primary-vm | Validation/Jump host | Yes (DHCP) | 192.168.100.1 | 4Gi | 2 | 30Gi (DataSource) | - |
| mongodb-0 | MongoDB primary | Yes (DHCP) | 192.168.100.10 | 4Gi | 2 | 30Gi (DataSource) | 50Gi PVC |
| mongodb-1 | MongoDB secondary | Yes (DHCP) | 192.168.100.11 | 4Gi | 2 | 30Gi (DataSource) | 50Gi PVC |
| mongodb-2 | MongoDB secondary | Yes (DHCP) | 192.168.100.12 | 4Gi | 2 | 30Gi (DataSource) | 50Gi PVC |
| nats-0 | NATS cluster node | Yes (DHCP) | 192.168.100.20 | 2Gi | 2 | 30Gi (DataSource) | - |
| nats-1 | NATS cluster node | Yes (DHCP) | 192.168.100.21 | 2Gi | 2 | 30Gi (DataSource) | - |
| nats-2 | NATS cluster node | Yes (DHCP) | 192.168.100.22 | 2Gi | 2 | 30Gi (DataSource) | - |

## Network Design

### Primary Network
- Default pod network via masquerade
- Used for external client access to MongoDB/NATS
- DHCP assigned IPs

### Secondary Network
- OVN-Kubernetes Layer 2 overlay (no AWS VLAN required)
- Subnet: 192.168.100.0/24
- Static IPs via cloud-init networkData
- Used for:
  - MongoDB replica set replication traffic
  - NATS cluster gossip/routing traffic

### Network Topology

```mermaid
graph LR
    subgraph jumphost["Jump Host"]
        pvm["primary-vm<br/>192.168.100.1"]
    end
    
    subgraph mongodb["MongoDB Replica Set"]
        m0["mongodb-0<br/>192.168.100.10"]
        m1["mongodb-1<br/>192.168.100.11"]
        m2["mongodb-2<br/>192.168.100.12"]
    end
    
    subgraph nats["NATS Cluster"]
        n0["nats-0<br/>192.168.100.20"]
        n1["nats-1<br/>192.168.100.21"]
        n2["nats-2<br/>192.168.100.22"]
    end
    
    pvm -.->|SSH| m0
    pvm -.->|SSH| n0
    
    m0 <-->|replication| m1
    m1 <-->|replication| m2
    m0 <-->|replication| m2
    
    n0 <-->|gossip| n1
    n1 <-->|gossip| n2
    n0 <-->|gossip| n2
```

## Directory Structure

```
milestone2/
├── README.md                    # Quick start and usage guide
├── ARCHITECTURE.md              # Technical deep-dive
├── PLAN.md                      # This file (design document)
├── 00-namespace.yaml            # Namespace definition
├── 01-network.yaml              # NetworkAttachmentDefinition
├── 02-storage.yaml              # PVCs for MongoDB
├── 10-primary-vm.yaml           # Primary validation/jump host VM
├── 20-mongodb-0.yaml            # MongoDB node 0
├── 21-mongodb-1.yaml            # MongoDB node 1
├── 22-mongodb-2.yaml            # MongoDB node 2
├── 30-nats-0.yaml               # NATS node 0
├── 31-nats-1.yaml               # NATS node 1
├── 32-nats-2.yaml               # NATS node 2
└── 40-services.yaml             # Services for primary network access
```

## Deployment Order

```mermaid
flowchart TD
    subgraph phase1["Phase 1: Infrastructure"]
        ns["00-namespace.yaml"]
        net["01-network.yaml"]
        stor["02-storage.yaml"]
    end
    
    subgraph phase2["Phase 2: Primary VM"]
        pvm["10-primary-vm.yaml"]
        validate["Validate SSH Access"]
    end
    
    subgraph phase3["Phase 3: MongoDB Cluster"]
        m0["20-mongodb-0.yaml"]
        m1["21-mongodb-1.yaml"]
        m2["22-mongodb-2.yaml"]
        rs["Configure Replica Set"]
    end
    
    subgraph phase4["Phase 4: NATS Cluster"]
        n0["30-nats-0.yaml"]
        n1["31-nats-1.yaml"]
        n2["32-nats-2.yaml"]
    end
    
    subgraph phase5["Phase 5: Services"]
        svc["40-services.yaml"]
    end
    
    ns --> net --> stor
    stor --> pvm --> validate
    validate --> m0 & m1 & m2
    m0 & m1 & m2 --> rs
    rs --> n0 & n1 & n2
    n0 & n1 & n2 --> svc
```

### Commands

```bash
# Set kubeconfig
export KUBECONFIG=/path/to/kubeconfig.yaml

# Phase 1: Infrastructure
oc apply -f 00-namespace.yaml
oc apply -f 01-network.yaml
oc apply -f 02-storage.yaml

# Phase 2: Primary VM (validation)
oc apply -f 10-primary-vm.yaml
# Wait for VM to be running, validate SSH access

# Phase 3: MongoDB cluster
oc apply -f 20-mongodb-0.yaml
oc apply -f 21-mongodb-1.yaml
oc apply -f 22-mongodb-2.yaml
# Configure replica set after VMs are running

# Phase 4: NATS cluster
oc apply -f 30-nats-0.yaml
oc apply -f 31-nats-1.yaml
oc apply -f 32-nats-2.yaml

# Phase 5: Services (optional)
oc apply -f 40-services.yaml
```

## Post-Deployment Configuration

### MongoDB Replica Set Initialization

```mermaid
flowchart LR
    subgraph rs0["Replica Set: rs0"]
        primary["mongodb-0<br/>192.168.100.10:27017<br/>(PRIMARY)"]
        sec1["mongodb-1<br/>192.168.100.11:27017<br/>(SECONDARY)"]
        sec2["mongodb-2<br/>192.168.100.12:27017<br/>(SECONDARY)"]
    end
    
    primary -->|oplog replication| sec1
    primary -->|oplog replication| sec2
    sec1 -.->|heartbeat| primary
    sec2 -.->|heartbeat| primary
    sec1 -.->|heartbeat| sec2
```

SSH to mongodb-0 and run:
```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "192.168.100.10:27017" },
    { _id: 1, host: "192.168.100.11:27017" },
    { _id: 2, host: "192.168.100.12:27017" }
  ]
})
```

### NATS Cluster Verification

```mermaid
flowchart LR
    subgraph nats_cluster["NATS Cluster"]
        n0["nats-0<br/>192.168.100.20:6222"]
        n1["nats-1<br/>192.168.100.21:6222"]
        n2["nats-2<br/>192.168.100.22:6222"]
    end
    
    n0 <-->|route| n1
    n1 <-->|route| n2
    n0 <-->|route| n2
```

```bash
# Check cluster routes via monitoring endpoint
curl http://localhost:8222/routez
# Should show 2 connected routes per node (full mesh)
```

## Key Design Decisions

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| Secondary Network | OVN layer2 topology | Works on AWS without VLAN/physical network config |
| IP Addressing | Static via cloud-init | Predictable addresses for cluster configuration |
| Base Image | Fedora (DataSource) | Pre-cached in cluster, faster boot |
| MongoDB Storage | Dedicated PVC per VM | Data persistence across VM restarts |
| NATS Storage | Root disk only | NATS is stateless messaging, no data persistence needed |
| Interface Type | Bridge for secondary | Required for layer2 connectivity |

## Alternative: Using containerDisk

The manifests use DataSource for boot volumes (clones pre-cached images from `openshift-virtualization-os-images`). To use containerDisk instead (ephemeral, pulls from external registry):

**1. Remove dataVolumeTemplates section:**
```yaml
spec:
  running: true
  # DELETE this entire block:
  # dataVolumeTemplates:
  #   - metadata:
  #       name: <vm>-rootdisk
  #     spec:
  #       sourceRef:
  #         kind: DataSource
  #         name: fedora
  #         namespace: openshift-virtualization-os-images
  #       storage:
  #         resources:
  #           requests:
  #             storage: 30Gi
```

**2. Replace dataVolume with containerDisk in volumes:**
```yaml
      volumes:
        - name: rootdisk
          # CHANGE FROM:
          # dataVolume:
          #   name: <vm>-rootdisk
          # TO:
          containerDisk:
            image: quay.io/containerdisks/fedora:40
```

**containerDisk considerations:**
- Ephemeral: root disk resets on VM restart
- Requires external registry access from cluster nodes
- cloud-init runcmd (package installs) re-executes each boot
- No additional PVCs created for root disk
- Good for testing/development, not recommended for production

## Validation Checklist

- [ ] All 7 VMs in Running state
- [ ] Primary VM accessible via SSH
- [ ] Secondary network connectivity (ping between VMs on 192.168.100.x)
- [ ] MongoDB replica set formed and healthy
- [ ] NATS cluster formed with 3 nodes
- [ ] External access to MongoDB via primary network
- [ ] External access to NATS via primary network

# MongoDB in This Environment

Comprehensive guide to the MongoDB replica set deployment, connection patterns, caveats, and operational considerations.

## Architecture Overview

```mermaid
flowchart TB
    subgraph clients["Client Applications"]
        pod["Pod/Deployment"]
        vm_app["VM Application"]
        external["External Client"]
    end
    
    subgraph ocp["OpenShift Cluster"]
        subgraph svc["Kubernetes Services"]
            mongo_svc["mongodb<br/>ClusterIP<br/>:27017"]
            mongo_hl["mongodb-headless<br/>ClusterIP: None<br/>:27017"]
        end
        
        subgraph primary_net["Pod Network (Primary)"]
            direction LR
            note_p["DHCP IPs<br/>Masquerade NAT<br/>Service routing"]
        end
        
        subgraph secondary_net["Layer 2 Network (Secondary)"]
            direction LR
            note_s["Static IPs<br/>Direct L2<br/>No NAT"]
        end
        
        subgraph vms["MongoDB Replica Set (rs0)"]
            m0["mongodb-0<br/>PRIMARY*<br/>enp1s0: DHCP<br/>enp2s0: 192.168.100.10"]
            m1["mongodb-1<br/>SECONDARY<br/>enp1s0: DHCP<br/>enp2s0: 192.168.100.11"]
            m2["mongodb-2<br/>SECONDARY<br/>enp1s0: DHCP<br/>enp2s0: 192.168.100.12"]
        end
        
        subgraph storage["Persistent Storage"]
            pvc0["mongodb-0-data<br/>50Gi"]
            pvc1["mongodb-1-data<br/>50Gi"]
            pvc2["mongodb-2-data<br/>50Gi"]
        end
    end
    
    pod --> mongo_svc
    vm_app --> secondary_net
    external --> mongo_svc
    
    mongo_svc --> primary_net
    primary_net --> vms
    secondary_net --> vms
    
    m0 --> pvc0
    m1 --> pvc1
    m2 --> pvc2
    
    m0 <-.->|"oplog<br/>replication"| m1
    m0 <-.->|"oplog<br/>replication"| m2
    m1 <-.->|"heartbeat"| m2
```

*\*PRIMARY is elected dynamically; any node can become primary*

## Configuration Details

### Replica Set Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Replica Set Name | `rs0` | Configured in `/etc/mongod.conf` |
| Members | 3 | Odd number for election quorum |
| Bind IP | `0.0.0.0` | Listens on all interfaces |
| Port | `27017` | Standard MongoDB port |
| Data Path | `/var/lib/mongo` | Mounted from PVC |
| Member Hosts | `192.168.100.10-12:27017` | **Secondary network IPs** |

### Network Interfaces per VM

| Interface | Network | IP Assignment | Used For |
|-----------|---------|---------------|----------|
| `enp1s0` | Pod Network | DHCP | Service routing, external access |
| `enp2s0` | Secondary L2 | Static (cloud-init) | Replica set communication |

### Why Secondary Network for Replica Set?

1. **Predictable IPs** - Replica set config requires known hostnames/IPs
2. **Dedicated bandwidth** - Replication traffic isolated from client traffic
3. **No NAT overhead** - Direct L2 communication between members
4. **Survives pod restarts** - IPs don't change when VMs restart

## Do You Need Replica Set Awareness?

Before choosing a connection pattern, determine if your application actually needs replica set awareness.

### directConnection=true is Sufficient For:

| Use Case | Why It Works |
|----------|--------------|
| Basic CRUD operations | Reads work on any node; writes forward to primary internally |
| Stateless web/API apps | No dependency on specific node |
| Batch processing jobs | Can retry on transient failures |
| Admin tools & scripts | Just need to execute commands |
| Session storage | Simple key-value patterns |
| Content management | Standard document operations |

**Most applications fall into this category.** The Kubernetes Service provides load balancing and health-based routing.

### Replica Set Awareness Required For:

| Feature | What It Does | Example Use Cases |
|---------|--------------|-------------------|
| **Change Streams** | Real-time notifications when data changes | Sync to Elasticsearch, event-driven microservices, cache invalidation |
| **Read Preferences** | Route reads to specific members | Read from secondaries to offload primary; "nearest" for low latency |
| **Multi-document Transactions** | ACID transactions across documents | Banking, inventory, booking systems |
| **Retryable Writes** | Automatic retry with deduplication | High-availability writes without duplicates |
| **Write Concern "majority"** | Confirm replication before acknowledging | Critical data that must survive node failure |
| **Causal Consistency** | "Read your own writes" guarantees | Distributed systems with consistency requirements |

### Decision Flowchart

```mermaid
flowchart TD
    start["Does your app need..."] --> q1{"Real-time change<br/>notifications?"}
    q1 -->|Yes| rs["Need Replica Set<br/>Awareness"]
    q1 -->|No| q2{"Read from<br/>secondaries?"}
    q2 -->|Yes| rs
    q2 -->|No| q3{"Multi-document<br/>ACID transactions?"}
    q3 -->|Yes| rs
    q3 -->|No| q4{"Write concern<br/>'majority'?"}
    q4 -->|Yes| rs
    q4 -->|No| direct["directConnection=true<br/>is sufficient"]
    
    rs --> secondary["Use Secondary Network<br/>or Multus-attached Pod"]
    direct --> service["Use Kubernetes Service"]
    
    style direct fill:#90EE90
    style rs fill:#FFB6C1
```

## Connection Patterns

### Pattern 1: Kubernetes Service (Recommended for Most Apps)

```mermaid
flowchart LR
    subgraph pod["Your Pod"]
        app["Application"]
    end
    
    subgraph k8s["Kubernetes"]
        svc["mongodb.vm-cluster.svc<br/>:27017"]
    end
    
    subgraph mongo["MongoDB VMs"]
        m0["mongodb-0<br/>10.128.x.x"]
        m1["mongodb-1<br/>10.128.x.y"]
        m2["mongodb-2<br/>10.128.x.z"]
    end
    
    app -->|"Connection String"| svc
    svc -->|"Load Balance"| m0
    svc -->|"Load Balance"| m1
    svc -->|"Load Balance"| m2
```

**Connection String:**
```
mongodb://mongodb.vm-cluster.svc:27017/?directConnection=true
```

**Characteristics:**
- Works from any pod in the cluster
- Service load-balances across healthy pods
- **Requires `directConnection=true`** (see caveats)
- No automatic replica set failover awareness

**Use Cases:**
- Simple CRUD operations
- Admin tools (mongo-express)
- Applications that don't need replica set features

---

### Pattern 2: Secondary Network (Full Replica Set)

```mermaid
flowchart LR
    subgraph app_vm["Application VM"]
        app["Application<br/>192.168.100.x"]
    end
    
    subgraph mongo["MongoDB Replica Set"]
        m0["mongodb-0<br/>192.168.100.10"]
        m1["mongodb-1<br/>192.168.100.11"]
        m2["mongodb-2<br/>192.168.100.12"]
    end
    
    app -->|"Connect"| m0
    app -.->|"Discover"| m1
    app -.->|"Discover"| m2
    
    m0 <-->|"Replication"| m1
    m0 <-->|"Replication"| m2
```

**Connection String:**
```
mongodb://192.168.100.10:27017,192.168.100.11:27017,192.168.100.12:27017/?replicaSet=rs0
```

**Characteristics:**
- Full replica set awareness
- Automatic primary failover
- Read preference support (primary, secondary, nearest)
- Change streams work correctly
- **Only accessible from secondary network**

**Use Cases:**
- VM-based applications on secondary network
- Applications requiring high availability
- Applications using Change Streams
- Multus-attached pods (see below)

---

### Pattern 3: Multus-Attached Pod

Pods can attach to the secondary network using Multus:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  annotations:
    k8s.v1.cni.cncf.io/networks: vm-cluster/secondary-l2
spec:
  containers:
    - name: app
      image: my-app:latest
```

The pod will have two interfaces:
- `eth0` - Pod network (default)
- `net1` - Secondary network (needs static IP via annotation or DHCP)

## Caveats and Considerations

### 1. Replica Set Discovery Problem

```mermaid
sequenceDiagram
    participant App as Pod Application
    participant Svc as K8s Service
    participant M0 as mongodb-0
    
    App->>Svc: Connect to mongodb.svc:27017
    Svc->>M0: Route to 10.128.x.x:27017
    M0->>App: Connected! Replica set members are:<br/>192.168.100.10, .11, .12
    App->>App: Try to connect to 192.168.100.10
    App--xApp: FAILED - Cannot reach 192.168.100.x
```

**Problem:** MongoDB advertises replica set members using their configured hostnames (secondary IPs). Pods on the pod network cannot reach these IPs.

**Solutions:**

| Solution | Pros | Cons |
|----------|------|------|
| `directConnection=true` | Simple, works immediately | No failover, no read preferences |
| Multus-attached pod | Full functionality | More complex networking |
| Reconfigure with pod IPs | Standard MongoDB usage | IPs are dynamic, complex to maintain |

---

### 2. Primary Election Timing

After `rs.initiate()`, primary election takes 10-30 seconds:

```bash
# Check status
mongosh --eval "rs.status().members.map(m => ({name: m.name, state: m.stateStr}))"

# Wait for primary
mongosh --eval "while(!rs.isMaster().ismaster) { sleep(1000); print('Waiting...'); }"
```

---

### 3. Data Volume Affinity

MongoDB data PVCs are `ReadWriteOnce`:
- Once a VM writes to a PVC, it's bound to that node
- VM will only schedule on that node
- Node failure = manual intervention required

**Mitigation:**
- Use storage classes with cross-node access (ReadWriteMany)
- Or accept node affinity as a constraint

---

### 4. No Authentication by Default

The deployment has no MongoDB authentication enabled.

**To enable authentication:**
```javascript
// Connect to primary
use admin
db.createUser({
  user: "admin",
  pwd: "securepassword",
  roles: ["root"]
})
```

Then update `/etc/mongod.conf`:
```yaml
security:
  authorization: enabled
```

---

### 5. Backup Considerations

**Options:**

1. **mongodump from secondary** (minimal impact):
   ```bash
   mongodump --host 192.168.100.11 --out /backup/$(date +%Y%m%d)
   ```

2. **Volume snapshots** (if storage class supports):
   ```bash
   oc get volumesnapshot -n vm-cluster
   ```

3. **Delayed replica member** (for point-in-time recovery):
   Add a 4th member with `slaveDelay` configured

## Operational Procedures

### Initialize Replica Set

```bash
mongosh --host 192.168.100.10 --eval '
rs.initiate({
  _id: "rs0",
  members: [
    {_id: 0, host: "192.168.100.10:27017"},
    {_id: 1, host: "192.168.100.11:27017"},
    {_id: 2, host: "192.168.100.12:27017"}
  ]
})'
```

### Check Replica Set Status

```bash
mongosh --host 192.168.100.10 --eval 'rs.status()'
```

### Force Primary Election

```bash
# On current primary
mongosh --eval 'rs.stepDown()'
```

### Add a New Member

```bash
mongosh --host <primary> --eval 'rs.add("192.168.100.13:27017")'
```

### Remove a Member

```bash
mongosh --host <primary> --eval 'rs.remove("192.168.100.12:27017")'
```

## Monitoring

### Via mongo-express (Web UI)

```
https://mongo-express-vm-cluster.apps.<cluster-domain>
```

Limited functionality due to `directConnection=true`.

### Via mongosh

```bash
# Replica set status
rs.status()

# Server status
db.serverStatus()

# Current operations
db.currentOp()

# Replication lag
rs.printSecondaryReplicationInfo()
```

### Key Metrics to Watch

| Metric | Command | Healthy Value |
|--------|---------|---------------|
| Replication Lag | `rs.printSecondaryReplicationInfo()` | < 10 seconds |
| Connections | `db.serverStatus().connections` | < 80% of max |
| Oplog Window | `rs.printReplicationInfo()` | > 24 hours |
| Lock % | `db.serverStatus().globalLock` | < 5% |

## Troubleshooting

### Cannot Connect from Pod

```bash
# Verify service exists
oc get svc mongodb -n vm-cluster

# Verify endpoints
oc get endpoints mongodb -n vm-cluster

# Test connectivity
oc run test --rm -it --restart=Never --image=mongo:7 -- \
  mongosh --host mongodb.vm-cluster.svc --eval "db.runCommand({ping:1})"
```

### Replica Set Not Initialized

```bash
# Check if initialized
mongosh --host 192.168.100.10 --eval "rs.status()" 2>&1 | grep "no replset config"

# If not initialized, run rs.initiate()
```

### No Primary Elected

```bash
# Check all members
for ip in 192.168.100.10 192.168.100.11 192.168.100.12; do
  echo "=== $ip ==="
  mongosh --host $ip --eval "rs.status().myState" 2>&1
done

# If all are SECONDARY (state 2), may need to force election
mongosh --host 192.168.100.10 --eval "rs.stepDown()"
```

### Replication Lag

```bash
# Check lag
mongosh --host 192.168.100.10 --eval "rs.printSecondaryReplicationInfo()"

# Common causes:
# - Network issues between VMs
# - Disk I/O bottleneck
# - Large write workload
```

## Designing Dual-Network Applications

When your application needs replica set awareness, you'll deploy it as a VM attached to both networks. Here's how to design the application to work correctly with both.

### Network Architecture

```mermaid
flowchart TB
    subgraph external["External Access"]
        user["Users / API Clients"]
        pods["Other Pods"]
    end
    
    subgraph ocp["OpenShift Cluster"]
        subgraph svc["Kubernetes Services"]
            app_svc["my-app-svc<br/>ClusterIP :8080"]
        end
        
        subgraph app_vm["Application VM"]
            subgraph interfaces["Network Interfaces"]
                enp1["enp1s0<br/>10.128.x.x (DHCP)<br/>Pod Network"]
                enp2["enp2s0<br/>192.168.100.50 (Static)<br/>Secondary Network"]
            end
            
            subgraph app["Application"]
                api["API Server<br/>binds 0.0.0.0:8080"]
                mongo_client["MongoDB Client<br/>connects to 192.168.100.10-12"]
            end
        end
        
        subgraph mongo["MongoDB Replica Set"]
            m0["192.168.100.10"]
            m1["192.168.100.11"]
            m2["192.168.100.12"]
        end
    end
    
    user --> app_svc
    pods --> app_svc
    app_svc -->|"routes to pod IP"| enp1
    enp1 --> api
    api --> mongo_client
    mongo_client -->|"secondary network"| enp2
    enp2 --> m0
    enp2 -.-> m1
    enp2 -.-> m2
```

### Key Design Principles

| Aspect | Recommendation |
|--------|----------------|
| **Inbound connections** | Bind to `0.0.0.0` or primary interface (enp1s0) |
| **MongoDB connections** | Use secondary network IPs explicitly |
| **Default route** | Primary network (for internet, DNS, registry access) |
| **Service exposure** | Create K8s Service selecting your VM's labels |

### Application Configuration

**1. Bind your application to all interfaces or primary network:**

```yaml
# Application config example
server:
  host: 0.0.0.0    # Accept connections from any interface
  port: 8080
```

This allows the Kubernetes Service to reach your app via the pod network.

**2. Connect to MongoDB via secondary network:**

```yaml
# MongoDB connection - use secondary IPs explicitly
mongodb:
  uri: "mongodb://192.168.100.10:27017,192.168.100.11:27017,192.168.100.12:27017/?replicaSet=rs0"
```

**3. Create a Kubernetes Service for your VM:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
  namespace: vm-cluster
spec:
  selector:
    app: my-app              # Must match your VM's labels
  ports:
    - port: 8080
      targetPort: 8080
  type: ClusterIP
---
# Optional: Create a Route for external access
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: my-app
  namespace: vm-cluster
spec:
  to:
    kind: Service
    name: my-app
  port:
    targetPort: 8080
  tls:
    termination: edge
```

### VM Manifest Template

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: my-app
  namespace: vm-cluster
  labels:
    app: my-app                    # Service selector matches this
spec:
  runStrategy: Always
  template:
    metadata:
      labels:
        app: my-app                # Labels inherited by virt-launcher pod
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}       # Primary network - NAT for outbound
            - name: secondary
              bridge: {}           # Secondary network - direct L2
      networks:
        - name: default
          pod: {}
        - name: secondary
          multus:
            networkName: secondary-l2
      volumes:
        - name: cloudinitdisk
          cloudInitNoCloud:
            networkData: |
              version: 2
              ethernets:
                enp2s0:
                  addresses:
                    - 192.168.100.50/24    # Choose unused IP
            userData: |
              #cloud-config
              # ... your app installation
```

### Traffic Flow Examples

**Example 1: API Request with MongoDB Query**

```mermaid
sequenceDiagram
    participant Client as Pod / External Client
    participant Svc as K8s Service<br/>my-app:8080
    participant VM as App VM<br/>enp1s0: 10.128.x.x
    participant App as Application
    participant Mongo as MongoDB<br/>192.168.100.10

    Client->>Svc: GET /api/users
    Svc->>VM: Route to 10.128.x.x:8080
    VM->>App: Request received
    App->>Mongo: db.users.find() via enp2s0
    Mongo-->>App: Results
    App-->>VM: JSON response
    VM-->>Svc: Response
    Svc-->>Client: 200 OK
```

**Example 2: Change Stream Event Processing**

```mermaid
sequenceDiagram
    participant Mongo as MongoDB<br/>192.168.100.10
    participant App as App VM<br/>(enp2s0)
    participant NATS as NATS<br/>nats.svc:4222
    participant Consumer as Consumer Pod

    Note over App,Mongo: Change Stream via secondary network
    Mongo->>App: Change event (insert)
    App->>App: Process event
    
    Note over App,NATS: Publish via pod network
    App->>NATS: Publish "events.user.created"
    NATS->>Consumer: Deliver message
```

### Routing Behavior

The VM will have two network interfaces with different purposes:

```
$ ip route
default via 10.128.0.1 dev enp1s0          # Default route = pod network
10.128.0.0/14 dev enp1s0 proto kernel      # Pod network CIDR
192.168.100.0/24 dev enp2s0 proto kernel   # Secondary network (direct L2)
```

**Traffic routing:**

| Destination | Route | Interface |
|-------------|-------|-----------|
| Internet (DNS, registries, APIs) | Default gateway | enp1s0 |
| Other pods (10.128.x.x) | Pod network | enp1s0 |
| Kubernetes Services | Default gateway | enp1s0 |
| MongoDB (192.168.100.10-12) | Direct L2 | enp2s0 |
| Other secondary network VMs | Direct L2 | enp2s0 |

No special routing configuration needed—MongoDB traffic automatically uses enp2s0 because it's a direct L2 path.

### Common Patterns

**Pattern A: REST API with MongoDB Backend**

```
Internet → Route → Service → App VM → MongoDB (replica set)
                              ↓
                         Returns JSON via pod network
```

**Pattern B: Event Processor (Change Streams → NATS)**

```
MongoDB Change Stream → App VM → NATS Service → Subscriber Pods
     (secondary net)      ↓         (pod net)
                    Transforms/enriches events
```

**Pattern C: Background Worker**

```
Redis/NATS Queue → App VM → MongoDB writes with transactions
   (pod net)          ↓        (secondary net)
                 Processes jobs with ACID guarantees
```

### Checklist for Dual-Network Apps

- [ ] VM attached to both `pod` and `multus` networks
- [ ] Static IP assigned via cloud-init networkData (e.g., 192.168.100.50/24)
- [ ] Application binds to `0.0.0.0` or primary interface for inbound
- [ ] MongoDB connection string uses secondary IPs (192.168.100.10-12)
- [ ] VM labels match the Kubernetes Service selector
- [ ] Service created to expose app on pod network
- [ ] Route created if external access needed

## See Also

- [README.md](README.md) - Deployment quick start
- [ARCHITECTURE.md](ARCHITECTURE.md) - Network and storage architecture
- [NATS.md](NATS.md) - NATS cluster documentation
- [MongoDB Replica Set Documentation](https://www.mongodb.com/docs/manual/replication/)

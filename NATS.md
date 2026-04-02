# NATS in This Environment

Comprehensive guide to the NATS cluster deployment, connection patterns, caveats, and operational considerations.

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
            nats_svc["nats<br/>ClusterIP<br/>:4222, :8222"]
            nats_hl["nats-headless<br/>ClusterIP: None<br/>:4222, :6222, :8222"]
        end
        
        subgraph primary_net["Pod Network (Primary)"]
            note_p["Client traffic<br/>Monitoring"]
        end
        
        subgraph secondary_net["Layer 2 Network (Secondary)"]
            note_s["Cluster routing<br/>Inter-node gossip"]
        end
        
        subgraph vms["NATS Cluster"]
            n0["nats-0<br/>Client: 0.0.0.0:4222<br/>Monitor: 0.0.0.0:8222<br/>Cluster: 192.168.100.20:6222"]
            n1["nats-1<br/>Client: 0.0.0.0:4222<br/>Monitor: 0.0.0.0:8222<br/>Cluster: 192.168.100.21:6222"]
            n2["nats-2<br/>Client: 0.0.0.0:4222<br/>Monitor: 0.0.0.0:8222<br/>Cluster: 192.168.100.22:6222"]
        end
    end
    
    pod -->|":4222"| nats_svc
    vm_app -->|":4222"| secondary_net
    external -->|":4222"| nats_svc
    
    nats_svc --> primary_net
    primary_net --> vms
    secondary_net --> vms
    
    n0 <-->|":6222<br/>routes"| n1
    n1 <-->|":6222<br/>routes"| n2
    n0 <-->|":6222<br/>routes"| n2
```

## Port Architecture

```mermaid
flowchart LR
    subgraph nats_node["Each NATS Node"]
        subgraph ports["Ports"]
            p4222["4222<br/>Client"]
            p6222["6222<br/>Cluster"]
            p8222["8222<br/>Monitoring"]
        end
        
        subgraph bindings["Interface Bindings"]
            all["0.0.0.0<br/>(all interfaces)"]
            secondary["192.168.100.x<br/>(secondary only)"]
        end
    end
    
    p4222 --> all
    p8222 --> all
    p6222 --> secondary
    
    subgraph access["Who Can Access"]
        clients["Any client<br/>(pods, VMs, external)"]
        cluster["Only NATS nodes<br/>(secondary network)"]
        monitors["Any monitoring tool"]
    end
    
    all --> clients
    all --> monitors
    secondary --> cluster
```

| Port | Purpose | Binds To | Accessible From |
|------|---------|----------|-----------------|
| 4222 | Client connections | All interfaces | Pods, VMs, external |
| 6222 | Cluster routing | Secondary network only | Other NATS nodes |
| 8222 | HTTP monitoring | All interfaces | Pods, VMs, external |

## Configuration Details

### Cluster Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Cluster Name | `nats-cluster` | Defined in nats.conf |
| Nodes | 3 | Full mesh topology |
| Client Port | 4222 | Standard NATS port |
| Cluster Port | 6222 | Inter-node routing |
| Monitoring Port | 8222 | HTTP/JSON API |

### NATS Configuration File

```
# /etc/nats/nats.conf (example for nats-0)
server_name: nats-0
port: 4222
http_port: 8222

cluster {
  name: nats-cluster
  listen: 192.168.100.20:6222    # Cluster binds to secondary ONLY
  
  routes: [
    nats-route://192.168.100.20:6222
    nats-route://192.168.100.21:6222
    nats-route://192.168.100.22:6222
  ]
}
```

### Why Cluster on Secondary Network?

1. **Isolation** - Cluster gossip/routing separated from client traffic
2. **Predictable IPs** - Static routes don't change
3. **Dedicated bandwidth** - High-throughput message routing
4. **Security** - Cluster traffic not exposed to pod network

## Connection Patterns

### Pattern 1: Kubernetes Service (Recommended for Pods)

```mermaid
sequenceDiagram
    participant App as Pod Application
    participant Svc as nats.svc:4222
    participant N0 as nats-0
    participant N1 as nats-1
    participant N2 as nats-2
    
    App->>Svc: Connect
    Svc->>N0: Route to node
    App->>N0: PUBLISH foo "hello"
    N0->>N1: Route message (internal)
    N0->>N2: Route message (internal)
    N1->>App: Deliver to subscriber
```

**Connection String:**
```
nats://nats.vm-cluster.svc:4222
```

**Multiple Servers (recommended):**
```
nats://nats.vm-cluster.svc:4222,nats://nats-0.nats-headless.vm-cluster.svc:4222
```

**Characteristics:**
- Works from any pod in the cluster
- Service load-balances initial connection
- Full pub/sub functionality
- Automatic reconnection on node failure
- **No access to cluster port (6222)** - not needed for clients

---

### Pattern 2: Secondary Network (For VMs)

```mermaid
flowchart LR
    subgraph app_vm["Application VM"]
        app["Application<br/>192.168.100.x"]
    end
    
    subgraph nats["NATS Cluster"]
        n0["nats-0<br/>192.168.100.20:4222"]
        n1["nats-1<br/>192.168.100.21:4222"]
        n2["nats-2<br/>192.168.100.22:4222"]
    end
    
    app -->|"pub/sub"| n0
    app -.->|"reconnect"| n1
    app -.->|"reconnect"| n2
```

**Connection String:**
```
nats://192.168.100.20:4222,192.168.100.21:4222,192.168.100.22:4222
```

**Use Cases:**
- VM-based applications on secondary network
- Lower latency (no NAT)
- Consistent with MongoDB connectivity pattern

---

### Pattern 3: Direct Pod Access via Headless Service

For clients that need to connect to specific nodes:

```
nats://nats-0.nats-headless.vm-cluster.svc:4222
nats://nats-1.nats-headless.vm-cluster.svc:4222
nats://nats-2.nats-headless.vm-cluster.svc:4222
```

## Message Flow

### Pub/Sub Across Cluster

```mermaid
sequenceDiagram
    participant Pub as Publisher<br/>(connected to nats-0)
    participant N0 as nats-0
    participant N1 as nats-1
    participant N2 as nats-2
    participant Sub1 as Subscriber A<br/>(connected to nats-1)
    participant Sub2 as Subscriber B<br/>(connected to nats-2)
    
    Note over Pub,Sub2: All subscribers on "events.>"
    
    Pub->>N0: PUBLISH events.user.created
    N0->>N1: Route via :6222 (secondary net)
    N0->>N2: Route via :6222 (secondary net)
    N1->>Sub1: Deliver message
    N2->>Sub2: Deliver message
```

**Key Point:** Clients never interact with port 6222. Cluster routing is entirely transparent to publishers and subscribers.

### Queue Groups (Load Balancing)

```mermaid
flowchart LR
    pub["Publisher"] -->|"work.tasks"| nats["NATS Cluster"]
    
    subgraph workers["Queue Group: workers"]
        w1["Worker 1"]
        w2["Worker 2"]
        w3["Worker 3"]
    end
    
    nats -->|"1 message"| w1
    nats -.->|"next msg"| w2
    nats -.->|"next msg"| w3
```

Each message is delivered to exactly one member of the queue group.

## Caveats and Considerations

### 1. No Persistence by Default

This deployment uses **Core NATS** without JetStream. Messages are not persisted:

```mermaid
flowchart LR
    subgraph core["Core NATS (current)"]
        pub1["Publish"] --> broker1["NATS"] --> sub1["Subscribe"]
        note1["Messages lost if no subscriber"]
    end
    
    subgraph jetstream["JetStream (not configured)"]
        pub2["Publish"] --> stream["Stream<br/>(persisted)"] --> sub2["Subscribe"]
        note2["Messages retained"]
    end
```

**To enable JetStream:**
```
# Add to nats.conf
jetstream {
  store_dir: /data/jetstream
  max_mem: 1G
  max_file: 10G
}
```

Requires adding a PVC to each NATS VM.

---

### 2. First Boot Download Time

NATS server is downloaded during cloud-init:

```mermaid
gantt
    title NATS VM Boot Timeline
    dateFormat X
    axisFormat %s
    
    section Boot
    VM Start           :0, 5
    Cloud-init start   :5, 10
    Download NATS      :10, 60
    Install & SELinux  :60, 70
    Start NATS         :70, 75
    Cluster forms      :75, 90
```

- First boot: ~90 seconds to NATS ready
- Subsequent boots: ~20 seconds (binary cached)

**Implication:** Wait for all NATS VMs to be Running before expecting cluster formation.

---

### 3. SELinux Context for Downloaded Binary

The NATS binary is downloaded and must have correct SELinux context:

```bash
# Included in cloud-init runcmd
restorecon -v /usr/local/bin/nats-server
```

Without this, systemd cannot execute the binary (exit code 203).

---

### 4. Cluster Partition Handling

```mermaid
flowchart TB
    subgraph normal["Normal Operation"]
        n0a["nats-0"] <--> n1a["nats-1"]
        n1a <--> n2a["nats-2"]
        n0a <--> n2a
    end
    
    subgraph partition["Network Partition"]
        n0b["nats-0"] <--> n1b["nats-1"]
        n2b["nats-2"]
        note["nats-2 isolated<br/>Clients on nats-2 can still pub/sub<br/>but messages don't reach nats-0/1"]
    end
```

**Behavior during partition:**
- Each partition continues operating independently
- Messages published to one partition don't reach the other
- When partition heals, clusters rejoin automatically
- No message replay (Core NATS)

---

### 5. Client Reconnection

NATS clients should be configured with multiple servers:

```go
// Go example
nc, err := nats.Connect(
    "nats://nats.vm-cluster.svc:4222",
    nats.MaxReconnects(-1),           // Infinite reconnects
    nats.ReconnectWait(time.Second),  // 1 second between attempts
    nats.DisconnectErrHandler(func(nc *nats.Conn, err error) {
        log.Printf("Disconnected: %v", err)
    }),
    nats.ReconnectHandler(func(nc *nats.Conn) {
        log.Printf("Reconnected to %s", nc.ConnectedUrl())
    }),
)
```

---

### 6. No Authentication by Default

The deployment has no NATS authentication.

**To enable authentication:**

```
# nats.conf
authorization {
  users = [
    {user: admin, password: secret, permissions: {publish: ">", subscribe: ">"}}
    {user: app, password: apppass, permissions: {publish: "app.>", subscribe: "app.>"}}
  ]
}
```

Or use **NKeys/JWT** for production.

## Monitoring

### Via Route (Web Browser)

```
https://nats-monitor-vm-cluster.apps.<cluster-domain>/
```

Endpoints:
- `/varz` - Server info
- `/connz` - Connections
- `/routez` - Cluster routes
- `/subsz` - Subscriptions
- `/healthz` - Health check

### Via CLI

```bash
# From a pod
oc run nats-cli --rm -it --restart=Never --image=natsio/nats-box -- \
  nats server info nats.vm-cluster.svc

# Check cluster routes
curl -s http://nats.vm-cluster.svc:8222/routez | jq '.routes | length'
```

### Key Metrics to Watch

| Metric | Endpoint | Healthy Value |
|--------|----------|---------------|
| Connections | `/connz` → `num_connections` | Application dependent |
| Routes | `/routez` → `num_routes` | 2+ (full mesh) |
| Subscriptions | `/subsz` → `num_subscriptions` | Application dependent |
| Slow Consumers | `/connz` → connections with `pending_bytes` | 0 or low |
| Memory | `/varz` → `mem` | < 80% of system |

### Prometheus Metrics

Enable in nats.conf:
```
http_port: 8222

# Prometheus endpoint at /metrics
server_tags: {
  prometheus: true
}
```

## Operational Procedures

### Check Cluster Health

```bash
# Via monitoring API
curl -s http://nats.vm-cluster.svc:8222/routez | jq '{
  num_routes: .num_routes,
  routes: [.routes[] | {remote_name, ip, port}]
}'
```

Expected output:
```json
{
  "num_routes": 2,
  "routes": [
    {"remote_name": "nats-1", "ip": "192.168.100.21", "port": 6222},
    {"remote_name": "nats-2", "ip": "192.168.100.22", "port": 6222}
  ]
}
```

### Test Pub/Sub

```bash
# Terminal 1: Subscribe
oc run nats-sub --rm -it --restart=Never --image=natsio/nats-box -- \
  nats sub -s nats://nats.vm-cluster.svc:4222 "test.>"

# Terminal 2: Publish
oc run nats-pub --rm -it --restart=Never --image=natsio/nats-box -- \
  nats pub -s nats://nats.vm-cluster.svc:4222 test.hello "world"
```

### Graceful Node Shutdown

NATS handles graceful shutdown automatically:
```bash
# On the VM
sudo systemctl stop nats

# Clients reconnect to other nodes
```

### Add a New Node

1. Create new VM with NATS config pointing to existing cluster
2. Add new node's route to existing nodes' configs
3. Reload existing nodes: `nats-server --signal reload`

### Remove a Node

1. Stop NATS on the node to remove
2. Remove its route from other nodes' configs
3. Reload remaining nodes: `nats-server --signal reload`

## Troubleshooting

### Cluster Not Forming

```bash
# Check each node's routes
for ip in 192.168.100.20 192.168.100.21 192.168.100.22; do
  echo "=== $ip ==="
  curl -s http://$ip:8222/routez 2>/dev/null | jq '.num_routes' || echo "unreachable"
done
```

**Common causes:**
- Secondary network not configured (check `ip addr` on VM)
- Firewall blocking port 6222
- Wrong IPs in nats.conf routes

### NATS Service Not Starting

```bash
# SSH to VM and check
sudo systemctl status nats
sudo journalctl -u nats -n 50

# Check SELinux
ls -Z /usr/local/bin/nats-server
# Should be: system_u:object_r:bin_t:s0
```

### Slow Consumers

```bash
# Find slow consumers
curl -s http://nats.vm-cluster.svc:8222/connz | jq '.connections[] | select(.pending_bytes > 0)'
```

**Solutions:**
- Increase client buffer sizes
- Implement message batching
- Use queue groups to distribute load
- Enable JetStream for flow control

### Connection Refused

```bash
# Verify service endpoints
oc get endpoints nats -n vm-cluster

# Verify VM is running
oc get vmi nats-0 -n vm-cluster

# Test from within cluster
oc run test --rm -it --restart=Never --image=busybox -- nc -zv nats.vm-cluster.svc 4222
```

## Comparison: Core NATS vs JetStream

| Feature | Core NATS (current) | JetStream |
|---------|---------------------|-----------|
| Message persistence | No | Yes |
| Replay messages | No | Yes |
| Acknowledgments | No | Yes |
| Flow control | Limited | Yes |
| Key-Value store | No | Yes |
| Object store | No | Yes |
| Complexity | Simple | More complex |
| Resource usage | Low | Higher |

**When to enable JetStream:**
- Need message durability
- Implementing event sourcing
- Need exactly-once delivery
- Building distributed state

## See Also

- [README.md](README.md) - Deployment quick start
- [ARCHITECTURE.md](ARCHITECTURE.md) - Network and storage architecture
- [MONGODB.md](MONGODB.md) - MongoDB cluster documentation
- [NATS Documentation](https://docs.nats.io/)
- [NATS Monitoring](https://docs.nats.io/running-a-nats-service/nats_admin/monitoring)

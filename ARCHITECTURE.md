# Architecture Deep Dive

Technical documentation covering networking, storage, and cloud-init implementation details for the multi-VM deployment.

## Network Architecture

```mermaid
flowchart TB
    subgraph external["External Access"]
        client["Client Applications"]
    end
    
    subgraph ocp["OpenShift Cluster"]
        subgraph services["Kubernetes Services (ClusterIP)"]
            mongo_svc["mongodb:27017"]
            nats_svc["nats:4222,8222"]
        end
        
        subgraph primary["Primary Network (Pod Network)"]
            direction LR
            note1["DHCP via OVN-K<br/>Masquerade NAT<br/>Service routing"]
        end
        
        subgraph vms["Virtual Machines"]
            pvm["primary-vm<br/>enp1s0: DHCP<br/>enp2s0: .100.1"]
            m0["mongodb-0<br/>enp1s0: DHCP<br/>enp2s0: .100.10"]
            m1["mongodb-1<br/>enp1s0: DHCP<br/>enp2s0: .100.11"]
            m2["mongodb-2<br/>enp1s0: DHCP<br/>enp2s0: .100.12"]
            n0["nats-0<br/>enp1s0: DHCP<br/>enp2s0: .100.20"]
            n1["nats-1<br/>enp1s0: DHCP<br/>enp2s0: .100.21"]
            n2["nats-2<br/>enp1s0: DHCP<br/>enp2s0: .100.22"]
        end
        
        subgraph secondary["Secondary Network (Layer 2 Overlay)"]
            direction LR
            note2["192.168.100.0/24<br/>Static IPs via cloud-init<br/>No IPAM"]
        end
    end
    
    client --> services
    services --> primary
    primary --> vms
    vms --> secondary
```

## Dual-Network Design

### Why Two Networks?

| Traffic Type | Network | Rationale |
|-------------|---------|-----------|
| Client access | Primary | Uses Kubernetes Services, load balancing, DNS |
| MongoDB replication | Secondary | Dedicated bandwidth, predictable IPs for replica set config |
| NATS clustering | Secondary | Cluster routing on known IPs, isolated from client traffic |
| SSH management | Both | Primary for external access, secondary for inter-VM access |

### Primary Network (Pod Network)

The default KubeVirt network using masquerade mode:

```yaml
interfaces:
  - name: default
    masquerade: {}
networks:
  - name: default
    pod: {}
```

**Characteristics:**
- DHCP-assigned IP from pod CIDR
- NAT for outbound traffic
- Accessible via Kubernetes Services
- Interface name in guest: `enp1s0`

### Secondary Network (OVN Layer 2)

A Multus-attached network using OVN-Kubernetes layer2 topology:

```yaml
interfaces:
  - name: secondary
    bridge: {}
networks:
  - name: secondary
    multus:
      networkName: secondary-l2
```

**Characteristics:**
- Static IPs configured via cloud-init
- Direct L2 connectivity between VMs
- No NAT, no routing through host
- Interface name in guest: `enp2s0`

## NetworkAttachmentDefinition

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: secondary-l2
  namespace: ${NAMESPACE}
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "secondary-l2",
      "type": "ovn-k8s-cni-overlay",
      "topology": "layer2",
      "netAttachDefName": "${NAMESPACE}/secondary-l2"
    }
```

### Critical: No `subnets` Field

The `subnets` field enables OVN IPAM, which assigns IPs dynamically:

```json
// DON'T DO THIS if you want static IPs
{
  "subnets": "192.168.100.0/24"  // Enables IPAM, ignores cloud-init
}
```

When `subnets` is specified:
- OVN assigns IPs from the range automatically
- cloud-init static IP configuration is ignored
- VMs get unpredictable IPs, breaking cluster configs

**Solution:** Omit `subnets` entirely. Let cloud-init configure static IPs.

### Layer 2 Topology

```mermaid
flowchart LR
    subgraph node1["Worker Node 1"]
        vm1["mongodb-0<br/>.100.10"]
        vm2["nats-0<br/>.100.20"]
    end
    
    subgraph node2["Worker Node 2"]
        vm3["mongodb-1<br/>.100.11"]
        vm4["nats-1<br/>.100.21"]
    end
    
    subgraph ovn["OVN Layer 2 Overlay"]
        switch["Logical Switch<br/>192.168.100.0/24"]
    end
    
    vm1 --- switch
    vm2 --- switch
    vm3 --- switch
    vm4 --- switch
```

**Benefits of layer2 topology:**
- Works on any infrastructure (AWS, bare metal, etc.)
- No VLAN configuration required
- L2 adjacency across nodes via Geneve tunneling
- Broadcast/multicast support for cluster discovery

## Storage Architecture

### Boot Disks (DataVolume)

```mermaid
flowchart LR
    ds["DataSource<br/>(fedora)"] -->|clone| dv["DataVolume<br/>(mongodb-0-rootdisk)"]
    dv -->|creates| pvc["PVC<br/>(30Gi)"]
    pvc -->|mounts| vm["VM<br/>(mongodb-0)"]
```

Each VM uses a `dataVolumeTemplates` to clone from a pre-cached DataSource:

```yaml
spec:
  dataVolumeTemplates:
    - metadata:
        name: mongodb-0-rootdisk
      spec:
        sourceRef:
          kind: DataSource
          name: fedora
          namespace: openshift-virtualization-os-images
        storage:
          resources:
            requests:
              storage: 30Gi
```

**Clone process:**
1. CDI creates a clone PVC
2. Source image is copied (smart clone if supported)
3. VM starts when clone completes
4. ~5-8 minutes for 7 VMs in parallel

### Data Disks (MongoDB)

Separate PVCs for MongoDB data persistence:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-0-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 50Gi
  storageClassName: gp3-csi
```

**Mount in VM:**
```yaml
volumes:
  - name: datadisk
    persistentVolumeClaim:
      claimName: mongodb-0-data
```

**Guest configuration via cloud-init:**
```bash
# Format if new, mount, add to fstab
mkfs.xfs /dev/vdb
mount /dev/vdb /var/lib/mongo
echo '/dev/vdb /var/lib/mongo xfs defaults 0 0' >> /etc/fstab
```

## Cloud-Init Configuration

### Recommended: Inline Configuration

For KubeVirt VMs, use inline `networkData` and `userData` in the `cloudInitNoCloud` volume:

```yaml
volumes:
  - name: cloudinitdisk
    cloudInitNoCloud:
      networkData: |
        version: 2
        ethernets:
          enp2s0:
            addresses:
              - 192.168.100.10/24
      userData: |
        #cloud-config
        hostname: mongodb-0
        user: fedora
        ...
```

### Known Limitations with Secret References

KubeVirt supports referencing secrets for cloud-init data, but there are important limitations:

| Method | Status | Notes |
|--------|--------|-------|
| `secretRef` (single secret for both) | Limited | Only mounts `userdata` key, ignores `networkdata` |
| `userDataSecretRef` + inline `networkData` | Broken | `userDataSecretRef` gets stripped from VM spec |
| Inline `userData` + `networkDataSecretRef` | Untested | May have similar issues |
| Fully inline | Works | Recommended approach |

**Recommendation:** Use fully inline cloud-init configuration. Despite the larger manifest size, it's the most reliable approach and avoids subtle issues with secret mounting.

### Network Configuration (networkData)

```yaml
cloudInitNoCloud:
  networkData: |
    version: 2
    ethernets:
      enp2s0:
        addresses:
          - 192.168.100.10/24
```

**Critical: Interface Naming**

| Expectation | Reality |
|-------------|---------|
| `eth0`, `eth1` | `enp1s0`, `enp2s0` |

Fedora (and most modern Linux) uses predictable interface names:
- `enp1s0` = First PCI ethernet (primary network)
- `enp2s0` = Second PCI ethernet (secondary network)

Using `eth1` in networkData will silently fail to configure the interface.

### User Configuration (userData)

```yaml
userData: |
  #cloud-config
  hostname: mongodb-0
  user: fedora
  password: changeme
  chpasswd:
    expire: false
  ssh_pwauth: true
  ssh_authorized_keys:
    - ssh-rsa AAAA...
  packages:
    - vim
    - mongodb-org
  write_files:
    - path: /etc/mongod.conf
      content: |
        ...
  runcmd:
    - systemctl start mongod
```

## SELinux Considerations

### Downloaded Binary Issue

When cloud-init downloads and installs a binary:

```yaml
runcmd:
  - curl -L https://...nats-server.tar.gz -o /tmp/nats.tar.gz
  - tar -xzf /tmp/nats.tar.gz -C /tmp
  - mv /tmp/nats-server-*/nats-server /usr/local/bin/
```

The binary gets SELinux context `cloud_init_tmp_t`, which cannot be executed by systemd.

**Symptom:**
```
systemctl status nats
Active: activating (auto-restart) (Result: exit-code)
Process: ExecStart=/usr/local/bin/nats-server (code=exited, status=203/EXEC)
```

**Solution:**
```yaml
runcmd:
  - mv /tmp/nats-server-*/nats-server /usr/local/bin/
  - chmod +x /usr/local/bin/nats-server
  - restorecon -v /usr/local/bin/nats-server  # Fix SELinux context
  - systemctl start nats
```

### Verification

```bash
# Before restorecon
ls -Z /usr/local/bin/nats-server
# system_u:object_r:cloud_init_tmp_t:s0 (WRONG)

# After restorecon
ls -Z /usr/local/bin/nats-server
# system_u:object_r:bin_t:s0 (CORRECT)
```

## Service Configuration

### MongoDB Replica Set

```mermaid
flowchart LR
    subgraph rs["Replica Set rs0"]
        p["mongodb-0<br/>PRIMARY<br/>192.168.100.10"]
        s1["mongodb-1<br/>SECONDARY<br/>192.168.100.11"]
        s2["mongodb-2<br/>SECONDARY<br/>192.168.100.12"]
    end
    
    p -->|oplog| s1
    p -->|oplog| s2
    s1 -.->|heartbeat| p
    s2 -.->|heartbeat| p
    s1 -.->|heartbeat| s2
```

**Configuration (`/etc/mongod.conf`):**
```yaml
net:
  port: 27017
  bindIp: 0.0.0.0  # Listen on all interfaces
replication:
  replSetName: rs0
```

**Initialization:**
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

All replication traffic uses the secondary network IPs.

### NATS Cluster

```mermaid
flowchart LR
    subgraph cluster["NATS Cluster: nats-cluster"]
        n0["nats-0<br/>192.168.100.20"]
        n1["nats-1<br/>192.168.100.21"]
        n2["nats-2<br/>192.168.100.22"]
    end
    
    n0 <-->|"routes<br/>:6222"| n1
    n1 <-->|"routes<br/>:6222"| n2
    n0 <-->|"routes<br/>:6222"| n2
    
    client["Clients<br/>:4222"] --> n0
    client --> n1
    client --> n2
```

**Configuration (`/etc/nats/nats.conf`):**
```
server_name: nats-0
port: 4222          # Client connections (all interfaces)
http_port: 8222     # Monitoring (all interfaces)

cluster {
  name: nats-cluster
  listen: 192.168.100.20:6222  # Cluster ONLY on secondary
  
  routes: [
    nats-route://192.168.100.20:6222
    nats-route://192.168.100.21:6222
    nats-route://192.168.100.22:6222
  ]
}
```

**Key point:** `listen: 192.168.100.X:6222` binds cluster port exclusively to secondary network interface, guaranteeing cluster traffic uses the dedicated network.

## Kubernetes Services

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongodb
spec:
  selector:
    app: mongodb
  ports:
    - port: 27017
      targetPort: 27017
  type: ClusterIP
```

Services target VMs via pod labels. KubeVirt's virt-launcher pods inherit labels from the VM template:

```yaml
template:
  metadata:
    labels:
      app: mongodb  # Service selector matches this
```

## Verification Procedures

### VM and Network Verification

```bash
# 1. Verify all VMs are running
oc get vm -n vm-cluster
# Expected: All 7 VMs show STATUS=Running, READY=True

# 2. Verify secondary network IPs are assigned correctly
oc get vmi -n vm-cluster -o jsonpath='{range .items[*]}{.metadata.name}{": "}{.status.interfaces[1].ipAddress}{"\n"}{end}'
# Expected:
# mongodb-0: 192.168.100.10
# mongodb-1: 192.168.100.11
# mongodb-2: 192.168.100.12
# nats-0: 192.168.100.20
# nats-1: 192.168.100.21
# nats-2: 192.168.100.22
# primary-vm: 192.168.100.1

# 3. Verify services have endpoints
oc get endpoints mongodb nats -n vm-cluster
# Expected: Both services show IP addresses (not <none>)
```

### Service Connectivity Tests

```bash
# Test MongoDB service (from any namespace)
oc run test-mongo -n vm-cluster --rm -i --restart=Never --image=busybox -- \
  nc -zv mongodb.vm-cluster.svc 27017
# Expected: "mongodb.vm-cluster.svc (172.30.x.x:27017) open"

# Test NATS client port
oc run test-nats -n vm-cluster --rm -i --restart=Never --image=busybox -- \
  nc -zv nats.vm-cluster.svc 4222
# Expected: "nats.vm-cluster.svc (172.30.x.x:4222) open"

# Test NATS monitoring endpoint
oc run test-nats-mon -n vm-cluster --rm -i --restart=Never --image=curlimages/curl -- \
  -s http://nats.vm-cluster.svc:8222/varz
# Expected: JSON response with server info
```

### NATS Cluster Verification

```bash
# Check cluster routes via monitoring API
oc run nats-routes -n vm-cluster --rm -i --restart=Never --image=curlimages/curl -- \
  -s http://nats.vm-cluster.svc:8222/routez

# Expected output includes:
# - "num_routes": 8 (or similar, indicating full mesh)
# - Routes to 192.168.100.20, .21, .22 on port 6222
# - "remote_name" shows nats-0, nats-1, nats-2
```

### MongoDB Replica Set Verification

```bash
# Check replica set status (requires mongosh)
MONGO_IP=$(oc get vmi mongodb-0 -n vm-cluster -o jsonpath='{.status.interfaces[0].ipAddress}')
oc run mongo-check -n vm-cluster --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y mongodb-mongosh -q 2>/dev/null
    mongosh --host ${MONGO_IP} --quiet --eval 'rs.status().members.forEach(m => print(m.name + \": \" + m.stateStr))'"

# Expected output:
# 192.168.100.10:27017: PRIMARY
# 192.168.100.11:27017: SECONDARY
# 192.168.100.12:27017: SECONDARY
```

### Secondary Network Connectivity Test

```bash
# From primary-vm, test L2 connectivity to all other VMs
PRIMARY_IP=$(oc get vmi primary-vm -n vm-cluster -o jsonpath='{.status.interfaces[0].ipAddress}')
oc run ping-test -n vm-cluster --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y openssh-clients sshpass -q 2>/dev/null
    sshpass -p changeme ssh -o StrictHostKeyChecking=no fedora@${PRIMARY_IP} '
      for ip in 192.168.100.{10,11,12,20,21,22}; do
        ping -c 1 -W 1 \$ip >/dev/null 2>&1 && echo \"\$ip: reachable\" || echo \"\$ip: unreachable\"
      done'"

# Expected: All IPs show "reachable"
```

## Troubleshooting Reference

### Common Issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| Secondary IP not assigned | Wrong interface name in networkData | Change `eth1` to `enp2s0` |
| Secondary IP from wrong range | NAD has `subnets` field | Remove `subnets` from NAD |
| NATS won't start (203/EXEC) | SELinux blocking | `restorecon -v /usr/local/bin/nats-server` |
| MongoDB can't form replica set | VMs can't reach each other | Check secondary network connectivity |
| Service has no endpoints | Labels don't match selector | Verify VM template labels |

### Diagnostic Commands

```bash
# Check VM interfaces
oc get vmi ${VM} -o jsonpath='{.status.interfaces}' | jq .

# Check DataVolume progress
oc get dv -n ${NAMESPACE}

# Check cloud-init logs (from inside VM)
cat /var/log/cloud-init-output.log

# Check SELinux denials
ausearch -m avc -ts recent

# Test L2 connectivity
# (from primary-vm)
ping 192.168.100.10
nc -zv 192.168.100.10 27017
```

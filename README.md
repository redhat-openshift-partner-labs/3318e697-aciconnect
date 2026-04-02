# OpenShift Virtualization Multi-VM Deployment

Deploy a 7-VM cluster on OpenShift Virtualization with dual-network architecture: primary network for client access, secondary network for internal cluster communication (MongoDB replication, NATS clustering).

## Quick Start

### Using Kustomize (Recommended)

```bash
# 1. Create namespace manually (kept separate so it's not deleted with kustomize delete)
oc apply -f 00-namespace.yaml

# 2. Customize the overlay for your environment
#    Edit files in overlays/example/patches/:
#    - network-namespace.yaml  : Change namespace in netAttachDefName
#    - storage-class.yaml      : Change storageClassName (e.g., gp3-csi, managed-premium)
#    - datasource.yaml         : Change DataSource name if not using 'fedora'
#    - credentials-*.yaml      : Change password and ssh_authorized_keys

# 3. Update namespace in overlay if different from vm-cluster
#    Edit overlays/example/kustomization.yaml: namespace: your-namespace

# 4. Deploy with Kustomize
oc apply -k overlays/example

# 5. Wait for VMs to be ready (~5-8 minutes for DataVolume cloning)
oc wait vm --all -n vm-cluster --for=condition=Ready --timeout=10m

# 6. Initialize MongoDB replica set (after all VMs are running)
MONGO0_IP=$(oc get vmi mongodb-0 -n vm-cluster -o jsonpath='{.status.interfaces[0].ipAddress}')
oc run mongo-init -n vm-cluster --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y openssh-clients sshpass -q 2>/dev/null
    sshpass -p changeme ssh -o StrictHostKeyChecking=no fedora@${MONGO0_IP} \
      'mongosh --eval \"rs.initiate({_id: \\\"rs0\\\", members: [
        {_id: 0, host: \\\"192.168.100.10:27017\\\"},
        {_id: 1, host: \\\"192.168.100.11:27017\\\"},
        {_id: 2, host: \\\"192.168.100.12:27017\\\"}]})\"'"
```

### Direct Apply (Without Kustomize)

```bash
# Deploy base manifests directly (uses default values)
oc apply -f 00-namespace.yaml
oc apply -f base/
```

## Prerequisites

| Component | Requirement |
|-----------|-------------|
| OpenShift | 4.14+ with OpenShift Virtualization |
| CNI | OVN-Kubernetes (required for layer2 topology) |
| Storage | StorageClass with dynamic provisioning (e.g., `gp3-csi`) |
| Boot Images | Fedora DataSource in `openshift-virtualization-os-images` namespace |

Verify prerequisites:
```bash
# Check OVN-Kubernetes
oc get network.operator.openshift.io cluster -o jsonpath='{.spec.defaultNetwork.type}'
# Expected: OVNKubernetes

# Check Fedora DataSource
oc get datasource fedora -n openshift-virtualization-os-images
```

## VM Inventory

| VM | Secondary IP | Purpose | Services |
|----|--------------|---------|----------|
| primary-vm | 192.168.100.1 | Validation / Jump host | SSH |
| mongodb-0 | 192.168.100.10 | MongoDB primary | 27017 |
| mongodb-1 | 192.168.100.11 | MongoDB secondary | 27017 |
| mongodb-2 | 192.168.100.12 | MongoDB secondary | 27017 |
| nats-0 | 192.168.100.20 | NATS cluster node | 4222, 6222, 8222 |
| nats-1 | 192.168.100.21 | NATS cluster node | 4222, 6222, 8222 |
| nats-2 | 192.168.100.22 | NATS cluster node | 4222, 6222, 8222 |

## Accessing VMs

### Via Web UI (Routes)

```bash
# Deploy web UIs (optional - requires MongoDB replica set to be initialized first)
oc apply -f 50-gui.yaml

# Get route URLs
oc get routes -n ${NAMESPACE}
```

| Route | Description |
|-------|-------------|
| `mongo-express` | MongoDB admin UI - browse databases, collections, documents |
| `nats-monitor` | NATS JSON monitoring - append `/varz`, `/routez`, `/connz` to URL |

Routes use TLS edge termination (HTTPS only). Example URLs:
- `https://mongo-express-vm-cluster.apps.<cluster-domain>`
- `https://nats-monitor-vm-cluster.apps.<cluster-domain>/routez`

> **Note:** mongo-express connects via Kubernetes Service (primary network) with `directConnection=true` because regular pods cannot reach the secondary network (192.168.100.x). The replica set must be initialized before mongo-express will work.

### Via Primary Network (Services)

```bash
# MongoDB - from any pod in cluster
mongosh mongodb.${NAMESPACE}.svc:27017

# NATS - from any pod in cluster  
nats pub -s nats://${NAMESPACE}.svc:4222 test "hello"
```

### Via SSH (Jump Host)

```bash
# Get primary-vm pod IP
PRIMARY_IP=$(oc get vmi primary-vm -n ${NAMESPACE} -o jsonpath='{.status.interfaces[0].ipAddress}')

# SSH to primary-vm, then reach other VMs via secondary network
oc run ssh-jump --rm -it --restart=Never --image=registry.access.redhat.com/ubi9/ubi -n ${NAMESPACE} -- \
  bash -c "yum install -y openssh-clients sshpass -q; sshpass -p changeme ssh -o StrictHostKeyChecking=no fedora@${PRIMARY_IP}"

# From primary-vm, access other VMs on secondary network
ssh fedora@192.168.100.10  # mongodb-0
ssh fedora@192.168.100.20  # nats-0
```

### Via virtctl

```bash
# Direct console access
virtctl console vmi/mongodb-0 -n ${NAMESPACE}

# SSH via virtctl (requires SSH key)
virtctl ssh fedora@vmi/mongodb-0 -n ${NAMESPACE}
```

## Verification

### 1. Check All VMs Running

```bash
# Quick status check
oc get vm -n ${NAMESPACE}
```

Expected output:
```
NAME         AGE   STATUS    READY
mongodb-0    10m   Running   True
mongodb-1    10m   Running   True
mongodb-2    10m   Running   True
nats-0       10m   Running   True
nats-1       10m   Running   True
nats-2       10m   Running   True
primary-vm   10m   Running   True
```

### 2. Verify Secondary Network IPs

```bash
# Check all VMs have correct secondary IPs
oc get vmi -n ${NAMESPACE} -o jsonpath='{range .items[*]}{.metadata.name}{": primary="}{.status.interfaces[0].ipAddress}{", secondary="}{.status.interfaces[1].ipAddress}{"\n"}{end}'
```

Expected output:
```
mongodb-0: primary=10.128.x.x, secondary=192.168.100.10
mongodb-1: primary=10.128.x.x, secondary=192.168.100.11
mongodb-2: primary=10.128.x.x, secondary=192.168.100.12
nats-0: primary=10.128.x.x, secondary=192.168.100.20
nats-1: primary=10.128.x.x, secondary=192.168.100.21
nats-2: primary=10.128.x.x, secondary=192.168.100.22
primary-vm: primary=10.128.x.x, secondary=192.168.100.1
```

### 3. Test Service Connectivity

```bash
# Test MongoDB service (port 27017)
oc run test-mongo -n ${NAMESPACE} --rm -i --restart=Never --image=busybox -- \
  nc -zv mongodb.${NAMESPACE}.svc 27017

# Test NATS client port (4222)
oc run test-nats -n ${NAMESPACE} --rm -i --restart=Never --image=busybox -- \
  nc -zv nats.${NAMESPACE}.svc 4222

# Test NATS monitoring port (8222)
oc run test-nats-mon -n ${NAMESPACE} --rm -i --restart=Never --image=busybox -- \
  nc -zv nats.${NAMESPACE}.svc 8222
```

Expected: All connections should show "open"

### 4. Verify NATS Cluster Formation

```bash
# Check NATS cluster routes via monitoring API
oc run nats-check -n ${NAMESPACE} --rm -i --restart=Never --image=curlimages/curl -- \
  -s http://nats.${NAMESPACE}.svc:8222/routez | head -30
```

Expected output shows routes to other NATS nodes:
```json
{
  "server_name": "nats-0",
  "num_routes": 8,
  "routes": [
    {
      "remote_name": "nats-1",
      "ip": "192.168.100.21",
      "port": 6222
    },
    ...
  ]
}
```

### 5. Verify MongoDB Replica Set

```bash
# Initialize replica set (first time only)
MONGO0_IP=$(oc get vmi mongodb-0 -n ${NAMESPACE} -o jsonpath='{.status.interfaces[0].ipAddress}')
oc run mongo-init -n ${NAMESPACE} --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y mongodb-mongosh -q 2>/dev/null
    mongosh --host ${MONGO0_IP} --eval 'rs.initiate({
      _id: \"rs0\",
      members: [
        {_id: 0, host: \"192.168.100.10:27017\"},
        {_id: 1, host: \"192.168.100.11:27017\"},
        {_id: 2, host: \"192.168.100.12:27017\"}
      ]
    })'"

# Check replica set status (after initialization)
oc run mongo-status -n ${NAMESPACE} --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y mongodb-mongosh -q 2>/dev/null
    mongosh --host ${MONGO0_IP} --eval 'rs.status().members.map(m => ({name: m.name, state: m.stateStr}))'"
```

Expected output after initialization:
```
[
  { name: '192.168.100.10:27017', state: 'PRIMARY' },
  { name: '192.168.100.11:27017', state: 'SECONDARY' },
  { name: '192.168.100.12:27017', state: 'SECONDARY' }
]
```

**Alternative: Using virtctl**

If you have `virtctl` installed, you can SSH directly to the VM:

```bash
# SSH to mongodb-0 and initialize replica set
virtctl ssh fedora@mongodb-0 -n ${NAMESPACE}

# Once connected, run:
mongosh --eval 'rs.initiate({
  _id: "rs0",
  members: [
    {_id: 0, host: "192.168.100.10:27017"},
    {_id: 1, host: "192.168.100.11:27017"},
    {_id: 2, host: "192.168.100.12:27017"}
  ]
})'
```

**Find the Primary Node**

The primary is elected dynamically and may not always be `mongodb-0`. To identify the current primary:

```bash
# Via virtctl (from any MongoDB VM)
virtctl ssh fedora@mongodb-0 -n ${NAMESPACE} -c "mongosh --quiet --eval 'rs.isMaster().primary'"

# Via oc run (no virtctl required)
MONGO0_IP=$(oc get vmi mongodb-0 -n ${NAMESPACE} -o jsonpath='{.status.interfaces[0].ipAddress}')
oc run mongo-primary -n ${NAMESPACE} --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y mongodb-mongosh -q 2>/dev/null
    mongosh --host ${MONGO0_IP} --quiet --eval 'rs.isMaster().primary'"

# Show all members with their roles
virtctl ssh fedora@mongodb-0 -n ${NAMESPACE} -c "mongosh --quiet --eval 'rs.status().members.forEach(m => print(m.name + \" : \" + m.stateStr))'"
```

### 6. Test Inter-VM Connectivity (Optional)

```bash
# SSH to primary-vm and test secondary network connectivity
PRIMARY_IP=$(oc get vmi primary-vm -n ${NAMESPACE} -o jsonpath='{.status.interfaces[0].ipAddress}')
oc run ssh-test -n ${NAMESPACE} --rm -it --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- bash -c "
    dnf install -y openssh-clients sshpass -q 2>/dev/null
    sshpass -p changeme ssh -o StrictHostKeyChecking=no fedora@${PRIMARY_IP} '
      echo \"Testing connectivity from primary-vm...\"
      for ip in 192.168.100.10 192.168.100.11 192.168.100.12 192.168.100.20 192.168.100.21 192.168.100.22; do
        nc -zv \$ip 22 2>&1 | grep -q open && echo \"\$ip: OK\" || echo \"\$ip: FAIL\"
      done
    '"
```

Expected: All IPs should show "OK"

## Customization

### Create a New Overlay

```bash
# Copy the example overlay
cp -r overlays/example overlays/my-cluster

# Edit the overlay
cd overlays/my-cluster

# 1. Change namespace in kustomization.yaml
sed -i 's/namespace: vm-cluster/namespace: my-namespace/g' kustomization.yaml

# 2. Update network-namespace.yaml with your namespace
sed -i 's/vm-cluster/my-namespace/g' patches/network-namespace.yaml

# 3. Update storage class if needed
sed -i 's/gp3-csi/your-storage-class/g' patches/storage-class.yaml

# 4. Update credentials in patches/credentials-*.yaml
#    - Change 'password: changeme' to your password
#    - Replace ssh_authorized_keys with your public key
```

### Quick Credential Update with sed

```bash
# Update password across all credential patches
NEW_PASSWORD="your-secure-password"
sed -i "s/password: changeme/password: ${NEW_PASSWORD}/g" overlays/example/patches/credentials-*.yaml

# Update SSH key across all credential patches  
NEW_SSH_KEY="ssh-rsa AAAA... your-key"
# (SSH key replacement is complex due to length - edit files directly)
```

## Cleanup

```bash
# Delete resources deployed with Kustomize (namespace preserved)
oc delete -k overlays/example

# Delete namespace manually when ready
oc delete -f 00-namespace.yaml
```

## Troubleshooting

### VMs Stuck in Provisioning

Check DataVolume status:
```bash
oc get dv -n ${NAMESPACE}
```

If stuck at "CloneInProgress", verify the source DataSource exists:
```bash
oc get datasource fedora -n openshift-virtualization-os-images
```

### Secondary Network Has No IP

Verify cloud-init networkData uses correct interface name (`enp2s0`, not `eth1`):
```bash
oc get vmi mongodb-0 -n ${NAMESPACE} -o jsonpath='{.status.interfaces}' | jq .
```

### NATS Service Failing to Start

SELinux may be blocking execution. SSH into the VM and fix:
```bash
sudo restorecon -v /usr/local/bin/nats-server
sudo systemctl restart nats
```

### MongoDB Replica Set Won't Initialize

Verify VMs can reach each other on secondary network:
```bash
# From mongodb-0
nc -zv 192.168.100.11 27017
nc -zv 192.168.100.12 27017
```

## Files

```
milestone2/
├── 00-namespace.yaml           # Namespace (applied separately)
├── base/                       # Base manifests
│   ├── kustomization.yaml
│   ├── 01-network.yaml         # NetworkAttachmentDefinition
│   ├── 02-storage.yaml         # MongoDB PVCs
│   ├── 10-primary-vm.yaml      # Jump host VM
│   ├── 20-mongodb-*.yaml       # MongoDB VMs (3)
│   ├── 30-nats-*.yaml          # NATS VMs (3)
│   ├── 40-services.yaml        # Kubernetes Services
│   └── 50-gui.yaml             # Web UIs (Routes)
├── overlays/
│   └── example/                # Example overlay - copy and customize
│       ├── kustomization.yaml
│       └── patches/
│           ├── network-namespace.yaml    # NAD namespace reference
│           ├── storage-class.yaml        # Storage class override
│           ├── datasource.yaml           # Boot disk DataSource
│           ├── credentials-primary-vm.yaml
│           ├── credentials-mongodb.yaml
│           └── credentials-nats.yaml
├── README.md
├── ARCHITECTURE.md
└── PLAN.md
```

### Customizable Values

| Value | Patch File | Description |
|-------|------------|-------------|
| Namespace | `kustomization.yaml` | Target namespace for all resources |
| netAttachDefName | `network-namespace.yaml` | Must match namespace in NAD config |
| StorageClass | `storage-class.yaml` | Storage class for MongoDB PVCs |
| DataSource | `datasource.yaml` | Boot disk source image |
| SSH Key | `credentials-*.yaml` | SSH public key for VM access |
| Password | `credentials-*.yaml` | VM user password |

## FAQ

### Connecting to MongoDB and NATS

**Q: How do I connect to MongoDB from a regular pod/Deployment?**

Use the Kubernetes Service with `directConnection=true`:
```
mongodb://mongodb.vm-cluster.svc:27017/?directConnection=true
```

This works for most applications (CRUD, web APIs, batch jobs). See [MONGODB.md](MONGODB.md#do-you-need-replica-set-awareness) to determine if your app needs full replica set awareness.

---

**Q: How do I connect to NATS from a regular pod/Deployment?**

Use the Kubernetes Service:
```
nats://nats.vm-cluster.svc:4222
```

NATS works seamlessly via the service. Unlike MongoDB, NATS clients don't need to know about cluster topology—message routing is handled internally. See [NATS.md](NATS.md#pattern-1-kubernetes-service-recommended-for-pods).

---

**Q: Why does my MongoDB driver complain about unreachable hosts?**

The replica set advertises secondary network IPs (192.168.100.x) that pods can't reach.

**First, ask:** Do you actually need replica set awareness? Most apps don't. See [MONGODB.md](MONGODB.md#do-you-need-replica-set-awareness).

**If you don't need it (most cases):**
```
mongodb://mongodb.vm-cluster.svc:27017/?directConnection=true
```

**If you need Change Streams, transactions, or read preferences:**
1. Run your app as a VM on the secondary network, or
2. Use a Multus-attached pod

See [MONGODB.md#connection-patterns](MONGODB.md#connection-patterns) for details.

---

**Q: Can I use MongoDB Change Streams from a pod?**

Not via the Kubernetes Service. Change Streams require replica set awareness.

**Do you actually need Change Streams?** They're for real-time data sync, event-driven architectures, and cache invalidation. Most CRUD apps don't need them.

**If you do need them:**
1. Run your application as a VM on the secondary network, or
2. Use a Multus-attached pod

See [MONGODB.md](MONGODB.md#do-you-need-replica-set-awareness) for the full decision guide.

---

**Q: Do I need to access NATS cluster port (6222)?**

No. Port 6222 is for internal cluster routing between NATS nodes. Clients only use port 4222. The cluster port is intentionally bound to the secondary network and not exposed via the Kubernetes Service.

---

### Application Architecture

**Q: Should my application be a VM or a pod?**

**Choose Pod (most cases):**
- Standard CRUD operations with MongoDB
- Pub/sub messaging with NATS
- Stateless or uses external persistence
- Cloud-native, containerized application

**Choose VM when:**
- Need MongoDB Change Streams, transactions, or read preferences
- Need to participate in NATS cluster (adding nodes)
- Running legacy software that can't be containerized
- Need persistent local state with specific disk requirements

**Bottom line:** Start with a pod. Only move to VM if you hit a specific limitation.

---

**Q: How do I add my application VM to the secondary network?**

Add the same network configuration as the MongoDB/NATS VMs:
```yaml
spec:
  template:
    spec:
      networks:
        - name: default
          pod: {}
        - name: secondary
          multus:
            networkName: secondary-l2
      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}
            - name: secondary
              bridge: {}
      volumes:
        - name: cloudinitdisk
          cloudInitNoCloud:
            networkData: |
              version: 2
              ethernets:
                enp2s0:
                  addresses:
                    - 192.168.100.50/24   # Choose unused IP
```

---

**Q: Can a pod attach to the secondary network?**

Yes, using Multus network annotation:
```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: vm-cluster/secondary-l2
```

The pod will have an additional interface (`net1`) on the secondary network.

---

### Operations

**Q: How do I initialize the MongoDB replica set?**

See [Verification step 5](#5-verify-mongodb-replica-set) or [MONGODB.md#initialize-replica-set](MONGODB.md#initialize-replica-set).

---

**Q: How do I check if NATS cluster is healthy?**

```bash
curl -s https://nats-monitor-vm-cluster.apps.<domain>/routez | jq '.num_routes'
```

Should return `2` (each node connects to 2 others in full mesh).

---

**Q: How do I add more MongoDB/NATS nodes?**

See operational procedures in:
- [MONGODB.md#add-a-new-member](MONGODB.md#add-a-new-member)
- [NATS.md#add-a-new-node](NATS.md#add-a-new-node)

---

**Q: Is there authentication enabled?**

No. Both MongoDB and NATS are deployed without authentication by default. See:
- [MONGODB.md#4-no-authentication-by-default](MONGODB.md#4-no-authentication-by-default)
- [NATS.md#6-no-authentication-by-default](NATS.md#6-no-authentication-by-default)

---

**Q: Is data persisted?**

| Service | Persistence |
|---------|-------------|
| MongoDB | Yes - 50Gi PVC per node at `/var/lib/mongo` |
| NATS | No - Core NATS without JetStream (messages not persisted) |

To enable NATS persistence, configure JetStream. See [NATS.md#1-no-persistence-by-default](NATS.md#1-no-persistence-by-default).

---

For more detailed information, see:
- [MONGODB.md](MONGODB.md) - MongoDB architecture, caveats, operations
- [NATS.md](NATS.md) - NATS architecture, caveats, operations

## See Also

- [MONGODB.md](MONGODB.md) - MongoDB replica set documentation
- [NATS.md](NATS.md) - NATS cluster documentation
- [KUSTOMIZE.md](KUSTOMIZE.md) - Detailed guide for customizing deployments with Kustomize
- [ARCHITECTURE.md](ARCHITECTURE.md) - Technical details on networking, storage, and cloud-init
- [PLAN.md](PLAN.md) - Original design document with diagrams

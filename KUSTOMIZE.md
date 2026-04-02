# Kustomize Guide

This document explains how to use Kustomize to deploy and customize the VM cluster for different environments.

## Overview

The manifests are organized using Kustomize's base/overlay pattern:

```
milestone2/
├── 00-namespace.yaml           # Applied separately (not managed by Kustomize)
├── base/                       # Base manifests with default values
│   ├── kustomization.yaml
│   └── *.yaml
└── overlays/
    └── example/                # Example overlay - copy for your environment
        ├── kustomization.yaml
        └── patches/
```

**Why this structure?**
- **Base** contains the full deployment with sensible defaults
- **Overlays** customize the base for specific clusters/environments
- **Namespace is separate** so it's not deleted when you run `oc delete -k`

## Quick Start

```bash
# 1. Create namespace (only once, managed separately)
oc apply -f 00-namespace.yaml

# 2. Copy example overlay for your environment
cp -r overlays/example overlays/my-cluster

# 3. Edit patches in overlays/my-cluster/patches/
#    (see "Patch Files" section below)

# 4. Deploy
oc apply -k overlays/my-cluster

# 5. Delete (namespace preserved)
oc delete -k overlays/my-cluster
```

## Patch Files Reference

### network-namespace.yaml

Updates the `netAttachDefName` in the NetworkAttachmentDefinition config.

**When to change:** When using a namespace other than `vm-cluster`

```yaml
spec:
  config: |
    {
      ...
      "netAttachDefName": "YOUR-NAMESPACE/secondary-l2"  # Change this
    }
```

**Why it's needed:** The NAD config contains a JSON string with the namespace embedded. Kustomize's namespace transformer doesn't modify strings inside JSON, so this must be patched explicitly.

---

### storage-class.yaml

Sets the StorageClass for MongoDB data PVCs.

**When to change:** When deploying to a cluster with a different storage provider

| Cloud/Platform | Common StorageClass |
|---------------|---------------------|
| AWS | `gp3-csi`, `gp2-csi` |
| Azure | `managed-premium`, `managed-standard` |
| GCP | `standard`, `premium-rwo` |
| vSphere | `thin`, `thick` |
| Local/Bare Metal | `local-storage`, `nfs-client` |

```yaml
spec:
  storageClassName: your-storage-class  # Change for each PVC
```

---

### datasource.yaml

Specifies the DataSource for VM boot disks.

**When to change:** When using a different OS image or the DataSource has a different name

```yaml
spec:
  dataVolumeTemplates:
    - spec:
        sourceRef:
          kind: DataSource
          name: fedora                              # Change image name
          namespace: openshift-virtualization-os-images  # Usually unchanged
```

**Find available DataSources:**
```bash
oc get datasource -n openshift-virtualization-os-images
```

---

### credentials-*.yaml

Contains the full `cloudInitNoCloud` configuration for each VM group. Used to customize:
- `password` - VM user password
- `ssh_authorized_keys` - SSH public keys for access

**Files:**
- `credentials-primary-vm.yaml` - Jump host VM
- `credentials-mongodb.yaml` - All 3 MongoDB VMs
- `credentials-nats.yaml` - All 3 NATS VMs

**What to change:**
```yaml
userData: |
  #cloud-config
  ...
  password: your-secure-password      # Change this
  ...
  ssh_authorized_keys:
    - ssh-rsa AAAA... your-key        # Change this
```

**Why full cloudInitNoCloud?** The SSH key and password are embedded in a multi-line YAML string (`userData`). Kustomize cannot patch inside strings, so we replace the entire `cloudInitNoCloud` section.

## Creating a New Overlay

### Step 1: Copy the Example

```bash
cp -r overlays/example overlays/production
cd overlays/production
```

### Step 2: Update Namespace

Edit `kustomization.yaml`:
```yaml
namespace: production-vms  # Your namespace
```

Edit `patches/network-namespace.yaml`:
```yaml
"netAttachDefName": "production-vms/secondary-l2"
```

### Step 3: Update Storage Class

Edit `patches/storage-class.yaml` - change `storageClassName` for all 3 PVCs.

### Step 4: Update DataSource (if needed)

Edit `patches/datasource.yaml` - change the DataSource `name` for all 7 VMs.

### Step 5: Update Credentials

Edit all `patches/credentials-*.yaml` files:
1. Change `password: changeme` to your password
2. Replace the SSH public key

**Tip:** Use sed for password:
```bash
sed -i 's/password: changeme/password: MySecurePass123/g' patches/credentials-*.yaml
```

### Step 6: Validate

```bash
# Preview what will be created
oc kustomize .

# Check for errors
oc apply -k . --dry-run=client
```

## Common Scenarios

### Scenario: Different Namespace per Environment

```
overlays/
├── dev/
│   └── kustomization.yaml      # namespace: dev-vms
├── staging/
│   └── kustomization.yaml      # namespace: staging-vms
└── production/
    └── kustomization.yaml      # namespace: prod-vms
```

### Scenario: Skip Credentials Patches (Use Base Defaults)

Edit `kustomization.yaml` and remove/comment the credentials patches:
```yaml
patches:
  - path: patches/network-namespace.yaml
  - path: patches/storage-class.yaml
  - path: patches/datasource.yaml
  # - path: patches/credentials-primary-vm.yaml   # Commented out
  # - path: patches/credentials-mongodb.yaml
  # - path: patches/credentials-nats.yaml
```

### Scenario: Add Additional Resources

Add new resources to your overlay:
```yaml
resources:
  - ../../base
  - my-additional-service.yaml    # Added resource
```

### Scenario: Change VM Resources (CPU/Memory)

Create a new patch file `patches/vm-resources.yaml`:
```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: mongodb-0
spec:
  template:
    spec:
      domain:
        cpu:
          cores: 4
        memory:
          guest: 8Gi
        resources:
          requests:
            memory: 8Gi
```

Add to `kustomization.yaml`:
```yaml
patches:
  - path: patches/vm-resources.yaml
```

## Troubleshooting

### Error: "namespace not found"

The namespace must exist before applying Kustomize resources:
```bash
oc apply -f 00-namespace.yaml
oc apply -k overlays/example
```

### Error: "no matches for kind VirtualMachine"

OpenShift Virtualization is not installed or CRDs are missing:
```bash
oc get crd virtualmachines.kubevirt.io
```

### Patch Not Applying

Verify the patch targets the correct resource:
- `metadata.name` must match exactly
- `apiVersion` and `kind` must match

Preview the merged output:
```bash
oc kustomize overlays/example | grep -A 20 "name: mongodb-0"
```

### netAttachDefName Mismatch

If VMs can't attach to the secondary network, verify the NAD config namespace matches:
```bash
oc get net-attach-def -n your-namespace -o yaml | grep netAttachDefName
```

## Reference

### Base Resources

| File | Resources |
|------|-----------|
| `01-network.yaml` | NetworkAttachmentDefinition |
| `02-storage.yaml` | 3 PersistentVolumeClaims |
| `10-primary-vm.yaml` | 1 VirtualMachine |
| `20-22-mongodb-*.yaml` | 3 VirtualMachines |
| `30-32-nats-*.yaml` | 3 VirtualMachines |
| `40-services.yaml` | 5 Services |
| `50-gui.yaml` | 1 Deployment, 1 Service, 2 Routes |

### Kustomize Commands

```bash
# Preview rendered manifests
oc kustomize overlays/example

# Apply with dry-run
oc apply -k overlays/example --dry-run=client

# Apply
oc apply -k overlays/example

# Delete
oc delete -k overlays/example

# Diff against cluster
oc diff -k overlays/example
```

## See Also

- [README.md](README.md) - Deployment quick start and verification
- [ARCHITECTURE.md](ARCHITECTURE.md) - Technical deep-dive on networking and cloud-init
- [Kustomize Documentation](https://kubectl.docs.kubernetes.io/references/kustomize/)

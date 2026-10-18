# Architecture

```mermaid
flowchart LR
  SRC["Sources: vSphere, ESXi (ssh), Azure, local VMDK/VHD(X)/OVA/OVF/raw"] --> P
  subgraph P["h2kvm"]
    A["pick up"] --> B["inspect / flatten"] --> C["offline repair"] --> D["qemu-img convert + check"]
  end
  C <--> GK["GuestKit (run_migrate_repair)"]
  D --> K["Kairon via Veyron API (--deploy-kairon)"]
  D --> L["libvirt host (--emit-domain-xml)"]
  D -.-> LEG["legacy: KubeVirt, OpenStack"]
```

Based on `docs/how-it-works.md`. Nothing is powered on until the disk is fixed.

## Pipeline

1. Pick up: extract OVA/VHD or download, discover disk files.
2. Inspect and flatten (`--flatten` merges a snapshot chain).
3. Repair offline through GuestKit; then h2kvm injectors (cloud-init, first-boot, network, user, service, hostname).
4. `qemu-img convert` to qcow2, then `qemu-img check`.
5. Deploy to one target, or keep the file.

## Code layout (top-level packages in `h2kvm/`)

`cli`, `config`, `converters`, `core` (includes `guestkit_client.py`), `fixers`, `libvirt` (domain emitter, firmware, manager), `orchestration` (modes, manifest, vSphere/Azure exporters), `pipeline` (LUKS/TPM encrypt flow), `luks`, `providers`, `platforms`, `runtime`, `infrastructure`, `vmspawn`, `systemd`, `quality`, `ai`.

## Manifest pipeline

`load_manifest -> inspect -> fix (boot disk) -> convert (all disks) -> validate`, plus an optional `libvirt_integration` stage that defines the domain and can import disks into pools, and pre/post hook points. It writes `report.json`.

## GuestKit boundary

Since 1.1.0 the in-tree VMCraft engine is gone; disk I/O, inspection and repair delegate to GuestKit through `h2kvm/core/guestkit_client.py` (`doctor`, `boot_inspect`, `migrate_plan`, `migrate_repair`, `convert_disk`).

## Other components in the repo

A Go Kubernetes operator (`operator/`), Helm charts (`helm/`), the h2kweb dashboard, and a worker protocol. Not described further here; see `docs/`.

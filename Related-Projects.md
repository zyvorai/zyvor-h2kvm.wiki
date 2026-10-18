# Related Projects

How h2kvm fits in the Zyvor family:

```mermaid
flowchart LR
  CH["Chimera (simulator)"] --> TR
  NX["Nutanix / vSphere"] --> TR["Transiva (exports, dashboard)"]
  TR --> H["h2kvm (fix / convert)"]
  H --> GK["guestkit (inspection engine)"]
  H --> T["libvirt / KubeVirt"]
```

- [Chimera](https://github.com/zyvorai/chimera): simulator used to stand in for source platforms.
- [Transiva](https://github.com/zyvorai/zyvor-transiva): pulls exports from Nutanix and vSphere and provides the dashboard. h2kvm's own docs say Nutanix AHV is not handled in this repo: Transiva does the pickup and the exported file is fed to `h2kvmctl --cmd local`.
- [h2kvm](https://github.com/zyvorai/h2kvm): this repo; fixes and converts disks.
- [guestkit](https://github.com/zyvorai/guestkit): the offline inspection and repair engine h2kvm calls (`run_migrate_repair`).
- libvirt / KubeVirt: where the converted VM is defined (`--emit-domain-xml`, `--deploy-k8s`).
- [Kryton](https://github.com/zyvorai/zyvor-kryton) and [Machina](https://github.com/zyvorai/zyvor-machina): machines/platform side. h2kvm's docs describe Machina as the private cloud managing libvirt hosts after h2kvm defines the VM; h2kvm has no API link to it.
- [Zorvia](https://github.com/zyvorai/zyvor-zorvia) and [Kairon](https://github.com/zyvorai/zyvor-kairon): Kubernetes side. h2kvm's `--deploy-kairon` calls the Veyron API to create a Kairon `Machine`; Zorvia is described in h2kvm docs as operating KubeVirt VMs (legacy target), with no API link from h2kvm.

Not verified: the exact repo roles of Kryton, and the repo URLs (the family layout is taken from the task brief; h2kvm's own docs use slightly different repo names such as `zyvorai/kairon`). Veyron and Zeus OS also appear in h2kvm docs but are not covered here.

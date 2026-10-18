# h2kvm

h2kvm is a Python toolkit that takes a VM disk from another hypervisor (vSphere, ESXi, Azure, or a VMDK/VHD(X)/OVA/OVF/raw file you already have), repairs the guest **offline** so it boots on KVM, converts it to qcow2, and optionally lands it on a target (Kairon via Veyron, a libvirt host, or legacy KubeVirt/OpenStack). Offline inspect and repair are done by [GuestKit](https://github.com/zyvorai/guestkit).

Latest version: **v1.8.1** (`pyproject.toml`, git tag `v1.8.1`). Source: https://github.com/zyvorai/h2kvm

## Who it is for

Operators moving VMs off another hypervisor onto KVM who want boot, driver and network problems fixed before first power-on rather than after cutover.

## Quickstart

```bash
git clone https://github.com/zyvorai/h2kvm.git && cd h2kvm
pip install -e ".[full]"          # needs Linux with qemu-img, qemu-nbd, losetup
sudo h2kvmctl --cmd local --vmdk ubuntu.vmdk --to-output ubuntu.qcow2 --backend guestkit
qemu-img check ubuntu.qcow2       # h2kvm also checks the result itself
```

For a declarative run, see `--manifest` in [[Usage]].

## Pages

- [[Install]]
- [[Usage]]
- [[Configuration]]
- [[Architecture]]
- [[Releases]]
- [[Troubleshooting]]
- [[Contributing]]
- [[Related-Projects]]

## About this wiki

Written from the contents of `origin/main` (v1.8.1). Nothing here was executed or tested against real hypervisors; commands are taken from the repo's README and docs. Where the repo's own docs disagree with each other, the page says so. Licence: Zyvor Production License v1.0 (free for evaluation, development and labs; production use needs a paid licence, per the README).

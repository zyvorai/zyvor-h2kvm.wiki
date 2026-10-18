# Usage

There are **no subcommands**. The mode is picked with `--cmd` (or `cmd:` in a YAML file passed with `--config`). All examples are from the README and `docs/`; run `h2kvmctl --help` for the authoritative flag list.

## Local disk to qcow2

```bash
h2kvmctl --cmd local --vmdk ubuntu.vmdk --to-output ubuntu.qcow2 --backend guestkit
```

`--backend` accepts `guestkit` (default), `guestfs`, `auto`.

## vSphere to Kairon

```bash
h2kvmctl --cmd vsphere --vcenter vc.example.com --vc-user admin \
  --vc-password-env VC_PASSWORD --vs-vm web-prod-01 \
  --output-dir ./out --to-output web-prod-01.qcow2 --flatten \
  --deploy-kairon --kairon-veyron-url https://veyron.example:30151 \
  --kairon-namespace vms \
  --kairon-serve 0.0.0.0:8099 --kairon-advertise-url http://10.0.0.5:8099
```

## Other pickup modes (per docs/how-it-works.md)

| Source | Invocation |
|---|---|
| vSphere datastore download | `--cmd vsphere --vs-download-only` |
| ESXi over SSH | `--cmd fetch-and-fix --host ... --remote ...` |
| Azure | `--cmd azure --azure-resource-group ...` |
| Other files | `--cmd local` with `--vmdk`, `--ova`, `--ovf`, `--vhd`, `--raw`, `--ami` |
| Folder watcher | `--cmd daemon` |

## Deploy targets (one per run)

- `--deploy-kairon` (Veyron API; see `docs/deployment/kairon-deployment.md`)
- `--emit-domain-xml`, with `--virsh-define` to run `virsh define` on the local host
- Legacy: `--deploy-k8s` (KubeVirt), `--deploy-openstack`

## Manifest mode

```bash
h2kvmctl --manifest migration.json
```

A manifest declares source, output and pipeline stages (`inspect`, `fix`, `convert`, `validate`, each with `enabled`), plus optional `configuration` and `options`. h2kvm writes `report.json` with per-stage results and artifact paths. An optional libvirt integration stage defines a domain; in manifest mode the domain XML is emitted for you (v1.8.0) and gets a unique name if one with the same VM name exists (v1.8.1). Full schema: `docs/reference/manifest-workflow.md` and `config/manifest.json` in the repo. Note that doc shows the command as `h2kvm --manifest`; the installed script in `pyproject.toml` is `h2kvmctl`.

## Offline fixes that run

Per the repo: fstab, bootloader, initramfs and hypervisor-aware changes via GuestKit `run_migrate_repair`; then h2kvm injects cloud-init, first-boot, network, user, service and hostname config. Since v1.6.0 the network fixer writes a DHCP-on-ethernet fallback (netplan or systemd-networkd) when a guest has no network configuration.

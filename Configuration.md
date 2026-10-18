# Configuration

h2kvmctl takes flags or a YAML file (`--config FILE`, keys mirror the flags, `cmd:` selects the mode). Examples in the repo: `config/batch.yaml`, `config/daemon.yaml`, `config/manifest.json`. `--dump-config` and `--dump-args` exist for inspecting what was parsed.

## Environment variables seen in the code

| Variable | Where it appears |
|---|---|
| `H2KVM_USE_SUDO` | `=1` runs privileged steps via sudo (docs/guides/troubleshooting.md) |
| `VEYRON_API_KEY` | Veyron key for `--deploy-kairon` (alternative to `--kairon-api-key`) |
| `H2KVM_DEBUG`, `H2KVM_VERBOSE`, `H2KVM_WORKERS` | referenced in `h2kvm/` |
| `H2KVM_GUESTFS_BACKEND` | referenced in `h2kvm/` |
| `H2KVM_LUKS_KEYFILE`, `H2KVM_LUKS_PASSPHRASE`, `H2KVM_TPM_HANDLE`, `H2KVM_VAULT_ADDR`, `H2KVM_VAULT_PATH`, `H2KVM_VAULT_TOKEN` | LUKS / TPM / Vault tooling |
| `H2KVM_API_TOKEN`, `H2KVM_KUBECTL_CP_TIMEOUT`, `H2KVM_CONTAINER_DISK_MAX_BYTES`, `H2KVM_SSH_HOST` | referenced in `h2kvm/` |

We only confirmed these names by grep; semantics beyond what is in the table were not verified. Secrets can be passed by env var name with flags such as `--vc-password-env` and `--govc-password-env`.

## Flag groups (names only)

`--cmd`, `--config`, `--manifest`, `--backend`, `--output-dir`, `--to-output`, `--out-format`, `--flatten`, `--resize`, `--compress`, `--dry-run`, `--report`, `--json`, `--log-file`, `--log-format`; `--vcenter`/`--vc-*`/`--vs-*`/`--govc-*`/`--ovftool-*` (vSphere); `--azure-*`; `--kairon-*`; `--k8s-*`; `--openstack-*`; `--libvirt-*`, `--emit-domain-xml`, `--virsh-define`; `--win-*`, `--virtio-*` (Windows); `--luks-*`. Meaning and defaults: `h2kvmctl --help`.

## Behaviour note from the CHANGELOG (1.4.0)

Offline repair ignores `--fstab-mode`, `--no-grub` and `--regen-initramfs` because GuestKit decides those changes; the run logs a warning. `--cmd live-fix` still honors `--no-grub` and `--regen-initramfs`.

## Manifest `fix` options (docs/reference/manifest-workflow.md)

`backup`, `print_fstab`, `update_grub`, `regen_initramfs`, `fstab_mode` (`stabilize-all`, `bypath-only`, `noop`), `remove_vmware_tools`. Convert: `compress`, `compress_level`. Validate: `check_image_integrity`.

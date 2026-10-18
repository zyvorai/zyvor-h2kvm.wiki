# Install

## Requirements (from the repo docs)

- Python 3.10 or newer (`requires-python = ">=3.10"`).
- Linux host with `qemu-img`, `qemu-nbd` and `losetup`. Repair and NBD mounts often need root, or `H2KVM_USE_SUDO=1`.
- GuestKit (`hypersdk-guestkit>=1.2.0` in `pyproject.toml`) for offline repair.

## From source

```bash
git clone https://github.com/zyvorai/h2kvm.git
cd h2kvm
pip install -e ".[full]"
```

## Extras defined in pyproject.toml

`guestkit`, `kubernetes` (for `--deploy-k8s`), `vsphere`, `azure`, `encryption` (LUKS/TPM), `full` (everything above plus OpenStack, web/API and metrics libraries), `dev`, `test`.

Console scripts installed: `h2kvmctl`, `h2kvm-luks`, `h2kvm-encrypt`.

## From PyPI

`docs/install-and-quick-start.md` shows `pip install "h2kvm[guestkit]==1.4.0"`. That page still pins 1.4.0, so it is stale relative to v1.8.1. We could not verify which versions are on PyPI; check the index before pinning.

## Other surfaces

The repo also contains a Dockerfile, Helm charts (`helm/h2kvm-operator`, `helm/h2kvm-worker`), a Kubernetes operator (`operator/`, Go) and a web dashboard (`h2kweb`). See the README and `docs/deployment/` for those; they are not covered here.

## Shell completion

Optional; scripts are in `completions/` (bash, zsh, fish).

# Releases

Latest: **v1.8.1** (2026-10-17). Tags present: v1.4.0 through v1.8.1.

Caveat: `CHANGELOG.md` on main only covers up to 1.4.0 plus an Unreleased entry. The notes below for 1.5.0 onward come from git commit subjects, not a changelog.

| Version | Date | Highlights |
|---|---|---|
| 1.8.1 | 2026-10-17 | Manifest mode: a second migration of the same VM gets a new libvirt domain name instead of overwriting the first |
| 1.8.0 | 2026-10-17 | Manifest mode emits a libvirt domain for the `libvirt_integration` stage, reports boot mode, and detects an EFI System Partition to choose UEFI |
| 1.7.2 | 2026-10-17 | Fix: `InfrastructureError` messages were dropped in libvirt code; typed domain emitter literals |
| 1.7.x | 2026-10-17 | Large mypy/pylint cleanup, CI gating on ruff format, mypy and pylint; website pages |
| 1.6.0 | 2026-10-17 | Network fixer installs a DHCP fallback (netplan or systemd-networkd) for guests with no network config, e.g. cloud images |
| 1.5.0 | 2026-10-07 | `--deploy-kairon` lands converted disks on Kairon as a `Machine` via Veyron's `POST /api/v1/imports` |
| 1.4.0 | 2026-09-19 | Fixes to web console YAML keys, `--vs-export`, `--backend guestfs`, `--resize`; license changed to Zyvor Production License v1.0 |

Full detail for <=1.4.0: `CHANGELOG.md`. Releases: https://github.com/zyvorai/h2kvm/releases

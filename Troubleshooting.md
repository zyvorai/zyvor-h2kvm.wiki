# Troubleshooting

Only issues documented in the repo (`docs/guides/troubleshooting.md`, `docs/troubleshooting/NBD_IO_ERRORS.md`, `docs/reference/failure-modes.md`, CHANGELOG). Not reproduced here.

## Permission denied on NBD or loop devices

Disk images are attached via NBD or loop devices. Run as root, or set `H2KVM_USE_SUDO=1`. Make sure the output directory is readable by QEMU.

## libvirt domain defined but will not start (permission denied on the qcow2)

Output file owner must match the libvirt QEMU user: `libvirt-qemu:kvm` on Debian/Ubuntu, `qemu:qemu` on RHEL-family (per the repo's table). `chown` the qcow2 before `virsh start`.

## `qemu-img` not found / `/dev/kvm` permission denied

Install qemu tools (`qemu-img` on RHEL/Fedora, `qemu-utils` on Debian/Ubuntu). For `/dev/kvm`, add the user to the `kvm` and `libvirt` groups and log in again.

## NBD I/O errors, "Too many open files"

Symptoms: `Error fsyncing/closing /dev/nbd0: Input/output error`, `Failed to add inotify watch for /run/udev: Too many open files`. The repo's guide names causes: cleanup order, thin-provisioned ESX VMDKs, orphaned NBD devices, low inotify/fd limits. Fixes are in `docs/troubleshooting/NBD_IO_ERRORS.md`.

## VM boots once, fails after reboot

Per `failure-modes.md`, the cause is an `/etc/fstab` using `/dev/sd*` or by-path names. fstab stabilization to UUIDs addresses it (manifest `fstab_mode: stabilize-all`).

## Guest comes up with no network

Since v1.6.0 a DHCP fallback is written when the guest has no network config at all. If the guest has config, it is not replaced.

## Misleading errors fixed in 1.4.0

`--backend guestfs` used to say "install GuestKit"; `h2kvmctl local ...` is not valid, use `--cmd local`.

For Windows, see `docs/guides/troubleshooting-windows-virtio.md` and `docs/guides/windows-troubleshooting-runbook.md`.

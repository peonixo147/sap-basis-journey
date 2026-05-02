# 00 — Lab Infrastructure Setup

## Objective

Build a local SAP-ready Linux lab from scratch on a Windows host.

## Stack

- **Hypervisor**: Oracle VirtualBox 7.x
- **Guest OS**: SUSE Linux Enterprise Server for SAP Applications 16
  - *Why SLES for SAP and not vanilla SLES?* It ships with `sapconf`, `saptune`, the HA Extension, and Page Cache Limit — the production-standard combo for SAP workloads.
- **Network**: NAT with port forwarding for SSH access from host

## High-Level Steps

### 1. Windows host preparation
- Disabled `Hyper-V`, `VirtualMachinePlatform`, and `HypervisorPlatform` Windows features
  - Reason: VirtualBox runs in degraded mode when Microsoft hypervisor stack is enabled
- Confirmed CPU virtualization is enabled in BIOS

### 2. VirtualBox install
- Standard install
- Custom default VM folder for clean storage layout

### 3. SLES 16 for SAP installation
- ISO downloaded from `suse.com` (free trial)
- VM resources tuned for future SAP workloads (RAM, CPU, disk)
- EFI boot mode and Nested Virtualization enabled
- Strong passwords enforced for both first user and root
- Root and user accounts kept strictly separated

### 4. SSH access from host
- `sshd` enabled and running
- `firewalld` configured to allow SSH service
- VirtualBox port forwarding rule created (host port → guest port 22)
- SSH connectivity validated end-to-end

### 5. Snapshot baseline
- Initial snapshot taken after clean install
- Provides a fast rollback point for all future destructive lab work

### 6. GitHub repository
- Public repo initialized
- SSH key authentication configured (ed25519)

## Lessons Learned

1. **Hyper-V conflict is silent** — VirtualBox doesn't refuse to run, it just becomes painfully slow. Always check the three Windows features before troubleshooting performance issues.

2. **"Connection refused" methodology** — Layered diagnosis is the right reflex:
   - Layer 1: Network path (port forwarding rule applied?)
   - Layer 2: Service status (`systemctl status sshd`)
   - Layer 3: Firewall rules (`firewall-cmd --list-services`)
   - In my case: rule was created but not saved.

3. **Password input on Linux is invisible by design** — No asterisks, no characters. Type blindly. This trips up nearly every Linux beginner.

4. **Production servers are headless** — Real SAP servers have no GUI. CLI is the standard, not a limitation. Embracing this early is critical.

5. **SSH keys > passwords for daily workflow** — One-time setup with `ed25519` keys, then friction-free pushes for the entire learning journey.

## Next Step

→ Project 01: The Paranoid SysAdmin
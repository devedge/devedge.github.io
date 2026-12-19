+++
title = "Current Activity — devedge"
description = "Current Activity"
template = "prose.html"

[extra]
title = "Current Activity"
subtitle = "Last Update: 2026-12-19"
+++

At any one point in time, I have dozens of active projects. This is an effort to categorize and organize them by status.

### Active

- Test binding rootless Podman containers to DMZ VLAN

### Planned

- Deploy modded Terraria server (tModLoader, Catalyst Mod) in rootless Podman Quadlets
- Image headers for posts in Serene theme

### Hold

- Deploy Killing Floor 1 server in rootless Podman Quadlets
- Post: Usable tmux shortcuts by hijacking terminal keycodes _(completed, writeup TODO)_
- Post: Igloo - Nord Starship prompt _(completed, writeup TODO)_
- Configure IPv6 DHCPv6-PD addresses across all VLANs
    - UniFi is broken and currently can't assign them for multiple VLANs
    - Attempting to use the API to PUT the correct configuration does not work

### Completed

- Upgrade servers to Fedora 45 to pull in Podman 6+ with its `pasta` network stack
    - This should allow for source IP preservation behind NAT in a rootless context
    - Prerequisite for game servers
- Homebridge deployment in rootless Podman Quadlet
- IPv6 ULA deployment in UniFi
- VLAN-tagged networks & firewall segmentation in UniFi

---

### Deep Freeze

- Post: SSH FDE unlocking using dracut-sshd _(completed, writeup TODO)_
- Post: TimeMachine backups to ZFS on Fedora _(completed, writeup TODO)_
- Post: systemd: Requires vs. Wants vs. Before/After
- Post: SELinux with MLS enforcement
    - Possible significant effort required
- Stand up a Talos Linux Kubernetes deployment
- Deploying draw.io on Kubernetes
    - Kubernetes required
- Multi-server overlay network using OVN and OvS
    - Overkill for Kubernetes, but could still be fun
- Self-Signed CA Chain using a templated OpenSSL config

### Abandoned

- Rancher/Kubernetes on Flatcar Container Linux & Flatcar setup + management on libvirt/KVM/QEMU
    - Talos Linux is superior
- systemd unit file hardening with node_exporter
    - Will investigate rootless Podman deployment instead

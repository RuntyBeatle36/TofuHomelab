# TofuHomelab 🏠

A home lab environment built to develop hands-on skills in system administration, networking, Active Directory, and security monitoring using a Wazuh SIEM stack.

## Overview

This lab simulates a small network environment with a Windows domain, firewall, and a full Wazuh SIEM deployment. All virtual machines run on VirtualBox hosted on a CachyOS machine, stored on a dedicated 2TB external SSD.

## Lab Goals

- Gain hands-on experience with Active Directory and Windows Server administration
- Deploy and configure a SIEM (Wazuh) to monitor endpoint activity
- Practice network segmentation with a dedicated firewall (OPNsense)
- Simulate real-world IT/security scenarios in a controlled environment

## Host Machine

| Component | Details |
|-----------|---------|
| OS | CachyOS (Arch-based Linux) |
| CPU | AMD Ryzen 7 9800X3D |
| RAM | 32GB DDR5 |
| GPU | NVIDIA RTX 3060 |
| Storage | 2TB Samsung External SSD (`/mnt/homelabssd`) |
| Hypervisor | VirtualBox 7.x (headless via `VBoxManage`) |

## Virtual Machines

| VM | Role | IP Address | OS |
|----|------|------------|----|
| OPNsense | Firewall / Gateway | 192.168.1.1 | OPNsense |
| WinServer2022 | Active Directory Domain Controller | 192.168.1.10 | Windows Server 2022 Standard Evaluation |
| UbuntuServer | Wazuh SIEM (Manager + Indexer + Dashboard) | 192.168.1.30 / 192.168.56.10 | Ubuntu 24.04 LTS |
| Win11Client | Domain-joined workstation | 192.168.1.20 | Windows 11 |

## Network Layout

```
Internet
    │
[OPNsense Firewall] — 192.168.1.1
    │
    ├── WinServer2022  — 192.168.1.10  (AD DC)
    ├── UbuntuServer   — 192.168.1.30  (Wazuh SIEM)
    └── Win11Client    — 192.168.1.20  (Workstation)

UbuntuServer also has a host-only adapter:
    └── 192.168.56.10  (SSH access from host)
```

## Active Directory

- **Domain:** `homelab.local`
- **NetBIOS Name:** `HOMELAB`
- **Domain Mode:** Windows 2016
- **Domain Controller:** WinServer2022

### Domain Users

| Name | Username |
|------|----------|
| Administrator | Administrator |
| Tofu Taylor | TTaylor |

## Wazuh SIEM

- **Version:** 4.7.5
- **Deployment:** All-in-one (Manager + Indexer + Dashboard on UbuntuServer)
- **Dashboard URL:** `https://192.168.56.10`
- **Monitored Agents:**

| ID | Name | IP |
|----|------|----|
| 001 | WinServer2022 | 192.168.1.10 |
| 003 | Win11Client | 192.168.1.20 |

## Repository Structure

```
TofuHomelab/
├── README.md
├── network-diagram.md
├── setup/
│   ├── opnsense.md
│   ├── wazuh.md
│   ├── winserver2022.md
│   └── win11client.md
├── agents/
│   └── agent-enrollment.md
└── assets/
```

## Skills Demonstrated

- VirtualBox VM deployment and headless management via CLI
- OPNsense firewall configuration and network segmentation
- Windows Server 2022 Active Directory setup and user management
- Ubuntu Server administration and LVM disk management
- Wazuh SIEM all-in-one deployment and agent enrollment
- Linux troubleshooting (disk expansion, service management, log analysis)

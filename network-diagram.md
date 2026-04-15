# Network Diagram

## Topology

```
                        ┌─────────────────┐
                        │   Host Machine  │
                        │   CachyOS       │
                        │   192.168.1.68  │
                        └────────┬────────┘
                                 │ VirtualBox
                                 │
                        ┌────────▼────────┐
                        │    OPNsense     │
                        │    Firewall     │
                        │  192.168.1.1   │
                        └────────┬────────┘
                                 │ 192.168.1.0/24 (homelabnet)
              ┌──────────────────┼──────────────────┐
              │                  │                  │
   ┌──────────▼──────┐  ┌───────▼────────┐  ┌─────▼──────────┐
   │  WinServer2022  │  │  UbuntuServer  │  │  Win11Client   │
   │  AD Domain      │  │  Wazuh SIEM    │  │  Workstation   │
   │  Controller     │  │                │  │                │
   │  192.168.1.10   │  │  192.168.1.30  │  │  192.168.1.20  │
   └─────────────────┘  │  192.168.56.10 │  └────────────────┘
                        │  (host-only)   │
                        └────────────────┘
```

## IP Address Table

| Device | Role | IP Address | Notes |
|--------|------|------------|-------|
| Host (CachyOS) | Hypervisor | 192.168.1.68 | Physical machine |
| OPNsense | Firewall / Gateway | 192.168.1.1 | Default gateway for all VMs |
| WinServer2022 | AD Domain Controller | 192.168.1.10 | `homelab.local` domain |
| UbuntuServer | Wazuh SIEM | 192.168.1.30 | Also 192.168.56.10 (host-only SSH) |
| Win11Client | Workstation | 192.168.1.20 | Domain joined |

## Network Segments

| Network | CIDR | Purpose |
|---------|------|---------|
| homelabnet | 192.168.1.0/24 | Main lab network, all VMs |
| host-only | 192.168.56.0/24 | SSH access to UbuntuServer from host |

## Ports Used

| Port | Protocol | Service |
|------|----------|---------|
| 443 | TCP | Wazuh Dashboard (HTTPS) |
| 1514 | TCP | Wazuh agent communication |
| 1515 | TCP | Wazuh agent enrollment |
| 55000 | TCP | Wazuh Manager REST API |
| 9200 | TCP | Wazuh Indexer (OpenSearch) |
| 22 | TCP | SSH to UbuntuServer (host-only) |

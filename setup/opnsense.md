# OPNsense — Firewall / Gateway

## System Info

| Setting | Value |
|---------|-------|
| OS | OPNsense |
| LAN IP | 192.168.1.1 |
| Role | Firewall, DHCP server, default gateway |

## Network Interfaces

| Interface | Role | Address |
|-----------|------|---------|
| LAN | Internal lab network | 192.168.1.1/24 |
| WAN | Uplink to host network | DHCP |

## Starting the VM

```bash
VBoxManage startvm "pfSense" --type headless
```

## Notes

- Acts as the default gateway for all lab VMs
- Provides DNS and DHCP for the 192.168.1.0/24 subnet

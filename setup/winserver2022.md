# WinServer2022 — Active Directory Domain Controller

## System Info

| Setting | Value |
|---------|-------|
| OS | Windows Server 2022 Standard Evaluation |
| IP Address | 192.168.1.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| Role | Active Directory Domain Controller |

## Active Directory Configuration

| Setting | Value |
|---------|-------|
| Domain Name | `homelab.local` |
| NetBIOS Name | `HOMELAB` |
| Domain Mode | Windows2016Domain |
| Forest Mode | Windows2016Forest |

## Domain Users

| Display Name | Username | Notes |
|-------------|----------|-------|
| Administrator | Administrator | Built-in domain admin |
| Tofu Taylor | TTaylor | Standard domain user |

## Starting the VM

```bash
# Headless (normal operation)
VBoxManage startvm "WinServer2022" --type headless

# With GUI (for administration)
VBoxManage startvm "WinServer2022" --type separate
```

## Wazuh Agent

The Wazuh agent is installed and enrolled with the SIEM on UbuntuServer.

- **Agent ID:** 001
- **Manager:** 192.168.1.30
- **Status:** Active

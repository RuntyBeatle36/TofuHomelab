# Win11Client — Domain Workstation

## System Info

| Setting | Value |
|---------|-------|
| OS | Windows 11 |
| IP Address | 192.168.1.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| Domain | homelab.local |
| Role | Domain-joined workstation |

## Domain Configuration

- Joined to `homelab.local` domain
- Primary domain user: `HOMELAB\TTaylor`

## Starting the VM

```bash
# Headless
VBoxManage startvm "Win11Client" --type headless

# With GUI
VBoxManage startvm "Win11Client" --type separate
```

## Wazuh Agent

The Wazuh agent is installed and enrolled with the SIEM on UbuntuServer.

- **Agent ID:** 003
- **Manager:** 192.168.1.30
- **Status:** Active

### Agent Installation

```powershell
# Download MSI
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.5-1.msi -OutFile $env:temp\wazuh-agent.msi

# Install
msiexec.exe /i $env:temp\wazuh-agent.msi WAZUH_MANAGER='192.168.1.30' WAZUH_AGENT_NAME='Win11Client' WAZUH_REGISTRATION_SERVER='192.168.1.30'

# Start service (run as Administrator)
NET START WazuhSvc
```

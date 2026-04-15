# Wazuh Agent Enrollment

Instructions for enrolling Windows agents into the Wazuh SIEM.

## Enrolled Agents

| ID | Name | OS | IP | Status |
|----|------|----|----|--------|
| 001 | WinServer2022 | Windows Server 2022 | 192.168.1.10 | Active |
| 003 | Win11Client | Windows 11 | 192.168.1.20 | Active |

## Enrolling a New Windows Agent

### Step 1 — Register the agent on the manager (UbuntuServer)

```bash
sudo /var/ossec/bin/manage_agents
```

- Press `A` to add agent
- Enter agent name and IP
- Note the assigned agent ID
- Press `Q` to quit

### Step 2 — Install the agent on the Windows machine

Run in PowerShell as Administrator:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.5-1.msi -OutFile $env:temp\wazuh-agent.msi

msiexec.exe /i $env:temp\wazuh-agent.msi WAZUH_MANAGER='192.168.1.30' WAZUH_AGENT_NAME='<AgentName>' WAZUH_REGISTRATION_SERVER='192.168.1.30'
```

### Step 3 — Register the agent key

If the agent name already exists in the manager, auto-registration will fail with a "Duplicate agent name" error. In that case, remove the existing entry first:

```bash
sudo /var/ossec/bin/manage_agents
# Press R, enter agent ID, confirm
```

Then re-register from the Windows machine:

```powershell
NET STOP WazuhSvc
& "C:\Program Files (x86)\ossec-agent\agent-auth.exe" -m 192.168.1.30 -A <AgentName>
NET START WazuhSvc
```

### Step 4 — Verify in dashboard

Navigate to `https://192.168.56.10` → Agents. The agent should appear as Active within 30 seconds.

## Checking Agent Status (Manager)

```bash
sudo /var/ossec/bin/manage_agents -l
sudo /var/ossec/bin/agent_control -i <agent_id>
```

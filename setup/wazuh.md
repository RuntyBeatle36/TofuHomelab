# Wazuh SIEM Setup

Wazuh 4.7.5 deployed as an all-in-one installation on UbuntuServer, providing security monitoring across the lab environment.

## Components

| Component | Description |
|-----------|-------------|
| Wazuh Manager | Core component, receives and analyzes agent data |
| Wazuh Indexer | OpenSearch-based data storage and indexing |
| Wazuh Dashboard | Web UI for alerts, agents, and security modules |
| Filebeat | Ships manager logs to the indexer |

## System Requirements (Minimum for Lab)

- **OS:** Ubuntu 24.04 LTS
- **RAM:** 4GB (2GB minimum but causes heavy swapping)
- **Disk:** 80GB+ recommended (indexer is disk-hungry)

## Installation

### Prerequisites

Ensure UFW allows required ports before installing:

```bash
sudo ufw allow 1514/tcp
sudo ufw allow 1515/tcp
sudo ufw allow 443/tcp
sudo ufw allow 55000/tcp
sudo ufw reload
```

### All-in-One Install

Download and run the official Wazuh install script:

```bash
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash wazuh-install.sh -a -i
```

The `-i` flag bypasses the OS compatibility check (required for Ubuntu 24.04).

At the end of the install, credentials are printed:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<ip>:443
      User: admin
      Password: <generated_password>
```

**Save these credentials immediately.**

### Accessing the Dashboard

```
URL:  https://192.168.56.10
User: admin
```

## Services

| Service | Command |
|---------|---------|
| Start all | `sudo systemctl start wazuh-manager wazuh-indexer wazuh-dashboard` |
| Stop all | `sudo systemctl stop wazuh-manager wazuh-indexer wazuh-dashboard` |
| Check status | `sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard` |

## Notes

- Do **not** install `wazuh-agent` on UbuntuServer — the manager handles local monitoring
- The all-in-one installer sets up `wazuh-wui` API credentials automatically; do not run the passwords tool unless necessary as it can desync credentials
- Wazuh indexer uses significant disk space over time; monitor with `df -h`

## Troubleshooting

### Disk Full

The indexer writes continuously and can fill disk. Expand LVM if needed:

```bash
sudo growpart /dev/sda 3
sudo pvresize /dev/sda3
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv --resizefs
df -h /
```

### Dashboard Not Loading

Check all three services are running. The indexer takes 30-60 seconds to fully initialize after boot — the dashboard will show "not ready yet" until it's up.

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
```

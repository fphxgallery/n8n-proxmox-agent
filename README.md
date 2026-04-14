# n8n Proxmox Agent

An n8n AI chat agent for managing Proxmox VE via natural language. Powered by xAI Grok with full access to the Proxmox REST API.

![n8n](https://img.shields.io/badge/n8n-workflow-orange) ![Proxmox](https://img.shields.io/badge/Proxmox-VE-e57000) ![xAI](https://img.shields.io/badge/xAI-Grok-black)

## What it does

Chat with your Proxmox cluster in plain English:

- `list all VMs on minibeast`
- `show cluster status`
- `start VM 100 on tiny02`
- `snapshot container 205 on elp`
- `what's the CPU usage on node tiny01?`
- `list all LXC containers across the cluster`

## Architecture

```
Chat Trigger
     │
     ▼
  AI Agent (xAI Grok)
     │
     ├── Window Buffer Memory  (20-message context window)
     ├── Proxmox Read tool     (GET requests)
     └── Proxmox Write tool    (POST / PUT / DELETE requests)
```

| Node | Type | Purpose |
|---|---|---|
| Chat Trigger | `chatTrigger` | Receives user messages |
| AI Agent | `agent` v3.1 | Orchestrates LLM + tools |
| xAI Grok | `lmChatXAiGrok` | `grok-4-1-fast-reasoning` model |
| Window Buffer Memory | `memoryBufferWindow` | Rolling 20-message conversation history |
| Proxmox Read | `httpRequestTool` | GET-only tool for reading API data |
| Proxmox Write | `httpRequestTool` | POST/PUT/DELETE tool for mutations |

## API coverage

### Cluster
- Resources, status, tasks

### Nodes
- Status, network, storage, task history

### Virtual Machines (QEMU/KVM)
- List, status, start, stop, shutdown, reboot, suspend
- Config read/update, snapshots, clone, delete

### Containers (LXC)
- List, status, start, stop, shutdown, reboot
- Config read/update, snapshots, delete

### Storage
- List definitions, browse content, usage stats

### Access Control
- Users, groups, roles, ACL entries

### Pools
- List pools and members

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- Proxmox VE 7+ with API access
- xAI API key

### 1. Import the workflow

In n8n: **Workflows → Import from file** → select `ProxmoxChat.json`

### 2. Configure Proxmox host

Replace `YOUR_PROXMOX_HOST` in both the **Proxmox Read** and **Proxmox Write** nodes with your Proxmox IP or hostname.

### 3. Create a Proxmox API token

In Proxmox UI: **Datacenter → Permissions → API Tokens → Add**

Recommended role: `PVEAuditor` for read-only, or `Administrator` for full control.

Token format for the credential:
```
Authorization: PVEAPIToken=USER@REALM!TOKENID=UUID
```

### 4. Add credentials in n8n

- **xAI Grok**: add your xAI API key
- **Proxmox Read** and **Proxmox Write**: create an **HTTP Header Auth** credential with the token above

### 5. Activate and test

Enable the workflow and open the chat interface. Try: `list all nodes`

## Notes

- `allowUnauthorizedCerts` is enabled for self-signed certificates (common on local Proxmox installs) — disable this if your instance has a valid cert
- Destructive operations (stop, delete) prompt for confirmation before executing
- If the agent can't find VMs, check your API token has `VM.Audit` permission on path `/`

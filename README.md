# MYX-Windows-Agent

**Brand:** MYX AI by Midhun Krishnan ("Discover. Detect. Defend.")  
**Agent Version:** `2.4.0-WIN`

Standalone, read-only local security auditing agent for **Microsoft Windows 10** and **Windows 11**.

## Security Guarantees

- **Windows 10 & 11 Only:** Supports Microsoft Windows 10 (20H2 and later) and Windows 11 (21H2, 22H2, 23H2, 24H2 and later) across Home, Pro, Enterprise, and Education editions. Linux and macOS local agents are intentionally excluded.
- **Read-Only Collectors:** Executes only compiled-in read-only collectors (`system_info`, `security_posture`, `network_diag`, `wifi_auditor`).
- **No Remote Shell:** Zero remote shell or arbitrary command execution paths.
- **Privilege Awareness:** Detects Standard User vs. Elevated Administrator context via `ctypes.windll.shell32.IsUserAnAdmin()`.

## Project Structure

- `myx_windows_agent.py` — Main CLI entry point (`enroll`, `audit`)
- `collectors/system_info.py` — Windows system information collector
- `collectors/security_posture.py` — Windows security posture collector
- `collectors/network_diag.py` — Network diagnostics collector
- `collectors/wifi_auditor.py` — Wi-Fi posture auditor
- `agent_config.example.json` — Example agent configuration
- `requirements.txt` — Python dependencies (`psutil`, `httpx`, `pywin32`, `wmi`)
- `README_AGENT.md` — Quick-start agent reference

## Quick Start (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 1. Enroll with a single-use token

```powershell
python myx_windows_agent.py enroll --server http://127.0.0.1:8000 --token MYX-ENR-...
```

### 2. Run a read-only local security audit

```powershell
python myx_windows_agent.py audit
```

## Configuration

Copy `agent_config.example.json` when configuring server connection details (`server_base_url`, `agent_id`, `agent_secret_token`, `hmac_signing_secret`, `heartbeat_interval_seconds`, `verify_tls`).

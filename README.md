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

## CLI commands

Run commands from the repository root. `myx_windows_agent.py`, `requirements.txt`, `agent_config.example.json`, and `collectors/` are all in that root; there is no `windows_agent` subdirectory.

`myx_windows_agent.py` registers two subcommands. With no subcommand it prints argparse help.

### `enroll --server --token`

```powershell
python myx_windows_agent.py enroll --server <server-url> --token <enrollment-token>
```

- `--server` is required. Argparse describes it as the FastAPI server URL.
- `--token` is required. Argparse describes it as a single-use enrollment token (`MYX-ENR-...`).
- The handler prints one line and exits: `[MYX-Windows-Agent] Enrolling host <hostname> with server <server-url>...`. `<hostname>` is `platform.node()`. `<server-url>` is the `--server` argument. The printed line contains those two values.

### `audit`

```powershell
python myx_windows_agent.py audit
```

`audit` takes no flags. It prints `json.dumps(run_local_audit(), indent=2)`.

`run_local_audit()` treats the host as Windows 10 or 11 only when `platform.system()` is `Windows` and either `platform.release()` is `10` or `11`, or `platform.version()` starts with `10.0.`. Otherwise the JSON object is:

- `status`: `UNSUPPORTED_OS`
- `message`: `MYX-Windows-Agent supports Microsoft Windows 10 and Windows 11 exclusively.`
- `detected_os`: `platform.platform()`

On a supported host the JSON object is:

- `agent_version`: `2.4.0-WIN`
- `collected_at`: `datetime.now(timezone.utc).isoformat()`
- `privilege_level`: `ELEVATED_ADMIN` when `ctypes.windll.shell32.IsUserAnAdmin()` returns true, and `STANDARD_USER` when it returns false or raises
- `system_info`: `collect_windows_system_info(elevated)`
- `security_posture`: `collect_windows_security_posture(elevated)`
- `network_diagnostics`: `collect_windows_network_diagnostics(elevated)`
- `wifi_audit`: `collect_windows_wifi_posture()`

The first three collectors receive that elevation flag. The Wi-Fi collector takes no arguments.

## Collector reports

### `system_info` (`collectors/system_info.py`)

`collect_windows_system_info(is_elevated)` returns:

- `hostname`: `platform.node()`
- `version`: `platform.version()`
- `architecture`: `platform.machine()`
- `privilege_level`: `ELEVATED_ADMIN` or `STANDARD_USER`
- `cim_os`: parsed JSON, included only when this command exits 0 and prints stdout:

  `powershell.exe -NoProfile -NonInteractive -Command "Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture | ConvertTo-Json -Compress"`

  The timeout is 8 seconds. Selected CIM properties are `Caption`, `Version`, `BuildNumber`, and `OSArchitecture`.
- `collector_note`: the exception text, included only when that call raises (timeout, JSON decode, or another exception). A non-zero exit or empty stdout omits both `cim_os` and `collector_note`.

### `security_posture` (`collectors/security_posture.py`)

`collect_windows_security_posture(is_elevated)` runs each query as `powershell.exe -NoProfile -NonInteractive -Command` with a 10 second timeout, then parses `ConvertTo-Json -Compress -Depth 3`. A non-zero exit, empty stdout, or exception makes that query `null`.

- `defender_status`: `Get-MpComputerStatus` selected as `AntivirusEnabled`, `RealTimeProtectionEnabled`, `BehaviorMonitorEnabled`, `IoavProtectionEnabled`, `TamperProtectionSource`, `AntivirusSignatureAge`.
- `firewall_profiles`: `Get-NetFirewallProfile` selected as `Name`, `Enabled`, `DefaultInboundAction`, `DefaultOutboundAction`.
- `bitlocker_volumes`:
  - When elevated, `Get-BitLockerVolume` selected as `MountPoint`, `VolumeStatus`, `ProtectionStatus`, `EncryptionMethod`. The collector uses that parsed value when it is truthy. A falsy result (`null`, `[]`, or `{}`) is replaced with `{"status": "Unsupported on Windows Home Edition"}`.
  - When not elevated, the field is `{"status": "REQUIRES_ELEVATION", "message": "Requires Elevated Administrator Privileges to query Get-BitLockerVolume."}`.

### `network_diag` (`collectors/network_diag.py`)

`collect_windows_network_diagnostics(is_elevated)` is the object stored as `network_diagnostics`:

- `privilege_level`: `ELEVATED_ADMIN` or `STANDARD_USER`
- `listening_tcp_sockets`: parsed JSON from

  `powershell.exe -NoProfile -NonInteractive -Command "Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess | ConvertTo-Json -Compress"`

  The timeout is 8 seconds. Selected properties are `LocalAddress`, `LocalPort`, and `OwningProcess`. A non-zero exit, empty stdout, or exception sets this field to `[]`.

### `wifi_auditor` (`collectors/wifi_auditor.py`)

`collect_windows_wifi_posture()` is the object stored as `wifi_audit`. It runs these commands, each with a 6 second timeout:

- `netsh wlan show interfaces`
- `netsh wlan show networks mode=bssid`

When both calls return, the object is:

- `location_permission_required`: true when the combined stdout (`interfaces` stdout, a newline, then BSSID stdout) contains `location` or `permission`, compared in lowercase. Stderr is not part of the check.
- `raw_interfaces_output`: stdout of `netsh wlan show interfaces`
- `raw_bssid_output`: stdout of `netsh wlan show networks mode=bssid`

If either call raises, the object is `{"error": "<exception text>"}`.

## Configuration fields

`agent_config.example.json` defines the fields below. `myx_windows_agent.py` does not read this file. `enroll` takes the server URL and token as flags, and `audit` takes no flags. Example values are omitted here; only the field name and purpose are listed.

- `server_base_url`: base URL of the server associated with the agent.
- `agent_id`: identifier for this agent.
- `agent_secret_token`: agent secret token. The example file stores a placeholder for a value supplied by enrollment exchange.
- `hmac_signing_secret`: HMAC signing secret. The example file stores a placeholder for a value supplied by enrollment exchange. `sign_telemetry_payload(payload_bytes, hmac_secret, timestamp_str)` returns the hex SHA-256 HMAC of the UTF-8 bytes of `{timestamp_str}.` concatenated with `payload_bytes`, using the UTF-8 secret as the key. `enroll` and `audit` do not call this function.
- `heartbeat_interval_seconds`: heartbeat interval in seconds.
- `verify_tls`: boolean TLS verification flag.

## Windows-only markers in `requirements.txt`

`requirements.txt` pins four packages. The Windows-only constraint is the pip environment marker `platform_system == "Windows"`:

- `psutil==6.1.0` — no environment marker
- `httpx==0.28.1` — no environment marker
- `pywin32==308; platform_system == "Windows"` — installed only when `platform_system` is `Windows`
- `wmi==1.5.1; platform_system == "Windows"` — installed only when `platform_system` is `Windows`

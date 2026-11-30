# PORT SCANNER — FEATURES & SPECIFICATIONS

### SILENT SCAN. DEEP INSIGHT.

---

## 1. Project Overview

PORT SCANNER is a Python 3.13-based TCP port scanning application designed for educational cybersecurity and authorized network testing.

The application provides an interactive command-line interface for scanning TCP ports, identifying common services, measuring connection response times, monitoring scan progress, and generating detailed reports.

This document defines the functional requirements and planned capabilities of the application.

**Project Name:** PORT SCANNER  
**Subtitle:** SILENT SCAN. DEEP INSIGHT.  
**Programming Language:** Python 3.13  
**Interface:** Command Line Interface (CLI)  
**Scanning Method:** TCP Connect Scan  
**Project Category:** Cybersecurity / Network Reconnaissance

---

# 2. Core Port Scanning Features

### Feature 01 — IP Address Scanner

**Module:** `network/target_manager.py`

Allows users to specify an IP address as the scanning target.

Capabilities:
- Accept IPv4 addresses.
- Accept IPv6 addresses where supported.
- Validate target addresses.
- Resolve supported hostnames.
- Display the selected target.

### Feature 02 — Localhost Scanner

**Module:** `network/target_manager.py`

Allows users to scan their own computer.

Supported targets:
- `127.0.0.1`
- `localhost`
- `::1`

### Feature 03 — Single Port Scanner

**Module:** `scanner/single_port.py`

Scans one user-specified TCP port.

Capabilities:
- Accept an individual port number.
- Check TCP connection availability.
- Display connection status.
- Measure response time.

### Feature 04 — Port Range Scanner

**Module:** `scanner/range_scanner.py`

Scans a continuous range of TCP ports.

Example:

```text
Start Port: 1
End Port: 1000
```

Capabilities:
- Custom starting port.
- Custom ending port.
- Validate port ranges.
- Prevent invalid port selections.
- Display scan progress.

### Feature 05 — Custom Port Scanner

**Module:** `scanner/custom_scanner.py`

Allows users to specify individual ports.

Example:

```text
22, 80, 443, 3306, 8080
```

Capabilities:
- Accept multiple ports.
- Validate individual entries.
- Remove duplicate ports.
- Sort port numbers.
- Scan selected ports.

### Feature 06 — TCP Connect Scanner

**Module:** `scanner/tcp_scanner.py`

Uses Python's built-in socket library to establish TCP connections with target ports.

Capabilities:
- Create TCP sockets.
- Attempt TCP connections.
- Detect successful connections.
- Detect refused connections.
- Handle connection timeouts.
- Close sockets after each attempt.

### Feature 07 — Open Port Detection

**Module:** `detection/port_status.py`

Identifies ports that successfully accept TCP connections.

Status:

```text
OPEN
```

### Feature 08 — Closed Port Detection

**Module:** `detection/port_status.py`

Identifies ports where the connection attempt is actively refused.

Status:

```text
CLOSED
```

### Feature 09 — Filtered / Unknown Port Detection

**Module:** `detection/port_status.py`

Identifies ports where the scanner cannot determine their state because of connection timeouts or other network conditions.

Possible status:

```text
FILTERED / UNKNOWN
```

A timeout does not necessarily mean a firewall is filtering the port.

### Feature 10 — Port Service Identification

**Module:** `detection/service_detection.py`

Associates common port numbers with conventional service names.

Examples:

| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |
| 8080 | HTTP Alternative |

Service associations are based on conventional port mappings and do not independently verify the running application.

---

# 3. Advanced Scanning Features

### Feature 11 — Multithreading

**Module:** `scanner/multi_thread.py`

Allows multiple TCP connection attempts to run concurrently.

Capabilities:
- Execute multiple scan tasks.
- Reduce sequential scanning overhead.
- Collect results from worker threads.
- Handle worker exceptions.

### Feature 12 — Adjustable Thread Count

**Module:** `config/settings.py`

Allows users to configure the number of concurrent scanning workers.

Example:

```text
Number of Threads: 100
```

The application should enforce a configurable maximum to prevent excessive resource usage.

### Feature 13 — Connection Timeout

**Module:** `scanner/timeout_manager.py`

Controls how long the scanner waits for a TCP connection attempt.

Example:

```text
Timeout: 1.0 seconds
```

Capabilities:
- Custom timeout values.
- Prevent indefinite waiting.
- Handle connection timeouts.
- Apply consistent timeout settings.

### Feature 14 — Scan Speed Control

**Module:** `config/settings.py`

Allows users to select scanning performance profiles.

Planned profiles:

| Profile | Description |
|---|---|
| Slow | Lower concurrency and longer delays |
| Normal | Balanced settings |
| Fast | Higher concurrency within configured limits |

The speed profile must respect timeout and worker limits.

### Feature 15 — Progress Indicator

**Module:** `interface/progress_bar.py`

Displays real-time scanning progress.

Example:

```text
Scanning: ████████████░░░░ 75%
```

Capabilities:
- Display completed tasks.
- Display total tasks.
- Calculate completion percentage.
- Update during scanning.

### Feature 16 — Scan Statistics

**Module:** `scanner/scan_statistics.py`

Collects and calculates scanning statistics.

Statistics include:
- Total ports scanned.
- Open ports.
- Closed ports.
- Filtered or unknown ports.
- Failed attempts.
- Scan duration.
- Average response time.

### Feature 17 — Scan Cancellation

**Module:** `scanner/scan_cancellation.py`

Allows users to stop an active scan.

Capabilities:
- Keyboard interruption handling.
- Stop scheduling new scan tasks.
- Cancel pending tasks where possible.
- Allow active connection attempts to finish or time out.
- Preserve completed results.
- Generate partial scan summaries.

### Feature 18 — Duplicate Port Prevention

**Module:** `scanner/custom_scanner.py`

Prevents repeated scanning of identical ports.

Capabilities:
- Detect duplicates.
- Remove duplicate entries.
- Normalize custom port selections.

### Feature 19 — Input Validation

**Module:** `utils/input_validator.py`

Validates user-provided scanning parameters.

Validation includes:
- IP addresses.
- Hostnames.
- Port numbers.
- Port ranges.
- Thread counts.
- Timeout values.
- Export formats.

Valid TCP port range:

```text
1–65535
```

### Feature 20 — Error Handling

**Module:** `utils/error_handler.py`

Handles unexpected errors and prevents unnecessary application crashes.

Examples:
- Invalid input.
- Connection refused.
- Connection timeout.
- DNS resolution errors.
- Socket errors.
- File permission errors.
- Report generation failures.

---

# 4. Service Detection Features

### Feature 21 — Service Information

**Module:** `detection/service_detection.py`

Displays conventional service information for recognized ports.

Information includes:
- Port number.
- Protocol.
- Common service name.
- Associated service description.

### Feature 22 — Response Time Measurement

**Module:** `detection/response_time.py`

Measures the elapsed time for TCP connection attempts.

Example:

```text
Port 80
Response Time: 4.25 ms
```

Response time measures the connection attempt duration, not necessarily application response latency.

### Feature 23 — Sensitive Service Identification

**Module:** `detection/sensitive_services.py`

Highlights services that may deserve additional security review.

Examples:
- Telnet (23).
- FTP (21).
- Remote Desktop (3389).
- Database services.
- Remote administration services.

A flagged port is not proof of a vulnerability. Findings require additional verification.

---

# 5. Reporting Features

### Feature 24 — Terminal Report

**Module:** `reports/scan_summary.py`

Displays scan results directly in the command line.

### Feature 25 — TXT Export

**Module:** `reports/txt_exporter.py`

Exports scan results into readable text files.

Example:

```text
output/txt/scan_report.txt
```

### Feature 26 — CSV Export

**Module:** `reports/csv_exporter.py`

Exports scan results into CSV format for spreadsheet applications.

Example:

```text
output/csv/scan_report.csv
```

### Feature 27 — JSON Export

**Module:** `reports/json_exporter.py`

Exports structured scan results in JSON format.

Example:

```text
output/json/scan_report.json
```

### Feature 28 — Scan History

**Module:** `reports/history_manager.py`

Maintains a local history of previous scans.

Stored information:
- Scan identifier.
- Target address.
- Scan date and time.
- Port range or selected ports.
- Scan configuration.
- Scan statistics.
- Report locations.

History storage:

```text
data/scan_history.json
```

---

# 6. Command-Line Interface Features

The following interface capabilities support the scanning features.

| Feature | Description |
|---|---|
| ASCII Banner | Display the PORT SCANNER logo |
| Interactive Menu | Provide selectable application options |
| Color-Coded Output | Differentiate statuses visually |
| Progress Bars | Show scanning progress |
| Animations | Display loading and scanning animations |
| Help Menu | Explain commands and options |
| Version Information | Display application version |
| Configuration Menu | Configure scanning preferences |
| Graceful Exit | Safely close the application |

### Example Main Menu

```text
==================================================
                 PORT SCANNER
          SILENT SCAN. DEEP INSIGHT.
==================================================

[1] Scan Localhost
[2] Scan IP Address
[3] Single Port Scan
[4] Port Range Scan
[5] Custom Port Scan
[6] Scan Configuration
[7] View Scan History
[8] Export Scan Reports
[9] Help
[0] Exit

==================================================
Select an option:
```

---

# 7. Report Data Specification

Each scan result should contain structured information.

Example:

```json
{
    "target": "127.0.0.1",
    "port": 80,
    "protocol": "TCP",
    "state": "OPEN",
    "service": "HTTP",
    "response_time_ms": 4.25,
    "timestamp": "2026-11-30T12:00:00"
}
```

A complete scan report should additionally include:

- Scan ID.
- Target.
- Start time.
- End time.
- Scan duration.
- Scan method.
- Number of scanned ports.
- Number of open ports.
- Number of closed ports.
- Number of unknown ports.
- Scan configuration.

---

# 8. Feature Implementation Priorities

Features will be implemented in the following order.

| Phase | Features | Priority |
|---|---|---|
| 1 | Configuration and port database | High |
| 2 | Target validation and authorization | High |
| 3 | TCP connection engine | Critical |
| 4 | Single-port and range scanning | Critical |
| 5 | Custom port scanning | High |
| 6 | Multithreading and timeout control | High |
| 7 | Port status detection | High |
| 8 | Service identification | Medium |
| 9 | Progress and scan statistics | Medium |
| 10 | Scan cancellation | Medium |
| 11 | CLI interface | High |
| 12 | TXT, CSV and JSON reporting | Medium |
| 13 | Scan history | Medium |
| 14 | Logging and error handling | High |
| 15 | Automated testing | High |
| 16 | Final integration | Critical |

---

# 9. Security and Usage Restrictions

PORT SCANNER is intended for educational purposes and authorized network security testing.

The application must:

1. Restrict scans to explicitly authorized targets.
2. Validate all target addresses and port selections.
3. Use configurable connection timeouts.
4. Limit concurrent connections.
5. Close sockets after scanning.
6. Handle interruptions safely.
7. Avoid storing unnecessary sensitive information.
8. Keep diagnostic logs free of credentials and secrets.

The initial implementation supports TCP connect scanning.

It does not aim to bypass firewalls, evade security monitoring, exploit vulnerabilities, or gain unauthorized access.

---

# 10. Development Status

**Current project status:** In Development

All features listed in this document are planned specifications. They should be marked implemented only after coding and successful testing.

| Component | Status |
|---|---|
| Project structure | Created |
| Python 3.13 environment | Set up |
| Dependencies | Installation planned/completed separately |
| Configuration system | Pending |
| TCP scanning engine | Pending |
| Detection engine | Pending |
| CLI interface | Pending |
| Reporting system | Pending |
| Automated tests | Pending |

---

# 11. Project Goals

The main goals of PORT SCANNER are:

- Develop a practical TCP port scanning tool.
- Understand Python socket programming.
- Learn TCP connection behavior.
- Practice multithreading and concurrency.
- Develop modular Python applications.
- Understand network reconnaissance fundamentals.
- Generate structured cybersecurity reports.
- Build a documented portfolio project.

---

**PORT SCANNER**

*SILENT SCAN. DEEP INSIGHT.*

Python 3.13 | TCP Connect Scanner | Educational Cybersecurity Project
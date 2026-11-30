# Usage Guide

# PORT SCANNER
**SILENT SCAN. DEEP INSIGHT**

## 1. Introduction

This document explains how to use PORT SCANNER, a Python-based TCP port scanning tool designed for educational purposes and authorized network testing.

The application is intended to help users understand TCP port states, identify commonly associated services, measure connection response times, and generate scan reports.

> **Development note:** This guide describes the planned application interface and features. Commands and options should be considered illustrative until the corresponding functionality has been implemented and tested.

## 2. Starting the Application

Open PowerShell and navigate to the project directory:

```powershell
cd D:\Port-Scanner
```

Activate the virtual environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Start the application:

```powershell
python main.py
```

The application will display its banner and main menu when the interface has been implemented.

## 3. Main Menu

The planned interactive menu includes the following options:

| Option | Description |
|---|---|
| 1 | Scan a single port |
| 2 | Scan a port range |
| 3 | Scan custom ports |
| 4 | Scan common ports |
| 5 | Configure scan settings |
| 6 | View scan history |
| 7 | View help |
| 0 | Exit application |

Select an option by entering its corresponding number.

The available menu options may change as development progresses.

## 4. Scan Modes

### 4.1 Single Port Scan

Checks the TCP connection status of one port on a target host.

Example:

```text
Target IP: 127.0.0.1
Port: 80
```

This mode is useful when checking a specific service.

### 4.2 Port Range Scan

Scans a continuous range of TCP ports.

Example:

```text
Target IP: 127.0.0.1
Start Port: 1
End Port: 1000
```

This checks ports from 1 through 1000.

### 4.3 Custom Port Scan

Allows users to specify individual ports.

Example:

```text
Target IP: 127.0.0.1
Ports: 22, 80, 443, 3306, 8080
```

Only the specified ports are checked.

### 4.4 Common Port Scan

Checks a predefined collection of commonly used TCP ports.

Examples include:

| Port | Common Association |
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
| 8080 | HTTP alternate |

Port numbers indicate commonly assigned services, not confirmed service identities.

## 5. Target Selection

The scanner is designed to accept valid IPv4 addresses and supported hostnames.

Examples:

```text
127.0.0.1
192.168.1.10
localhost
```

### Target Validation

Before scanning, the application should:

- Validate the target format.
- Resolve supported hostnames.
- Reject invalid addresses.
- Prevent duplicate targets where applicable.
- Require authorization for the selected target.

For initial testing, use `127.0.0.1` or another system in a controlled lab environment.

## 6. Scan Configuration

The planned scanner supports configurable settings.

### 6.1 Connection Timeout

The timeout determines how long the scanner waits for a connection attempt.

Example:

```text
Timeout: 1.0 seconds
```

A shorter timeout may improve scan speed but can produce more uncertain results on slow networks.

### 6.2 Thread Count

The thread count controls how many port checks can run concurrently.

Example:

```text
Threads: 100
```

Higher thread counts can increase resource usage and place more load on the target. Choose a reasonable value for your test environment.

### 6.3 Scan Speed Profiles

Planned speed profiles:

| Profile | Description |
|---|---|
| Slow | Lower concurrency and longer timeout |
| Normal | Balanced scanning configuration |
| Fast | Higher concurrency and shorter timeout |

Actual settings depend on the implementation and should be tested before use.

## 7. Understanding Scan Results

The scanner is designed to report the following port states.

### Open

A TCP connection was successfully established.

This generally indicates that an application is accepting connections on that port.

### Closed

The target responded in a way that indicates no application is accepting TCP connections on that port.

### Filtered / Unknown

The scanner could not establish the port state reliably, often because a connection attempt timed out or encountered a network error.

A timeout alone does not prove that a firewall is filtering the port.

### Example Output

Illustrative output:

```text
PORT       STATE       SERVICE
------------------------------------------------
21         CLOSED      FTP
22         OPEN        SSH
80         OPEN        HTTP
443        OPEN        HTTPS
3306       UNKNOWN     MySQL
8080       CLOSED      HTTP-ALT
------------------------------------------------

Total Ports Scanned: 6
Open Ports:          2
Closed Ports:        3
Unknown Ports:       1
```

The output above is an example, not a result from an actual scan.

## 8. Service Detection

The scanner may associate port numbers with commonly assigned service names.

For example:

```text
22  -> SSH
80  -> HTTP
443 -> HTTPS
3306 -> MySQL
```

This is a basic service mapping feature.

A port number does not prove which application is running. Reliable service identification may require additional protocol-specific checks, which are not part of basic TCP connect scanning.

## 9. Response Time

The scanner is designed to measure the time taken for TCP connection attempts.

Example:

```text
PORT       STATE       RESPONSE TIME
------------------------------------
22         OPEN        12.4 ms
80         OPEN        8.7 ms
443        CLOSED      4.2 ms
```

Response time can vary depending on network conditions, system load, and connection behavior.

## 10. Scan Progress and Statistics

During a scan, the planned interface may display:

- Current port being checked.
- Number of completed checks.
- Total number of ports.
- Percentage completed.
- Number of open ports.
- Number of closed ports.
- Number of unknown ports.
- Elapsed scan time.

Example:

```text
Scanning: 127.0.0.1

Progress:  [################----] 80%

Completed: 800 / 1000
Open:      12
Closed:    780
Unknown:   8
```

## 11. Cancelling a Scan

The planned scan controller supports graceful cancellation.

When cancellation is implemented, users will be able to stop an active scan without abruptly terminating the entire application.

Completed results may be retained and included in a partial report.

## 12. Exporting Scan Reports

The project is designed to support three report formats.

### 12.1 TXT Report

A readable text report containing scan details and results.

Example filename:

```text
scan_report_2026-12-01.txt
```

### 12.2 CSV Report

A spreadsheet-friendly format suitable for further analysis.

Example:

```text
scan_report_2026-12-01.csv
```

### 12.3 JSON Report

A structured format suitable for scripts and other applications.

Example:

```text
scan_report_2026-12-01.json
```

### Example JSON Structure

```json
{
  "target": "127.0.0.1",
  "scan_type": "TCP Connect",
  "timestamp": "2026-12-01T00:00:00",
  "statistics": {
    "total_scanned": 3,
    "open": 1,
    "closed": 1,
    "unknown": 1
  },
  "results": [
    {
      "port": 22,
      "state": "open",
      "service": "SSH",
      "response_time_ms": 12.4
    },
    {
      "port": 80,
      "state": "closed",
      "service": "HTTP",
      "response_time_ms": 4.2
    },
    {
      "port": 443,
      "state": "unknown",
      "service": "HTTPS",
      "response_time_ms": null
    }
  ]
}
```

This is an illustrative report structure. Actual field names may change during implementation.

## 13. Scan History

The project is designed to store scan history locally.

The history file is:

```text
data/scan_history.json
```

Users will be able to review previous scans, including:

- Target address.
- Scan date and time.
- Scan type.
- Number of scanned ports.
- Number of open ports.
- Number of closed ports.
- Number of unknown ports.

Avoid sharing scan history files if they contain information about private networks or systems.

## 14. Output Directory

Generated reports are organized by format:

```text
output/
├── txt/
├── csv/
└── json/
```

Each report type is stored in its corresponding directory.

Generated reports are intended to remain separate from the application's source code.

## 15. Help and Version Information

The application is planned to include an interactive help menu explaining:

- Available scan modes.
- Input requirements.
- Configuration options.
- Port states.
- Report formats.
- Responsible-use guidelines.

A version-information option may also display the current project version.

## 16. Recommended First Test

Start with a simple scan against your own computer.

1. Open PowerShell.
2. Navigate to the project directory.
3. Activate the virtual environment.
4. Start the application.
5. Select single-port scanning.
6. Enter `127.0.0.1` as the target.
7. Enter a port you expect to be listening on locally.
8. Review the result.

If no local service is listening on the selected port, it may be reported as closed.

You can also test against a virtual machine or another lab device that you own or are explicitly authorized to assess.

## 17. Troubleshooting

| Problem | Possible Solution |
|---|---|
| Invalid target | Check the IP address or hostname |
| Invalid port | Use a TCP port between 1 and 65535 |
| Connection timeout | Check connectivity and timeout settings |
| No open ports found | Verify that a service is listening |
| Slow scan | Review timeout and concurrency settings |
| Report not generated | Check output directory permissions |
| Application fails to start | Verify dependencies and implementation status |

## 18. Responsible Use

PORT SCANNER is intended for learning about TCP networking and authorized security testing.

Always:

- Scan systems you own or have explicit permission to test.
- Use localhost and controlled lab environments while learning.
- Avoid scanning public or third-party networks without authorization.
- Respect organizational policies and applicable laws.
- Store scan reports securely.

The application performs TCP connect scanning. It is not designed to bypass firewalls, evade monitoring, or conceal scanning activity.

---

## Conclusion

PORT SCANNER provides a modular foundation for learning TCP port scanning, network programming, concurrent execution, service mapping, and report generation.

As development progresses, this guide should be updated to reflect the actual implemented commands, menu options, and behavior.

**PORT SCANNER — SILENT SCAN. DEEP INSIGHT**
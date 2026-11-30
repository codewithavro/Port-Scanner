\# PORT SCANNER — SYSTEM ARCHITECTURE



\### SILENT SCAN. DEEP INSIGHT.



\---



\## 1. Overview



PORT SCANNER is a modular, multithreaded TCP port scanning application developed using Python 3.13.



The application follows a modular architecture in which each component is responsible for a specific operation. This separation improves maintainability, readability, testing, and future development.



The system is designed to scan localhost and authorized network targets, identify open TCP ports, associate common service names with ports, measure connection response times, and generate scan reports.



\### Architectural Goals



\- Modular and maintainable codebase.

\- Separation of responsibilities.

\- Efficient TCP connection handling.

\- Concurrent port scanning.

\- Configurable scanning parameters.

\- Reliable error handling.

\- Structured reporting.

\- Secure target authorization.

\- Automated testing.



\---



\## 2. High-Level Architecture



The application consists of ten primary components:



1\. Application Entry Point

2\. Configuration Management

3\. Network Management

4\. Scanning Engine

5\. Detection Engine

6\. User Interface

7\. Reporting Engine

8\. Utility Layer

9\. Data Storage

10\. Testing Framework



\### System Architecture Diagram



```mermaid

flowchart TD

&#x20;   A\["main.py"] --> B\["Configuration"]

&#x20;   B --> C\["Authorization \& Target Validation"]

&#x20;   C --> D\["CLI Interface"]

&#x20;   D --> E\["Scan Controller"]



&#x20;   E --> F\["TCP Scanning Engine"]

&#x20;   F --> G\["Thread Pool Manager"]

&#x20;   G --> H\["Connection Handler"]



&#x20;   H --> I\["Port Status Detection"]

&#x20;   I --> J\["Service Detection"]

&#x20;   J --> K\["Response Time Analysis"]



&#x20;   K --> L\["Scan Statistics"]

&#x20;   L --> M\["Report Manager"]



&#x20;   M --> N\["TXT Exporter"]

&#x20;   M --> O\["CSV Exporter"]

&#x20;   M --> P\["JSON Exporter"]



&#x20;   M --> Q\["Scan History"]



&#x20;   R\["Utility Layer"] -.-> E

&#x20;   R -.-> F

&#x20;   R -.-> M

```



\---



\## 3. Project Directory Architecture



```text

Port-Scanner/

│

├── main.py

├── requirements.txt

├── README.md

├── LICENSE

├── .gitignore

├── Logo.png

│

├── config/

│   ├── \_\_init\_\_.py

│   ├── settings.py

│   ├── defaults.py

│   └── port\_database.json

│

├── scanner/

│   ├── \_\_init\_\_.py

│   ├── tcp\_scanner.py

│   ├── single\_port.py

│   ├── range\_scanner.py

│   ├── custom\_scanner.py

│   ├── multi\_thread.py

│   ├── connection\_handler.py

│   ├── timeout\_manager.py

│   ├── scan\_controller.py

│   ├── scan\_cancellation.py

│   └── scan\_statistics.py

│

├── detection/

│   ├── \_\_init\_\_.py

│   ├── port\_status.py

│   ├── service\_detection.py

│   ├── response\_time.py

│   └── sensitive\_services.py

│

├── network/

│   ├── \_\_init\_\_.py

│   ├── ip\_validator.py

│   ├── target\_manager.py

│   └── authorization.py

│

├── interface/

│   ├── \_\_init\_\_.py

│   ├── banner.py

│   ├── menu.py

│   ├── terminal\_output.py

│   ├── colors.py

│   ├── progress\_bar.py

│   ├── animations.py

│   └── help\_menu.py

│

├── reports/

│   ├── \_\_init\_\_.py

│   ├── report\_manager.py

│   ├── txt\_exporter.py

│   ├── csv\_exporter.py

│   ├── json\_exporter.py

│   ├── scan\_summary.py

│   ├── timestamp.py

│   └── history\_manager.py

│

├── utils/

│   ├── \_\_init\_\_.py

│   ├── logger.py

│   ├── error\_handler.py

│   ├── input\_validator.py

│   ├── file\_manager.py

│   ├── performance.py

│   └── helpers.py

│

├── data/

│   └── scan\_history.json

│

├── output/

│   ├── txt/

│   ├── csv/

│   └── json/

│

├── tests/

│   ├── \_\_init\_\_.py

│   ├── test\_tcp\_scanner.py

│   ├── test\_single\_port.py

│   ├── test\_range\_scanner.py

│   ├── test\_ip\_validator.py

│   ├── test\_service\_detection.py

│   ├── test\_multi\_thread.py

│   ├── test\_reports.py

│   └── test\_error\_handler.py

│

└── docs/

&#x20;   ├── installation.md

&#x20;   ├── usage.md

&#x20;   ├── features.md

&#x20;   └── architecture.md

```



\---



\## 4. Module Responsibilities



\### 4.1 Application Entry Point



\*\*Location:\*\* `main.py`



The main entry point initializes the application and coordinates the major components.



Responsibilities:



\- Initialize application settings.

\- Load configuration.

\- Initialize logging.

\- Display the application banner.

\- Launch the interactive menu.

\- Coordinate scanning operations.

\- Handle application shutdown.



The entry point should not contain the actual scanning implementation.



\### 4.2 Configuration Layer



\*\*Location:\*\* `config/`



| File | Responsibility |

|---|---|

| settings.py | Application configuration |

| defaults.py | Default scanning parameters |

| port\_database.json | Common port and service mappings |



Configuration examples:



\- Default timeout.

\- Default thread count.

\- Default scan range.

\- Report preferences.

\- Terminal display settings.



\### 4.3 Network Management Layer



\*\*Location:\*\* `network/`



| File | Responsibility |

|---|---|

| ip\_validator.py | Validate IPv4 and IPv6 addresses |

| target\_manager.py | Manage authorized scan targets |

| authorization.py | Enforce target authorization |



This layer validates targets before scanning begins.



Only explicitly authorized targets should be accepted for scanning.



\### 4.4 Scanning Engine



\*\*Location:\*\* `scanner/`



This is the core component of the application.



| File | Responsibility |

|---|---|

| tcp\_scanner.py | Core TCP scanning functionality |

| single\_port.py | Scan an individual port |

| range\_scanner.py | Scan a specified port range |

| custom\_scanner.py | Scan user-selected ports |

| multi\_thread.py | Manage concurrent scanning |

| connection\_handler.py | Handle TCP connections |

| timeout\_manager.py | Manage connection timeouts |

| scan\_controller.py | Coordinate scan execution |

| scan\_cancellation.py | Manage scan cancellation |

| scan\_statistics.py | Collect scan statistics |



The scanning engine uses Python's built-in `socket` library.



The initial implementation uses TCP connect scanning rather than raw packet manipulation.



\### 4.5 Detection Engine



\*\*Location:\*\* `detection/`



| File | Responsibility |

|---|---|

| port\_status.py | Determine port connection states |

| service\_detection.py | Associate ports with common services |

| response\_time.py | Measure connection response times |

| sensitive\_services.py | Flag potentially sensitive exposed services |



Port states:



\- OPEN: TCP connection succeeded.

\- CLOSED: Connection was actively refused.

\- FILTERED/UNKNOWN: Connection timed out or could not be classified reliably.



A timeout alone cannot prove that a port is filtered.



Service names from the port database are conventional associations, not definitive service identification.



\### 4.6 User Interface



\*\*Location:\*\* `interface/`



| File | Responsibility |

|---|---|

| banner.py | Display application branding |

| menu.py | Interactive CLI menu |

| terminal\_output.py | Format terminal output |

| colors.py | Terminal color management |

| progress\_bar.py | Display scan progress |

| animations.py | Terminal animations |

| help\_menu.py | Display usage instructions |



The interface uses Rich and Colorama.



\### 4.7 Reporting Engine



\*\*Location:\*\* `reports/`



| File | Responsibility |

|---|---|

| report\_manager.py | Coordinate report generation |

| txt\_exporter.py | Export text reports |

| csv\_exporter.py | Export CSV reports |

| json\_exporter.py | Export JSON reports |

| scan\_summary.py | Generate scan summaries |

| timestamp.py | Manage scan timestamps |

| history\_manager.py | Manage historical scan records |



Reports are stored in the corresponding output directories.



\### 4.8 Utility Layer



\*\*Location:\*\* `utils/`



| File | Responsibility |

|---|---|

| logger.py | Application logging |

| error\_handler.py | Centralized exception handling |

| input\_validator.py | Validate user input |

| file\_manager.py | Manage file operations |

| performance.py | Measure application performance |

| helpers.py | Reusable helper functions |



\### 4.9 Data Storage



\*\*Location:\*\* `data/`



The data directory stores persistent application information.



Primary file:



`scan\_history.json`



It stores previous scan summaries, timestamps, targets, and scan configurations.



Generated reports are stored separately in `output/`.



\### 4.10 Testing Framework



\*\*Location:\*\* `tests/`



The project uses Pytest for automated testing.



Testing areas include:



\- TCP connection behavior.

\- Single-port scanning.

\- Port-range scanning.

\- IP validation.

\- Service mapping.

\- Multithreading.

\- Report generation.

\- Exception handling.



Tests should primarily use localhost and controlled test sockets rather than unauthorized external targets.



\---



\## 5. Application Execution Workflow



The application follows this execution sequence:



```mermaid

flowchart TD

&#x20;   A\["Launch Application"] --> B\["Load Configuration"]

&#x20;   B --> C\["Initialize Logger"]

&#x20;   C --> D\["Display CLI Banner"]

&#x20;   D --> E\["Display Main Menu"]

&#x20;   E --> F\["User Selects Scan Type"]

&#x20;   F --> G\["Enter Target and Ports"]

&#x20;   G --> H\["Validate Target"]

&#x20;   H --> I{"Authorized?"}

&#x20;   I -->|No| J\["Reject Scan"]

&#x20;   I -->|Yes| K\["Initialize Scan Controller"]

&#x20;   K --> L\["Start TCP Scan"]

&#x20;   L --> M\["Collect Results"]

&#x20;   M --> N\["Analyze Port Status"]

&#x20;   N --> O\["Map Common Services"]

&#x20;   O --> P\["Calculate Statistics"]

&#x20;   P --> Q\["Display Results"]

&#x20;   Q --> R\["Generate Report"]

&#x20;   R --> S\["Update Scan History"]

&#x20;   S --> T\["Return to Main Menu"]

```



\---



\## 6. TCP Scanning Architecture



The scanning engine uses TCP connection attempts to determine whether a target port accepts connections.



\### Connection Workflow



```mermaid

flowchart TD

&#x20;   A\["Receive Target IP and Port"] --> B\["Create TCP Socket"]

&#x20;   B --> C\["Set Connection Timeout"]

&#x20;   C --> D\["Attempt TCP Connection"]

&#x20;   D --> E{"Connection Result"}

&#x20;   E -->|Success| F\["OPEN"]

&#x20;   E -->|Connection Refused| G\["CLOSED"]

&#x20;   E -->|Timeout| H\["FILTERED/UNKNOWN"]

&#x20;   E -->|Other Error| I\["ERROR/UNKNOWN"]

&#x20;   F --> J\["Record Result"]

&#x20;   G --> J

&#x20;   H --> J

&#x20;   I --> J

```



Each connection attempt is handled independently.



Sockets are closed after each attempt to prevent resource leakage.



\---



\## 7. Multithreading Architecture



The application uses Python's `concurrent.futures.ThreadPoolExecutor` to perform multiple TCP connection attempts concurrently.



\### Threading Workflow



```mermaid

flowchart TD

&#x20;   A\["Scan Controller"] --> B\["Generate Port Tasks"]

&#x20;   B --> C\["ThreadPoolExecutor"]

&#x20;   C --> D\["Worker 1"]

&#x20;   C --> E\["Worker 2"]

&#x20;   C --> F\["Worker 3"]

&#x20;   C --> G\["Worker N"]

&#x20;   D --> H\["TCP Connection"]

&#x20;   E --> H

&#x20;   F --> H

&#x20;   G --> H

&#x20;   H --> I\["Collect Results"]

&#x20;   I --> J\["Update Progress"]

&#x20;   J --> K\["Update Statistics"]

```



\### Thread Management



The thread manager is responsible for:



\- Configurable worker count.

\- Task scheduling.

\- Concurrent execution.

\- Result collection.

\- Progress updates.

\- Cancellation handling.

\- Exception propagation.



The thread count should have a safe configurable limit to prevent excessive resource consumption.



\---



\## 8. Data Flow Architecture



The application processes information through several stages.



\### Input Data



\- Target IP address.

\- Port number or port range.

\- Thread count.

\- Connection timeout.

\- Scan configuration.



\### Processing Data



\- TCP connection attempts.

\- Connection status.

\- Response time.

\- Common service mapping.

\- Scan duration.

\- Error information.



\### Output Data



\- Open ports.

\- Closed ports.

\- Filtered or unknown ports.

\- Associated service names.

\- Scan statistics.

\- Exportable reports.



\### Result Data Structure



A scan result may use the following logical structure:



```json

{

&#x20;   "target": "127.0.0.1",

&#x20;   "port": 80,

&#x20;   "protocol": "TCP",

&#x20;   "state": "OPEN",

&#x20;   "service": "HTTP",

&#x20;   "response\_time\_ms": 2.45,

&#x20;   "timestamp": "2026-11-30T12:00:00"

}

```



This is an illustrative result schema.



\---



\## 9. Reporting Architecture



The reporting engine receives completed scan results and converts them into different formats.



```mermaid

flowchart TD

&#x20;   A\["Scan Results"] --> B\["Report Manager"]

&#x20;   B --> C\["Generate Summary"]

&#x20;   C --> D\["TXT Exporter"]

&#x20;   C --> E\["CSV Exporter"]

&#x20;   C --> F\["JSON Exporter"]

&#x20;   D --> G\["output/txt"]

&#x20;   E --> H\["output/csv"]

&#x20;   F --> I\["output/json"]

&#x20;   C --> J\["History Manager"]

&#x20;   J --> K\["data/scan\_history.json"]

```







\---



\## 10. Error Handling Architecture



The application should handle errors gracefully without unexpectedly terminating an entire scan.



Expected error categories:



| Error | Handling |

|---|---|

| Invalid IP address | Reject input |

| Invalid port number | Reject input |

| Connection refused | Record CLOSED |

| Connection timeout | Record FILTERED/UNKNOWN |

| DNS resolution failure | Report target resolution error |

| Socket creation failure | Log and report error |

| Permission error | Report insufficient permissions |

| File writing failure | Report export failure |

| Keyboard interruption | Cancel scan gracefully |



Unexpected errors should be logged with sufficient diagnostic information.



\---



\## 11. Security Architecture



Security is an important part of the application design.



The following safeguards should be implemented:



1\. Require an explicitly authorized target.

2\. Restrict scanning to approved targets and port ranges.

3\. Validate all user-provided IP addresses.

4\. Apply reasonable connection timeouts.

5\. Limit concurrent workers.

6\. Close sockets after connection attempts.

7\. Avoid storing sensitive information unnecessarily.

8\. Handle malformed input safely.

9\. Keep logs free of secrets.

10\. Stop scans cleanly when cancellation is requested.



The initial scanner is designed for TCP connect scanning only.



It does not implement stealth scanning, packet spoofing, exploitation, vulnerability exploitation, or unauthorized access.



\---



\## 12. Dependencies



\### External Dependencies



| Package | Purpose |

|---|---|

| colorama | Terminal colors |

| rich | CLI presentation |

| tabulate | Result tables |

| pytest | Automated testing |



\### Python Standard Library



| Module | Purpose |

|---|---|

| socket | TCP networking |

| threading | Thread management |

| concurrent.futures | Thread pool |

| ipaddress | IP validation |

| datetime | Timestamps |

| json | Data serialization |

| csv | CSV export |

| argparse | CLI argument handling |

| time | Timing |

| logging | Logging |

| pathlib | File management |

| queue | Thread-safe task management |



\---



\## 13. Development Phases



The application will be developed incrementally.



| Phase | Component | Status |

|---|---|---|

| 1 | Configuration system | Planned |

| 2 | Network validation and authorization | Planned |

| 3 | Basic TCP scanning engine | Planned |

| 4 | Single-port and range scanning | Planned |

| 5 | Multithreading | Planned |

| 6 | Port and service detection | Planned |

| 7 | Scan statistics and cancellation | Planned |

| 8 | CLI interface | Planned |

| 9 | Reporting and exporting | Planned |

| 10 | Scan history | Planned |

| 11 | Error handling and logging | Planned |

| 12 | Automated testing | Planned |

| 13 | Final integration | Planned |



\---



\## 14. Future Improvements



Potential future enhancements include:



\- Graphical user interface.

\- IPv6 scanning improvements.

\- Configurable scan profiles.

\- Enhanced service identification.

\- More detailed historical analytics.

\- Additional report formats.

\- Performance benchmarking.

\- Improved configuration management.



Future features will be evaluated for compatibility with the project's educational and authorized-testing purpose.



\---



\## 15. Conclusion



PORT SCANNER uses a modular architecture to separate network scanning, detection, interface presentation, reporting, and configuration management.







\*\*Project:\*\* PORT SCANNER  

\*\*Subtitle:\*\* SILENT SCAN. DEEP INSIGHT.  

\*\*Language:\*\* Python 3.13  

\*\*Interface:\*\* Command Line  

\*\*Scanning Method:\*\* TCP Connect  

\*\*Purpose:\*\* Educational Network Security and Authorized Testing



\---


PORT SCANNER



SILENT SCAN. DEEP INSIGHT.



A multithreaded TCP Port Scanner built with Python 3.13. A command-line cybersecurity tool for discovering open ports, identifying common network services, and analyzing TCP connectivity on computers and authorized lab networks.



About The Project



PORT SCANNER is a Python-based network reconnaissance tool designed to help beginners understand network security, TCP connections, socket programming, and multithreading.



It provides an interactive command-line interface, configurable scanning options, service identification, scan statistics, and exportable reports.



The project is developed with a modular architecture to make it easy to maintain, test, and extend.



Features



1\. Port Scanning



Localhost scanning



IP address scanning



Single-port scanning



Port-range scanning



Custom port selection



TCP connect scanning



Open port detection



Closed port detection



Filtered or unknown status reporting



2\. Advanced Scanning



Multithreaded scanning



Adjustable thread count



Configurable connection timeout



Scanning speed configuration



Real-time progress tracking



Scan cancellation



Duplicate port prevention



Input validation



Error handling



3\. Service Detection



Common port identification



Service name identification



TCP protocol identification



Connection response-time measurement



Identification of potentially sensitive exposed services



4\. Reporting



Terminal scan reports



TXT export



CSV export



JSON export



Scan timestamps



Scan statistics



Scan history



Total scanned ports



Open and closed port summaries



5\. Command-Line Interface



Custom application banner



Interactive menu



Color-coded terminal output



Progress bars



Scanning animations



Help menu



Version information



Configuration options



Graceful application exit



Technologies Used



Technology



Purpose



Python 3.13



Main programming language



Socket



TCP connections and port scanning



Threading



Concurrent execution



Concurrent Futures



Thread pool management



Colorama



Terminal colors



Rich



CLI interface and progress bars



Tabulate



Formatted result tables



Pytest



Automated testing



JSON



Structured data storage



CSV



Report exporting



Installation



Requirements



Windows, Linux, or macOS



Python 3.13 or later



pip package manager

1\. Clone the repository



git clone https://github.com/codewithavro/Port-Scanner.git



2\. Navigate to the project directory



cd Port-Scanner



3\. Create a virtual environment



py -3.13 -m venv venv



4\. Activate the virtual environment



Windows PowerShell:



.\\venv\\Scripts\\Activate.ps1



Windows CMD:



venv\\Scripts\\activate



Linux/macOS:



source venv/bin/activate



5\. Install dependencies



python -m pip install --upgrade pip

pip install -r requirements.txt



Usage



Start the application:



python main.py



The application will launch its interactive command-line interface.



Example Scanning Configuration



Setting



Example



Target



127.0.0.1



Scan type



TCP Connect



Port range



1–1000



Threads



100



Timeout



1 second



Output format



CSV / TXT / JSON



These are illustrative settings, not a claim that every feature is already implemented.



Example Scan Output



========================================================

&#x20;                   PORT SCANNER

&#x20;            SILENT SCAN. DEEP INSIGHT.

========================================================



\[+] Target: 127.0.0.1

\[+] Scan Type: TCP Connect

\[+] Port Range: 1-1000

\[+] Threads: 100



\[\*] Starting scan...



PORT       STATE       SERVICE

\--------------------------------------------------------

22         OPEN        SSH

80         OPEN        HTTP

443        CLOSED      HTTPS

3306       CLOSED      MySQL

8080       OPEN        HTTP-ALT



\--------------------------------------------------------

SCAN SUMMARY

\--------------------------------------------------------

Total Scanned : 1000

Open Ports    : 3

Closed Ports  : 997



\[+] Scan completed.

\[+] Report generated.

========================================================



Illustrative output only.



Running Tests



Run the automated test suite using:



pytest -v



Run a specific test:



pytest tests/test\_tcp\_scanner.py -v



Output Reports



Generated scan reports are organized by format:



output/

│

├── txt/

├── csv/

└── json/



Scan history is stored separately in:



data/scan\_history.json



Learning Objectives



This project provides practical experience with:



Python socket programming



TCP networking fundamentals



Port scanning techniques



Multithreading and concurrency



Network service identification



Exception handling



CLI application development



File handling and report generation



Software architecture



Automated testing



Security Disclaimer



PORT SCANNER is intended strictly for educational purposes and authorized security testing.



Only scan:



Your own computer.



Your own laboratory machines.



Networks for which you have explicit permission to perform security testing.



Unauthorized scanning may violate applicable laws, organizational policies, or network terms of service.



The developer is not responsible for misuse of this software.



Project Status



Development status: In Development



Planned capabilities are not necessarily implemented yet. Features will be completed and tested progressively.



Author



Developer: Avro Mostafi Hassan



Project: PORT SCANNER



Language: Python 3.13



Category: Cybersecurity / Network Reconnaissance



License


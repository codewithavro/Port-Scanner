# Installation Guide

## PORT SCANNER
**SILENT SCAN. DEEP INSIGHT**

This guide explains how to set up the PORT SCANNER project on Windows using Python 3.13.

---

## 1. System Requirements

Before installing, make sure your system meets these requirements.

| Requirement | Minimum |
|---|---|
| Operating System | Windows 10 or 11 |
| Python | Python 3.10 or newer |
| Recommended Python | Python 3.13 |
| RAM | 4 GB |
| Disk Space | 100 MB |
| Terminal | Windows PowerShell |
| Internet | Required for initial dependency installation |

The scanner uses Python's standard networking libraries and a few third-party packages for terminal presentation and testing.

## 2. Install Python

1. Visit the official Python website: https://www.python.org/downloads/
2. Download Python 3.13 for Windows.
3. Run the installer.
4. Enable **Add Python to PATH**.
5. Complete the installation.

Verify the installation in PowerShell:

```powershell
py -3.13 --version
```

Expected output:

```text
Python 3.13.x
```

If Python is already installed, you can skip this step.

## 3. Open the Project Directory

Open Windows PowerShell and navigate to the project directory:

```powershell
cd D:\Port-Scanner
```

Check that the project files are present:

```powershell
dir
```

You should see files and folders such as:

```text
main.py
requirements.txt
config
scanner
detection
network
interface
reports
utils
tests
docs
```

## 4. Create a Virtual Environment

A virtual environment keeps project dependencies separate from other Python installations.

Create it:

```powershell
py -3.13 -m venv venv
```

Activate it:

```powershell
.\venv\Scripts\Activate.ps1
```

Your PowerShell prompt should now begin with:

```text
(venv) PS D:\Port-Scanner>
```

### If PowerShell blocks activation

Run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```powershell
.\venv\Scripts\Activate.ps1
```

This changes the execution policy only for the current PowerShell session.

## 5. Upgrade pip

Upgrade the Python package installer:

```powershell
python -m pip install --upgrade pip
```

## 6. Install Project Dependencies

The project uses the following third-party packages:

| Package | Purpose |
|---|---|
| colorama | Cross-platform terminal colors |
| rich | Enhanced terminal output and progress displays |
| tabulate | Formatted terminal tables |
| pytest | Automated testing |

Install all dependencies using:

```powershell
python -m pip install -r requirements.txt
```

Alternatively, install them individually:

```powershell
python -m pip install colorama rich tabulate pytest
```

### Standard Library Modules

The scanner also uses Python's built-in modules. These do not need separate installation.

Examples:

- socket
- threading
- concurrent.futures
- ipaddress
- datetime
- json
- csv
- argparse
- time
- logging
- pathlib

## 7. Verify Dependencies

Run this command:

```powershell
python -c "import colorama, rich, tabulate, pytest; print('ALL MODULES INSTALLED SUCCESSFULLY!')"
```

Expected output:

```text
ALL MODULES INSTALLED SUCCESSFULLY!
```

If you see an import error, reinstall the missing package.

## 8. Verify the Project Structure

Make sure the required project folders and files exist.

```powershell
tree /F
```

The project should contain the scanner, detection, network, interface, reports, configuration, utility, test, and documentation modules.

Some files may still be awaiting implementation during development.

## 9. Run the Application

Once the application entry point and its required modules have been implemented, start it from the project root:

```powershell
python main.py
```

If the application has not been implemented yet, this command may not work. Complete the required development steps before expecting the full scanner interface.

## 10. Run Tests

After implementing the test modules, run:

```powershell
python -m pytest
```

For detailed test output:

```powershell
python -m pytest -v
```

To run a specific test file:

```powershell
python -m pytest tests/test_tcp_scanner.py -v
```

Tests should be run against controlled local or lab environments.

## 11. Troubleshooting

### Python is not recognized

Try:

```powershell
py --version
```

If that works, use the Python launcher:

```powershell
py -3.13 -m pip install -r requirements.txt
```

If neither command works, check your Python installation and PATH configuration.

### Virtual environment activation fails

Make sure you are in the project directory:

```powershell
cd D:\Port-Scanner
```

Then run:

```powershell
.\venv\Scripts\Activate.ps1
```

If necessary, use the temporary execution policy adjustment described in Section 4.

### No module named 'colorama', 'rich', or 'tabulate'

Activate the virtual environment and run:

```powershell
python -m pip install -r requirements.txt
```

### pip installation fails

Upgrade pip:

```powershell
python -m pip install --upgrade pip
```

Then retry the dependency installation.

### Application cannot connect to a target

Check that:

- The target IP address is correct.
- The target device is reachable.
- The selected port is valid.
- The target service is running, if you expect the port to be open.
- Your firewall and network settings allow the connection.

A failed connection does not necessarily mean a port is filtered; timeouts and network errors can have several causes.

## 12. Updating Dependencies

To update installed packages:

```powershell
python -m pip install --upgrade -r requirements.txt
```

To see installed packages:

```powershell
python -m pip list
```

## 13. Deactivate the Virtual Environment

When you finish working, deactivate the environment:

```powershell
deactivate
```

You can reactivate it later by returning to the project directory and running:

```powershell
.\venv\Scripts\Activate.ps1
```

## 14. Security and Responsible Use

PORT SCANNER is intended for educational purposes and authorized network testing.

- Scan your own computer or systems you have explicit permission to test.
- Use localhost or a controlled lab environment while learning.
- Do not scan networks without authorization.
- Follow applicable laws, organizational policies, and network rules.

The project uses TCP connect scanning. It does not claim to provide stealth scanning or bypass network security controls.

---

## Installation Complete

After completing these steps, your Python environment should be ready for PORT SCANNER development.

**Project:** PORT SCANNER  
**Tagline:** SILENT SCAN. DEEP INSIGHT  
**Python:** 3.13 recommended  
**Platform:** Windows


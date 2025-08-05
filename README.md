# CODTECH-Task
**Name:** SANJANA PUROHIT
**Company:** CODTECH IT SOLUTIONS
**ID:** CT08DL1470
**Domain:** Cyber Security & Ethical Hacking
**Duration:** 30th May to 30th July 2025
**Mentor:** Neela Kumar


# Task 2 – Penetration Testing Toolkit

### 🔍 Objective
This is a Python-based command-line toolkit designed for basic penetration testing tasks.

---

### ⚙️ Technologies Used
- Port Scanner
- Banner Grabber
- Directory Fuzzer

---

### 🛠️ Features

## 1. Port Scanner
Scans the top 1024 ports on a given target to find open ports.

**Usage:**
```bash
python pentest_toolkit.py --module scan --target scanme.nmap.org
```

---

## 2. Banner Grabber
Connects to a given port and retrieves service information if available.

**Usage:**
```bash
python pentest_toolkit.py --module banner --target testphp.vulnweb.com --port 80
```

---

## 3. Directory Fuzzer
Brute-forces hidden directories on a target website using a built-in wordlist.

**Usage:**
```bash
python pentest_toolkit.py --module fuzz --url http://testphp.vulnweb.com
```

---

### CMD 
```bash
python pentest_toolkit.py --module scan --target scanme.nmap.org
python pentest_toolkit.py --module banner --target scanme.nmap.org --port 22
python pentest_toolkit.py --module banner --target testphp.vulnweb.com --port 80
python pentest_toolkit.py --module fuzz --url http://testphp.vulnweb.com

# DVWA Web Enumeration using Gobuster

## Overview
This project demonstrates web directory and file enumeration using Gobuster against a deliberately vulnerable web application (DVWA) in a controlled local environment.

The lab focuses on identifying hidden directories, exposed configuration files, and misconfigurations during the reconnaissance phase of a web attack.

---

## Tools Used
- Kali Linux
- DVWA (Damn Vulnerable Web Application)
- Gobuster
- Apache2
- MySQL
- PHP

---

## Lab Environment
- Target: DVWA (localhost – 127.0.0.1)
- Security Level: Low
- Scope: Authorized local testing only

---

## Gobuster Command Used
```bash
gobuster dir -u http://127.0.0.1/dvwa -w /usr/share/wordlists/dirb/common.txt -x php

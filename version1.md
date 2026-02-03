# Pentesting Playbook v1 – CTF

A basic pentesting workflow designed for TryHackMe CTF-style rooms.

---

## 1. Nmap

Run an initial full port scan to discover open services:

```bash
nmap -sC -sV -p- [MACHINE_IP]
````

If a specific port looks interesting, enumerate it further:

```bash
nmap -p [PORT_NUMBER] -A [MACHINE_IP]
````

## 2. Inspect the Page

> Visit: http://[MACHINE_IP]
> Read the page content carefully
> Note any functionality, claims, or hints

## 3. Directory Brute Force

Enumerate hidden directories and files:

```bash
gobuster dir -u http://[MACHINE_IP] -w /usr/share/wordlists/dirb/common.txt
````

## 4. View Source Code

>Press Ctrl + U
>Inspect HTML and linked JavaScript files
>Look for comments, hidden routes, or exposed logic

## 5. Authentication Handling

>Inspect cookies using browser DevTools
>Send requests through Burp Suite
>Identify cookie formats (hashes, JWTs, session IDs)
>Attempt cookie manipulation or reuse

## 6. Input Injection

>Test URLs and all input fields for injection vulnerabilities.

### Try the following payloads:

Script Injection
```bash
<script>alert(1)</script>
```

SSRF / Internal Access
```bash
<iframe src="http://localhost/admin"></iframe>
```

Local File Inclusion

```bash
![x](file:///etc/passwd)
```

Path Traversal
```bash
../
```

7. Privilege Escalation

If shell access is obtained, run the following commands:
```bash
whoami
```
```bash
ls
```
```bash
find / -perm -4000 2>/dev/null
```

# TryHackMe: CTF Example Room

**Date:** 2026-08-26  
**Platform:** TryHackMe  
**Category:** Web Exploitation / Enumeration  
**Difficulty:** Medium  

## Summary

This writeup documents the approach used to complete a sample CTF challenge. The focus is on methodology: enumeration, vulnerability identification, exploitation, and remediation.

> **Redaction Notice:** All flags and passwords have been redacted from this writeup.

---

## Reconnaissance

Started with an Nmap scan to identify open ports and services:

```
nmap -sC -sV -oA nmap/initial <target-ip>
```

Key findings:
- Port 80: HTTP service running Apache
- Port 22: SSH open
- Directory brute-forcing revealed hidden endpoints

---

## Enumeration

Used Gobuster to discover directories:

```
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt
```

Found:
- `/admin` — admin panel
- `/robots.txt` — contained sensitive path references
- `/uploads` — file upload endpoint

---

## Exploitation

Identified a file upload vulnerability in `/uploads` allowing PHP shells. Uploaded a reverse shell, gained initial access.

**Note:** The specific flag value has been redacted. Flag format: `THM{...}`

---

## Privilege Escalation

Checked for:
- SUID binaries
- Cron jobs
- Kernel exploits

Found a misconfigured sudo permission allowing `less` to run as root.

```
sudo less /etc/shadow
```

Escalated to root and retrieved the final flag.

---

## Remediation

- Restrict file upload types and validate on server side
- Remove unnecessary sudo permissions
- Keep systems patched
- Implement least-privilege principles

---

## Key Takeaways

- Always check for file upload functionality
- Enumerate thoroughly before exploiting
- Document every step for repeatability

---

*This writeup is for educational purposes. Always have explicit permission before testing systems.*

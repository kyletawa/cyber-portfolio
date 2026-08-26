# Technical Competencies

[← Back to README](README.md)

## Offensive Security

- **Active Directory:** RID brute forcing, username-as-password spraying, Kerberoasting, Pass-the-Hash
- **Web Application Attacks:** IDOR, Server-Side Template Injection (SSTI), Local File Inclusion (LFI/path traversal), JWT algorithm confusion (`alg: none`), client-side validation bypass, GraphQL introspection abuse
- **Vulnerability / CVE Reproduction:** MagnusBilling pre-auth command injection (CVE-2023-30258), WordPress plugin RCE (CVE-2024-25600), FreePBX pre-auth SQLi (CVE-2025-57819)
- **IoT / Embedded:** MQTT enumeration and exploitation (`mosquitto_sub`)
- **Reverse Engineering:** .NET/Godot binary analysis, Confuser obfuscation defeat, cryptographic key-derivation flaws
- **Privilege Escalation:** `fail2ban` misconfig abuse, `cap_setuid` binary abuse, SUID `nmap`, `fwconsole` misconfig
- **OSINT / Recon:** EXIF metadata analysis, WHOIS/VPN attribution, GitHub commit-metadata leaks, geolocation from imagery

## Tooling

| Category | Tools |
|---|---|
| Recon / Fuzzing | subfinder, ffuf, feroxbuster |
| Exploitation | Metasploit, Burp Suite |
| AD | BloodHound |
| Forensics / DFIR | log analysis, EDR review (LetsDefend SOC training) |

## Operating Systems

Kali Linux, Ubuntu, Windows Server

## Scripting

Python, Bash

## AI-Assisted Security Tooling

Designed and operate **Hermes**, a multi-agent cybersecurity system, which has autonomously completed full exploitation chains against live HackTheBox targets (e.g. HTB "Connected" — FreePBX pre-auth SQLi to root).

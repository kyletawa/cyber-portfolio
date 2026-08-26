# Offensive Security Portfolio

## IT Support → Offensive Security | CTF & Bug Bounty Write-ups

**Kyle (Tawanda Chihata)** | *IT Support Specialist | Founder, CoreSec Group | Transitioning into Penetration Testing*

[← About Me](about-me.md) · [Technical Competencies](technical-competencies.md) · [Blog](https://tawandablog.netlify.app) · [Full Portfolio Site](https://tawandachihata.netlify.app)

---

## 🎯 Focus Areas

- **Active Directory Attacks** — enumeration, Kerberoasting, Pass-the-Hash
- **Web Application Security** — IDOR, SSTI, LFI, JWT/auth flaws, SQLi
- **Vulnerability Research** — CVE reproduction & exploitation
- **OSINT & Reconnaissance**
- **Reverse Engineering** — .NET/Godot binaries, obfuscation defeat
- **Bug Bounty** — live-scope vulnerability disclosure (Bugcrowd)

---

## 🔥 Featured Write-ups

### [SoupeDecode 01 — Active Directory Compromise](security-assessments/active-directory-assessments/soupedecode-01.md)
First full AD box completed. **Attack chain:** RID brute force → username-as-password spray → Kerberoasting → Pass-the-Hash.

### [Whiterose — Web Attack Chain](security-assessments/web-application-assessments/whiterose.md)
**Attack chain:** IDOR → EJS Server-Side Template Injection (SSTI) → RCE.

### [Billing — CVE-2023-30258 Exploitation](security-assessments/web-application-assessments/billing-cve-2023-30258.md)
MagnusBilling pre-auth command injection, escalated via fail2ban misconfiguration.

### [Bricks Heist — CVE-2024-25600 (WordPress RCE)](security-assessments/web-application-assessments/bricks-heist-cve-2024-25600.md)
WordPress plugin RCE, followed by cryptominer-infection forensics on the compromised host.

### [HTB: Connected — FreePBX CVE-2025-57819](security-assessments/network-penetration-testing/htb-connected.md)
Pre-auth SQL injection → cron-based webshell → `fwconsole` privilege escalation. First box rooted end-to-end by an autonomous pentesting agent I built and operate (Hermes/Selene).

### [Grand Larceny Auto — Reverse Engineering](security-assessments/reverse-engineering/grand-larceny-auto.md)
Godot/.NET binary analysis: defeating Confuser obfuscation and breaking a flawed SHA-256 key-derivation scheme.

---

## 📂 Portfolio Structure

### 🔓 [Active Directory Assessments](security-assessments/active-directory-assessments)
AD enumeration and domain-compromise write-ups.

### 🌐 [Network Penetration Testing](security-assessments/network-penetration-testing)
Internal/external network and infrastructure boxes.

### 🖥️ [Web Application Assessments](security-assessments/web-application-assessments)
Web app and API vulnerability chains, including CVE reproductions.

### 🧩 [Reverse Engineering](security-assessments/reverse-engineering)
Binary analysis and obfuscation-defeat write-ups.

### 📜 [Certifications](certifications)
Credentials in progress and completed study.

### 🐛 [Bug Bounty](bug-bounty)
Live-scope findings and disclosure activity.

---

## 📜 Certifications

- **eJPT** — in progress
- **CompTIA A+** — study completed
- Evaluated **Security+** as a next step

---

## 🛠️ Technical Arsenal

**Testing areas:** Active Directory, Web Application Security, IoT/Embedded, OSINT, Reverse Engineering
**Tools:** BloodHound, subfinder, ffuf, feroxbuster, Burp Suite, Metasploit, mosquitto_sub
**OS:** Kali Linux, Ubuntu, Windows Server
**Scripting:** Python, Bash

*(See [technical-competencies.md](technical-competencies.md) for the full breakdown.)*

---

## 🐛 Bug Bounty Highlights

- **Bugcrowd** (handle: `kylec@bugcrowdninja.com`) — accepted **P3** against Code.org (admin route enumeration + Rails debug-mode disclosure)
- Reviewed CRLF injection and SSRF reports for LaunchDarkly

Full list: [bug-bounty/README.md](bug-bounty/README.md)

---

## 📫 Connect

- Blog / write-ups: [tawandablog.netlify.app](https://tawandablog.netlify.app)
- Portfolio site: [tawandachihata.netlify.app](https://tawandachihata.netlify.app)
- LinkedIn / X: linked from portfolio site
- Company: [CoreSec Group (Pty) Ltd](https://tawandachihata.netlify.app)

# Checking Out of the Byte Lotus Hotel

**TryHackMe Hacker Holidays 2026 — 14-Day Wrap-Up**
*Kyle.exe field notes*

---

## The Stay

Fourteen days. Fourteen rooms. One hotel that got progressively harder to leave.

TryHackMe's Hacker Holidays 2026 event ran through the "Byte Lotus Hotel" storyline — a continuous narrative rather than a stack of disconnected CTF flags. Each room peeled back another layer of the hotel's infrastructure, and by the end it stopped feeling like a challenge series and started feeling like a real engagement.

---

## The Route Through

### 🔍 Forensics & OSINT
- PCAP analysis with XOR-encoded traffic recovery
- WMI artifact parsing and .NET assembly analysis
- Gravatar-based OSINT trail reconstruction

### ☁️ Cloud
- Cognito / DynamoDB misconfiguration abuse
- Azure SAS token exploitation

### 🌐 Web Exploitation
- NoSQL injection chained into EJS server-side template injection
- Node.js debug port pivoting
- YAML deserialization → RCE
- Zip-slip path traversal
- Race condition exploitation
- Command injection chains with firewall pivoting

### 🤖 AI Security
- Direct and indirect prompt injection against VERA, the hotel's in-fiction concierge AI

### 💥 Boot2Root
- Full chain compromise combining injection, pivoting, and privilege escalation

---

## Takeaways

Range mattered more than depth here. Jumping from binary forensics to cloud IAM misconfig to LLM attack surface in the same sitting is a different muscle than grinding one box for six hours — it forces clean context-switching, which is closer to how real assessments actually run.

The AI security rooms (VERA) stood out as the freshest ground — prompt injection is still a moving target, and TryHackMe folding it into a boot2root narrative made it click in a way a standalone lab wouldn't have.

---

## What's Next

Individual room writeups — full field-notes style, dark terminal aesthetic — are being finalized on the blog. This wrap-up closes the loop on the 14-day arc; deeper technical breakdowns of standout rooms (VERA prompt injection, the NoSQLi→SSTI chain, and the Cognito/DynamoDB misconfig) to follow.

On to the next target.

---

*`#CTF #TryHackMe #OffensiveSecurity #CyberSecurity #InfoSec #BugBounty`*

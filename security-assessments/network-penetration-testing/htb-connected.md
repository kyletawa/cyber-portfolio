# HTB: Connected — CVE-2025-57819 (FreePBX Pre-Auth SQLi)

[← Back to README](../../README.md)

**Category:** Network / Infrastructure | **Status:** Completed (rooted autonomously by Hermes agent)

## Summary

Full domain-of-control compromise of a HackTheBox target running FreePBX, chaining a pre-authentication SQL injection into a webshell and root access. This was the first box rooted end-to-end by an autonomous multi-agent pentesting system I built and operate (Hermes).

## Attack Chain

1. **Pre-auth SQL injection** — exploited CVE-2025-57819 in FreePBX without credentials
2. **Cron-based webshell** — planted a webshell via a cron job for persistence/code execution
3. **`fwconsole` privilege escalation** — abused FreePBX's `fwconsole` utility to escalate to root

## Skills Demonstrated

Pre-auth SQLi exploitation, webshell deployment, Linux privilege escalation, autonomous agent-driven exploitation.

## Notes

*Expand with autonomous agent decision log, payloads, and full exploitation timeline before publishing.*

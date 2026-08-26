# Whiterose — Web Attack Chain (IDOR + SSTI)

[← Back to README](../../README.md)

**Category:** Web Application | **Status:** Completed

## Summary

Chained an Insecure Direct Object Reference (IDOR) with a Server-Side Template Injection (SSTI) vulnerability in an EJS-rendered application to achieve remote code execution.

## Attack Chain

1. **IDOR** — accessed unauthorized resources by manipulating object references
2. **EJS SSTI** — injected template syntax into an unsanitized input rendered server-side
3. **RCE** — leveraged the SSTI to execute arbitrary code

## Skills Demonstrated

Access control testing, template injection identification, exploit chaining.

## Notes

*Expand with request/response evidence, payloads used, and remediation guidance before publishing.*

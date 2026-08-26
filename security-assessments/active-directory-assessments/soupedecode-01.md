# SoupeDecode 01 — Active Directory Compromise

[← Back to README](../../README.md)

**Category:** Active Directory | **Status:** Completed

## Summary

First full Active Directory box completed end-to-end. Chained AD enumeration weaknesses into a full domain-credential compromise.

## Attack Chain

1. **RID brute forcing** — enumerated valid domain usernames via RID cycling
2. **Username-as-password spraying** — credential access using the enumerated usernames as passwords
3. **Kerberoasting** — extracted and cracked service account TGS tickets
4. **Pass-the-Hash** — used recovered credentials/hashes for lateral access

## Skills Demonstrated

Active Directory enumeration, credential spraying, Kerberos ticket abuse, hash-based authentication.

## Notes

*Expand with full command-by-command methodology, screenshots, and remediation recommendations before publishing.*

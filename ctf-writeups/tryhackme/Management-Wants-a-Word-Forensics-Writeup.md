# Management Wants a Word - Forensics Write-up

## Challenge overview

This investigation examines a Windows KAPE collection from the TryHackMe room **Management Wants a Word**. The objective was to recover the flag from the supplied forensic evidence without executing any files from the collection.

The evidence ultimately revealed an encrypted VeraCrypt container. Its password was recovered through a chain involving Windows registry secrets, DPAPI, and a Chrome saved login. After decrypting the container, the flag was found inside an invoice PDF.

> **Final flag:** `THM{[REDACTED]}`

## Evidence supplied

The ZIP archive contained a KAPE-style collection with, among other artifacts:

- Windows registry hives: `SYSTEM`, `SAM`, `SECURITY`, and `SOFTWARE`
- Vera's `NTUSER.DAT` and DPAPI material
- A Chrome for Testing user profile
- A 100 MiB file named `C:\Users\vera\Documents\backup`

The `backup` file had no conventional signature and appeared uniformly random, which was an early indication that it was encrypted.

## 1. Triage the archive

I first listed the archive without executing or opening its contents:

```bash
unzip -l management-wants-a-word-forensics-hh-day-14.zip
```

After extracting the collection, the largest and most suspicious user-created artifact was:

```text
C:\Users\vera\Documents\backup
Size: 104,857,600 bytes
```

A hex inspection showed high-entropy data from the first byte, with no normal filesystem or archive magic. This behavior is consistent with a VeraCrypt volume, whose header is encrypted and therefore does not expose a recognizable signature.

## 2. Examine Chrome history

Chrome's `History` database was located at:

```text
C:\Users\vera\AppData\Local\Google\Chrome For Testing\User Data\Default\History
```

The relevant browsing records were:

```text
2026-07-19 22:53:30  http://bytelotus.thm:8080/login
2026-07-19 22:53:45  http://bytelotus.thm:8080/  SecureVault Portal
```

The cached login page described itself as a portal for encrypted backups:

```html
<h1>SecureVault Portal</h1>
<p>Sign in to access your encrypted backups</p>
```

This connected the browser artifacts to the suspicious `backup` file.

## 3. Locate the saved SecureVault login

Chrome's `Login Data` SQLite database contained one saved credential:

```text
Origin:   http://bytelotus.thm:8080/
Username: VeraSecretVault
Password: encrypted Chrome v10 blob
```

Chrome did not store the password in plaintext. The credential used AES-GCM, and its encryption key was stored in the Chrome `Local State` file as a DPAPI-protected value. Recovering the password therefore required Vera's Windows DPAPI master key.

## 4. Recover Vera's Windows secrets

The collected `SYSTEM`, `SAM`, and `SECURITY` registry hives were processed offline with Impacket's `secretsdump.py`:

```bash
secretsdump.py \
  -sam SAM \
  -system SYSTEM \
  -security SECURITY \
  LOCAL
```

The important results were:

```text
vera:1000:...:[REDACTED]:::
DefaultPassword: minivera
```

The `DefaultPassword` LSA secret showed that Windows autologon had retained Vera's plaintext password:

```text
minivera
```

This password was then used to decrypt Vera's DPAPI master-key file. The user's SID and master-key GUID were:

```text
SID:  S-1-5-21-2529683458-431225740-1723070931-1000
GUID: c90719ef-5b98-474e-b934-136d606a702a
```

Example command:

```bash
dpapi.py masterkey \
  -file c90719ef-5b98-474e-b934-136d606a702a \
  -sid S-1-5-21-2529683458-431225740-1723070931-1000 \
  -password minivera
```

The master key decrypted successfully.

## 5. Decrypt Chrome's saved password

Chrome's `Local State` file contained an `os_crypt.encrypted_key` value. The workflow was:

1. Base64-decode `os_crypt.encrypted_key`.
2. Remove its five-byte `DPAPI` prefix.
3. Decrypt the remaining DPAPI blob using Vera's recovered master key.
4. Use the resulting 256-bit Chrome key to decrypt the `v10` password blob from `Login Data` with AES-GCM.

This recovered the SecureVault credential:

```text
Username: VeraSecretVault
Password: Wh4t1sV3raD0inG0nTh1sH0st
```

The password translates to “What is Vera doing on this host,” and the username strongly hints at VeraCrypt.

## 6. Identify and unlock the encrypted backup

The recovered SecureVault password was tested against the encrypted `backup` file as a VeraCrypt password.

VeraCrypt's primary header occupies the first 512 bytes:

- Bytes `0-63`: salt
- Bytes `64-511`: encrypted header

Using PBKDF2-HMAC-SHA-512 with 500,000 iterations and the recovered password produced a 64-byte AES-XTS header key. Decrypting the header returned the expected magic value:

```text
VERA
```

The decrypted header fields were:

```text
Header version:       5
Required version:     267
Encrypted area start: 131072 bytes
Encrypted length:     104595456 bytes
Sector size:          512 bytes
Cipher:               AES-XTS
```

Both header CRC values validated, confirming that the password and decryption parameters were correct.

## 7. Decrypt the filesystem

The volume's master AES-XTS key was obtained from the decrypted VeraCrypt header. Each 512-byte sector in the encrypted area was then decrypted using its physical sector number as the little-endian XTS tweak.

The first decrypted filesystem sector contained:

```text
OEM ID:         MSDOS5.0
Filesystem:     FAT32
Bytes/sector:   512
Sectors/cluster: 2
Boot signature: 55 AA
```

The FAT32 root directory contained:

```text
/$RECYCLE.BIN/
/secret_financial_documents/
/System Volume Information/
```

Inside `secret_financial_documents` were:

```text
important_invoice_byte_lotus.pdf
transactions_q3.csv
```

The CSV listed ordinary-looking financial transactions, including a payment to Byte Lotus Resorts. The more important artifact was the invoice PDF.

## 8. Inspect the invoice

The PDF had no extractable text because the invoice content was embedded as an image. It therefore had to be rendered and inspected visually:

```bash
pdftoppm -png -r 400 important_invoice_byte_lotus.pdf invoice
```

The invoice's first line item displayed:

```text
Flag: THM{[REDACTED]}
```

## Final answer

```text
THM{[REDACTED]}
```

The phrase reads as: **“It was Vera all along?!”**

## Investigation chain

```text
Windows registry hives
        |
        v
Autologon password: minivera
        |
        v
Vera's DPAPI master key
        |
        v
Chrome AES key from Local State
        |
        v
Saved SecureVault password
        |
        v
VeraCrypt backup volume
        |
        v
FAT32 filesystem -> invoice PDF -> flag
```

## Security lessons

- Windows autologon can leave a plaintext password recoverable from LSA secrets.
- A user's Windows password may unlock their DPAPI master keys and, consequently, locally saved browser credentials.
- Chrome protects saved passwords with DPAPI and AES-GCM, but that protection depends heavily on the security of the Windows account.
- Encrypted containers are only as secure as their password storage and operational practices.
- Image-based PDFs may contain critical evidence that ordinary text extraction misses; visual rendering is essential during document forensics.

---

*This analysis was performed offline against the supplied TryHackMe forensic evidence. No files from the collection were executed.*

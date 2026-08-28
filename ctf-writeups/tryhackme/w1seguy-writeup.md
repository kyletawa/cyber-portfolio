# W1seGuy — TryHackMe Writeup

**Category:** Cryptography
**Difficulty:** Easy
**Techniques:** XOR encryption, known-plaintext attack, repeating-key cryptanalysis

---

## Overview

W1seGuy hands you the full server source up front — a small `socketserver`-based
TCP service that XOR-encrypts a hardcoded flag with a randomly generated 5-character
key, sends you the ciphertext, then asks you to guess the key. Get it right, and it
hands you a second flag. On paper it looks like a straight brute-force job (62 possible
characters, 5 positions = ~916 million combinations) — but the actual vulnerability is
that **you don't need to brute-force the key at all.** You can derive it directly.

## Source Review

```python
def setup(server, key):
    flag = 'THM{[REDACTED]}'
    xored = ""
    for i in range(0, len(flag)):
        xored += chr(ord(flag[i]) ^ ord(key[i % len(key)]))
    return xored.encode().hex()

def start(server):
    res = ''.join(random.choices(string.ascii_letters + string.digits, k=5))
    key = str(res)
    ...
```

Two details matter immediately:

- The key is only **5 characters**, drawn from `string.ascii_letters + string.digits`
  (62 possible characters per position).
- `key[i % len(key)]` means the key repeats every 5 bytes across the whole
  ciphertext — classic repeating-key XOR (Vigenère-style), which is famously
  weak against known-plaintext attacks.

The obvious next move: the fake flag in the leaked source is hardcoded, so
XOR it against the ciphertext and read off the key. That plan hit a snag fast.

## Dead End #1 — Length Mismatch

The sample source's placeholder flag, `THM{[REDACTED]}`, is 20 characters.
The live server's ciphertext came back at 40 bytes. XOR never changes length,
so a 20-char known plaintext flatly can't explain a 40-byte ciphertext — the
deployed flag text isn't the placeholder from the leaked source. Known-plaintext
via the full string was out.

## Dead End #2 — Printable-Only Filtering Is Too Weak

Next approach: brute-force each of the 5 key positions independently. Since the
key repeats every 5 bytes, each key byte gets reused ~8 times across a 40-byte
ciphertext. Filtering candidates down to "decrypts every occurrence to a
printable ASCII character" sounded strong on paper, but in practice dozens of
wrong candidates survived per position — an offset that just flips the ASCII
case bit (`0x20`) still maps most letters onto other valid letters, so
coincidental matches are common with a restricted plaintext alphabet.

## Dead End #3 — English Letter Frequency Doesn't Apply

Tightened the candidate filter to a "flag body" charset (letters, digits,
underscore) and tried breaking ties with English letter-frequency scoring.
Still no dice — the flag body isn't English words, it's a random-looking
token, so frequency scoring actively steered guesses toward the *wrong*
candidates rather than the right one.

## The Real Fix — Known Prefix *and* Known Suffix

TryHackMe flags are always formatted `THM{...}`. That's not just a
prefix — it's two anchor points:

- `THM{` gives key bytes 0–3 with certainty (XOR the known chars directly
  against the first 4 ciphertext bytes).
- The closing `}` is the **last** character of the plaintext. Its ciphertext
  position, modulo the key length, tells you exactly which key byte it
  corresponds to.

With a 40-byte ciphertext, the last byte sits at index 39. `39 % 5 == 4` —
which is exactly the one key position the 4-character prefix couldn't reach.
XOR the known `}` against that final ciphertext byte, and all 5 key bytes are
solved deterministically. No brute force, no frequency heuristics, no repeated
connection attempts — one shot, one correct key.

```python
KNOWN_PREFIX = "THM{"
KNOWN_SUFFIX = "}"

for i, ch in enumerate(KNOWN_PREFIX):
    key[i] = chr(ord(ch) ^ ct_bytes[i])

suffix_pos = (len(ct_bytes) - 1) % KEY_LEN
if key[suffix_pos] is None:
    key[suffix_pos] = chr(ord(KNOWN_SUFFIX) ^ ct_bytes[-1])
```

## Flags

- **Flag 1:** `THM{[REDACTED]}`
- **Flag 2:** `THM{[REDACTED]}`

## Takeaways

- Repeating-key XOR is only as strong as its resistance to known-plaintext —
  and rigid output formats (like `PREFIX{...}`) are known-plaintext even when
  you didn't ask for it.
- When one filtering heuristic doesn't fully collapse the candidate space,
  look for a *second* independent anchor before reaching for brute force —
  here, the suffix did what the prefix alone couldn't.
- Domain assumptions (English letter frequency) can actively mislead when the
  underlying content isn't actually natural-language text. Worth sanity
  checking what kind of string you're really attacking before leaning on
  statistical heuristics.

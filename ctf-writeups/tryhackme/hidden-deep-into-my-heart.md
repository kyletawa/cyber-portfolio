# TryHackMe — Hidden Deep Into My Heart (`lafb2026e9`)

Platform: TryHackMe  
Room: Hidden Deep Into My Heart  
Difficulty: Easy  
Category: Web / Information Disclosure  
Target IP: 10.129.128.7  

## Reconnaissance

- Initial scan showed only one interesting service: `http` on port `5000` (Werkzeug / Python).
- The home page was a static landing page titled **Love Letters Anonymous** with no visible input vectors.
- `robots.txt` returned two meaningful lines:
  - `Disallow: /cupids_secret_vault/*`
  - `# cupid_arrow_2026!!!`

## Finding #1 — `robots.txt` as an information source

`robots.txt` is often used by developers to hide paths from search engines. In this room it served double duty as both a directory hint and a credential leak:

- `/cupids_secret_vault/` clearly pointed to the hidden area.
- The trailing comment contained what looked like a temporary password.

## Finding #2 — Hidden admin panel

Inside `/cupids_secret_vault/` the only useful route was:

- `/cupids_secret_vault/administrator` — 200 OK, returned a login form with `username` and `password`.

## Exploitation — Credential stuffing

Using the comment from `robots.txt` as the password and `admin` as a default username worked:

```http
POST /cupids_secret_vault/administrator HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=cupid_arrow_2026!!!
```

The application accepted the credentials and returned the admin dashboard.

## Flag

The flag was rendered directly in the admin dashboard:

```text
[REDACTED]
```

## Lessons

- Always inspect `robots.txt` during web recon — it commonly reveals hidden paths and, occasionally, secrets.
- Do not leave passwords in comments inside publicly accessible files.
- Default usernames like `admin` / `administrator` are still worth trying when a password is already known.

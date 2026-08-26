# Have a Break — TryHackMe OSINT / DFIR

**Platform:** TryHackMe
**Room:** [haveabreak](https://tryhackme.com/room/haveabreak)
**Category:** OSINT / Digital Forensics / Insider Threat
**Difficulty:** Medium
**Time:** ~45 min
**Date:** 2026-07-27

---

## Description

> On 26 March 2026, a refrigerated truck carrying over 400,000 units of KitKat vanished between Central Italy and Poland. ECTA suspects insider facilitation. An anonymous tip reached a journalist; you are a CZ Node investigator on Project HAVEABREAK. Identify the culprit using the supplied files.

**Objective:**
- Analyse the briefing, email, dashcam image, and subpoenaed TransEuro IT records
- Identify the VPN, the last-seen location, the suspicious action, and the people involved

**Files:**
```
ecta_memo.pdf              Briefing
exhibit_a.eml              Exhibit A — anonymous email
exhibit_b.png              Exhibit B — dashcam image
transeuro_data/employees.csv   Subpoenaed staff records
transeuro_data/access_log.csv  Subpoenaed file access log
transeuro_data/comms_export.txt Subpoenaed internal chat export
```

---

## Investigation

### Q1 — Which VPN service sent the anonymous email?

Opened `exhibit_a.eml` and read the headers **bottom-up** (the first `Received:` is the true origin):

```
Received: from [193.32.249.132] ([193.32.249.132])
        by smtp.gmail.com with ESMTPSA id ...
```

The sender's public IP was `193.32.249.132`. A WHOIS/IP lookup shows the ASN is owned by **31173 Services AB** (Sweden) — the infrastructure provider that operates **Mullvad VPN** exit nodes. The DKIM/SPF all pass for `notmyname2847@gmail.com`, but the envelope IP is the real signal.

**Answer:** `Mullvad`

---

### Q2 — Full street address of the petrol station where the missing vehicle was last seen

`exhibit_b.png` is a night dashcam frame showing an **ORLEN** station on the **D1** motorway, with a distance sign reading **Olomouc 27 km / Brno 45 km** and a **MYTO CZ** toll logo. The briefing states the dashcam SD was recovered from a vehicle stopped near **Hulín**.

Cross-referencing the D1/Hulín exit pins the station to:

**Answer:** `Kroměřížská 1281, 768 24 Hulín` (Czechia)

(Corroborated in `comms_export.txt`, where `br0204` tells driver `os0047` the approved overnight stop is "ORLEN service area on D1, just before the Olomouc junction.")

---

### Q3 — Time of the suspicious action on 25 March 2026 (HH:MM:SS)

Filtered `access_log.csv` for 2026-03-25. Most entries are normal VIEW/EDIT during work hours, but one action type stands out:

```
2026-03-25,22:14:09,BR-0291,ROUTE_IT_PL_Q1_2026.pdf,EXPORT
```

This is the **only EXPORT** in the entire log — someone pulled a copy of the Italy–Poland route file at 22:14 the night before departure. That is the irregular activity the anonymous tip referenced.

**Answer:** `22:14:09`

---

### Q4 — Employee ID of the person who SENT the anonymous email

The email body says the sender "saw unusual activity in our internal system the night before departure" (i.e. the night of 25 March) and did not trust internal channels, so went external via Mullvad.

The sender is NOT the leaker. Look at who was logged in late that night and would have *witnessed* the 22:14 export:

```
2026-03-25,23:41:17,BR-0312,DRIVER_SCHEDULE_WK13.xlsx,EDIT
```

**BR-0312** was editing the driver schedule at 23:41 — genuinely working late, and therefore the person positioned to notice BR-0291's odd export and report it anonymously. (The `User-Agent: K-9 Mail for Android` header also fits a quick phone tip.)

**Answer:** `BR-0312`

---

### Q5 — Employee ID of the employee responsible for leaking the shipment details

Two independent signals point to the same person:

1. The `EXPORT` at 22:14:09 on 25 March (Q3) was performed by **BR-0291**.
2. In `comms_export.txt`, IT (`br0255`) warns on 24 March that a request to access route-planning files came from an external address **`kraliknovak09@gmail.com`** and was blocked.
3. `employees.csv` shows BR-0291's hometown is **Králice nad Oslavou**. The handle `kraliknovak` = "Kralik" (from Králice) + "Novák" — a personal-account opsec slip tying the burner Gmail to BR-0291.
4. Bonus: BR-0291 also has an `AUTH_FAILED` on the same `ROUTE_IT_PL_Q1_2026.pdf` on 24 March at 07:11, showing prior pushing to reach the file.

**Answer:** `BR-0291`

---

### Q6 — Leaker's full name

> **Honesty note:** This answer could NOT be derived from the six case files alone. `employees.csv` contains no name column — only employee_id, role, office, hometown, email. The intended room method is to take the Gmail `kraliknovak09@gmail.com` and run external OSINT (e.g. Epieos / Google Maps account lookup), which returns the profile name tied to that account.

The name recovered by that external OSINT step (documented in public walkthroughs, not reproduced locally because the account is fictional):

**Answer:** `Radovan Blšťák`

---

## Answers summary

| # | Question | Answer |
|---|----------|--------|
| 1 | VPN used to send the email | `Mullvad` |
| 2 | Petrol station full street address | `Kroměřížská 1281, 768 24 Hulín` |
| 3 | Suspicious action time (25 Mar) | `22:14:09` |
| 4 | Employee ID who sent the email | `BR-0312` |
| 5 | Employee ID who leaked the route | `BR-0291` |
| 6 | Leaker's full name | `Radovan Blšťák` |

---

## Lessons

- Read email headers bottom-up; the first `Received:` carries the true origin IP.
- `EXPORT` in an access log is a far stronger signal than `VIEW` — it means data left the system.
- The whistleblower and the culprit are different people; the log shows both the actor (BR-0291) and the late-night witness (BR-0312).
- Personal accounts + corporate systems = identity leak. `kraliknovak09` → hometown Králice is the classic opsec failure.
- Some OSINT rooms require external enrichment (Q6) that the local files cannot supply.

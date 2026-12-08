# Penetration Test Report — Mediroza General Hospital

**Black-Box Web Application Penetration Test**

| | |
|---|---|
| **Client** | Mediroza General Hospital |
| **Target** | https://medirozahospital.com |
| **Engagement type** | Black-box penetration test & vulnerability assessment |
| **Program** | NetworkWalks — Week 4 Project |
| **Tester** | Prince |
| **Report date** | 8 December 2026 |
| **Engagement window** | 5 days |
| **Classification** | CONFIDENTIAL — Authorised personnel only |
| **Overall risk rating** | **CRITICAL** |

> **Authorisation notice.** This assessment was performed in a controlled NetworkWalks training environment against a target explicitly authorised for security testing. Written permission was granted for all milestones. The techniques described here must never be used against any system without explicit written permission from its owner. All personal data shown in this report is synthetic lab data; where it resembles real personal information (e.g. national ID numbers), it has been masked as a matter of good reporting practice.

---

## 1. Executive Summary

Mediroza General Hospital engaged NetworkWalks to perform a black-box penetration test of its public web platform at `https://medirozahospital.com`. The objective was to determine whether an unauthenticated attacker on the public internet could reach confidential hospital data, and if so, to demonstrate the real-world impact.

The result is unambiguous: **an unauthenticated attacker can fully compromise the confidentiality of the hospital's most sensitive data without exploiting a single software bug.** Starting from nothing but the domain name, the test chained together a series of configuration and process failures to reach, in order:

1. **Confidential patient pathology reports** (protected health information / PHI), retrieved from a patient portal that exposed other patients' files.
2. **The plaintext contents of those reports**, recovered by defeating weak PDF passwords — two were trivial (`123456`, `password`) and the third fell to a short dictionary attack.
3. **A complete, unprotected database backup** (`mediroza_db_backup_2019.sql`) left on the public web server, containing every employee's name, personal email, phone number, **national ID number** and **monthly salary**, plus the hospital's full **shareholder register**.

The single most severe issue is the **publicly downloadable database backup**. On its own it constitutes a mass breach of staff personal data and corporate financial information. The chain that led to it — information leaked in `robots.txt`, a patient portal serving reports belonging to other people, weak file encryption, and an internal note left inside a PDF's metadata pointing at the backup's location — shows that the exposure is systemic rather than a one-off mistake.

**Business impact.** In a real engagement these findings would represent a reportable data breach under health-data and personal-information protection regulations (e.g. South Africa's POPIA), carrying regulatory penalties, mandatory patient and staff notification, legal liability, and severe reputational damage to a healthcare provider whose patients trust it with their most private information.

### Summary of findings

| # | Finding | Severity |
|---|---------|:--------:|
| F-01 | Publicly accessible database backup exposing staff PII, national IDs, salaries and shareholder data | **CRITICAL** |
| F-02 | Broken access control — patient portal discloses other patients' lab reports | **HIGH** |
| F-03 | Weak / guessable encryption passwords on confidential PDF reports | **HIGH** |
| F-04 | Sensitive internal paths disclosed via `robots.txt` | **MEDIUM** |
| F-05 | Internal information leaked in PDF document metadata (server path + staff username) | **MEDIUM** |
| F-06 | Server / technology information disclosure and missing DNSSEC | **LOW** |

**Overall posture:** The platform fails the most basic data-protection expectations for a healthcare provider. Remediation of F-01, F-02 and F-03 should be treated as emergency work.

---

## 2. Scope and Methodology

### 2.1 Scope

| Item | Detail |
|---|---|
| In-scope target | `https://medirozahospital.com` (and its resolved host `199.188.201.16`) |
| Engagement type | Full black-box — no credentials, source code or internal knowledge provided |
| Rules of engagement | Testing limited to the target domain. No social engineering. No denial-of-service. No testing outside the agreed scope. |
| Authorisation | Written authorisation granted by the client via NetworkWalks for all milestones. |

### 2.2 Methodology

The engagement followed a standard web-application penetration testing flow aligned with the PTES phases and the OWASP Testing Guide:

1. **Reconnaissance & footprinting** — identify the hosting, technology stack, WAF, DNS and any publicly exposed entry points.
2. **Enumeration** — map reachable paths and discover restricted or hidden areas.
3. **Exploitation / initial access** — reach restricted content and retrieve the confidential files.
4. **Post-exploitation & data extraction** — defeat file encryption and analyse what was recovered.
5. **Pivot to deeper exposure** — follow evidence from recovered artefacts to additional exposures on the server.
6. **Reporting** — document findings, rate risk and produce remediation guidance.

### 2.3 Tools used

| Tool | Purpose in this engagement |
|---|---|
| `wafw00f` | Web application firewall fingerprinting |
| `whois` | Domain registration / ownership intelligence |
| `nslookup` | DNS resolution of the target to its host IP |
| `dnsrecon` | DNS enumeration (attempted) |
| `whatweb` | Web technology fingerprinting (server, framework, headers) |
| `curl` | Manual HTTP requests, retrieval of `robots.txt` |
| Firefox | Manual browsing of the patient portal and retrieval of files |
| `qpdf` | Removing/decrypting PDF encryption once passwords were known |
| `exiftool` | PDF/document metadata analysis |
| NetworkWalks Hash Calculator + Password Cracker (dictionary attack lab) | Extracting the `$pdf$` hash and recovering the complex PDF password |
| AI assistant | Analysis of recovered data and report preparation (permitted under M3) |

### 2.4 Limitations

- Testing was time-boxed to 5 days and limited strictly to the authorised domain.
- No destructive testing, denial-of-service or social engineering was performed.
- The assessment focused on confidentiality exposures reachable by an unauthenticated external attacker; it is not an exhaustive audit of every component of the platform.

---

## 3. Findings and Proof of Exploitation

This section documents the full attack chain, mapped to the project milestones, with evidence for each step.

### 3.1 Reconnaissance

Enumeration began with passive and active fingerprinting of the target.

**WAF fingerprinting** showed the site sits behind a LiteSpeed web application firewall:

> `[+] The site https://medirozahospital.com is behind LiteSpeed (LiteSpeed Technologies) WAF.`

![WAF fingerprinting with wafw00f](evidence/01_wafw00f.png)

**Domain intelligence** (`whois`) identified the registrar (NameCheap), the NameCheap hosting name servers, and an unsigned DNSSEC configuration.

![WHOIS lookup](evidence/02_whois.png)

**Technology fingerprinting** (`whatweb`) and **DNS resolution** (`nslookup`) confirmed the host runs LiteSpeed on IP `199.188.201.16` and returned a `403 Forbidden` on the root with technology details leaked in the response headers (`X-Turbo-Charged-By`, `PoweredBy: LiteSpeed`).

![whatweb fingerprinting](evidence/04_whatweb.png)

![nslookup resolution](evidence/05_nslookup.png)

> **Note on tooling.** `dnsrecon` was initially run with the full URL rather than a bare domain and the `-d` flag, so it returned usage errors (see appendix screenshot). This did not affect the engagement, as DNS was resolved with `nslookup`. It is recorded here for transparency.

### 3.2 Finding F-04 — Sensitive paths disclosed via `robots.txt` *(MEDIUM)*

Retrieving `robots.txt` directly with `curl` revealed three "hidden" directories the site operators did not want indexed:

```
# robots.txt
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
Sitemap: https://medirozahospital.com/sitemap.xml
```

![robots.txt disclosure](evidence/06_robots.png)

`robots.txt` is a crawler directive, **not** an access control. By listing `/patient/`, `/staff/` and `/old/`, the file hands an attacker a map of exactly the areas most likely to contain sensitive content. Every subsequent finding in this report descends from these three paths.

### 3.3 Finding F-02 — Broken access control on the patient portal *(HIGH)*

Browsing to the `/patient/` area reached a patient portal page, **My lab reports**, at `/patient/portal.php`. Rather than showing only the authenticated user's own documents, the portal listed and served **three different patients'** pathology reports for download:

- Pathology Report — **S. Dlamini** — Lab Ref `LR-2024-1187` — 2024-11-04 — PDF (encrypted)
- Pathology Report — **P. Reddy** — Lab Ref `LR-2024-1192` — 2024-11-05 — PDF (encrypted)
- Pathology Report — **E. Thompson** — Lab Ref `LR-2024-1205` — 2024-11-06 — PDF (encrypted)

![Patient portal listing three patients' reports](evidence/10_patient_portal.png)

All three PDF files were downloaded successfully, satisfying **Milestone 1** (initial access + retrieval of 3 confidential patient reports). The portal relies on patients not being able to *see* other records, but exposes them directly — a classic broken-access-control / insecure-direct-object-reference weakness.

### 3.4 Finding F-03 — Weak encryption passwords on confidential PDFs *(HIGH)*

The three retrieved PDFs were password-protected (encrypted). Each was defeated, satisfying **Milestone 2**:

| File | Patient | Password recovered | Method |
|---|---|---|---|
| `patient_report_1.pdf` | S. Dlamini | `123456` | Common-password guess |
| `patient_report_2.pdf` | P. Reddy | `password` | Common-password guess |
| `patient_report_3.pdf` | E. Thompson | `!@#$%^&` | Dictionary attack on the `$pdf$` hash |

Two of the three files used passwords from the top of every common-password list. The third used a "complex-looking" keyboard-walk password (`!@#$%^&`) which nonetheless appears in standard wordlists and was recovered by hashing each candidate and matching it against the extracted `$pdf$` hash — the same technique John the Ripper / hashcat use.

![qpdf decrypting the reports](evidence/07_qpdf_decrypt.png)

![Dictionary attack recovering the complex password](evidence/15_password_crack.png)

Once the passwords were known, `qpdf --decrypt` produced fully readable copies. The recovered reports contained complete protected health information (PHI) — patient name, patient ID, date of birth, gender, referring doctor, specimen type and full clinical results:

- **Sipho Dlamini** (ID MG-P-10231) — Full Blood Count; White Cell Count flagged **HIGH**.
- **Priya Reddy** (ID MG-P-10244) — Lipid Profile; Total Cholesterol, LDL and Triglycerides flagged **HIGH**.
- **Emily Thompson** (ID MG-P-10258) — Haemoglobin, Ferritin and Vitamin D flagged **LOW**.

![Recovered report — Dlamini](evidence/11_report_dlamini.png)

![Recovered report — Reddy](evidence/12_report_reddy.png)

![Recovered report — Thompson](evidence/13_report_thompson.png)

### 3.5 Finding F-05 — Internal information leaked in PDF metadata *(MEDIUM)*

Following the Milestone 3 hint to "look beyond the obvious content — examine all file properties," the recovered PDFs were analysed with `exiftool`. The metadata exposed the internal CMS (`Mediroza CMS 1.4.2`) and, critically, a free-text **Comments** field in the third report left by an author identified as **`j.malik`** (the IT Systems Administrator):

> **Comments:** `DB backup moved to /old/ before site migration, do not delete`
> **Author:** `j.malik`

![exiftool metadata on reports 1 and 2](evidence/08_exif_r1_r2.png)

![exiftool reveals the internal comment pointing to the DB backup](evidence/09_exif_r3_comment.png)

This single comment — combined with the `/old/` path already disclosed by `robots.txt` — pointed directly at the most damaging exposure.

### 3.6 Finding F-01 — Publicly accessible database backup *(CRITICAL)*

Navigating to the path indicated by the metadata leak,
`https://medirozahospital.com/old/mediroza_db_backup_2019.sql`,
returned a **complete, unauthenticated, plaintext SQL database dump** rendered directly in the browser and available for download. This satisfies **Milestone 3** and represents the critical data exposure.

![Exposed SQL database backup served over the web](evidence/16_db_backup_exposed.png)

The backup's own header describes its contents:

```
-- Mediroza General Hospital - internal database backup
-- WARNING: contains confidential staff and shareholder records
```

The dump contained two highly sensitive tables:

- **`staff`** — 30 employees, each with full name, job title, department, personal email, phone number, **national ID number**, **monthly salary (ZAR)** and date joined.
- **`shareholders`** — the hospital's complete share register: 10 shareholders with shares held, ownership percentage and share class.

Full readable summaries of both tables are provided in **Appendix A** and **Appendix B**. National ID numbers are masked in this report; they were present in full, in cleartext, in the exposed file.

**Observations from the exposed data worth flagging to the client:**

- The backup header is dated **2019-08-27**, yet the `staff` table contains employees whose join dates are *after* that date — James Wilson (2019-09-02), Andile Mbeki (2019-11-05) and Linda Fourie (2020-02-10). The file is therefore either mislabelled or was updated after its stated backup date; in either case it is **current enough to be damaging**.
- Several staff hold **disproportionately large shareholdings relative to their roles** — e.g. a Network Engineer (R46,000/month) holding 10% and a Pharmacy Assistant (R26,000/month) holding 7%. This is not a security vulnerability, but it is an unusual governance signal the client may wish to review.

---

## 4. Risk Rating

Ratings reflect the likelihood of exploitation by an unauthenticated external attacker combined with business impact. All findings in the critical chain are trivially exploitable (no authentication, no special skill, standard tooling).

| # | Finding | Likelihood | Impact | **Rating** |
|---|---------|:---:|:---:|:---:|
| F-01 | Public database backup (staff PII, national IDs, salaries, shareholders) | High | Critical | **CRITICAL** |
| F-02 | Broken access control on patient portal (PHI of other patients) | High | High | **HIGH** |
| F-03 | Weak/guessable PDF encryption passwords | High | High | **HIGH** |
| F-04 | Sensitive paths disclosed in `robots.txt` | High | Medium | **MEDIUM** |
| F-05 | Internal path + username leaked in PDF metadata | Medium | Medium | **MEDIUM** |
| F-06 | Tech/version disclosure in headers; DNSSEC unsigned | Medium | Low | **LOW** |

**Justification highlights**

- **F-01 (CRITICAL):** No authentication required; a single URL yields a mass breach of employee personal data (including government identity numbers) and confidential corporate financial information. Directly reportable under data-protection law.
- **F-02 (HIGH):** Exposes regulated health data of patients other than the requester; high likelihood as it requires only normal browsing.
- **F-03 (HIGH):** Encryption is the last line of defence once files leak; passwords like `123456` and `password` provide effectively none. The "complex" third password fell in seconds to a wordlist.
- **F-04 / F-05 (MEDIUM):** Information-disclosure issues that do not breach data by themselves but materially accelerate and enable the critical findings.
- **F-06 (LOW):** Standard hardening gaps; useful to an attacker for targeting but not directly exposing data.

---

## 5. Recommendations and Remediation

### 5.1 Immediate (emergency — within 24–48 hours)

1. **Remove the exposed database backup.** Delete `mediroza_db_backup_2019.sql` and purge the entire `/old/` directory from the public web root immediately. Confirm it is not cached by the CDN/WAF.
2. **Treat this as a data breach.** Assume the staff PII, national IDs, salary data, shareholder register and the three patient reports are compromised. Invoke the incident-response and breach-notification process (patients, staff, and the relevant regulator as required by law, e.g. POPIA / the Information Regulator).
3. **Rotate exposed secrets.** Any credentials, API keys or tokens present in the backup must be rotated. Staff whose national ID numbers were exposed should be advised on identity-theft monitoring.
4. **Lock down the patient portal.** Take the portal offline or restrict it until access control is fixed, so no further patient reports leak while longer-term fixes are built.

### 5.2 Short term (within 2 weeks)

5. **Fix broken access control (F-02).** Enforce server-side authorisation so each authenticated patient can retrieve **only their own** documents. Validate ownership on every file request; never rely on obscurity or on hiding links in the UI.
6. **Stop relying on `robots.txt` for security (F-04).** Remove sensitive directories from `robots.txt`. Protect them with real authentication/authorisation and server-side access controls instead. Disable directory listing/indexing site-wide.
7. **Enforce strong file encryption (F-03).** Stop using weak, shared or human-chosen passwords for confidential documents. Deliver reports through the authenticated portal over TLS rather than as password-protected email attachments; if file passwords are unavoidable, generate long random per-file passwords delivered out-of-band.
8. **Strip document metadata (F-05).** Sanitise all generated PDFs to remove author names, internal comments, software versions and file paths before they are published or delivered.

### 5.3 Medium term (within 1–3 months)

9. **Harden the server (F-06).** Suppress server/version banners and unnecessary response headers; sign DNS with DNSSEC; review WAF rules to block access to backup/source file extensions (`.sql`, `.bak`, `.zip`, `.old`, etc.).
10. **Implement a secure backup process.** Backups must never reside in the web root. Store them in access-controlled, encrypted storage off the public server, with retention and secure-deletion policies.
11. **Introduce a secure software development lifecycle.** Add access-control and data-handling requirements, code review, and a pre-release checklist that includes "no backups/secrets/metadata in the web root."
12. **Schedule regular testing.** Re-test after remediation, and adopt periodic penetration testing and automated scanning, especially for a provider handling health and identity data.

---

## 6. Conclusion

An external attacker with no credentials was able to move from a bare domain name to a full breach of patient health records, staff personal and financial data, and the hospital's shareholder register — in a single short engagement, using only standard tooling. None of the steps required a software exploit; every one of them stemmed from configuration, access-control and data-handling failures. The exposed database backup (F-01) alone is a critical, legally reportable incident.

The good news is that the root causes are well understood and fixable. Removing the backup, fixing portal authorisation, and ending reliance on weak file passwords and `robots.txt` as "security" would eliminate the entire critical chain demonstrated here.

---

## Appendix A — Exposed staff salary data

Recovered from `mediroza_db_backup_2019.sql` (`staff` table). National ID numbers were present in cleartext in the source file and are **omitted here** as a reporting-hygiene measure.

| # | Name | Job title | Department | Monthly salary (ZAR) |
|---|------|-----------|------------|---------------------:|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | 96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | 46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 |
| 25 | David Smith | Facilities Manager | Operations | 52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29,000 |
| 27 | James Wilson | Security Supervisor | Operations | 27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | 19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21,000 |
| | **Total (30 staff)** | | | **2,027,000** |

## Appendix B — Exposed shareholder register

Recovered from `mediroza_db_backup_2019.sql` (`shareholders` table).

| # | Shareholder | Shares held | Share % | Class | Also on staff as |
|---|-------------|------------:|--------:|-------|------------------|
| 1 | Dr. Rajesh Naidoo | 180,000 | 18.00 | Ordinary | Chief Pathologist |
| 2 | Cedar Health Holdings (Pty) Ltd | 150,000 | 15.00 | Ordinary | Not staff (company) |
| 3 | Dr. Johan van der Merwe | 120,000 | 12.00 | Ordinary | Medical Director |
| 4 | Reddy Family Trust | 110,000 | 11.00 | Ordinary | Not staff (trust) |
| 5 | Thabo Molefe | 100,000 | 10.00 | Ordinary | Network Engineer |
| 6 | Sarah Botha | 90,000 | 9.00 | Ordinary | Chief Financial Officer |
| 7 | Dr. Ahmed Kara | 80,000 | 8.00 | Preferential | Consultant Physician |
| 8 | Naledi Zulu | 70,000 | 7.00 | Ordinary | Pharmacy Assistant |
| 9 | Michael Roberts | 60,000 | 6.00 | Ordinary | HR Director |
| 10 | Dr. Vikram Chetty | 40,000 | 4.00 | Preferential | Anaesthetist |
| | **Total** | **1,000,000** | **100.00** | | |

## Appendix C — Attack chain at a glance

```
Domain only
   │  recon (wafw00f, whois, whatweb, nslookup)
   ▼
robots.txt  ──►  discloses /patient/  /staff/  /old/      [F-04 MEDIUM]
   │
   ├──►  /patient/portal.php  ──►  3 patients' reports served   [F-02 HIGH]  → Milestone 1
   │              │
   │              ▼
   │        weak PDF passwords (123456 / password / !@#$%^&)    [F-03 HIGH]  → Milestone 2
   │              │
   │              ▼
   │        PDF metadata comment by j.malik:
   │        "DB backup moved to /old/..."                       [F-05 MEDIUM]
   │              │
   └──────────────┴──►  /old/mediroza_db_backup_2019.sql
                        full DB dump: staff PII, national IDs,
                        salaries, shareholder register          [F-01 CRITICAL] → Milestone 3
```

## Appendix D — Additional reconnaissance evidence

![dnsrecon usage output](evidence/03_dnsrecon.png)

---

*End of report. Prepared for the NetworkWalks Week 4 project. Target authorised for testing; techniques must not be used without explicit written permission.*

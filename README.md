# 🏥 Mediroza General Hospital — Black-Box Penetration Test (NetworkWalks Week 4)

> ⚠️ **Authorised lab engagement.** This assessment was carried out in a controlled **NetworkWalks** training environment against a target explicitly authorised for security testing. All data is synthetic. **Never use these techniques against any system without explicit written permission.**

A 5-day black-box web application penetration test in which an **unauthenticated external attacker** goes from *nothing but a domain name* to a **full breach of patient health records, staff PII and the hospital's shareholder register** — without using a single software exploit. Every step came from configuration, access-control and data-handling failures.

**Overall risk rating: 🔴 CRITICAL**

---

## 📄 Full report

- **[Mediroza_Week4_Penetration_Test_Report.pdf](./Mediroza_Week4_Penetration_Test_Report.pdf)** — complete professional report with embedded evidence (submission copy)
- **[Mediroza_Week4_Penetration_Test_Report.md](./Mediroza_Week4_Penetration_Test_Report.md)** — markdown source

---

## 🎯 Engagement at a glance

| | |
|---|---|
| **Target** | `https://medirozahospital.com` (→ `199.188.201.16`, LiteSpeed) |
| **Type** | Black-box web application penetration test |
| **Methodology** | Recon → enumeration → initial access → data extraction → pivot → reporting (PTES / OWASP) |
| **Result** | Critical mass data exposure, no auth required |

## 🧰 Tools used

`wafw00f` · `whois` · `nslookup` · `dnsrecon` · `whatweb` · `curl` · Firefox · `qpdf` · `exiftool` · dictionary password cracker

## 🔗 The attack chain

```
Domain only
   │  recon (wafw00f · whois · whatweb · nslookup)
   ▼
robots.txt  ──►  leaks /patient/  /staff/  /old/            [F-04 · MEDIUM]
   │
   ├─► /patient/portal.php  serves 3 patients' lab reports  [F-02 · HIGH]  (Milestone 1)
   │        │
   │        ▼
   │   weak PDF passwords: 123456 · password · !@#$%^&       [F-03 · HIGH]  (Milestone 2)
   │        │
   │        ▼
   │   PDF metadata comment (j.malik):
   │   "DB backup moved to /old/..."                         [F-05 · MEDIUM]
   │        │
   └────────┴─► /old/mediroza_db_backup_2019.sql
               full DB dump — staff PII, national IDs,
               salaries, shareholder register                [F-01 · CRITICAL] (Milestone 3)
```

## 🧪 Findings summary

| # | Finding | Severity |
|---|---------|:--------:|
| F-01 | Publicly accessible database backup (staff PII, national IDs, salaries, shareholders) | 🔴 **Critical** |
| F-02 | Broken access control — patient portal discloses other patients' lab reports | 🟠 **High** |
| F-03 | Weak / guessable PDF encryption passwords | 🟠 **High** |
| F-04 | Sensitive paths disclosed via `robots.txt` | 🟡 **Medium** |
| F-05 | Internal path + staff username leaked in PDF metadata | 🟡 **Medium** |
| F-06 | Server/tech version disclosure; DNSSEC unsigned | 🟢 **Low** |

## ✅ Milestones completed

- [x] **M1 – Initial Access:** retrieved 3 confidential patient PDF reports via the exposed portal
- [x] **M2 – Data Extraction:** cracked encryption on all 3 PDFs (2 common passwords + 1 dictionary attack)
- [x] **M3 – Critical Data Exposure:** found the public SQL backup via PDF metadata → recovered staff salaries & shareholder register
- [x] **M4 – Report:** this professional penetration testing report

## 🛠️ Top remediations

1. **Delete the public DB backup** and purge `/old/`; treat as a reportable data breach (rotate secrets, notify).
2. **Fix portal authorisation** so patients can only ever access their *own* files.
3. **Stop relying on `robots.txt`** as access control; enforce real server-side authz and disable directory indexing.
4. **Use strong, random per-file encryption**; deliver reports through the authenticated portal over TLS.
5. **Strip document metadata** before any file is published; harden server banners and sign DNS (DNSSEC).

## 🖼️ Evidence

Proof-of-exploitation screenshots live in [`/evidence`](./evidence). They are embedded inline throughout the full report.

---

### 📁 Repository layout

```
.
├── README.md
├── Mediroza_Week4_Penetration_Test_Report.pdf
├── Mediroza_Week4_Penetration_Test_Report.md
└── evidence/
    ├── 01_wafw00f.png ... 16_db_backup_exposed.png
```

---

# 👤 Author

**Prince Odinakachi Onyeoziri** 
**Cybersecurity Intern B084**
Github [@vindicatedprince](https://github.com/vindicatedprince)
LinkedIn: [https://www.linkedin.com/in/onyeoziri-prince](https://www.linkedin.com/in/onyeoziri-prince-b4387a348/))


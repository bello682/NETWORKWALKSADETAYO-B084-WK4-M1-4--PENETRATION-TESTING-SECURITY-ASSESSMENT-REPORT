# PENETRATION TESTING & SECURITY ASSESSMENT REPORT

### Web Application & Data Exposure Review

**W4-FINAL | CYBERSECURITY | NETWORKWALKS**

| Field                                           | Detail                                                                            |
| ----------------------------------------------- | --------------------------------------------------------------------------------- |
| **Pentester Name (Cybersecurity Professional)** | **BELLO ADETAYO OLAMIJI**                                                         |
| **Program/Batch**                               | B084-Networkwalks                                                                 |
| **Date**                                        | 07 December 2026                                                                  |
| **Project / Target**                            | Mediroza General Hospital Lab (`medirozahospital.com`)                            |
| **Permission secured from client?**             | Yes (Authorized lab environment)                                                  |
| **Focus Areas**                                 | Reconnaissance, Input/Auth Hardening, File Encryption, & Data Exposure Prevention |

# 1. Liability Disclaimer

I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purpose only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

# 2. Introduction

This report documents the security assessment of the Mediroza General Hospital internship lab environment (`medirozahospital.com`). It outlines initial reconnaissance findings, common web and file-security risk categories, and defensive remediation steps to protect sensitive healthcare and organizational data.

# 3. Tools Used

The table below lists each tool used during the assessment and its purpose.

| Tool             | Purpose                                                                |
| ---------------- | ---------------------------------------------------------------------- |
| Kali Linux       | Operating system used for security testing and analysis                |
| `curl`           | Fetch HTTP responses and inspect public files such as `robots.txt`     |
| Browser DevTools | Inspect page behavior, network traffic, and client-side responses      |
| Hash / Audit CLI | Analyze password strength and document/hash protection concepts in lab |

# 4. Assessment Overview & Observations

## 4.1 Reconnaissance & Exposed Paths

Initial reconnaissance using `curl` against `https://medirozahospital.com/robots.txt` revealed disallowed path entries (such as `/patient/`, `/staff/`, and `/old/`) along with a sitemap reference. While `robots.txt` is meant for search engine crawlers rather than access control, listing sensitive or legacy directories can highlight areas that require strict server-side authentication and access restrictions.

## 4.2 Authentication & Input Handling

Testing authentication endpoints during the lab highlighted the importance of strict server-side validation, parameterized queries, and strong credential policies. Applications that concatenate user input directly into queries or rely on weak/predictable credentials are vulnerable to unauthorized access.

## 4.3 Encrypted Files & Data Exposure

Protected documents and backup archives in web directories require proper access controls, strong encryption/passphrases, and removal of unauthenticated backup files from public web roots.

# 5. Risk Analysis / Impact

| **\#** | **Risk Category**                     | **Observation Summary**                                                     | **Potential Impact**                                                 | **Risk Level** |
| ------ | ------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------- |
| 1      | Sensitive Data & Backup Exposure      | Publicly reachable backup or restricted path references identified in recon | Exposure of confidential records if access controls are missing      | **● Critical** |
| 2      | Weak Authentication / Input Flaws     | Insufficient input sanitization or weak password policies on login flows    | Unauthorized account access or data disclosure                       | **● High**     |
| 3      | Weak Passphrases on Protected Files   | Predictable or short passwords used on encrypted files                      | Faster offline guessing or dictionary recovery of protected archives | **● Medium**   |
| 4      | Information Disclosure (`robots.txt`) | Sensitive directory paths listed in public crawler rules                    | Gives insight into application structure and legacy/admin areas      | **● Low**      |

**Risk level key:** ● Critical ● High ● Medium ● Low

# 6. Recommendations & Remediation

1. **Remove Backups & Restrict Sensitive Directories**  
   Never store SQL dumps or internal backups under publicly accessible web directories (such as `/old/`). Enforce authentication and role-based access control on all sensitive routes.
2. **Use Parameterized Queries & Strong Auth**  
   Always use prepared statements/parameterized queries or safe ORM methods, enforce strong password policies, and implement rate limiting/account protection on login endpoints.
3. **Enforce Strong Encryption & Key/Password Hygiene**  
   Use strong encryption standards and long, complex passphrases rather than simple numeric or dictionary passwords for sensitive files.
4. **Harden Server & Crawler Configuration**  
   Keep `robots.txt` minimal, disable directory listing, and ensure sensitive endpoints return proper authorization errors (`401`/`403`) rather than exposing data.

# 7. Conclusion

This Week 4 lab exercise reinforced how surface reconnaissance, weak input/authentication controls, and exposed files or weak passwords can lead to serious data exposure if not properly secured. Applying defense-in-depth—proper access control, parameterized queries, strong passphrases, and clean server configurations—is essential to protecting sensitive records.

# 8. Evidences Collected

_Add your lab screenshots to your repository folder and update the paths below:_

![Robots.txt Reconnaissance](images/01-robots-txt.png)

![Lab Evidence 2](images/02-lab-evidence.png)
![Lab Evidence 2](images/patient-login-bypassed-and-logged-in.png)

![Lab Evidence 3](images/001-lab-evidence.png)
![Lab Evidence 3](images/002-lab-evidence.png)
![Lab Evidence 3](images/003-lab-evidence.png)
![Lab Evidence 3](images/file-cracker.png)

![Lab Evidence 4](images/04-lab-evidence.png)

-End-

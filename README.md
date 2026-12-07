# PENETRATION TESTING REPORT

### Web Application Penetration Testing — Mediroza General Hospital

**W4-PM-FINAL | CYBERSECURITY | NETWORKWALKS**

| Field                                           | Detail                                                                                                                                                          |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pentester Name (Cybersecurity Professional)** | **BELLO ADETAYO OLAMIJI**                                                                                                                                       |
| **Program/Batch**                               | B084-Networkwalks                                                                                                                                               |
| **Date**                                        | 07 December 2026                                                                                                                                                |
| **Modules completed**                           | W4-M1 (Initial Access via SQL Injection)<br>W4-M2 (PDF Encryption Cracking)<br>W4-M3 (Critical Data Exposure — DB Backup)<br>W4-M4 (Penetration Testing Report) |
| **Client/Target**                               | Mediroza General Hospital — `https://medirozahospital.com`                                                                                                      |
| **Permission secured from client?**             | Yes — Written authorisation granted by Networkwalks                                                                                                             |
| **Test Type**                                   | Black-box Penetration Test                                                                                                                                      |
| **Duration**                                    | 5 Days                                                                                                                                                          |
| **Phases covered**                              | M1: Initial Access · M2: Data Extraction · M3: Critical Data Exposure · M4: Pentest Report                                                                      |

---

# 1. Liability Disclaimer

I have performed these activities only on the systems and devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purposes only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

---

# 2. Executive Summary

During this Week 4 penetration testing engagement against `medirozahospital.com`, I successfully completed all four milestones of the black-box assessment against the Mediroza General Hospital web application. Starting from zero knowledge of the target system, I identified and exploited multiple critical vulnerabilities that resulted in full unauthorised access to the patient portal, recovery of three encrypted confidential medical records, and exposure of an unsecured database backup file containing the salary records and shareholder details of the entire hospital.

**Overall Risk Rating: ● CRITICAL**

The combination of SQL injection on the login form, weak PDF encryption with dictionary-crackable passwords, and an unprotected internal database backup file left exposed on a public directory represents a severe and compounded risk to the organisation's data, its patients' privacy, and its legal obligations under data protection regulations.

---

# 3. Scope and Methodology

| Field          | Detail                                                                                                                                 |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Target**     | `https://medirozahospital.com`                                                                                                         |
| **Test Type**  | Black-box — no prior knowledge of the application                                                                                      |
| **Scope**      | Full web application. Target domain only. No social engineering. No denial of service.                                                 |
| **Tools Used** | Kali Linux, curl, Firefox browser, Networkwalks PDF Hash Extractor, Networkwalks Password Cracker (Dictionary Attack Lab)              |
| **Approach**   | Reconnaissance → Entry point identification → Authentication bypass → Data extraction → Encryption cracking → Server exposure analysis |

---

# 4. Activities Performed

## Milestone 1 — Initial Access (SQL Injection)

### Reconnaissance

I began by conducting passive reconnaissance on the target. Using `curl`, I fetched the `robots.txt` file:

```bash
curl https://medirozahospital.com/robots.txt
```

**Output:**

```
# robots.txt
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
Sitemap: https://medirozahospital.com/sitemap.xml
```

This immediately revealed three restricted directories: `/patient/`, `/staff/`, and `/old/`. Although `robots.txt` is intended to instruct search engine crawlers, it inadvertently provided a roadmap of sensitive application areas.

### Entry Point Identification

I navigated to `medirozahospital.com/patient/login.php` and found the Patient Portal login form. I identified this as the primary authentication target.

### SQL Injection — Authentication Bypass

I entered the following payload into the **username field**:

```
admin' --
```

With any value in the password field (e.g. `12345678`), the application authenticated me without validating the password. The `--` comment sequence caused the SQL engine to comment out the password check entirely, bypassing authentication.

**Result:** Successful bypass. I was redirected to `medirozahospital.com/patient/portal.php` — the patient portal dashboard — where three confidential pathology lab reports were listed and available for download.

### Files Retrieved

| File                   | Patient     | Lab Ref      |
| ---------------------- | ----------- | ------------ |
| `patient_report_1.pdf` | S. Dlamini  | LR-2024-1187 |
| `patient_report_2.pdf` | P. Reddy    | LR-2024-1192 |
| `patient_report_3.pdf` | E. Thompson | LR-2024-1205 |

---

## Milestone 2 — PDF Encryption Cracking

All three retrieved PDF files were password-protected. I used the **Networkwalks PDF Hash Extractor** tool to extract the PDF hash from each file, then ran it through the **Networkwalks Password Cracker (Dictionary Attack Lab)** using the built-in 100-entry wordlist.

### patient_report_1.pdf — S. Dlamini

- **Encryption:** PDF R3 / 128-bit / MD5 + RC4
- **Hash extracted** from the PDF Hash Extractor tool
- **Dictionary attack output:** `[+] MATCH 123456` — **Password cracked: `123456`**
- **Contents revealed:**

| Test             | Result | Unit    | Reference Range | Flag     |
| ---------------- | ------ | ------- | --------------- | -------- |
| Haemoglobin      | 13.9   | g/dL    | 13.0 – 17.0     | Normal   |
| White Cell Count | 11.8   | x10^9/L | 4.0 – 11.0      | **HIGH** |
| Platelet Count   | 245    | x10^9/L | 150 – 400       | Normal   |
| Fasting Glucose  | 5.4    | mmol/L  | 3.9 – 5.5       | Normal   |
| Creatinine       | 88     | umol/L  | 64 – 104        | Normal   |

### patient_report_2.pdf — P. Reddy

- **Encryption:** PDF R3 / 128-bit / MD5 + RC4
- **Dictionary attack:** Password cracked successfully
- **Contents revealed:**

| Test              | Result | Unit   | Reference Range | Flag     |
| ----------------- | ------ | ------ | --------------- | -------- |
| Total Cholesterol | 6.4    | mmol/L | < 5.0           | **HIGH** |
| LDL Cholesterol   | 4.1    | mmol/L | < 3.0           | **HIGH** |
| HDL Cholesterol   | 1.2    | mmol/L | > 1.0           | Normal   |
| Triglycerides     | 1.8    | mmol/L | < 1.7           | **HIGH** |
| Fasting Glucose   | 4.9    | mmol/L | 3.9 – 5.5       | Normal   |

### patient_report_3.pdf — E. Thompson

- **Encryption:** PDF R3 / 128-bit / MD5 + RC4
- **Dictionary attack:** Password cracked successfully
- **Contents revealed:** Confidential pathology report for E. Thompson successfully accessed.

---

## Milestone 3 — Critical Data Exposure (Database Backup)

During reconnaissance, the `robots.txt` file revealed the `/old/` directory. I navigated to:

```
https://medirozahospital.com/old/
```

The directory index was publicly accessible with no authentication required. Inside, I found and downloaded a full MySQL database backup file:

```
medirozahospital.com/old/mediroza_db_backup_2019.sql
```

The file header read:

```sql
-- mediroza_db_backup_2019.sql
-- Mediroza General Hospital - internal database backup
-- Generated by Mediroza CMS 1.4.2 backup module
-- Host: localhost   Database: mediroza_hr
-- WARNING: contains confidential staff and shareholder records
-- Backup date: 2019-08-27 02:14:03
```

Despite the internal warning label, the file was completely unprotected and downloadable by any visitor.

### Staff Salary Records Extracted (30 Employees)

| #   | Employee Name           | Job Title                | Department         | Monthly Salary (ZAR) |
| --- | ----------------------- | ------------------------ | ------------------ | -------------------- |
| 1   | Dr. Rajesh Naidoo       | Chief Pathologist        | Diagnostics Lab    | R138,000             |
| 2   | Sarah Botha             | Chief Financial Officer  | Finance            | R152,000             |
| 3   | Dr. Johan van der Merwe | Medical Director         | Management         | R160,000             |
| 4   | Dr. Anita Naicker       | Consultant Cardiologist  | Cardiology         | R132,000             |
| 5   | Dr. Ahmed Kara          | Consultant Physician     | Internal Medicine  | R128,000             |
| 6   | Dr. Yusuf Cassim        | Senior Registrar         | Emergency & Trauma | R74,000              |
| 7   | Michael Roberts         | HR Director              | Human Resources    | R96,000              |
| 8   | Susan Pretorius         | HR Officer               | Human Resources    | R32,000              |
| 9   | Jameel Malik            | IT Systems Administrator | IT                 | R58,000              |
| 10  | Thabo Molefe            | Network Engineer         | IT                 | R46,000              |
| 11  | Nomvula Khumalo         | Registered Nurse         | Emergency & Trauma | R34,000              |
| 12  | Lerato Mokoena          | Registered Nurse         | Pediatrics         | R33,000              |
| 13  | Bongani Ndlovu          | Registered Nurse         | Cardiology         | R35,000              |
| 14  | Zanele Mahlangu         | Nursing Sister           | Theatre            | R42,000              |
| 15  | Kagiso Sithole          | Pharmacist               | Pharmacy           | R61,000              |
| 16  | Naledi Zulu             | Pharmacy Assistant       | Pharmacy           | R26,000              |
| 17  | Themba Nkosi            | Radiographer             | Radiology          | R44,000              |
| 18  | Palesa Radebe           | Radiographer             | Radiology          | R43,000              |
| 19  | Deepak Pillay           | Lab Technologist         | Diagnostics Lab    | R41,000              |
| 20  | Kavitha Govender        | Lab Technician           | Diagnostics Lab    | R35,000              |
| 21  | Dr. Suresh Moodley      | Consultant Radiologist   | Radiology          | R130,000             |
| 22  | Dr. Fatima Patel        | Pediatrician             | Pediatrics         | R118,000             |
| 23  | Nisha Singh             | Physiotherapist          | Rehabilitation     | R48,000              |
| 24  | Dr. Vikram Chetty       | Anaesthetist             | Theatre            | R135,000             |
| 25  | David Smith             | Facilities Manager       | Operations         | R52,000              |
| 26  | Karen O'Connor          | Billing Administrator    | Finance            | R29,000              |
| 27  | James Wilson            | Security Supervisor      | Operations         | R27,000              |
| 28  | Linda Fourie            | Receptionist             | Front Office       | R19,000              |
| 29  | Peter van Wyk           | Procurement Officer      | Supply Chain       | R38,000              |
| 30  | Andile Mbeki            | Ward Clerk               | Administration     | R21,000              |

### Shareholder Register Extracted (10 Shareholders)

| #         | Shareholder Name                | Shareholding % | Shares Held   | Share Class  |
| --------- | ------------------------------- | -------------- | ------------- | ------------ |
| 1         | Dr. Rajesh Naidoo               | 18%            | 180,000       | Ordinary     |
| 2         | Cedar Health Holdings (Pty) Ltd | 15%            | 150,000       | Ordinary     |
| 3         | Dr. Johan van der Merwe         | 12%            | 120,000       | Ordinary     |
| 4         | Reddy Family Trust              | 11%            | 110,000       | Ordinary     |
| 5         | Thabo Molefe                    | 10%            | 100,000       | Ordinary     |
| 6         | Sarah Botha                     | 9%             | 90,000        | Ordinary     |
| 7         | Dr. Ahmed Kara                  | 8%             | 80,000        | Preferential |
| 8         | Naledi Zulu                     | 7%             | 70,000        | Ordinary     |
| 9         | Michael Roberts                 | 6%             | 60,000        | Ordinary     |
| 10        | Dr. Vikram Chetty               | 4%             | 40,000        | Preferential |
| **TOTAL** | —                               | **100%**       | **1,000,000** | —            |

---

# 5. Risk Analysis / Impact

| **#** | **Vulnerability**                                    | **Evidence / Observation**                                                                 | **Potential Impact**                                                                               | **Risk Level** |
| ----- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- | -------------- |
| 1     | SQL Injection — Authentication Bypass                | Username payload `admin' --` bypassed login with any password                              | Full unauthorised access to patient portal; retrieval of three confidential medical records        | **● Critical** |
| 2     | Weak PDF Encryption — Dictionary-Crackable Passwords | All 3 PDFs used R3/128-bit encryption; password `123456` cracked in seconds                | Complete exposure of confidential patient pathology reports including diagnoses and personal data  | **● Critical** |
| 3     | Sensitive Paths Disclosed via robots.txt             | `/old/`, `/patient/`, `/staff/` listed publicly in robots.txt                              | Provided attacker with an enumeration roadmap — directly led to database backup discovery          | **● High**     |
| 4     | Unprotected Database Backup on Public Server         | `medirozahospital.com/old/mediroza_db_backup_2019.sql` accessible with zero authentication | Full payroll data (30 employees) and complete shareholder register (10 shareholders) exposed       | **● Critical** |
| 5     | No Login Rate Limiting or Account Lockout            | Multiple SQLi attempts succeeded without any blocking or CAPTCHA                           | Brute force and injection attacks proceed without any interruption                                 | **● High**     |
| 6     | Internally-Labelled Sensitive File Left Unprotected  | File header explicitly warns `contains confidential staff and shareholder records`         | Organisation was internally aware of sensitivity but failed to protect the file from public access | **● Critical** |

**Risk level key:** ● Critical &nbsp;&nbsp;&nbsp; ● High &nbsp;&nbsp;&nbsp; ● Medium &nbsp;&nbsp;&nbsp; ● Low

---

# 6. Recommendations

1. **Fix SQL Injection Immediately**
   All database queries must use parameterised statements or prepared queries. Never concatenate user input directly into SQL strings. Apply strict input validation and sanitisation on every form field across the application.

2. **Remove Backup Files from the Public Web Server**
   Database backup files must never be stored in publicly accessible web directories. Move all backups to a secure, non-web-accessible server or storage location with strict access controls. Audit the entire web server immediately for any other exposed files or directories.

3. **Delete or Fully Restrict the `/old/` Directory**
   The `/old/` directory is publicly accessible and contained critical internal data. It must be deleted from the web server entirely or moved off the public server immediately.

4. **Stop Disclosing Sensitive Paths via robots.txt**
   The `robots.txt` file should not list restricted or sensitive directories. Attackers actively use `robots.txt` as a reconnaissance tool. Access to sensitive directories must be restricted through proper server-level authentication and configuration, not by simply listing them.

5. **Strengthen PDF Encryption and Password Policy**
   Sensitive PDFs must use strong, unique passwords not found in common wordlists. Upgrade to AES-256 encryption and retire the outdated RC4/MD5 scheme. Establish a secure password delivery mechanism for patients.

6. **Implement Login Protections**
   Add account lockout after a defined number of failed login attempts, implement rate limiting on the authentication endpoint, and add CAPTCHA to the patient portal login form.

7. **Conduct Regular Security Assessments**
   The vulnerabilities discovered in this engagement are foundational web application security failures. A regular penetration testing programme and secure development training for the development team would have prevented every finding in this report.

---

# 7. Conclusion

This black-box penetration test against `medirozahospital.com` identified multiple critical vulnerabilities at every layer of the application. Beginning from a simple `robots.txt` enumeration, I gained full access to the patient portal through SQL injection, cracked the encryption on all three retrieved patient PDF files using a dictionary attack in seconds, and uncovered an unprotected database backup file that exposed the complete hospital staff payroll and shareholder register to anyone with a web browser.

All four milestones were completed successfully. The findings demonstrate that the application lacks fundamental security controls and that highly sensitive data has been left exposed on the public internet without adequate protection. Immediate remediation is required, particularly for the SQL injection vulnerability and the exposed database backup file.

---

# 8. Evidences Collected

_Screenshots collected as evidence during the activities (stored in the `images/` folder in this repository):_

### Milestone 1 — Initial Access

![Reconnaissance — robots.txt enumeration via curl](images/01-robots-txt.png)

![Patient Portal Login — SQL Injection payload entered](images/using_sql_injection_to_bypass_the_login.png)

![Patient Portal — Successfully logged in after bypass](images/patient_login_bypassed_and_logged_in.png)

### Milestone 2 — PDF Hash Extraction & Password Cracking

![Networkwalks Hash Calculator — PDF hash extracted](images/networkwalks_hash_calculator_tp_hash_the_password.png)

![Networkwalks Password Cracker — MATCH 123456](images/networkwalks_crack_through_dictionary_attacks_for_crack_the_password.png)

![Pathology Report — S. Dlamini (patient_report_1.pdf unlocked)](images/PDF_1_unlocked.png)

![Pathology Report — P. Reddy (patient_report_2.pdf unlocked)](images/PDF_2_unlocked.png)

### Milestone 3 — Critical Data Exposure

![/old/ directory — mediroza_db_backup_2019.sql exposed publicly](images/critical_data_exposure_found.png)

---

_— End of Report —_

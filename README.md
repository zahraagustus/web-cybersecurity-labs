# Bootcamp Cybersecurity November 2026

Dokumentasi praktik keamanan aplikasi web, pengujian kerentanan (*OWASP Top 10*), inspeksi lalu lintas HTTP, penyusunan laporan celah keamanan (*bug report*), dan penyelesaian tantangan *Capture The Flag* (CTF) dari program **Bootcamp Cybersecurity for Web Application Security** yang diselenggarakan oleh **Nusacodes**.

---

## Kurikulum & Dokumentasi Lab

### Week 01

#### Pertemuan 1: Fundamental Cybersecurity & Web Security
* **Materi Silabus:**
  * Pengantar *Cybersecurity* & *landscape* serangan siber saat ini
  * Konsep *CIA Triad* (*Confidentiality*, *Integrity*, *Availability*)
  * Cara *hacker* menyerang *website*
  * Struktur dasar *web application* (*Client*, *Server*, *Database*)
  * Konsep *Attack Surface*
* **Dokumentasi Praktik & Hasil Lab:**
  1. **Setup Lingkungan Lab DVWA (Docker):**
     * Mengunduh dan menjalankan kontainer resmi `vulnerables/web-dvwa` melalui Windows Command Prompt dengan *port mapping* `88:80`:
       ```bash
       docker pull vulnerables/web-dvwa
       docker run --rm -it -p 88:80 vulnerables/web-dvwa
       ```
     * Melakukan autentikasi awal (`admin`) dan menurunkan tingkat keamanan (**DVWA Security**) dari *Impossible* menjadi **Low**.
  2. **Inspeksi HTTP Traffic & Cookie Security (Browser DevTools):**

     | Parameter Observasi | Website 1: Detik.com | Website 2: Wikipedia (`id.wikipedia.org`) |
     | :--- | :--- | :--- |
     | **Protokol** | HTTPS | HTTPS |
     | **Total Requests (Refresh)** | 594 requests | 40 requests |
     | **Contoh Status Code** | `302` (Redirect) | `304` (Not Modified) |
     | **Contoh Cookie** | `_dtma` | `GeoIP`, `WMF...` |
     | **Flag `HttpOnly` pada Session Cookie** | Tidak ditemukan pada cookie yang diamati (`_dtma` tidak memiliki flag `HttpOnly`) | **Ya** — terdapat atribut `HttpOnly` pada cookie sesi berawalan `WMF` |
     | **Header Respons Menarik** | `Access-Control-Allow-Origin: *` | `Cache-Control: private, s-maxage=0, max-age=0, must-revalidate` |

     * *Catatan:* Perbedaan jumlah permintaan (**594** vs **40 requests**) dipengaruhi aset pihak ketiga serta mekanisme *caching* (`304 Not Modified`), sedangkan atribut **`HttpOnly`** melindungi cookie sesi dari akses JavaScript di sisi klien (*mitigasi pencurian sesi via XSS*).
  3. **Ringkasan Konsep Fundamental:** *CIA Triad* (*Confidentiality*, *Integrity*, *Availability*), arsitektur 3 lapis (*Client*, *Server*, *Database*), metode login `POST`, status `404`, pengenal sesi `PHPSESSID`, *Attack Surface*, dan tahap awal serangan (*Reconnaissance*).
  4. **Studi Kasus Awal — Kebocoran Data Bank Syariah Indonesia (BSI) 2023:** Analisis dugaan eksfiltrasi data (~1,5 TB dan 15 juta data pengguna/kredensial) serta indikasi serangan *ransomware* LockBit ditinjau dari aspek *Availability* layanan transaksi, *Confidentiality* data pribadi, serta dampak finansial, reputasi, dan kepatuhan hukum ([CNN Indonesia](https://www.cnnindonesia.com/teknologi/20231231054937-192-1043657/daftar-dugaan-kebocoran-data-2023-termasuk-data-pemilih-dan-bank)).

#### Pertemuan 2: OWASP Top 10 Overview
* **Materi Silabus:**
  * *Broken Access Control*
  * *Cryptographic Failures*
  * *Injection*
  * *Insecure Design*
  * *Security Misconfiguration*
  * *Vulnerable Components*
  * *Identification & Authentication Failures*
  * *Software & Data Integrity Failures*
  * *Security Logging Failures*
  * *Server Side Request Forgery (SSRF)*
* **Dokumentasi Praktik & Hasil Lab:**
  * Pemetaan *input vector* dan hipotesis kerentanan 9 modul DVWA (*Brute Force*, *Command Injection*, *CSRF*, *File Inclusion*, *SQL Injection*, *SQL Injection Blind*, *File Upload*, *XSS Reflected*, *XSS Stored*) ke kategori **OWASP Top 10**.
  * Pemetaan studi kasus *breach* global serta evaluasi lanjutan insiden kebocoran data BSI 2023.

---

### Week 02

#### Pertemuan 3: Injection Attack (SQL Injection, XSS, Command Injection)
* **Materi Silabus:**
  * *SQL Injection*
  * *Cross Site Scripting (XSS)* — *Stored XSS*, *Reflected XSS*, *DOM XSS*
  * *Command Injection*
  * Cara *hacker* mengeksploitasi *input form*
  * Pengenalan *Tools* **SQLMap** (`sqlpash` + ekstensi)

#### Pertemuan 4: Authentication & Session Security
* **Materi Silabus:**
  * Cara kerja *authentication*
  * *Password attack* — *Brute force (DB)*, *Credential stuffing*
  * *Session hijacking*
  * *Cookie security*
  * Implementasi *Multi Factor Authentication*

---

### Week 03

#### Pertemuan 5: Security Testing Tools
* **Materi Silabus:**
  * Pengenalan *tools*: **Burp Suite**, **ffuf**, **Nuclei**, **Nmap**

#### Pertemuan 6: Secure Coding & Web Security Best Practices
* **Materi Silabus:**
  * *Secure coding principles*
  * *Input validation* & *output encoding*
  * *CSRF protection* & *file upload security*
  * *Security headers* (*Content Security Policy*, *HSTS*, *X-Frame-Options*)
  * *Checklist* keamanan *web developer* & menyusun **Laporan Bug**

---

## Praktik CTF & Linux Wargames
* **OverTheWire Bandit (Level 0 – Level 33):** Penyelesaian tantangan *command-line* Linux via SSH (navigasi & file khusus, `find`/`grep`/`strings`, `base64`/ROT13/`xxd`/arsip kompresi, `nc`/`openssl s_client`, *SUID*, *cronjob*/MD5, *shell scripting*, serta investigasi Git).
* **CyLab Security Academy:** Penyelesaian *learning path* **Python in CTF's** (6/6 modul).

---

## Tools & Lingkungan Praktik

### A. Software Wajib Install
| Tool | Link Resmi / Unduhan |
| :--- | :--- |
| **FoxyProxy Chrome** | https://chromewebstore.google.com/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp |
| **Burp Suite Community Edition** | https://portswigger.net/burp/communitydownload |
| **DVWA VM** | https://www.vulnhub.com/entry/damn-vulnerable-web-application-dvwa-107,43/ |
| **Nmap** | https://nmap.org/download.html |
| **SQLMap** | https://sqlmap.org/ |
| **ffuf** | https://github.com/ffuf/ffuf/releases |
| **Nuclei** | https://github.com/projectdiscovery/nuclei/releases |
| **Visual Studio Code** | https://code.visualstudio.com/download |

### B. Software Opsional
| Tool | Link Resmi / Unduhan |
| :--- | :--- |
| **VirtualBox** | https://www.virtualbox.org/wiki/Downloads |
| **VMware Workstation** | https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion |
| **Hashcat** | https://hashcat.net/hashcat/ |
| **John the Ripper** | https://www.openwall.com/john/ |

### C. Vulnerable Web App (Target Praktek via Docker) & OS
| Resource | Link Resmi / Unduhan |
| :--- | :--- |
| **DVWA** | https://github.com/digininja/DVWA |
| **Kali Linux** | https://www.kali.org/get-kali/ |

### D. Tools Berbasis Web (Tidak Perlu Install)
| Tool | Link Akses |
| :--- | :--- |
| **CyberChef** | https://gchq.github.io/CyberChef/ |

### E. File / Resource Pendukung
| Resource | Link Resmi / Unduhan |
| :--- | :--- |
| **Wordlist `rockyou.txt` (untuk demo brute force)** | https://github.com/danielmiessler/SecLists/blob/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz |

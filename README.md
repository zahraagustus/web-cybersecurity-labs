# Bootcamp Cybersecurity — Web Application Security

Dokumentasi pembelajaran, pengujian kerentanan aplikasi web (*OWASP Top 10*), dan *write-up* CTF dari program **Bootcamp Cybersecurity for Web Application Security** oleh **Nusacodes** (November 2026) — **Zahra Agustina**.

![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue)
![Standard](https://img.shields.io/badge/Standard-OWASP%20Top%2010-red)
![Environment](https://img.shields.io/badge/Lab-DVWA%20%7C%20Kali%20Linux-green)

---

## Ringkasan Progres Kurikulum

| Week | Pertemuan | Topik Utama | Status |
| :--- | :--- | :--- | :---: |
| **Week 01** | Pertemuan 1 | Fundamental Cybersecurity & Web Security | Completed |
| **Week 01** | Pertemuan 2 | OWASP Top 10 Overview | Completed |
| **Week 02** | Pertemuan 3 | Injection Attack (SQLi, XSS, Command Injection) | Completed |
| **Week 02** | Pertemuan 4 | Authentication & Session Security | Completed |
| **Week 03** | Pertemuan 5 | Security Testing Tools (Burp Suite, ffuf, Nuclei, Nmap) | Completed |
| **Week 03** | Pertemuan 6 | Secure Coding, Security Headers & Bug Reporting | In Progress |

<details>
<summary><strong>Lihat Detail Materi Silabus (Week 01 – Week 03)</strong></summary>

- **Pertemuan 1 — Fundamental Cybersecurity & Web Security:** Pengantar Cybersecurity, lanskap serangan siber, CIA Triad (*Confidentiality, Integrity, Availability*), alur serangan web, arsitektur aplikasi (*Client, Server, Database*), dan *Attack Surface*.
- **Pertemuan 2 — OWASP Top 10 Overview:** *Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, Vulnerable Components, Identification & Authentication Failures, Software & Data Integrity Failures, Security Logging Failures,* dan *SSRF*.
- **Pertemuan 3 — Injection Attack:** *SQL Injection, Cross-Site Scripting (Stored, Reflected, DOM XSS), Command Injection,* eksploitasi *input form*, dan pengenalan **SQLMap**.
- **Pertemuan 4 — Authentication & Session Security:** Mekanisme autentikasi, *password attack* (*brute force, credential stuffing*), *session hijacking*, *cookie security*, dan *Multi-Factor Authentication (MFA)*.
- **Pertemuan 5 — Security Testing Tools:** Praktik penggunaan **Burp Suite**, **ffuf**, **Nuclei**, dan **Nmap**.
- **Pertemuan 6 — Secure Coding & Best Practices:** *Input validation, output encoding, CSRF protection, file upload security, security headers (CSP, HSTS, X-Frame-Options), developer checklist,* dan penyusunan **Bug Report**.

</details>

---

## Dokumentasi Lab & Studi Kasus

### Week 01 — Web Fundamentals & OWASP Top 10
- **Setup Lingkungan Lab DVWA (Docker):** Menjalankan kontainer `vulnerables/web-dvwa` pada port `88:80` dengan tingkat keamanan dikonfigurasi ke **Low** sebagai lingkungan simulasi kerentanan dasar.
- **Analisis HTTP Traffic & Cookie Security:** Inspeksi *Network* dan *Application > Cookies* via Browser DevTools membandingkan **Detik.com** (594 *requests*, status `302`, cookie `_dtma` tanpa `HttpOnly`, header `Access-Control-Allow-Origin: *`) dengan **Wikipedia** (40 *requests*, status `304`, cookie sesi `WMF` dengan atribut `HttpOnly`, header `Cache-Control`).
- **Pemetaan OWASP Top 10 & Studi Kasus Insiden:** Pemetaan 9 modul DVWA ke kategori **OWASP Top 10**, analisis *breach* global (*Equifax, Facebook, Capital One, Heartland, Marriott*), serta analisis insiden kebocoran data **Bank Syariah Indonesia (BSI) 2023**.

<details>
<summary><strong>Lihat Tabel Observasi HTTP DevTools (Pertemuan 1)</strong></summary>

| Parameter Observasi | Detik.com | Wikipedia (`id.wikipedia.org`) |
| :--- | :--- | :--- |
| **Protokol** | HTTPS | HTTPS |
| **Total Requests (Refresh)** | 594 requests | 40 requests |
| **Contoh Status Code** | `302` (Redirect) | `304` (Not Modified) |
| **Contoh Cookie** | `_dtma` | `GeoIP`, `WMF...` |
| **Flag `HttpOnly`** | Tidak ditemukan pada `_dtma` | **Ya** (pada cookie sesi `WMF`) |
| **Header Menarik** | `Access-Control-Allow-Origin: *` | `Cache-Control: private, s-maxage=0, max-age=0, must-revalidate` |

</details>

<details>
<summary><strong>Lihat Analisis Studi Kasus Kebocoran Data BSI 2023</strong></summary>

- **Objek Studi Kasus:** Insiden kebocoran data & gangguan layanan **PT Bank Syariah Indonesia Tbk (BSI)** pada Mei 2023, dievaluasi secara komparatif berdasarkan laporan media (*CNN Indonesia*, 31 Desember 2023) dan siaran pers resmi perusahaan (10 Mei 2023).
- **Klaim Data & Dugaan Serangan:** Dilaporkan dugaan eksfiltrasi data sekitar **1,5 TB** dan sekitar **15 juta data pengguna/kredensial** serta data pribadi nasabah, dengan indikasi keterkaitan kelompok *ransomware* **LockBit**.
- **Dampak CIA Triad & Bisnis:**
  - **Availability:** Gangguan akses layanan transaksi di cabang, ATM, dan kanal digital berdampak langsung pada kenyamanan serta kelangsungan layanan nasabah.
  - **Confidentiality:** Risiko penyalahgunaan data pribadi maupun kredensial akses internal/layanan untuk serangan lanjutan atau penipuan.
  - **Finansial, Reputasi & Hukum:** Potensi biaya pemulihan/mitigasi, tuntutan tebusan dari pihak penyerang, tekanan reputasi publik, serta kewajiban kepatuhan regulasi perlindungan data.
- **Pemetaan Kategori OWASP Top 10:** Relevan dikaitkan dengan **A07 (Identification and Authentication Failures)** terkait pengelolaan kredensial/autentikasi dan **A05 (Security Misconfiguration)** terkait pengamanan konfigurasi sistem serta pembatasan akses.

</details>

### Week 02 — Injection, Authentication & Session Security
- **Pertemuan 3 (Injection Attack):** Praktik pengujian dan eksploitasi celah injeksi pada aplikasi web (*SQL Injection*, *Cross-Site Scripting* / XSS, dan *Command Injection*) serta otomatisasi pengujian dengan **SQLMap**.
- **Pertemuan 4 (Authentication & Session Security):** Analisis alur autentikasi, *password attack*, *session hijacking*, keamanan *cookie*, dan penerapan *Multi-Factor Authentication* (MFA).

### Week 03 — Security Testing Tools & Secure Coding
- **Pertemuan 5 (Security Testing Tools):** Praktik penggunaan *security testing tools* (**Burp Suite**, **ffuf**, **Nuclei**, dan **Nmap**) di lingkungan *command-line* dan lab lokal.
- **Pertemuan 6 (Secure Coding & Best Practices):** *Upcoming* — *input validation*, *output encoding*, proteksi CSRF, keamanan *file upload*, *security headers*, *developer checklist*, dan penyusunan **Bug Report**.

### CTF & Linux Wargames
- **OverTheWire Bandit (Level 0 – Level 33):** Penyelesaian 34 level tantangan *command-line* Linux via SSH — mencakup navigasi file khusus, pencarian metadata (`find`, `grep`, `strings`), *decoding* & dekompresi berlapis (`base64`, ROT13, `xxd`, `gzip`, `bzip2`, `tar`), inspeksi koneksi jaringan & TLS (`nc`, `openssl s_client`), *SUID binary*, otomasi *cronjob* & *brute force* via *shell script*, serta investigasi riwayat repositori Git.
- **CyLab Security Academy:** Menyelesaikan *learning path* **Python in CTF's** (6/6 modul).

---

## Tools & Resources

| Kategori | Tools & Tautan Resmi | Kegunaan Utama |
| :--- | :--- | :--- |
| **Web Proxy & Inspection** | [Burp Suite Community](https://portswigger.net/burp/communitydownload) · [FoxyProxy](https://chromewebstore.google.com/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp) | Intersepsi, inspeksi, dan modifikasi lalu lintas HTTP/HTTPS |
| **Recon & Exploitation** | [Nmap](https://nmap.org/download.html) · [ffuf](https://github.com/ffuf/ffuf/releases) · [Nuclei](https://github.com/projectdiscovery/nuclei/releases) · [SQLMap](https://sqlmap.org/) | Pemindaian port, *fuzzing* direktori/parameter, *vulnerability scanning*, dan injeksi SQL |
| **Target Lab & OS** | [DVWA (GitHub)](https://github.com/digininja/DVWA) · [DVWA VM](https://www.vulnhub.com/entry/damn-vulnerable-web-application-dvwa-107,43/) · [Kali Linux](https://www.kali.org/get-kali/) | Lingkungan target aplikasi rentan dan sistem operasi pengujian |
| **Virtualisasi & Password** | [VirtualBox](https://www.virtualbox.org/wiki/Downloads) · [VMware](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) · [Hashcat](https://hashcat.net/hashcat/) · [John the Ripper](https://www.openwall.com/john/) | Virtualisasi lab terisolasi dan pengujian kekuatan kredensial/*hash* |
| **Utilitas & Wordlist** | [CyberChef](https://gchq.github.io/CyberChef/) · [VS Code](https://code.visualstudio.com/download) · [SecLists (`rockyou.txt`)](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz) | *Encoding/decoding* berbasis web, editor skrip, dan *wordlist* simulasi autentikasi |

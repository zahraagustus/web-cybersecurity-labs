# Web Cybersecurity Labs & CTF Write-ups

Dokumentasi praktik keamanan aplikasi web, pengujian kerentanan (*OWASP Top 10*), inspeksi lalu lintas HTTP, penyusunan laporan celah keamanan (*bug report*), dan penyelesaian tantangan *Capture The Flag* (CTF) dari program **Bootcamp Cybersecurity for Web Application Security** yang diselenggarakan oleh **Nusacodes** — dikerjakan oleh **Zahra Agustina**.

---

## Kurikulum & Struktur Lab

### Week 01 — Web Security Fundamentals & OWASP Top 10
* **[Pertemuan 1: Fundamental Cybersecurity & Web Security](./week01-p1-web-fundamentals/)** *(Completed)*
  * **Materi Bahasan:** Pengantar *Cybersecurity*, lanskap serangan siber terkini, konsep *CIA Triad* (*Confidentiality*, *Integrity*, *Availability*), alur serangan terhadap aplikasi web, struktur arsitektur aplikasi web (*Client*, *Server*, *Database*), dan konsep *Attack Surface*.
  * **Praktik & Hasil Lab:**
    * Konfigurasi lingkungan lab **DVWA** menggunakan Docker (`vulnerables/web-dvwa` pada port `88:80`) dan pengaturan *Security Level* ke **Low**.
    * Inspeksi lalu lintas HTTP (*Network tab*) dan keamanan sesi (*Application > Cookies*) menggunakan **Browser Developer Tools** pada **Detik.com** (594 *requests*, protokol HTTPS, status kode `302`, cookie `_dtma` tanpa atribut `HttpOnly`, header `Access-Control-Allow-Origin: *`) serta **Wikipedia** (40 *requests*, protokol HTTPS, status kode `304`, cookie `GeoIP` dan sesi `WMF` dengan atribut `HttpOnly`, header `Cache-Control: private, s-maxage=0, max-age=0, must-revalidate`).
    * Studi kasus awal kebocoran data **Bank Syariah Indonesia (BSI) 2023** ditinjau dari aspek *CIA Triad* (*Confidentiality* & *Availability*).
* **[Pertemuan 2: OWASP Top 10 Overview](./week01-p2-owasp-top10/)** *(Completed)*
  * **Materi Bahasan:** Pemahaman kategori **OWASP Top 10:2021** (*Broken Access Control*, *Cryptographic Failures*, *Injection*, *Insecure Design*, *Security Misconfiguration*, *Vulnerable and Outdated Components*, *Identification and Authentication Failures*, *Software and Data Integrity Failures*, *Security Logging and Monitoring Failures*, dan *Server-Side Request Forgery / SSRF*).
  * **Praktik & Hasil Lab:**
    * Identifikasi *input vector*, hipotesis kerentanan, dan pemetaan 9 modul DVWA (*Brute Force*, *Command Injection*, *CSRF*, *File Inclusion*, *SQL Injection*, *SQL Injection Blind*, *File Upload*, *XSS Reflected*, dan *XSS Stored*) ke kategori **OWASP Top 10:2021**.
    * Pemetaan studi kasus insiden kebocoran data global (*Equifax 2017*, *Facebook 2019*, *Capital One 2019*, *Heartland 2008*, *Marriott 2018*) serta evaluasi komparatif insiden **BSI 2023** (~1,5 TB dan 15 juta data pengguna/kredensial; indikasi *ransomware* LockBit) berdasarkan laporan media (*CNN Indonesia*) dan siaran pers resmi perusahaan (10 Mei 2023).

### Week 02 — Exploitation & Session Security
* **Pertemuan 3: Injection Attack (SQL Injection, XSS, Command Injection)** *(In Progress)*
  * **Materi & Rencana Lab:** Eksploitasi *SQL Injection*, *Cross-Site Scripting* (*Stored XSS*, *Reflected XSS*, *DOM XSS*), *Command Injection* pada input form, serta otomatisasi pengujian injeksi menggunakan **SQLMap**.
* **Pertemuan 4: Authentication & Session Security** *(In Progress)*
  * **Materi & Rencana Lab:** Analisis mekanisme autentikasi, simulasi *password attack* (*brute force* & *credential stuffing*), *session hijacking*, pengamanan atribut *cookie*, dan penerapan *Multi-Factor Authentication* (MFA).

### Week 03 — Security Testing Tools & Secure Coding
* **Pertemuan 5: Security Testing Tools** *(In Progress)*
  * **Materi & Rencana Lab:** Praktik pemindaian jaringan, *fuzzing*, intersepsi lalu lintas HTTP, dan deteksi kerentanan menggunakan **Burp Suite**, **ffuf**, **Nuclei**, dan **Nmap**.
* **Pertemuan 6: Secure Coding & Web Security Best Practices** *(In Progress)*
  * **Materi & Rencana Lab:** Implementasi *input validation*, *output encoding*, proteksi CSRF, keamanan *file upload*, konfigurasi *security headers* (*Content Security Policy / CSP*, *HSTS*, *X-Frame-Options*), *checklist* keamanan pengembang web, serta penyusunan **Bug Report**.

### Additional Labs — CTF & Linux Wargames
* **[CTF & Linux Command-Line Write-ups](./ctf-writeups/)** *(Completed)*
  * **OverTheWire Bandit (Level 0 – Level 33):** Dokumentasi metodologi penyelesaian 34 level tantangan *command-line* Linux melalui SSH (`port 2220`), meliputi manipulasi file karakter khusus (`-`, spasi, titik tersembunyi), pencarian metadata dan ukuran file (`find`, `file`, `grep`, `sort | uniq -u`, `strings`), *decoding* & dekompresi berlapis (`base64`, `tr` ROT13, `xxd -r`, `gzip`, `bzip2`, `tar`), analisis koneksi jaringan dan TLS (`nc`, `openssl s_client`), eksploitasi *SUID binary* (`bandit20-do`), inspeksi *cronjob* & hashing MD5, otomasi *brute-force* PIN melalui *shell scripting*, serta investigasi riwayat *commit*, *branch*, dan *tag* pada repositori Git (`git log`, `git diff`, `git show`).
  * **CyLab Security Academy:** Penyelesaian *learning path* **Python in CTF's** (6/6 modul selesai) sebagai dasar otomasi skrip penyelesaian tantangan CTF.

---

## Tools & Lingkungan Praktik

### A. Software Wajib / Utama
| Tool | Fungsi dalam Praktik | Tautan Resmi / Unduhan |
| :--- | :--- | :--- |
| **FoxyProxy Chrome** | Mengatur profil *proxy* browser secara cepat saat mengarahkan lalu lintas ke *proxy* pengujian. | https://chromewebstore.google.com/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp |
| **Burp Suite Community Edition** | *Web proxy* untuk intersepsi, inspeksi, dan modifikasi permintaan HTTP/HTTPS. | https://portswigger.net/burp/communitydownload |
| **DVWA VM (VulnHub)** | *Virtual machine* target latihan aplikasi web rentan berbasis DVWA. | https://www.vulnhub.com/entry/damn-vulnerable-web-application-dvwa-107,43/ |
| **Nmap** | *Network & port scanner* untuk pemetaan layanan dan port terbuka pada target. | https://nmap.org/download.html |
| **SQLMap** | Alat otomatisasi deteksi dan pengujian kerentanan *SQL Injection*. | https://sqlmap.org/ |
| **ffuf** | *Fast web fuzzer* untuk *directory*, *file*, dan *parameter discovery*. | https://github.com/ffuf/ffuf/releases |
| **Nuclei** | Pemindai kerentanan aplikasi dan infrastruktur berbasis *template*. | https://github.com/projectdiscovery/nuclei/releases |
| **Visual Studio Code** | *Code editor* untuk penulisan skrip eksploitasi, konfigurasi, dan dokumentasi lab. | https://code.visualstudio.com/download |

### B. Software Opsional & Virtualisasi
| Tool | Fungsi dalam Praktik | Tautan Resmi / Unduhan |
| :--- | :--- | :--- |
| **VirtualBox** | *Hypervisor* open-source untuk menjalankan *virtual machine* lab. | https://www.virtualbox.org/wiki/Downloads |
| **VMware Workstation** | *Hypervisor* desktop untuk menjalankan lingkungan lab terisolasi. | https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion |
| **Hashcat** | Alat pemulihan dan pengujian kekuatan *hash* password berbasis CPU/GPU. | https://hashcat.net/hashcat/ |
| **John the Ripper** | Alat *password auditing* dan pengujian kekuatan kredensial. | https://www.openwall.com/john/ |

### C. Target Lab, Sistem Operasi & Wordlists
| Resource | Fungsi dalam Praktik | Tautan Resmi / Unduhan |
| :--- | :--- | :--- |
| **DVWA (GitHub / Docker `vulnerables/web-dvwa`)** | Kode sumber dan *image* kontainer resmi Damn Vulnerable Web Application. | https://github.com/digininja/DVWA |
| **Kali Linux** | Sistem operasi berbasis Debian untuk *security testing* dan utilitas *command-line*. | https://www.kali.org/get-kali/ |
| **SecLists (`rockyou.txt.tar.gz`)** | Koleksi *wordlist* keamanan untuk simulasi pengujian autentikasi di lingkungan lab. | https://github.com/danielmiessler/SecLists/blob/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz |

### D. Tools Berbasis Web (Tanpa Instalasi)
| Tool | Fungsi dalam Praktik | Tautan Akses |
| :--- | :--- | :--- |
| **CyberChef** | Utilitas berbasis web untuk *encoding/decoding*, *hashing*, kompresi, dan analisis format data. | https://gchq.github.io/CyberChef/ |
```[cite: 7, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31]

Kalau `README.md` utama ini sudah di-*commit*, kita bisa langsung lanjut bikin sub-folder pertamanya (**`week01-p1-web-fundamentals/README.md`**) dari isi `P1_ZahraAgustina.pdf` kamu[cite: 7, 10, 11, 12, 13]. Sudah siap di-*commit* belum nih, Zahra?

# Bootcamp Cybersecurity — Web Application Security

Dokumentasi pembelajaran, pengujian kerentanan aplikasi web (*OWASP Top 10*), dan *write-up* CTF dari program **Bootcamp Cybersecurity for Web Application Security** oleh **Nusacodes** (November 2026) — **Zahra Agustina**.

![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue)
![Standard](https://img.shields.io/badge/Standard-OWASP%20Top%2010-red)
![Environment](https://img.shields.io/badge/Lab-DVWA%20%7C%20Kali%20Linux-green)

---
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
- **Pemetaan OWASP Top 10 & Studi Kasus Insiden:** Pemetaan 9 modul DVWA ke kategori **OWASP Top 10**, analisis *breach* global (*Equifax, Facebook, Capital One, Heartland, Marriott*), serta analisis insiden kebocoran data **Bank Syariah Indonesia (BSI) 2023** ditinjau dari aspek *CIA Triad*.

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

---

### Week 02 — Linux Wargame & Hunting Flag CTF
- **Pertemuan 3 — OverTheWire Bandit Wargame (Level 0 – Level 33):** Menyelesaikan 34 level tantangan *command-line* Linux melalui koneksi SSH (`bandit.labs.overthewire.org` port `2220`) menggunakan dokumentasi manual (`man`, `--help`) untuk membangun fondasi pengoperasian sistem Linux dalam keamanan siber.
- **Pertemuan 4 — Hunting Flag CTF (CyLab Security Academy):** Menyelesaikan *hunting flag* dan *learning path* **Python in CTF's** (6/6 modul selesai) sebagai penguatan logika pemrograman dan otomasi dalam menyelesaikan tantangan *Capture The Flag*.

<details>
<summary><strong>Lihat Rincian Teknik Penyelesaian OverTheWire Bandit (Level 0 – 33)</strong></summary>

- **Level 0 – 6 (Navigasi & Manipulasi File Khusus):** Membaca file dengan nama karakter khusus (`./-`, spasi, titik tersembunyi `ls -la`), mengidentifikasi tipe file ASCII (`file`), serta mencari file berdasarkan ukuran, *owner*, dan *permission* (`find / -user ... -group ... -size 33c 2>/dev/null`).
- **Level 7 – 11 (Pemrosesan Teks & Encoding):** Menyaring baris unik dan pola teks (`grep`, `sort | uniq -u`), mengekstrak teks terbaca dari file biner (`strings`), serta melakukan *decoding* **Base64** (`base64 -d`) dan **ROT13** (`tr 'A-Za-z' 'N-ZA-Mn-za-m'`).
- **Level 12 – 13 (Dekompresi Berlapis & SSH Key):** Mengonversi *hexdump* ke biner (`xxd -r`) diikuti ekstraksi bertahap arsip **gzip**, **bzip2**, dan **tar**, serta autentikasi SSH menggunakan *private key* (`ssh -i`).
- **Level 14 – 20 (Jaringan, TLS & SUID Privilege Escalation):** Berkomunikasi melalui TCP socket (`nc`) dan koneksi terenkripsi SSL/TLS (`openssl s_client`), membandingkan perbedaan file (`diff`), melewati *restricted shell* via eksekusi perintah SSH jarak jauh, dan menjalankan *SUID binary* (`./bandit20-do`).
- **Level 21 – 26 (Cronjob Automation & Brute Force Scripting):** Menganalisis skrip *scheduled task* di `/etc/cron.d/`, menghitung *hash* `md5sum`, menulis *shell script* kustom di `/var/spool/bandit24/foo/`, mengotomatiskan *brute-force* 4-digit PIN (0000–9999) melalui `nc`, serta melakukan *shell escape* dari terminal terbatas.
- **Level 27 – 33 (Investigasi Git & Uppercase Shell):** Mengkloning repositori Git melalui SSH, menelusuri riwayat *commit*, *branch*, dan *tag* (`git log`, `git diff`, `git branch -a`, `git tag`, `git show`), melakukan *push* ke remote repository, serta melewati pembatasan *uppercase shell* menggunakan variabel posisi `$0`.

</details>

---

### Week 03 — Security Testing Tools & Secure Coding *(In Progress)*
- **Pertemuan 5 — Security Testing Tools *(In Progress)*:** Sedang mempelajari dan mempraktikkan penggunaan *tools* pengujian keamanan web (**Burp Suite**, **ffuf**, **Nuclei**, dan **Nmap**) untuk inspeksi lalu lintas HTTP, *directory/parameter fuzzing*, *vulnerability scanning*, dan pemetaan port.
- **Pertemuan 6 — Secure Coding & Web Security Best Practices *(Upcoming)*:** Penerapan *input validation*, *output encoding*, proteksi CSRF, keamanan *file upload*, *security headers* (CSP, HSTS, X-Frame-Options), *developer checklist*, dan penyusunan **Bug Report**.

---

## Tools & Resources

| Kategori | Tools & Tautan Resmi | Kegunaan Utama |
| :--- | :--- | :--- |
| **Web Proxy & Inspection** | [Burp Suite Community](https://portswigger.net/burp/communitydownload) · [FoxyProxy](https://chromewebstore.google.com/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp) | Intersepsi, inspeksi, dan modifikasi lalu lintas HTTP/HTTPS |
| **Recon & Exploitation** | [Nmap](https://nmap.org/download.html) · [ffuf](https://github.com/ffuf/ffuf/releases) · [Nuclei](https://github.com/projectdiscovery/nuclei/releases) · [SQLMap](https://sqlmap.org/) | Pemindaian port, *fuzzing* direktori/parameter, *vulnerability scanning*, dan injeksi SQL |
| **Target Lab & OS** | [DVWA (GitHub)](https://github.com/digininja/DVWA) · [DVWA VM](https://www.vulnhub.com/entry/damn-vulnerable-web-application-dvwa-107,43/) · [Kali Linux](https://www.kali.org/get-kali/) | Lingkungan target aplikasi rentan dan sistem operasi pengujian |
| **Virtualisasi & Password** | [VirtualBox](https://www.virtualbox.org/wiki/Downloads) · [VMware](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) · [Hashcat](https://hashcat.net/hashcat/) · [John the Ripper](https://www.openwall.com/john/) | Virtualisasi lab terisolasi dan pengujian kekuatan kredensial/*hash* |
| **Utilitas & Wordlist** | [CyberChef](https://gchq.github.io/CyberChef/) · [VS Code](https://code.visualstudio.com/download) · [SecLists (`rockyou.txt`)](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz) | *Encoding/decoding* berbasis web, editor skrip, dan *wordlist* simulasi autentikasi |

---

| Kategori | Tools / Platform | Fungsi dalam Praktik |
| :--- | :--- | :--- |
| **Web Proxy & Inspection** | **Browser Developer Tools**, **Burp Suite Community Edition**, **FoxyProxy** | Menganalisis *HTTP request/response headers*, *status codes*, atribut *cookies*, serta mencegat dan memodifikasi lalu lintas HTTP/HTTPS di browser. |
| **Vulnerability & Recon** | **Nmap**, **ffuf**, **Nuclei**, **SQLMap** | Pemindaian port dan layanan jaringan, *directory/parameter fuzzing*, pemindaian kerentanan berbasis template, serta otomatisasi pengujian *SQL Injection*. |
| **Target Lab & OS** | **Docker (`vulnerables/web-dvwa`)**, **Kali Linux**, **Windows PowerShell / CMD** | Menjalankan lingkungan aplikasi web rentan secara terisolasi, eksekusi *command-line* Linux, serta manajemen kontainer dan utilitas keamanan. |
| **Utilities & Wordlists** | **CyberChef**, **Visual Studio Code**, **SecLists (`rockyou.txt`)** | *Encoding/decoding* dan analisis format data berbasis web, penyuntingan skrip/dokumentasi, serta *wordlist* untuk simulasi pengujian autentikasi di lab. |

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

# Web Cybersecurity Labs & CTF Write-ups

Dokumentasi praktik keamanan aplikasi web, pengujian kerentanan (*OWASP Top 10*), inspeksi lalu lintas HTTP, penyusunan laporan celah keamanan (*bug report*), dan penyelesaian tantangan *Capture The Flag* (CTF) dari program **Bootcamp Cybersecurity for Web Application Security** yang diselenggarakan oleh **Nusacodes** — dikerjakan oleh **Zahra Agustina**.

---

## Kurikulum & Detail Dokumentasi Lab

### Week 01 — Web Security Fundamentals & OWASP Top 10

#### 1. Pertemuan 1: Fundamental Cybersecurity & Web Security *(Completed)*
* **Materi Bahasan:** Pengantar *Cybersecurity*, lanskap serangan siber terkini, konsep *CIA Triad* (*Confidentiality*, *Integrity*, *Availability*), alur serangan terhadap aplikasi web, arsitektur aplikasi web (*Client*, *Server*, *Database*), dan konsep *Attack Surface*.
* **Setup Lingkungan Lab DVWA (Docker):**
  * Menjalankan *image* kontainer resmi `vulnerables/web-dvwa` melalui Windows Command Prompt dengan *port mapping* `88:80` (`docker run --rm -it -p 88:80 vulnerables/web-dvwa`).
  * Melakukan autentikasi awal pada antarmuka web DVWA (`admin`) dan menurunkan tingkat keamanan (*DVWA Security*) dari *Impossible* menjadi **Low** sebagai lingkungan pengujian dasar.
* **Inspeksi HTTP Traffic & Cookie Security (Browser DevTools):**

| Parameter Observasi | Website 1: Detik.com | Website 2: Wikipedia (`id.wikipedia.org`) |
| :--- | :--- | :--- |
| **Protokol** | HTTPS | HTTPS |
| **Total Requests (Refresh)** | 594 requests | 40 requests |
| **Contoh Status Code** | `302` (Redirect) | `304` (Not Modified) |
| **Contoh Cookie** | `_dtma` | `GeoIP`, `WMF...` |
| **Flag `HttpOnly` pada Session Cookie** | Tidak ditemukan pada cookie yang diamati (`_dtma` kosong) | **Ya** — terdapat atribut `HttpOnly` pada cookie sesi berawalan `WMF` |
| **Header Respons Menarik** | `Access-Control-Allow-Origin: *` | `Cache-Control: private, s-maxage=0, max-age=0, must-revalidate` |

* **Studi Kasus Awal Kebocoran Data — Bank Syariah Indonesia (BSI) 2023:**
  * Menganalisis dugaan eksfiltrasi data (~1,5 TB dan 15 juta data pengguna/kredensial) serta indikasi serangan *ransomware* LockBit ditinjau dari gangguan *Availability* layanan transaksi harian dan risiko *Confidentiality* data pribadi.

---

#### 2. Pertemuan 2: OWASP Top 10 Overview *(Completed)*
* **Materi Bahasan:** Pemahaman kategori **OWASP Top 10:2021** (*Broken Access Control*, *Cryptographic Failures*, *Injection*, *Insecure Design*, *Security Misconfiguration*, *Vulnerable and Outdated Components*, *Identification and Authentication Failures*, *Software and Data Integrity Failures*, *Security Logging and Monitoring Failures*, dan *Server-Side Request Forgery / SSRF*).
* **Pemetaan Permukaan Serangan (*Attack Surface*) DVWA:**

| Modul DVWA | Input Vector | Kategori OWASP Top 10:2021 | Ringkasan Hipotesis Celah |
| :--- | :--- | :--- | :--- |
| **Brute Force** | Form `Username` & `Password` | **A07** – Identification & Authentication Failures | Ketiadaan *rate limiting* memungkinkan percobaan login berulang secara otomatis. |
| **Command Injection** | Form `Enter an IP address` | **A03** – Injection | Input IP diteruskan ke shell sistem operasi tanpa sanitasi sehingga rentan penyisipan perintah. |
| **CSRF** | Form `New password` & `Confirm` | **A01** – Broken Access Control | Ketiadaan token anti-CSRF atau verifikasi password lama memungkinkan perubahan kredensial tanpa otorisasi. |
| **File Inclusion** | Parameter URL (`file1.php`–`file3.php`) | **A01** – Broken Access Control | Manipulasi parameter nama file pada URL berpotensi membuka file sensitif di server. |
| **SQL Injection** | Form `User ID` | **A03** – Injection | Input digabungkan langsung ke *query* database tanpa *parameterized query*. |
| **SQL Injection (Blind)** | Form `User ID` | **A03** – Injection | Celah injeksi SQL tanpa tampilan output langsung di layar (berbasis respons boolean/waktu). |
| **File Upload** | Form `Choose File` | **A04** – Insecure Design | Kurangnya validasi tipe dan isi file berpotensi memungkinkan unggahan *web shell* berbahaya. |
| **XSS (Reflected)** | Form `What's your name?` | **A03** – Injection | Input dipantulkan langsung ke halaman HTML tanpa *output encoding*. |
| **XSS (Stored)** | Form `Name` & `Message` | **A03** – Injection | Skrip berbahaya tersimpan di database dan tereksekusi setiap kali halaman guestbook dimuat. |

* **Pemetaan Studi Kasus Insiden Global & Analisis Komparatif BSI 2023:**
  * Memetakan insiden **Equifax 2017** (*A06 Vulnerable & Outdated Components*), **Facebook 2019** (*A05 Security Misconfiguration*), **Capital One 2019** (*A10 SSRF*), **Heartland 2008** (*A03 Injection*), dan **Marriott 2018** (*A07 Identification & Authentication Failures*).
  * Mengevaluasi insiden **BSI 2023** secara komparatif berdasarkan pemberitaan media (*CNN Indonesia*, 31 Desember 2023) dan siaran pers resmi PT Bank Syariah Indonesia Tbk (10 Mei 2023), memetakan akar risiko ke kategori **A07** dan **A05** beserta dampak finansial, reputasi, dan kepatuhan hukum.

---

### Week 02 — Exploitation & Session Security *(In Progress)*
* **Pertemuan 3: Injection Attack (SQL Injection, XSS, Command Injection)** — Eksploitasi *SQL Injection*, *Stored/Reflected/DOM XSS*, *Command Injection* pada input form, serta otomatisasi pengujian injeksi menggunakan **SQLMap**.
* **Pertemuan 4: Authentication & Session Security** — Analisis mekanisme autentikasi, simulasi *password attack* (*brute force* & *credential stuffing*), *session hijacking*, pengamanan atribut *cookie*, dan implementasi *Multi-Factor Authentication* (MFA).

---

### Week 03 — Security Testing Tools & Secure Coding *(In Progress)*
* **Pertemuan 5: Security Testing Tools** — Pengujian dan pemindaian aplikasi web menggunakan **Burp Suite**, **ffuf**, **Nuclei**, dan **Nmap**.
* **Pertemuan 6: Secure Coding & Web Security Best Practices** — Penerapan *input validation*, *output encoding*, proteksi CSRF, keamanan *file upload*, konfigurasi *security headers* (*Content Security Policy / CSP*, *HSTS*, *X-Frame-Options*), *checklist* keamanan pengembang web, serta penyusunan **Bug Report**.

---

## CTF & Linux Wargames Write-ups *(Completed)*

### 1. OverTheWire Bandit (Level 0 – Level 33)
Penyelesaian 34 level tantangan *command-line* Linux melalui koneksi SSH (`bandit.labs.overthewire.org` port `2220`) di lingkungan **Kali Linux**, mencakup teknik:
* **Navigasi & Manipulasi File Khusus (Level 0–6):** Pembacaan file diawali tanda `-` (`./-`), nama file berspasi, file tersembunyi (`ls -la`), identifikasi tipe file ASCII (`file`), serta pencarian berdasarkan ukuran, *owner*, dan *permission* (`find / -user ... -group ... -size 33c 2>/dev/null`).
* **Pemrosesan Teks & Encoding (Level 7–11):** Pencarian pola teks dan baris unik (`grep`, `sort | uniq -u`), ekstraksi string dari file biner (`strings`), serta *decoding* **Base64** (`base64 -d`) dan **ROT13** (`tr 'A-Za-z' 'N-ZA-Mn-za-m'`).
* **Dekompresi Berlapis & SSH Key (Level 12–13):** Konversi *hexdump* ke biner (`xxd -r`) diikuti ekstraksi bertahap arsip **gzip**, **bzip2**, dan **tar**, serta autentikasi SSH menggunakan *private key* (`ssh -i`).
* **Jaringan, TLS & SUID Privilege Escalation (Level 14–20):** Pengiriman data melalui TCP socket (`nc`) dan koneksi terenkripsi SSL/TLS (`openssl s_client`), komparasi perbedaan file (`diff`), bypass *restricted shell* melalui perintah SSH jarak jauh, dan eksekusi *SUID binary* (`./bandit20-do`).
* **Cronjob Automation & Brute Force Scripting (Level 21–26):** Analisis skrip *scheduled task* di `/etc/cron.d/`, kalkulasi hash `md5sum`, penulisan *shell script* kustom di `/var/spool/bandit24/foo/`, otomasi *brute-force* 4-digit PIN (0000–9999) via `nc`, serta *shell escape* dari terminal terbatas.
* **Investigasi Git & Uppercase Shell (Level 27–33):** Kloning repositori Git melalui SSH, penelusuran riwayat *commit*, *branch*, dan *tag* (`git log`, `git diff`, `git branch -a`, `git tag`, `git show`), *push* ke remote repository, serta *bypass* pembatasan *uppercase shell* menggunakan variabel posisi `$0`.

### 2. CyLab Security Academy (picoCTF / Nusacodes CTF Hunting)
* Menyelesaikan *learning path* **Python in CTF's** (6/6 modul selesai) sebagai fondasi pembuatan skrip otomasi untuk penyelesaian tantangan *Capture The Flag*.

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
```[cite: 2, 3, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 36]

Semua sudah tergabung jadi satu halaman utama tanpa perlu membuat banyak sub-folder lagi, dan bebas dari *password* level CTF agar aman dipublikasikan. Tinggal simpan di **`README.md`** dan klik **Pin** di bagian atas repositori `web-cybersecurity-labs` supaya langsung tampil di profil GitHub kamu!

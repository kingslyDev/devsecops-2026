<div align="center">

# Laporan Praktikum DevSecOps

## Fondasi Teoretis dan Kerangka Kerja

![Logo PENS](images/image1.png)

**Disusun oleh:**  
Ghaly Abrarian Putra  
3126640066  
D4 RPL IT B

**Politeknik Elektronika Negeri Surabaya**  
2026

---

# BAB I — PENDAHULUAN


</div>

## **1.1 Latar Belakang**

Transformasi digital mendorong organisasi mempercepat pengiriman perangkat lunak tanpa mengabaikan keamanan. DevOps menjawab kebutuhan tersebut melalui kolaborasi tim pengembangan dan operasi serta otomatisasi alur integrasi dan pengiriman berkelanjutan (CI/CD), namun kontrol keamanan sering kali baru dilakukan di akhir siklus. DevSecOps mengubah pola tersebut dengan menyisipkan kontrol keamanan di sepanjang siklus hidup perangkat lunak: prinsip _shift-left_ untuk analisis dan pencegahan sedini mungkin sejak tahap perancangan, serta prinsip _shift-right_ untuk pemantauan dan deteksi ancaman saat aplikasi beroperasi. Pendekatan ini bersifat sosio-teknis: bukan hanya menambahkan alat pemindai (_scanner_) ke dalam pipeline, melainkan juga membangun kolaborasi lintas fungsi, proses yang terstandarisasi, dan bukti jaminan (_evidence_) yang dapat diverifikasi. Laporan ini menggunakan NIST SSDF, OWASP DevSecOps Guideline, dan SLSA sebagai kerangka referensi konseptual sebagaimana tercantum dalam daftar pustaka. Fokus praktikum Bab 1 adalah menetapkan baseline laboratorium berupa struktur direktori kerja, pencatatan versi komponen, dan verifikasi mekanisme keamanan host, agar eksperimen pada bab-bab berikutnya dapat direproduksi secara konsisten.

## **1.2 Tujuan**

1. Menjelaskan DevSecOps sebagai evolusi DevOps yang mengintegrasikan kontrol keamanan sejak tahap perancangan hingga operasional _runtime_, bukan sekadar penambahan _scanner_ pada pipeline CI/CD.
2. Mengaitkan konsep DevSecOps dengan kerangka referensi NIST SSDF, OWASP DevSecOps Guideline, dan SLSA yang tercantum dalam daftar pustaka.
3. Membedakan secara operasional pengertian _shift-left_, _shift-right_, _security gate_, dan bukti jaminan (_evidence_) yang dapat diverifikasi.
4. Menyiapkan baseline laboratorium beserta kriteria keberhasilan eksperimen yang aman, legal, dan dapat direproduksi.


## BAB II — DASAR TEORI

## **2.1 Transformasi Digital dan DevOps**

Transformasi digital merupakan perubahan mendasar dalam cara organisasi menciptakan nilai dengan memanfaatkan data, aplikasi, dan infrastruktur sebagai satu sistem yang terintegrasi. DevOps lahir untuk memperkecil jarak antara kebutuhan bisnis yang dinamis dan kemampuan operasional TI melalui kolaborasi erat antara tim pengembangan (_development_) dan operasi (_operations_). Prinsip utamanya melibatkan siklus belajar yang pendek, penggunaan data umpan balik yang andal, serta pengurangan ukuran _batch_ perubahan untuk meningkatkan kecepatan dan stabilitas _delivery_.

## **2.2 Evolusi SDLC Menuju DevSecOps**

Model pengembangan perangkat lunak telah berevolusi dari model _Waterfall_ yang berurutan namun lambat dalam memberikan umpan balik, menuju model Agile yang iteratif. DevOps kemudian memperluas prinsip Agile ke seluruh aliran _delivery_ dengan otomatisasi CI/CD. Akhirnya, DevSecOps muncul sebagai evolusi lebih lanjut yang mengintegrasikan kontrol keamanan ke dalam _lifecycle_ yang sama. Praktik ini menerapkan prinsip _shift-left_ (analisis keamanan sedini mungkin) dan _shift-right_ (pemantauan serta deteksi ancaman saat _runtime_ operasional) yang didukung oleh bukti jaminan (_evidence_) terverifikasi.


## BAB III — PELAKSANAAN PRAKTIKUM

## **3.1 Persiapan Baseline Laboratorium**

Praktikum ini bertujuan untuk menyiapkan struktur direktori kerja terpadu serta merekam versi seluruh komponen perangkat lunak yang digunakan guna memastikan seluruh eksperimen dapat direproduksi secara konsisten (_reproducible_).

Perintah yang dijalankan pada host Linux/VM:

```bash
# Membuat struktur direktori kerja DevSecOps
mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}
cd ~/devsecops-lab

# Pemeriksaan versi komponen dan runtime engine
docker version
docker compose version
git --version
openssl version
curl --version

# Pemeriksaan opsi keamanan kernel dan Docker daemon
docker info --format '{{json .SecurityOptions}}'
```

## **3.2 Dokumentasi Praktikum**

1. Akses SSH ke lingkungan virtual machine / VPS  
   ![][image2]
2. Pembuatan struktur direktori `~/devsecops-lab/{app,policy,reports,sbom,keys}`  
   ![][image3]
3. Berpindah ke direktori kerja utama `~/devsecops-lab`  
   ![][image4]
4. Verifikasi instalasi dan versi `docker version`  
   ![][image5]
5. Verifikasi versi `docker compose version`  
   ![][image6]
6. Verifikasi versi Git dengan `git --version`  
   ![][image7]
7. Verifikasi versi OpenSSL dengan `openssl version`  
   ![][image8]
8. Verifikasi versi cURL dengan `curl --version`  
   ![][image9]
9. Pemeriksaan fitur keamanan aktif host dengan `docker info --format '{{json .SecurityOptions}}'`  
   ![][image10]

## **3.3 Verifikasi dan Skenario Pengujian**

Berikut adalah matriks pengujian dan verifikasi kriteria keberhasilan praktikum Bab 1:

- [x] **Docker daemon dapat diakses oleh akun praktikum dan Docker Compose menggunakan plugin v2**  
      _Evidence_: Docker Client dan Docker Server Engine versi 29.1.3 serta Docker Compose plugin v2.40.3 dapat diakses langsung oleh user `ubuntu` tanpa kendala perizinan (_permission denied_).  
      ![][image5]

- [x] **Direktori `reports`, `sbom`, dan `keys` tidak dipublikasikan sebagai _web root_**  
      _Evidence_: Struktur direktori kerja laboratorium berada di direktori lokal `~/devsecops-lab/` yang terisolasi dan perizinan direktori sensitif `keys/` dikonfigurasi ketat dengan `chmod 700` (`drwx------`).  
      ![][image11]

- [x] **SecurityOptions menampilkan mekanisme keamanan host Linux yang aktif**  
      _Evidence_: Perintah `docker info --format '{{json .SecurityOptions}}'` membuktikan profil isolasi keamanan aktif pada host, mencakup `apparmor`, `seccomp (profile=builtin)`, dan `cgroupns`.  
      ![][image10]

- [x] **Penyusunan satu paragraf _threat statement_ komprehensif**  
      _Evidence_: Terverifikasi pada Subbab 4.2 melalui tabel threat modeling dan penyusunan satu paragraf _threat statement_ komprehensif untuk seluruh aset direktori laboratorium.


## BAB IV — HASIL DAN PEMBAHASAN

## **4.1 Analisis Hasil**

Pencatatan versi perangkat lunak (Docker Engine 29.x, Docker Compose v2.x, Git, OpenSSL, dan cURL) menjadi bukti awal (_baseline evidence_) yang krusial. Hasil pemindaian kerentanan pada pipeline keamanan sangat bergantung pada versi engine, database CVE, dan parser yang aktif. Pemeriksaan `SecurityOptions` membuktikan bahwa mekanisme keamanan tingkat kernel Linux (seperti _apparmor_, _seccomp_, dan _cgroup_) telah aktif dan siap digunakan untuk membatasi hak akses serta mengisolasi container dari sistem host.

## **4.2 Analisis Ancaman (Threat Modeling)**

| Aset                                        | Aktor Ancaman                                          | Jalur Serangan                                                                                  | Dampak Bisnis                                                                                                  |
| ------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `keys/` (Kunci Kriptografi & Signing)       | Penyerang eksternal / akun lokal tak sah               | Kebocoran _private key_ akibat izin akses longgar atau terekspos ke _web root_ / VCS            | Kompromi tanda tangan digital (_supply chain attack_), pemalsuan identitas rilis, hilangnya integritas artefak |
| `policy/` (Aturan Keamanan OPA/Rego)        | Pengembang internal / penyerang dengan hak tulis lokal | Modifikasi atau _tampering_ aturan _security gate_ pada runner atau host                        | Pelolosan artefak rentan (_bypass security gate_) ke lingkungan produksi                                       |
| `reports/` & `sbom/` (Laporan Audit & SBOM) | Penyerang eksternal (fase _reconnaissance_)            | Akses tidak sah ke direktori laporan audit yang terpapar sebagai _web root_ publik              | Pengungkapan informasi (_information disclosure_) daftar kerentanan (CVE) untuk serangan terarah               |
| `app/` (Kode Sumber Aplikasi)               | Penyerang / aktor internal                             | Penyusupan kode berbahaya (_backdoor_) atau penempatan _hardcoded secrets_ pada direktori kerja | Kompromi keamanan aplikasi sejak tahap kompilasi dan build                                                     |

**Threat Statement:**  
Sebagai _baseline_ laboratorium DevSecOps, aset kritis yang dikelola dalam struktur direktori `~/devsecops-lab/` mencakup kunci kriptografi (`keys/`), aturan kebijakan gerbang keamanan (`policy/`), inventaris komponen serta laporan audit kerentanan (`sbom/`, `reports/`), dan kode sumber aplikasi (`app/`). Aktor ancaman dapat memanfaatkan jalur serangan berupa kesalahan konfigurasi izin akses berkas (seperti _world-readable/writable permissions_) atau paparan direktori kerja sebagai _web root_ publik. Dampak bisnis yang ditimbulkan meliputi kompromi rantai pasok perangkat lunak (_software supply chain attack_), kebocoran rahasia kriptografi, manipulasi kebijakan gerbang keamanan (_security gate bypass_), serta _reconnaissance_ terarah terhadap daftar kerentanan sistem.

![][image11]

## **4.3 Analisis Konfigurasi Keamanan (Security Hardening)**

Berdasarkan analisis ancaman terhadap struktur direktori kerja laboratorium, langkah-langkah pengerasan keamanan (_security hardening_) diterapkan sebagai berikut:

1. **Penerapan Prinsip Least Privilege pada Izin Akses Direktori (POSIX Permissions)**: Direktori sensitif seperti `keys/` dikonfigurasi dengan izin ketat `chmod 700` (`drwx------`), sehingga hanya pemilik (_owner_) yang dapat masuk dan mengakses isinya (sebagaimana diverifikasi pada Gambar 11).
2. **Pencegahan Eksposur Web Root**: Memastikan direktori `reports/`, `sbom/`, dan `keys/` tidak pernah dijadikan dokumen root pada web server publik (Nginx/Apache) ataupun dipublikasikan tanpa mekanisme otentikasi/enkripsi.
3. **Pemberlakuan .gitignore dan Secret Exclusion**: Mengonfigurasi berkas `.gitignore` pada direktori kerja utama untuk mencegah berkas kunci (`*.key`, `*.pem`, `keys/`) dan kredensial sensitif terunggah secara tidak sengaja ke repositori Git publik.
4. **Verifikasi Mekanisme Keamanan Host (SecurityOptions)**: Memanfaatkan isolasi kernel tingkat host (_AppArmor_, _Seccomp_, dan _cgroup_) yang terdeteksi aktif pada Docker daemon untuk membatasi kapabilitas container runtime dan mencegah potensi _container breakout_ ke filesystem host.

## **4.4 Analisis Masalah dan Solusi (Troubleshooting)**

Dalam penyiapan baseline laboratorium, kendala operasional yang dapat terjadi meliputi:

1. **Izin Akses Daemon Docker Tanpa Sudo**: Jika user non-root tidak dapat menjalankan perintah Docker (error `permission denied`), solusinya adalah memasukkan user ke group `docker` (`sudo usermod -aG docker $USER`) dan memuat ulang group dengan `newgrp docker`.
2. **Kesesuaian Versi Komponen**: Perbedaan versi tool antara workstation lokal dan server build CI/CD dapat menyebabkan hasil pemindaian yang inkonsisten. Solusinya adalah mendokumentasikan baseline dan memanfaatkan containerized runners dengan image versi terkunci.

## **4.5 Evaluasi dan Latihan Mandiri**

**1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?**  
Penambahan _scanner_ ke pipeline CI/CD merupakan aspek teknis, sedangkan DevSecOps juga mencakup identifikasi ancaman, mitigasi, kolaborasi, dan perancangan keamanan sejak awal. Alat bantu dapat mendeteksi kerentanan yang diketahui, tetapi tidak menangkap seluruh _edge case_ yang bergantung pada perilaku manusia. Oleh karena itu, keamanan perlu dirancang sejak tahap perancangan dan menjadi tanggung jawab bersama tim DevSecOps dan pengembang.

**2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?**  
Hal yang terpenting dalam _evidence_ terverifikasi adalah telemetri atau metadata. Bukti hasil yang terverifikasi dari seorang ahli mungkin seperti _pentester_ atau QA dapat membuat itu menjadi berbeda karena bereputasi dan berbeda dengan klaim kontrol yang tidak terverifikasi terkhususnya yang hanya asumsi.

**3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?**  
_Shared responsibility_ dalam sebuah tim dibagi antara developer dan tim Ops, di mana developer memastikan tidak adanya kode yang dapat mengundang _threat_ masuk, baik dalam penggunaan _3rd party library_ dan lingkungan pengembangannya, sedangkan Ops berperan melindungi atau isolasi terhadap infra dan runtime dari aplikasi dengan memfasilitasi otomasi. Dengan pembagian ini, temuan kerentanan tidak lagi menjadi ajang saling lempar tanggung jawab, melainkan dikelola bersama sebagai prioritas _backlog_ untuk segera ditindaklanjuti.


## BAB V — KESIMPULAN

DevSecOps adalah mekanisme pengelolaan risiko dan penyediaan bukti jaminan (_evidence_) yang terintegrasi pada seluruh siklus hidup _delivery_ perangkat lunak. Keberhasilan implementasi DevSecOps ditentukan oleh keterpaduan antara budaya kolaborasi, proses tata kelola, dan otomatisasi kontrol keamanan. Penetapan baseline laboratorium pada Bab 1 ini memberikan landasan operasional yang solid dan dapat direplikasi untuk eksperimen keamanan, pemindaian kerentanan, serta pengerasan sistem pada bab-bab berikutnya.


## BAB VI — DAFTAR PUSTAKA

1. NIST SP 800-218 Secure Software Development Framework (SSDF) v1.1.
2. OWASP DevSecOps Guideline.
3. Supply-chain Levels for Software Artifacts (SLSA) v1.0.
4. [DevOps Concept-Day1](https://github.com/ferryas-pens/devsecops/blob/main/bab-01.md)

[image1]: images/image1.png
[image2]: images/image2.png
[image3]: images/image3.png
[image4]: images/image4.png
[image5]: images/image5.png
[image6]: images/image6.png
[image7]: images/image7.png
[image8]: images/image8.png
[image9]: images/image9.png
[image10]: images/image10.png
[image11]: images/image11.png

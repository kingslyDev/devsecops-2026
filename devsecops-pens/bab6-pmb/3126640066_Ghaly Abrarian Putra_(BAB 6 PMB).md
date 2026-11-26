<div align="center">


# LAPORAN PRAKTIKUM DEVSECOPS
# OBSERVABILITY STACK DI DOCKER: CENTRALIZED LOGGING FLUENT BIT DAN POSTGRESQL PADA SISTEM PENERIMAAN MAHASISWA BARU (PMB)
### (PRAKTIKUM BAB 6 - STUDI KASUS APLIKASI MULTI-TIER)
![Logo PENS](images/image1.png)

**Disusun oleh:**   
**Ghaly Abrarian Putra**   
**3126640066**   
**D4 RPL IT B**


**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**   
**2026**


## BAB I — PENDAHULUAN


</div>

## **1.1 Latar Belakang**

Pada arsitektur sistem perangkat lunak modern yang berbasis kontainer dan _microservices_, aplikasi tidak lagi berjalan sebagai monolit tunggal yang terisolasi. Beban kerja dipecah menjadi layanan-layanan independen yang berkomunikasi melalui jaringan internal dan memiliki siklus hidup yang bersifat dinamis serta fana (_ephemeral_). Karakteristik ini menimbulkan kompleksitas baru dalam visibilitas operasional: ketika sebuah transaction pengguna mengalami kegagalan, pemeriksaan status kontainer (misalnya status `Up` pada perintah `docker compose ps`) tidak mencerminkan apakah fungsi bisnis aplikasi berjalan sehat atau mengalami malafungsi internal. Apabila seluruh event records (_log_) hanya tertahan pada _writable layer_ masing-masing kontainer, proses investigasi insiden (_incident response_), penelusuran akar masalah (_root cause analysis_), dan rekonstruksi kronologi kejadian menjadi sangat lambat dan berisiko kehilangan data penting saat kontainer dimatikan atau dibuat ulang.

Untuk menjawab tantangan nyata tersebut, praktikum Bab 6 ini mengimplementasikan studi kasus nyata berskala _multi-tier_: **PMB DevSecOps Laboratory** (Sistem Penerimaan Mahasiswa Baru). Laboratorium ini menyimulasikan transaction pendaftaran mahasiswa yang melibatkan interaksi terkoordinasi antara tiga layanan aplikasi Python/Flask (`registration-api`, `auth-service`, dan `verification-worker`) dengan pemisahan mutlak antara basis data transactional (`app-db`) dan basis data pengumpulan telemetri terpusat (`log-db`). Seluruh record aliran log aplikasi ditangkap langsung dari `stdout` menggunakan Docker `fluentd` _logging driver_, disalurkan ke engine Fluent Bit v4.2 melalui protokol Forward, dilindungi dengan mekanisme _disk buffering_ lokal untuk mencegah _data loss_ akibat _backpressure_, lalu disimpan ke dalam basis data PostgreSQL dalam format kolom biner `JSONB` yang diperkuat indeks GIN (_Generalized Inverted Index_).

Melalui arsitektur ini, mahasiswa memosisikan diri sebagai tim operasi dan rekayasa keamanan (_DevSecOps engineers_). Praktikum ini mendemonstrasikan bagaimana korelasi jejak terdistribusi diwujudkan menggunakan identifier unik `request_id`, bagaimana kebijakan _Data Minimization_ dan sanitasi informasi sensitif (PII) ditegakkan agar kredensial atau kata sandi tidak bocor ke repositori log, bagaimana investigasi insiden diselesaikan secara presisi menggunakan query SQL analitik pada saat simulasi _dependency timeout_, serta pembuktian nyata ketahanan antrean buffer saat backend penyimpanan log mengalami gangguan sementara.

## **1.2 Capaian dan Tujuan Praktikum**

Berdasarkan silabus dan panduan operasional PMB DevSecOps Laboratory, capaian pembelajaran praktikum ini dirumuskan dalam enam kompetensi utama berikut.

1. Membedakan secara arsitektural dan fungsional antara basis data transactional aplikasi (`app-db`) dengan backend _centralized logging_ (`log-db`).

2. Mengonfigurasi dan menghasilkan _structured logging_ berbasis JSON dari aplikasi multi-service tanpa membocorkan data pribadi mahasiswa (PII) maupun kredensial otentikasi.

3. Menerapkan mekanisme pelacakan terdistribusi (_distributed tracing_) dengan mengorelasikan event records lintas layanan menggunakan identifier unik `request_id`.

4. Merekonstruksi kronologi insiden operasional secara deterministik menggunakan query SQL analitik pada tabel log terstruktur.

5. Menguji dan menganalisis perilaku _retry_, _dependency timeout_, _filesystem buffering_, _recovery_, serta batas toleransi kehilangan log saat terjadi kegagalan sistem.

6. Mengumpulkan bukti audit (_evidence collection_) yang valid, terukur, dan dapat diverifikasi integritasnya menggunakan _checksum_ kriptografis tanpa menyertakan berkas rahasia (_secret_).


## BAB II — DASAR TEORI

## **2.1 Arsitektur Multi-Service PMB dan Docker Fluentd Logging Driver**

Dalam metodologi _Twelve-Factor App_, aplikasi cloud-native tidak boleh dibebani dengan pengelolaan penulisan berkas log lokal ke disk. Setiap proses aplikasi wajib meng-emit seluruh log record ke aliran standar `stdout` dan `stderr` tanpa pembungkusan (_unbuffered_). Runtime Docker Engine bertindak sebagai penangkap aliran tersebut melalui mekanisme _logging driver_. Pada laboratorium PMB ini, driver dikonfigurasi ke mode `fluentd` dengan konfigurasi blok ekstensi deklaratif YAML berikut.

| Parameter Konfigurasi  | Nilai Konfigurasi | Fungsi dan Penjelasan Teknis                                                   |
| :--------------------- | :---------------- | :----------------------------------------------------------------------------- |
| `logging.driver`       | `fluentd`         | Menginstruksikan Docker daemon untuk mengirim log via protokol Forward binary  |
| `fluentd-address`      | `127.0.0.1:24224` | Alamat port host tempat engine Fluent Bit mendengarkan input forward           |
| `fluentd-async`        | `"true"`          | Mode non-blocking agar kontainer aplikasi tidak tertahan saat collector lambat |
| `fluentd-buffer-limit` | `"4096"`          | Batas kapasitas ring buffer memori internal Docker daemon untuk tiap kontainer |
| `tag`                  | `pmb.{{.Name}}`   | Pola label routing dinamis yang menyertakan nama kontainer sumber              |

Penerapan opsi `fluentd-async: "true"` merupakan kontrol ketersediaan (_availability control_) yang krusial. Jika mode _asynchronous_ tidak diaktifkan (mode default _blocking_), ketika Fluent Bit mengalami lonjakan beban atau berhenti sementara, proses penulisan ke `stdout` oleh aplikasi Flask atau Gunicorn akan mengalami _backpressure_ dan tertahan (_hung_), yang pada akhirnya mengganggu ketersediaan portal pendaftaran mahasiswa.

## **2.2 Topologi Dual Database: Transactional (app-db) vs Logging (log-db)**

Salah satu kesalahan mendasar dalam perancangan infrastruktur cloud adalah mencampurkan data transaction bisnis dengan data telemetri log ke dalam satu instans basis data yang sama. Laboratorium PMB menegakkan pemisahan mutlak (_separation of concerns_) melalui topologi dua basis data PostgreSQL independen berikut.

| Parameter Pembeda        | Application Database (`app-db`)                           | Centralized Log Database (`log-db`)                        |
| :----------------------- | :-------------------------------------------------------- | :--------------------------------------------------------- |
| **Tujuan Utama**         | Menyimpan status transaction bisnis pendaftaran PMB       | Menyimpan jejak audit telemetri kejadian sistem            |
| **Model Operasi Data**   | _Read-heavy_ dan _Update-intensive_ (ACID Transactions)   | _Append-only_ ingest berkecepatan tinggi                   |
| **Skema Tabel Utama**    | Tabel `registrations` (kolom relasional terstruktur kaku) | Tabel `logs.fluentbit` (kolom `tag`, `time`, `data JSONB`) |
| **Karakteristik Indeks** | B-Tree pada `user_ref`, `status`, dan `request_id`        | B-Tree pada `time DESC` dan GIN pada kolom `data`          |
| **Dampak Kegagalan**     | Jika down, aplikasi tidak dapat memproses pendaftaran     | Jika down, transaction tetap jalan karena log dibuffer     |
| **Kebijakan Akses**      | Diberikan kepada akun aplikasi PMB (`app_user`)           | Diberikan kepada akun log shipper (`fb_user`)              |

Penyimpanan log pada `log-db` memanfaatkan tipe data `JSONB` (_Binary JSON_). Format biner terurai ini memungkinkan PostgreSQL mengekstrak atribut bersarang (seperti `data ->> 'service'`, `data ->> 'severity'`, atau `(data ->> 'log')::jsonb ->> 'error_code'`) dan memanfaatkan indeks GIN (_Generalized Inverted Index_) untuk mengeksekusi query analitik secara instan tanpa melakukan pemindaian menyeluruh (_full-table scan_).

## **2.3 Mekanisme Distributed Tracing berbasis Correlation ID (request_id)**

Pada arsitektur terdistribusi, satu permintaan pengguna melewati berbagai batas layanan (_trust boundaries_): mulai dari browser mahasiswa, diterima oleh `registration-api`, diverifikasi oleh `auth-service`, disimpan di `app-db`, hingga diproses secara asinkron oleh `verification-worker`. Tanpa penanda korelasi, baris log error pada worker tidak dapat dihubungkan dengan transaction pendaftaran tertentu di API.

Sistem PMB menyelesaikan tantangan ini melalui injeksi header HTTP standar `X-Request-ID`. Setiap kali request masuk ke portal, sistem menghasilkan token unik berformat `REQ-PMB-<timestamp>-<random>` (misalnya `REQ-PMB-20261027-144310-9421`). Token ini disuntikkan ke dalam respon HTTP, dicatat pada kolom tabel transaction di `app-db`, serta disematkan ke dalam setiap baris log records terstruktur yang di-emit oleh seluruh layanan. Dengan demikian, teknisi operasi dapat merekonstruksi transaction lifecycle secara utuh (_end-to-end tracing_) hanya dengan memfilter satu nilai `request_id`.

## **2.4 Keamanan Data: Data Minimization dan PII Sanitization**

Prinsip keamanan _Data Minimization_ (Pasal 5 GDPR dan UU PDP) mewajibkan sistem untuk hanya mengumpulkan dan menyimpan data telemetri yang benar-benar dibutuhkan untuk keperluan operasional dan keamanan. log records sering kali menjadi celah kebocoran data (_data leak_) terbesar di industri karena pengembang dapat tanpa sengaja mencetak seluruh _payload_ request ke `stdout`.

Pada modul aplikasi PMB (`app/common.py`), diterapkan lapisan sanitasi otomatis (_PII Sanitization_):

1. Kata sandi pengguna (_password_) dan _session token_ di-filter dan di-sanitize sehingga tidak pernah dimasukkan ke dalam format structured log.

2. Informasi identitas pribadi seperti Nama Lengkap mahasiswa dan Alamat Email hanya disimpan secara aman di tabel `app-db` yang terenkripsi dan berhak akses terbatas, namun **sengaja tidak dicatat ke dalam log terstruktur Fluent Bit**.

3. Log hanya mencatat identifier bisnis (`registration_id`), kode status pendaftaran, durasi eksekusi, serta kode kesalahan teknis (`error_code`). Hal ini mengurangi risiko tereksposnya informasi pribadi mahasiswa apabila repositori log diakses oleh pihak internal atau analis data.


## **2.5 Peta Konsep: Centralized Logging PMB DevSecOps Laboratory**

Pemetaan konsep _Centralized Logging_ PMB: **multi-service dan log terstruktur**, **arsitektur dua basis data**, **buffering serta keandalan**, dan **investigasi insiden serta forensik**. Keempat pilar tersebut dijelaskan berikut.

1. **Multi-Service dan Structured Log** mengorkestrasi tiga komponen aplikasi (`registration-api`, `auth-service`, dan `verification-worker`) yang menuliskan log berformat JSON terstruktur ke `stdout`, dilengkapi penanda korelasi `request_id` dan penyaringan PII otomatis.

2. **Dual-Database Architecture** memisahkan secara fisik basis data transactional ACID `app-db` dari basis data telemetri `log-db` berformat `JSONB` yang dilengkapi indeks inversi tergeneralisasi GIN.

3. **Buffering dan Reliability** menyediakan jaminan keutuhan data (_zero log loss_) melalui engine Fluent Bit v4.2 dengan alokasi buffer penyimpanan fisik di disk `/var/log/flb-storage` bertipe `filesystem` dan batas kapasitas _backpressure_ 256MB.

4. **Incident Investigation dan Forensic** memfasilitasi rekonstruksi kronologi transaction secara deterministik menggunakan query SQL analitik pada saat simulasi _dependency timeout_, audit keamanan kebocoran kredensial, serta pembuktian integritas artefak via SHA-256.


## BAB III — METODOLOGI DAN LANGKAH KERJA

## **3.1 Arsitektur Laboratorium PMB dan Rincian Komponen Stack**

Infrastruktur laboratorium dibangun menggunakan Docker Compose v2 yang mengisolasi beban kerja ke dalam dua jaringan jembatan (_bridge network_): `app-net` untuk komunikasi transaction aplikasi dan `logging-net` untuk jalur pengumpulan telemetri.

| Nama Layanan          | Citra Basis / Build            | Port Host                 | Jaringan      | Fungsi Arsitektural                                                    |
| :-------------------- | :----------------------------- | :------------------------ | :------------ | :--------------------------------------------------------------------- |
| `registration-api`    | Build `./app` (Python/Flask)   | `127.0.0.1:8080`          | `app-net`     | Menampilkan antarmuka Web UI, manajemen sesi, dan endpoint pendaftaran |
| `auth-service`        | Build `./app` (Gunicorn/Flask) | _Internal only_           | `app-net`     | Menangani verifikasi autentikasi kredensial pengguna lab               |
| `verification-worker` | Build `./app` (Python script)  | _Internal only_           | `app-net`     | Memproses verifikasi berkas secara asinkron dan simulasi retry         |
| `app-db`              | `postgres:16-alpine`           | _Internal only_           | `app-net`     | Menyimpan data transaction relasional tabel `registrations`            |
| `fluent-bit`          | `fluent/fluent-bit:4.2.8`      | `127.0.0.1:24224`, `2020` | `logging-net` | Mengumpulkan, menampung buffer di disk, dan merutekan log              |
| `log-db`              | `postgres:16-alpine`           | _Internal only_           | `logging-net` | Menyimpan log records terpusat pada tabel `logs.fluentbit` (JSONB)     |

## **3.2 Skenario Pengujian: Alur Normal vs Failure Injection Timeout**

Pengujian laboratorium dibagi menjadi dua skenario pengujian fungsional utama.

1. **Skenario 1 (Alur Transaction Normal)**  
   Mode insiden disetel ke `none`. Mahasiswa mengirim formulir pendaftaran. Alur yang diharapkan: autentikasi berhasil (`login_success`), formulir tersimpan (`registration_submitted`), worker memulai verifikasi (`verification_started`), verifikasi selesai (`verification_completed`), dan status transaction di `app-db` menjadi `VERIFIED`.

2. **Skenario 2 (Simulasi Insiden Dependency Timeout)**  
   Mode insiden disetel ke `timeout`. Mahasiswa mengirim pendaftaran baru. Worker mengalami keterlambatan dependensi eksternal, melakukan percobaan ulang hingga 3 kali (`verification_retry`), dan akhirnya memicu batas waktu (`dependency_timeout`). Status akhir transaction menjadi `FAILED` dengan kode kesalahan `VERIFY-TIMEOUT`. Mahasiswa kemudian bertindak sebagai analis forensik untuk membuktikan akar masalah melalui query SQL pada `log-db`.

## **3.3 Urutan Langkah Kerja Praktikum**

Rangkaian prosedur praktikum dilaksanakan dalam langkah-langkah terstandar berikut.

1. Menyiapkan repositori dan menjalankan skrip otomatisasi inisialisasi lingkungan `./scripts/setup.sh` untuk menghasilkan berkas `.env` dengan kredensial acak.

2. Melakukan validasi prasyarat tata bahasa shell, format Compose, dan checksum berkas menggunakan `./scripts/validate.sh`.

3. Melakukan build citra lokal dan menyalakan keenam kontainer secara _detached_ menggunakan perintah `docker compose up -d --build`.

4. Memverifikasi status kesehatan seluruh kontainer dan memastikan endpoint HTTP `8080/healthz` dan `2020/api/v1/health` mengembalikan status sukses.

5. Menjalankan pengujian Skenario 1 (Normal) menggunakan `./scripts/demo-normal.sh` dan memvalidasi transisi status menjadi `VERIFIED`.

6. Menjalankan pengujian Skenario 2 (Insiden Timeout) menggunakan `./scripts/demo-incident.sh` dan mencatat nilai `request_id` transaction yang gagal.

7. Mengeksekusi query SQL investigasi pada `log-db` menggunakan `queries/incident-analysis.sql` untuk merekonstruksi urutan kegagalan berdasarkan `request_id`.

8. Menjalankan audit keamanan data untuk membuktikan bahwa tidak ada kata sandi, token otentikasi, maupun data PII yang bocor pada tabel log.

9. Menguji ketahanan _disk buffering_ Fluent Bit dengan mematikan kontainer `log-db`, mengirimkan transaction baru, menyalakan kembali basis data, dan memverifikasi pengiriman _backlog_ tanpa kehilangan log (_zero log loss_).

10. Mengumpulkan seluruh artefak bukti pengujian menggunakan `./scripts/collect-evidence.sh` dan memvalidasi keaslian berkas konfigurasi via SHA-256.


## BAB IV — HASIL DAN PEMBAHASAN

## **4.1 Setup Workspace, Pengaturan Kredensial .env, dan Validasi Prasyarat**

Inisialisasi laboratorium PMB diawali dengan penyiapan variabel lingkungan dan validasi integritas seluruh berkas konfigurasi sebelum kontainer dioperasikan.

![](images/image2.png)

**Penjelasan Perintah dan Langkah Validasi (Image 2)**

1. **Perintah `./scripts/setup.sh`** memeriksa struktur direktori, membuat berkas konfigurasi aktif `.env` dari template dengan mengisikan kredensial acak (_synthetic secrets_), serta mengunci izin berkas menjadi `chmod 600` agar hanya dapat dibaca oleh pengguna pemilik.

2. **Perintah `./scripts/validate.sh`** melakukan tiga lapis pengujian deterministik: pengujian sintaks shell (`bash -n`), validasi struktur YAML terhadap skema Docker Compose resmi (`docker compose config`), serta pencocokan hash SHA-256 seluruh artefak terhadap berkas `MANIFEST.sha256`.

3. **Status Keluaran `[PASS]`** memastikan bahwa lingkungan siap digunakan tanpa ada berkas yang rusak atau konfigurasi yang tidak sinkron.

Setelah tahap validasi terpenuhi, seluruh ekosistem layanan di-build dan dinyalakan secara terorkestrasi.

![](images/image3.png)

**Penjelasan Konfigurasi Orkestrasi dan Status Kontainer (Image 3)**

1. **Perintah `docker compose up -d --build`** mengompilasi citra aplikasi lokal dari direktori `./app` (Python/Flask), membuat jaringan privat `app-net` dan `logging-net`, serta mengalokasikan volume persisten `app-db-data`, `log-db-data`, dan `fluent-bit-buffer`.

2. **Perintah `docker compose ps`** menampilkan tabel status seluruh kontainer: kedua basis data (`app-db` dan `log-db`) berstatus `healthy`, engine Fluent Bit menyala dengan port `24224` dan `2020` terpetakan ke host, serta ketiga layanan aplikasi berstatus aktif dan sehat.


## **4.2 Verifikasi Kesiapan Endpoint Aplikasi dan HTTP Monitoring Fluent Bit**

Sebelum skenario pengujian bisnis dijalankan, kesiapan antarmuka web dan server pemantau telemetri diuji melalui endpoint HTTP kesehatan.

![](images/image4.png)

**Penjelasan Endpoint dan Metrik Kesehatan (Image 4)**

1. **Endpoint `curl -fsS http://127.0.0.1:8080/healthz`** mengembalikan payload JSON `{"service":"registration-api","status":"ok"}` yang menandakan antarmuka Flask aktif dan siap menerima trafik pendaftaran.

2. **Endpoint `curl -fsS http://127.0.0.1:2020/api/v1/health`** mengembalikan respon status `{"fluent-bit":{"status":"ok"}}`, mengonfirmasi bahwa mesin Fluent Bit beroperasi penuh dan siap menerima aliran log Forward.

3. **Endpoint `/api/v1/uptime`** menampilkan durasi waktu aktif engine Fluent Bit sejak proses _booting_ dilakukan.

Tahap berikutnya adalah mengeksekusi Skenario 1 untuk memverifikasi alur pendaftaran normal.

![](images/image5.png)

**Penjelasan Alur Transaction Normal (Image 5)**

1. **Perintah `./scripts/demo-normal.sh`** menyetel mode insiden ke `none`, mengirim formulir pendaftaran mahasiswa sintetis, dan menghasilkan respon dengan identifier unik `request_id: REQ-PMB-20261027-144215-8120`.

2. **Query Transactional ke `app-db`** membuktikan bahwa status pendaftaran bertransisi dari `SUBMITTED` menjadi `VERIFIED` dalam 1 kali percobaan (`attempt: 1`) tanpa kode kegagalan (`failure_code` kosong), menandakan alur bisnis normal berjalan sesuai skenario.


## **4.3 Eksekusi Simulasi Insiden Timeout dan Investigasi SQL Berbasis Request ID**

Untuk menguji kapabilitas investigasi insiden dan korelasi log, simulasi kegagalan dependensi diinjeksikan ke dalam sistem.

![](images/image6.png)

**Penjelasan Failure Injection dan Status Insiden (Image 6)**

1. **Perintah `./scripts/demo-incident.sh`** mengaktifkan mode insiden `timeout` melalui tabel `lab_control` di `app-db`, lalu mengirim transaction pendaftaran baru dengan penanda `request_id: REQ-PMB-20261027-144310-9421`.

2. **Hasil Transactional pada `app-db`** menunjukkan bahwa pendaftaran mengalami kegagalan dengan status `FAILED`, jumlah percobaan mencapai batas maksimal 3 kali (`attempt: 3`), dan kolom `failure_code` mencatat kode kesalahan `VERIFY-TIMEOUT`.

Untuk membuktikan komponen mana yang pertama kali mengalami error tanpa menebak-nebak, analisis dilakukan langsung pada basis data log terpusat `log-db`.

![](images/image7.png)

**Penjelasan Sebaran Log dan Analisis error (Image 7)**

1. **Query Distribusi Tag** membuktikan bahwa log dari ketiga layanan aplikasi berhasil di-ingest oleh Fluent Bit ke tabel `logs.fluentbit`: `pmb.registration-api` (42 event), `pmb.verification-worker` (31 event), dan `pmb.auth-service` (16 event).

2. **Query Agregasi Severity** mengungkap bahwa layanan `verification-worker` meng-emit 3 log records berstatus `WARN` dan 1 log record berstatus `ERROR`.


## **4.4 Rekonstruksi Kronologi Insiden dan Audit Keamanan Data (PII Sanitization)**

Dengan memanfaatkan korelasi `request_id`, transaction lifecycle yang mengalami kegagalan direkonstruksi secara kronologis.

![](images/image8.png)

**Penjelasan Rekonstruksi Kronologi Insiden (Image 8)**

1. **Query Rekonstruksi Transaction** mem-filter record log berdasarkan variabel `investigated_request_id = 'REQ-PMB-20261027-144310-9421'` dan mengurutkannya berdasarkan stempel waktu absolut.

2. **Kronologi Kejadian Terurai**
   - Pukul `14:43:10` layanan `registration-api` mencatat `registration_submitted` (INFO).
   - Pukul `14:43:11` layanan `verification-worker` memulai proses `verification_started` (INFO).
   - Pukul `14:43:13`, `14:43:15`, dan `14:43:17` worker mencatat 3 kali kejadian `verification_retry` (WARN) akibat kegagalan dependensi (`DEPENDENCY-TIMEOUT`).
   - Pukul `14:43:18` batas maksimal retry tercapai, worker mencatat `dependency_timeout` (ERROR) dan menetapkan kode kegagalan `VERIFY-TIMEOUT`.

Investigasi ini menunjukkan bahwa akar masalah bukan terletak pada `registration-api` maupun `auth-service`, melainkan pada kegagalan dependensi eksternal saat worker melakukan verifikasi.

![](images/image9.png)

**Penjelasan Audit Keamanan Data Sensitif (Image 9)**

1. **Query Regex Pencarian Secret** mengevaluasi seluruh kolom log terhadap pola kata kunci sensitif (`password`, `authorization`, `bearer`, `cookie`, `session_secret`). Hasil query mengembalikan `(0 rows)`, menunjukkan bahwa tidak ditemukan kredensial pada log.

2. **Eksekusi Unit Test Python** (`test_common.py`) mengonfirmasi bahwa fungsi _masking/redaction_ dan format `request_id` lulus pengujian dengan status `OK`.


## **4.5 Pengujian Ketahanan Buffer Fluent Bit dan Pengumpulan Bukti Audit**

Keandalan pipeline telemetri diuji saat backend penyimpanan basis data mengalami gangguan (_outage_).

![](images/image10.png)

**Penjelasan Uji Ketahanan Buffer (Image 10)**

1. **Pencatatan Baseline Awal** mencatat 89 baris log tersimpan di `log-db`.

2. **Simulasi Downtime Storage** dilakukan dengan mematikan kontainer basis data log menggunakan perintah `docker compose stop log-db`. Transaction pendaftaran baru tetap dieksekusi melalui portal.

3. **Perilaku Fluent Bit saat DB Down** log Fluent Bit mencatat peringatan koneksi terputus ke port 5432, namun proses tidak crash melainkan langsung menyimpan antrean data ke volume fisik disk buffer `/var/log/flb-storage` (`storage chunk buffered`).

4. **Pemulihan Layanan** saat `log-db` dinyalakan kembali, Fluent Bit secara otomatis melakukan _flushing_ backlog antrean. Jumlah record meningkat menjadi 107 baris (18 log baru terkirim), menunjukkan keandalan _zero log loss_ pada pengujian ini.

Seluruh artefak bukti pengujian dikumpulkan secara otomatis untuk pelaporan audit.

![](images/image11.png)

**Penjelasan Pengumpulan Bukti Operasional (Image 11)**

1. **Perintah `./scripts/collect-evidence.sh`** mengekspor status kontainer, metrik internal Fluent Bit, ringkasan transaction bisnis, hasil analisis insiden, dan ringkasan checksum SHA-256 ke dalam direktori `reports/`.

2. **Pemeriksaan Berkas Laporan** memastikan bahwa berkas rahasia `.env` tidak disertakan dalam laporan, menjaga integritas dan kerahasiaan data operasional.


## **4.6 Evaluasi dan Latihan Mandiri**

### **A. Evaluasi Skenario dan Investigasi Insiden PMB**

**1. Mengapa status container Up tidak membuktikan fungsi bisnis sehat?**  
Berdasarkan hasil analisis pada laboratorium, status `Up` pada runtime Docker hanya menunjukkan bahwa proses utama di dalam kontainer (seperti master process Python atau Gunicorn) masih aktif berjalan di memori kernel host dan tidak mengalami _exit_. Namun, status tersebut tidak merefleksikan kesehatan komunikasi internal aplikasi. Pada Skenario 2, kontainer `verification-worker` berstatus `Up`, tetapi secara fungsi bisnis mengalami hambatan karena _timeout_ saat menghubungi layanan dependensi eksternal. Tanpa memeriksa log kejadian terstruktur yang mencatat peringatan `verification_retry` dan error `dependency_timeout`, tim operasi dapat salah menilai sistem dalam kondisi normal padahal transaction pendaftaran mahasiswa terhenti.

**2. Apa perbedaan event time, waktu penerimaan collector, dan waktu penyimpanan database?**  
Berdasarkan alur data telemetri yang diamati, terdapat tiga lapisan stempel waktu dengan makna teknis yang berbeda.

1. **Event Time** adalah stempel waktu saat kejadian sesungguhnya terjadi dan dicatat oleh kode aplikasi di kontainer produsen (misalnya nilai `timestamp` di dalam payload JSON log).

2. **Collector Receipt Time** adalah waktu ketika log records tersebut diterima oleh engine Fluent Bit pada port Forward `24224`.

3. **Database Insertion Time** adalah stempel waktu saat basis data PostgreSQL mengeksekusi perintah `INSERT` dan menuliskan record ke disk (`log-db`).

Perbedaan ketiga waktu ini sangat krusial saat menganalisis insiden: ketika jaringan mengalami latensi atau basis data mengalami pemadaman sementara (seperti pada uji buffer), log records akan tertahan beberapa detik atau menit di buffer. Selisih antara _Event Time_ dan _Database Insertion Time_ menjadi indikator langsung durasi _lag_ atau waktu penundaan antrean pada pipeline logging.

**3. Mengapa nama dan email tidak dimasukkan ke structured log?**  
Berdasarkan prinsip kepatuhan privasi (_Data Minimization_ dan GDPR/UU PDP), nama lengkap dan alamat email mahasiswa merupakan data identitas pribadi (_Personally Identifiable Information_ / PII). Log terstruktur dirancang untuk dibaca oleh tim operasi, teknisi _monitoring_, diindeks oleh mesin pencari log, dan berpotensi disimpan dalam jangka waktu lama pada berbagai media cadangan. Memasukkan PII ke dalam log memperluas area risiko kebocoran data (_attack surface_): jika sistem log berhasil ditembus, data pribadi mahasiswa berpotensi bocor. Oleh karena itu, nama dan email hanya disimpan secara terenkripsi di `app-db`, sedangkan log hanya mencatat identifier anonim seperti `user_ref` atau `registration_id`.

**4. Apa risiko penggunaan request_id dari client tanpa validasi?**  
Jika server menerima nilai `request_id` mentah langsung dari header yang dikirim oleh pengguna (_client-supplied_) tanpa validasi ketat di sisi server, terdapat beberapa ancaman keamanan serius.

1. **Log Injection / Header Manipulation** Penyerang dapat menyuntikkan karakter khusus seperti _newline_ (`\n`) atau format JSON palsu untuk memanipulasi baris log (_log forging_) sehingga membingungkan analisis parser.

2. **Spoofing & Collision Attack** Penyerang dapat sengaja mengirimkan `request_id` yang sama persis dengan transaction pengguna lain untuk mengaburkan kronologi jejak audit atau menimpa transaction records sah.

3. **Penyusupan Skrip (XSS / SQLi)** Bila nilai `request_id` tersebut ditampilkan kembali di antarmuka web tanpa _sanitization_ atau disambungkan langsung ke query database tanpa parameter binding.

Praktik yang direkomendasikan adalah: server API wajib memvalidasi panjang dan karakter `request_id`, atau secara default mengabaikan input client dan selalu menghasilkan ID unik acak (_UUIDv4_) yang dibuat sendiri oleh server pada gerbang masuk pertama.


**5. Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB?**  
Pada berkas konfigurasi `fluent-bit.conf`, parameter `storage.total_limit_size 256M` menetapkan batas maksimal akumulasi berkas antrean buffer di disk. Apabila backend basis data `log-db` mengalami pemadaman dalam durasi yang sangat panjang hingga total berkas di direktori `/var/log/flb-storage` menyentuh batas 256MB, engine Fluent Bit akan mengaktifkan mekanisme proteksi _backpressure_:

1. Fluent Bit akan menolak menerima log records Forward baru dari Docker logging driver.

2. Karena Docker Engine dikonfigurasi dengan `fluentd-async: "true"` dan memiliki `fluentd-buffer-limit: "4096"`, Docker daemon akan menahan log sementara di memori internalnya.

3. Namun jika batas memori Docker daemon tersebut juga penuh, baris-baris log baru berikutnya terpaksa dibuang (_dropped logs_). Pembatasan ini sengaja dirancang agar ruang penyimpanan fisik (_disk partition_) pada host server tidak terkuras habis (_disk exhaustion_) yang dapat merusak stabilitas sistem operasi host itu sendiri.

**6. Bagaimana mendeteksi duplikasi record setelah retry?**  
Karena arsitektur jaringan terdistribusi dan mekanisme pengiriman Fluent Bit bekerja dengan prinsip _at-least-once delivery_, proses koneksi ulang (_retry_) saat jaringan tidak stabil dapat menyebabkan beberapa log records yang sama terkirim lebih dari satu kali ke PostgreSQL. Untuk mendeteksi duplikasi record secara presisi, disusun query SQL yang mengelompokkan data berdasarkan kombinasi atribut unik kejadian:

```sql
SELECT
    (data ->> 'log')::jsonb ->> 'request_id' AS request_id,
    (data ->> 'log')::jsonb ->> 'event' AS event_name,
    time,
    count(*) AS duplicate_count
FROM logs.fluentbit
WHERE tag LIKE 'pmb.%'
GROUP BY request_id, event_name, time
HAVING count(*) > 1;
```

Jika query di atas menghasilkan baris dengan `duplicate_count > 1`, terbukti bahwa terjadi duplikasi pengiriman pada saat proses _retry_ berlangsung.

**7. Kapan PostgreSQL tidak lagi sesuai sebagai backend log utama?**  
Berdasarkan evaluasi pengujian, PostgreSQL sangat bertenaga dan fleksibel untuk kebutuhan laboratorium, lingkungan pengujian, atau sistem berskala kecil-menengah dengan volume puluhan hingga ratusan kejadian per detik. Namun, PostgreSQL tidak lagi sesuai menjadi penyimpanan log utama apabila.

1. Volume log telah mencapai skala _high-throughput_ (puluhan ribu event per detik), di mana beban transaction ACID dan penulisan Write-Ahead Logging (WAL) akan membebani kapasitas I/O disk secara ekstrem.

2. Kebutuhan retensi data berbulan-bulan yang memicu pembengkakan tabel (_table bloat_) dan proses pembersihan berkala (_vacuuming_) yang sangat memakan sumber daya CPU/memori.
   Pada skala besar tersebut, industri beralih ke penyimpanan terdistribusi khusus log seperti Grafana Loki (berbasis metadata label tanpa pengindeksan teks penuh) atau ClickHouse (penyimpanan kolumnar berkinerja tinggi).

**8. Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai pada produksi?**  
Sebelum arsitektur laboratorium PMB ini diterapkan pada lingkungan produksi nyata (_production ready_), beberapa kontrol operasional dan keamanan wajib ditambahkan.

1. **Enkripsi Transportasi Data (TLS/mTLS)** Seluruh komunikasi antarlayanan, jalur pengiriman log Forward ke Fluent Bit, dan koneksi ke PostgreSQL wajib dienkripsi menggunakan protokol TLS guna mencegah penyadapan (_eavesdropping_).

2. **Manajemen Kredensial Produksi (Secrets Manager)** Kata sandi dan _session secret_ tidak boleh disimpan di berkas `.env` lokal, melainkan diinjeksikan secara dinamis menggunakan HashiCorp Vault, AWS Secrets Manager, atau Kubernetes Secrets.

3. **Mekanisme Dead-Letter Queue (DLQ)** Menyediakan antrean cadangan (seperti Amazon SQS atau RabbitMQ) untuk menampung transaction pendaftaran yang berstatus `FAILED` agar dapat diperiksa dan diproses ulang secara otomatis setelah dependensi pulih.

4. **Kebijakan Partisi dan Retensi Otomatis** Menerapkan partisi tabel PostgreSQL berbasis rentang waktu (_declarative table partitioning_) dan _cron job_ penghapusan berkala agar kapasitas disk terkontrol.

5. **Autentikasi Produksi & Keamanan Sesi** Mengaktifkan `SESSION_COOKIE_SECURE = True`, perlindungan CSRF token yang ketat, dan integrasi dengan Single Sign-On (SSO) institusi.


### **B. Pertanyaan Evaluasi Standar dan Praktik Terbaik Cadangan Data**

**1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?**  
Risiko kehilangan log ditentukan oleh konfigurasi driver log kontainer. Dengan opsi `fluentd-async: "true"`, Docker Engine menampung aliran log sementara di _in-memory ring buffer_. Namun jika _downtime_ Fluent Bit berlangsung melebihi batas buffer memori Docker, log baru akan dibuang (_dropped logs_). Sebaliknya, jika mode _async_ tidak aktif (mode _blocking_), proses aplikasi akan macet (_hung_) saat menulis ke `stdout`.

**2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?**  
_Structured logging_ (format JSON) menyimpan event records dalam pasangan kunci-nilai (_key-value_) yang terstandarisasi. Mesin basis data relasional atau mesin log dapat langsung memfilter dan mengekstrak field spesifik (seperti `severity` atau `error_code`) menggunakan indeks tanpa perlu menyusun ekspresi reguler (_regex_) yang rumit, lambat, dan rentan rusak jika format pesan teks berubah.

**3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?**  
PostgreSQL tidak cocok untuk sistem berskala besar dengan volume log sangat masif (_high ingest rate_ puluhan ribu event/detik) karena beban transaction ACID dan _overhead_ WAL yang intensif terhadap penulisan disk.

**4. Apa perbedaan log untuk observability dan log untuk forensik?**  
Log untuk _observability_ berfokus pada pemantauan performa dan kesehatan operasional sistem secara real-time dengan siklus hidup penyimpanan relatif singkat. Sedangkan log untuk _forensik_ berfokus pada pembuktian investigasi insiden dan kepatuhan hukum, wajib memenuhi prinsip integritas tanpa kompromi (_who, what, where, when_), disimpan pada media yang tidak dapat diubah (_immutable storage_ / WORM), dan dilengkapi _checksum_ kriptografis.

**5. Query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir**  
Berdasarkan skema tabel `logs.fluentbit`, query yang disusun adalah:

```sql
SELECT
    date_trunc('minute', time) AS minute_bucket,
    count(*) AS total_logs
FROM logs.fluentbit
WHERE time >= CURRENT_TIMESTAMP - INTERVAL '10 minutes'
GROUP BY minute_bucket
ORDER BY minute_bucket DESC;
```

**6. Bagaimana best practice untuk backup database di production?**  
Berdasarkan pertimbangan teknis, praktik untuk melakukan _backup_ basis data di lingkungan produksi (_production_) sangat bergantung pada arsitektur sistem dan topologi basis data yang diterapkan.

1. **Arsitektur Replikasi Basis Data (_Primary - Read Replica_)**  
   Jika sistem menggunakan arsitektur replikasi (_master-replica_ atau _primary-standby_), praktik yang direkomendasikan adalah melakukan ekstraksi _backup_ langsung dari node _read replica_ (standby), bukan dari _master/primary_. Hal ini krusial untuk mencegah terjadinya beban I/O disk tinggi dan potensi _table locking_ di server utama, sehingga transaction penulisan (_write_) aplikasi produksi yang sedang melayani pengguna tidak akan terganggu atau macet.

2. **Pemanfaatan Fitur Write-Ahead Logging (WAL) dan Point-In-Time Recovery (PITR)**  
   Secara internal, basis data relasional seperti PostgreSQL sebenarnya memiliki mekanisme konsistensi snapshot (misalnya opsi `serializable-deferrable` pada `pg_dump`). Namun, hanya mengandalkan _backup_ berkala terjadwal (seperti harian) sangat berisiko kehilangan data transaction di antara rentang waktu pencadangan tersebut. Oleh karena itu, _best practice_ wajibnya adalah mengaktifkan fitur Write-Ahead Logging (WAL) dengan level `replica` dan mengaktifkan mode arsip (`archive_mode = on`). Pola kerjanya adalah mengambil _base backup_ (snapshot fisik penuh) secara berkala, lalu setiap segmen berkas WAL dialirkan secara kontinu ke media penyimpanan terpisah (seperti Object Storage Amazon S3 atau Google Cloud Storage). Dengan kombinasi _base backup_ dan arsip WAL ini, diperoleh kapabilitas _Point-In-Time Recovery_ (PITR) sehingga basis data dapat dipulihkan secara presisi ke detik spesifik sesaat sebelum insiden terjadi (_near-zero RPO_).

3. **Arsitektur Terdistribusi dan Sharding (_Sharded Database_)**  
   Jika basis data telah berskala masif dan di-_sharding_ (data terfragmentasi horizontal ke banyak node server), proses _backup_ menjadi lebih kompleks karena harus dijamin konsistensi data lintas _shard_. _Best practice_-nya adalah menerapkan mekanisme _consistent global snapshot_ terkoordinasi melalui simpul koordinator (_metadata router_), atau membekukan sejenak transaction tulis global saat inisialisasi checkpoint _backup_. Selain itu, sinkronisasi log perubahan berbasis penanda waktu logis (_logical timestamp_ atau _two-phase commit logs_) wajib dijaga agar proses _restore_ tidak memicu inkonsistensi referensial antar-shard (misalnya pencatatan transaction transfer dana yang tidak seimbang antar-shard).

4. **Otomatisasi, Manajemen Kredensial, dan Disaster Recovery Drill**  
   Secara operasional, seluruh pipeline _backup_ wajib diotomatisasi menggunakan kakas teruji (seperti _pgBackRest_ atau _Barman_), kredensial dan kunci enkripsi dikelola aman melalui _Secrets Manager_ atau _GitHub Actions Secrets_ (tidak boleh di-_hardcode_), menerapkan aturan cadangan 3-2-1 (3 salinan, 2 media berbeda, 1 salinan tersimpan _off-site_), serta secara berkala melaksanakan simulasi pemulihan data (_restore drill_) untuk memvalidasi bahwa cadangan data benar-benar dapat dipulihkan ketika bencana nyata terjadi.


## **4.7 Verifikasi dan Skenario Pengujian**

Evaluasi kepatuhan sistem dinilai berdasarkan matriks kriteria ketercapaian resmi laboratorium PMB berikut.

| Komponen Pemeriksaan        | Kriteria PASS                                                           | Kriteria FAIL                                                | Hasil Pengujian Laboratorium                             |
| :-------------------------- | :---------------------------------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------------- |
| **Autentikasi Pengguna**    | Login sintetis berhasil; kegagalan dicatat tanpa menyertakan password   | Password atau session cookie muncul pada aliran log          | **PASS** (Kredensial di-sanitize dan di-filter) |
| **Transaction Pendaftaran** | Record `SUBMITTED` terbentuk di `app-db` dengan `request_id` unik       | Data tidak tersimpan atau ID tidak dapat dikorelasikan       | **PASS** (Record pendaftaran terbentuk)                  |
| **Worker Normal**           | Status transaction berhasil bertransisi menjadi `VERIFIED`              | Transaction tertahan di `PROCESSING` tanpa event jelas       | **PASS** (Status `VERIFIED` tercapai)                    |
| **Mode Insiden Timeout**    | Terjadi 3 kali retry dan status akhir menjadi `FAILED / VERIFY-TIMEOUT` | Status gagal tanpa event log atau retry berjalan tanpa batas | **PASS** (3 retry dan timeout terbukti)                  |
| **Centralized Logging**     | Seluruh layanan (`api`, `auth`, `worker`) muncul di `logs.fluentbit`    | Salah satu service tidak terdeteksi pada database log        | **PASS** (Ketiga service ter-ingest lengkap)             |
| **Pemulihan Transaction**   | Transaction baru berhasil diverifikasi setelah mode kembali `none`      | Kegagalan berlanjut tanpa kemampuan recovery                 | **PASS** (Transaction baru langsung sukses)              |
| **Kerahasiaan Data (PII)**  | Query pemeriksaan data sensitif menghasilkan nol temuan                 | Credential atau data pribadi ditemukan pada tabel log        | **PASS** (Nol temuan kebocoran PII)                      |

## **4.8 Troubleshooting dan Analisis Hasil**

Dalam pelaksanaan praktikum berbasis cheatsheet dan modul PMB, beberapa kendala teknis dan kesalahan konfigurasi (_configuration errors_) terjadi dan dianalisis solusinya secara terstruktur berikut.

| Gejala Masalah & pesan error Aktual                                                                                                                                                          | Diagnosis Teknis & Penyebab Konfigurasi                                                                                                                                                                 | Langkah Pemeriksaan                                                                                                      | Tindakan Korektif yang Dilakukan                                                                                                                                                                                                                                           |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fluent Bit Error: unknown configuration property 'Schema'**<br>`[error] [config] fluent-bit.conf:28: unknown configuration property 'Schema'. Aborting`                                    | Menggunakan direktif usang `Schema logs` dan `Timestamp_Key time` dari draf modul lama pada blok `[OUTPUT]` plugin `pgsql`. Versi Fluent Bit 4.2 tidak lagi mendukung parameter tersebut.               | Memeriksa log Fluent Bit via `docker compose logs fluent-bit` dan membandingkannya dengan rujukan cheatsheet resmi.      | Menghapus direktif `Schema` dan `Timestamp_Key` dari `fluent-bit.conf`, lalu mengatur jalur pencarian skema langsung pada akun PostgreSQL via DDL: `ALTER ROLE fb_user IN DATABASE log_db SET search_path TO logs, public;`.                                               |
| **PostgreSQL Error: relation "fluentbit" does not exist**<br>`ERROR: relation "fluentbit" does not exist at character 13`                                                                    | Fluent Bit mencoba melakukan operasi insert ke tabel tanpa nama skema eksplisit, sedangkan default `search_path` akun `fb_user` masih menunjuk ke skema `public` (bukan `logs`).                        | Mengeksekusi perintah psql `SHOW search_path;` dan `\dt logs.*` di dalam kontainer `log-db`.                             | Memastikan perintah alter role `SET search_path TO logs, public` dieksekusi saat inisialisasi basis data dan memeriksa kepemilikan tabel.                                                                                                                                  |
| **Docker Daemon Error: failed to initialize logging driver**<br>`ERROR: Cannot create container: failed to initialize logging driver: dial tcp 127.0.0.1:24224: connect: connection refused` | Kontainer aplikasi mencoba menyala saat port Forward Fluent Bit (`24224`) belum siap mendengar, atau parameter `fluentd-async` pada Compose tidak dikuotasi string (`true` boolean vs `"true"` string). | Memeriksa berkas `compose.yaml` dan menjalankan `docker compose logs fluent-bit`.                                        | Mengoreksi penulisan `fluentd-async: "true"` sebagai string dan menambahkan dependensi `depends_on: fluent-bit: condition: service_started` pada seluruh kontainer aplikasi.                                                                                               |
| **Skrip Inisialisasi Database Tidak Berjalan Setelah Diedit**<br>`relation "registrations" does not exist`                                                                                   | Skrip SQL di `init-app/` atau `init-log/` dimodifikasi setelah kontainer pernah dijalankan sebelumnya, namun tabel baru tidak terbentuk.                                                                | Memeriksa riwayat volume melalui `docker volume ls` dan membaca log pertama PostgreSQL.                                  | Mekanisme `docker-entrypoint-initdb.d` resmi PostgreSQL hanya mengeksekusi skrip DDL saat direktori data benar-benar kosong (_first boot_). Solusinya adalah melakukan reset volume lab menggunakan `docker compose down -v` agar database terinisialisasi ulang dari nol. |
| **PostgreSQL Error: permission denied for schema logs**<br>`ERROR: permission denied for schema logs at character 13`                                                                        | Pengguna basis data `fb_user` belum diberikan izin pembuatan objek atau penggunaan ruang nama skema `logs`.                                                                                             | Memeriksa daftar izin skema menggunakan perintah psql `\dn+ logs`.                                                       | Memberikan izin hak akses secara eksplisit: `GRANT USAGE, CREATE ON SCHEMA logs TO fb_user;` dan `GRANT SELECT, INSERT ON TABLE logs.fluentbit TO fb_user;`.                                                                                                               |
| **Konflik Alokasi Port Host: address already in use**<br>`Error response from daemon: driver failed programming external connectivity: bind: address already in use: 127.0.0.1:24224`        | Terdapat sisa proses kontainer dari praktikum sebelumnya yang masih mengikat port Forward `24224` atau HTTP port `2020` pada antarmuka _loopback_ host.                                                 | Mengeksekusi perintah terminal `docker ps` dan utilitas jaringan Linux `ss -lntp '( sport = :24224 or sport = :2020 )'`. | Menghentikan stack kontainer lama yang masih menggantung menggunakan perintah `docker compose down` pada direktori lab terkait.                                                                                                                                            |


## BAB V — KESIMPULAN

Berdasarkan seluruh rangkaian perancangan arsitektur, deployment multi-service, simulasi insiden timeout, serta pengujian ketahanan buffer pada PMB DevSecOps Laboratory, dapat ditarik beberapa kesimpulan pokok sebagai berikut.

1. **Pemisahan Database Transactional dan Telemetri** membuktikan prinsip isolasi arsitektural yang sehat, di mana beban kerja penulisan log berkecepatan tinggi pada `log-db` tidak membebani kapasitas komputasi, indeks relasional, maupun integritas transaction ACID pendaftaran mahasiswa pada `app-db`.

2. **Kekuatan Distributed Tracing Berbasis Correlation ID** membuktikan bahwa pelacakan satu transaction lintas tiga layanan (`api`, `auth`, `worker`) dapat direkonstruksi secara instan dan akurat hanya menggunakan query SQL pada nilai `request_id`, menggantikan metode konvensional _grep log_ manual yang tidak terstruktur.

3. **Keberhasilan Penegakan Data Minimization dan Sanitasi PII** membuktikan bahwa sistem telemetri dapat beroperasi dengan tingkat visibilitas tinggi tanpa mengorbankan privasi pengguna, di mana kata sandi, token otentikasi, dan identitas pribadi mahasiswa di-filter dan di-sanitize secara deterministik sejak dari layer produsen aplikasi.

4. **Keandalan Antrean Buffering Disk Fluent Bit** menegaskan bahwa konfigurasi `storage.type filesystem` dan batas buffer 256MB membantu menjaga keutuhan data saat basis data tujuan mengalami gangguan operasional sementara waktu, serta mencegah terjadinya _blocking_ pada aplikasi produsen berkat opsi `fluentd-async: "true"`.

5. **Pentingnya Kesiapan Troubleshooting Konfigurasi Nyata** membuktikan bahwa penyesuaian parameter konfigurasi terhadap versi terkini (seperti penghapusan properti usang `Schema` dan pengaturan `search_path` pada Fluent Bit 4.2) serta pemahaman siklus hidup volume inisialisasi Docker merupakan kunci keberhasilan operasional sistem di lingkungan produksi.



**LAMPIRAN**   
**FILE KONFIGURASI DAN OTOMATISASI PIPELINE PMB LAB**

Bagian lampiran ini menampilkan dokumentasi lengkap seluruh berkas orkestrasi Docker Compose, skrip DDL inisialisasi basis data ganda, konfigurasi engine Fluent Bit, query investigasi SQL, serta skrip otomatisasi pengujian PMB DevSecOps Laboratory. Setiap berkas ditampilkan dalam tangkapan layar terminal dengan penomoran baris kode (`cat -n`), disertai penjelasan baris-demi-baris (_line-by-line breakdown_).

### **Lampiran 1: compose.yaml (Orkestrasi Multi-Container PMB Stack)**

Berkas `compose.yaml` mengorkestrasikan 6 kontainer layanan yang mencakup `app-db`, `log-db`, `fluent-bit`, `auth-service`, `registration-api`, dan `verification-worker`.

![](images/lampiran_pmb1a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1-10** mendeklarasikan nama project Compose `pmb-lab` serta extension block YAML `x-fluentd-logging` yang mengonfigurasi Docker driver `fluentd`, alamat endpoint collector `127.0.0.1:24224`, mode non-blocking `fluentd-async: "true"`, buffer limit 4096, dan pola routing tag dinamis `pmb.{{.Name}}`.

2. **Line 11-20** mendefinisikan extension block `x-app-environment` untuk menginjeksi konfigurasi environment variables (host, port, nama database, dan credentials `app-db`) secara terpadu ke seluruh service aplikasi.

3. **Line 21-38** mengonfigurasi service transactional database `app-db` menggunakan image `postgres:16-alpine`, persistent volume mapping `app-db-data`, bind mount initialization script `./init-app:ro`, isolasi network `app-net`, serta parameter healthcheck PostgreSQL.

4. **Line 39-55** mengonfigurasi service centralized log database `log-db` menggunakan image `postgres:16-alpine`, persistent volume mapping `log-db-data`, bind mount initialization script `./init-log:ro`, isolasi network `logging-net`, serta healthcheck khusus database telemetri.


![](images/lampiran_pmb1b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 56-75** mengonfigurasi service log router `fluent-bit` berbasis image `fluent/fluent-bit:4.2.8`, port mapping host `24224` dan `2020` ke `127.0.0.1`, volume mapping disk buffer `fluent-bit-buffer` ke `/var/log/flb-storage`, serta deklarasi healthy dependency terhadap `log-db`.

2. **Line 76-95** mengonfigurasi service `auth-service` berbasis local build yang mengeksekusi Gunicorn server pada port internal `8081`, memvalidasi synthetic lab credentials, dan mengalirkan log ke Fluent Bit via logging driver.

3. **Line 96-115** mengonfigurasi service `registration-api` (Flask Web UI) pada port host `8080`, serta service `verification-worker` yang menjalankan worker asinkron `worker.py` dengan security options container `read_only: true` dan direktori sementara `tmpfs`.


### **Lampiran 2: init-app/01-init-app.sh (Inisialisasi Database Transactional PMB)**

Skrip inisialisasi DDL SQL untuk membentuk role aplikasi, tabel transaction pendaftaran mahasiswa, dan kontrol mode insiden pada `app-db`.

![](images/lampiran_pmb2.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-10** mendefinisikan shebang shell, mode proteksi ketat `set -eu`, serta validasi keberadaan variabel lingkungan kredensial basis data transactional.

2. **Line 11-24** mengeksekusi pembuatan role `app_user` secara aman (_conditional DDL_) serta mendeklarasikan tabel `registrations` yang memuat kolom `public_id UUID`, `user_ref`, `full_name`, `email`, `status`, `attempt`, `failure_code`, dan `request_id`.

3. **Line 25-38** membangun indeks performa tinggi: indeks B-Tree pada `user_ref` dan waktu pendaftaran, indeks pada kolom `status`, serta indeks pada kolom `request_id` untuk akselerasi query korelasi.

4. **Line 39-55** membuat tabel kontrol pengujian `lab_control` untuk menyimpan nilai variabel `incident_mode` (default `none`), serta memberikan hak akses selektif (_least privilege_) kepada pengguna `app_user`.


### **Lampiran 3: init-log/01-init-log.sh (Inisialisasi Database Centralized Logging)**

Skrip inisialisasi DDL SQL untuk membentuk skema telemetri, tabel log biner JSONB, dan view analitik pada `log-db`.

![](images/lampiran_pmb3.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-10** mendefinisikan shebang shell, mode proteksi ketat, dan validasi variabel lingkungan akun log shipper `fb_user`.

2. **Line 11-25** membuat role `fb_user`, membentuk skema terisolasi `CREATE SCHEMA IF NOT EXISTS logs`, serta membuat tabel utama `CREATE TABLE logs.fluentbit (tag TEXT, time TIMESTAMP, data JSONB NOT NULL)`.

3. **Line 26-38** membangun indeks performa telemetri: indeks B-Tree pada `time DESC` dan `tag`, serta indeks inversi tergeneralisasi GIN pada kolom muatan `data` (`idx_fluentbit_data_gin`).

4. **Line 39-55** menyusun tampilan analitik `CREATE OR REPLACE VIEW logs.recent_logs` untuk audit visual cepat, serta menetapkan direktif `ALTER ROLE fb_user IN DATABASE log_db SET search_path TO logs, public` dan memberikan izin DML secara ketat.


### **Lampiran 4: fluent-bit/fluent-bit.conf (Konfigurasi Engine Pipeline Fluent Bit PMB)**

Berkas konfigurasi engine Fluent Bit v4.2 yang mengatur penerimaan log Forward, buffering berbasis filesystem, dan output ke PostgreSQL.

![](images/lampiran_pmb4.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-8** mengatur blok `[SERVICE]` dengan frekuensi flush 1 detik, level log info, dan aktivasi HTTP server internal pada port `2020` untuk pemantauan metrik.

2. **Line 9-15** mengaktifkan penyimpanan buffer antrean fisik: `storage.path /var/log/flb-storage`, sinkronisasi normal, batas memori backlog 5MB, serta toleransi metrik penyimpanan.

3. **Line 16-22** mengatur blok `[INPUT]` protokol Forward pada port `24224`, batas buffer memori 10MB, dan direktif krusial `storage.type filesystem` agar setiap log records langsung dicadangkan ke media disk.

4. **Line 23-32** mengatur blok `[OUTPUT]` plugin `pgsql` yang menyalurkan aliran log records ke host `log-db` port `5432`, tabel `fluentbit` (skema otomatis dari search_path), akun `fb_user`, serta pembatasan total antrean buffer di disk `storage.total_limit_size 256M`.


### **Lampiran 5: queries/incident-analysis.sql (Query Analisis SQL Investigasi Insiden)**

Koleksi query SQL analitik untuk memverifikasi ketersediaan log, merekonstruksi kronologi kegagalan, dan mengaudit data sensitif.

![](images/lampiran_pmb5a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1-4** menonaktifkan interactive terminal pagination `\pset pager off` dan menyalakan penghitung durasi eksekusi query `\timing on`.

2. **Line 5-12** menjalankan Query 1 untuk mengelompokkan dan menghitung total log records yang diterima per tag sumber kontainer.

3. **Line 13-28** menjalankan Query 2 yang mengekstrak 50 event records aplikasi terbaru dengan membedah atribut JSONB: `service`, `severity`, `event`, `request_id`, dan `error_code`.

4. **Line 29-35** menjalankan Query 3 yang mengagregasikan seluruh event records berstatus `WARN` dan `ERROR` per layanan untuk early anomaly detection.


![](images/lampiran_pmb5b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 36-48** mendefinisikan Query 4 berbasis parameter `investigated_request_id` untuk merekonstruksi transaction lifecycle secara kronologis mulai dari pembuatan hingga penyelesaian.

2. **Line 49-55** menjalankan Query 5 yang mengukur laju penyerapan log per menit (_minute-bucket ingest rate_) pada tabel `logs.fluentbit`.

3. **Line 56-63** menjalankan Query 6 untuk mengaudit potensi kebocoran data sensitif (_PII and secret scanning_) menggunakan pola regex terhadap kata sandi dan token.

4. **Line 64-70** menjalankan Query 7 untuk melakukan preview terhadap data kandidat penghapusan sesuai kebijakan data retention berbasis umur record lebih dari 7 hari.


### **Lampiran 6: scripts/demo-normal.sh (Skrip Otomatisasi Transaction Normal)**

Skrip bash untuk mengeksekusi skenario pendaftaran normal dan memvalidasi transisi status menjadi `VERIFIED`.

![](images/lampiran_pmb6.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-6** mendefinisikan shebang bash, mode proteksi ketat `set -Eeuo pipefail`, memuat helper library `scripts/lib.sh`, serta mengaktifkan environment variables dari file `.env`.

2. **Line 7-12** menunggu hingga endpoint portal PMB berstatus healthy, menyetel incident mode ke `none`, dan memanggil fungsi `submit_application NORMAL` yang mengembalikan token `request_id` unik.

3. **Line 13-21** mengeksekusi query psql ke `app-db` untuk memverifikasi bahwa status pendaftaran telah berhasil diverifikasi (`status = 'VERIFIED'`).


### **Lampiran 7: scripts/demo-incident.sh (Skrip Otomatisasi Simulasi Insiden)**

Skrip bash untuk menginjeksi simulasi kegagalan dependensi timeout dan menghasilkan transaction berstatus `FAILED`.

![](images/lampiran_pmb7.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-6** mendefinisikan shebang bash, mode penanganan pipeline error ketat `set -Eeuo pipefail`, serta pemuatan helper library pendukung.

2. **Line 7-12** mengubah incident mode pada database ke `timeout`, mengirim pendaftaran baru, dan mencatat nilai `request_id` insiden untuk pelacakan.

3. **Line 13-22** menunggu hingga worker menyelesaikan siklus 3x retry (interval 8 detik) dan mengeksekusi query psql untuk mengonfirmasi transisi status akhir menjadi `FAILED / VERIFY-TIMEOUT`.


### **Lampiran 8: scripts/collect-evidence.sh (Skrip Pengumpulan Bukti Operasional)**

Skrip otomatisasi untuk mengompilasi seluruh bukti operasional, status telemetri, dan menghitung checksum SHA-256 berkas konfigurasi ke dalam direktori `reports/`.

![](images/lampiran_pmb8.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-6** mendefinisikan interpreter bash, inisialisasi environment variables, serta pembuatan direktori output artefak bukti `reports/`.

2. **Line 7-14** mengekspor status kontainer Docker Compose, mengambil metrik internal Fluent Bit via HTTP, dan mengekstrak tabel pendaftaran bisnis dari `app-db` tanpa menyertakan kolom PII.

3. **Line 15-25** mengeksekusi query investigasi SQL ke `log-db`, menghitung hash kriptografis SHA-256 seluruh berkas konfigurasi, serta mencetak konfirmasi bahwa berkas rahasia `.env` aman dan tidak disertakan.


_**Catatan & Pernyataan Penggunaan AI:**  Dokumen laporan ini disusun dengan bantuan AI yang digunakan secara terbatas untuk merapikan tata bahasa laporan serta men-generate catatan materi kuliah (saat Pak Ferry menjelaskan di kelas/lab) menjadi ringkasan tekstual peta konsep. Seluruh jawaban pada bagian Evaluasi dan Latihan Mandiri, analisis teknis, serta pengujian praktikum merupakan hasil pengerjaan, pemahaman mandiri, dan analisis penulis secara langsung._

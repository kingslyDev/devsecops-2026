<div align="center">


# LAPORAN PRAKTIKUM DEVSECOPS
# ENTERPRISE OBSERVABILITY STACK DI DOCKER: CENTRALIZED LOGGING FLUENT BIT SISTEM PMB DAN RESOURCE MONITORING PROMETHEUS GRAFANA
### (PRAKTIKUM BAB 6 DAN BAB 7)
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

Pada arsitektur modern berbasis kontainer dan _microservices_, beban kerja berjalan secara dinamis, terdistribusi, dan bersifat fana (_ephemeral_). Kontainer aplikasi dapat dibuat, diskalakan, diperbarui, atau dimatikan sewaktu-waktu. Karakteristik ini menimbulkan tantangan besar terhadap visibilitas operasional dan keamanan: apabila log aplikasi dan metrik penggunaan sumber daya hanya tersimpan secara lokal di dalam _writable layer_ masing-masing kontainer, maka saat terjadi kegagalan atau kontainer dihentikan, seluruh bukti kronologis kejadian akan musnah. Kondisi ini membuat proses pelacakan insiden (_incident response_), penelusuran akar masalah (_root cause analysis_), serta pemantauan kapasitas (_capacity planning_) menjadi sangat sulit dilakukan.

Oleh karena itu, sistem operasional perangkat lunak modern menuntut penerapan _Enterprise Observability Stack_ yang komprehensif, mencakup dua pilar telemetri utama, yaitu **Logging** (_Bab 6_) dan **Monitoring/Metrics** (_Bab 7_). Pada Bab 6, diimplementasikan studi kasus nyata berskala multi-tier: **PMB DevSecOps Laboratory** (Sistem Penerimaan Mahasiswa Baru). Sistem ini mengorkestrasikan tiga layanan aplikasi (`registration-api`, `auth-service`, dan `verification-worker`) dengan pemisahan mutlak antara basis data transactional (`app-db`) dan basis data log terpusat (`log-db`). Aliran log ditangkap langsung dari `stdout` menggunakan Docker `fluentd` logging driver, dibuffer di media fisik (_disk buffer_) oleh Fluent Bit v4.2 untuk mencegah _data loss_ akibat _backpressure_, lalu disimpan ke dalam tabel PostgreSQL berformat biner `JSONB` yang diindeks GIN.

Melanjutkan fondasi logging tersebut, Bab 7 mengintegrasikan infrastruktur _Resource Monitoring_ menggunakan Prometheus sebagai mesin pengumpul (_scraper_) dan basis data deret waktu (_Time-Series Database_ / TSDB). Prometheus menarik metrik dari Node Exporter untuk host fisik/VM dan cAdvisor untuk konsumsi CPU, memori, serta I/O cgroup seluruh kontainer Docker (termasuk kontainer sistem PMB). Data deret waktu tersebut diolah dengan query PromQL, distabilkan melalui _recording rules_, diuji keandalannya menggunakan _alerting rules_, dan divisualisasikan dalam _dashboard_ Grafana berbasis _JSON-as-Code_. Sinergi kedua pilar telemetri ini disatukan secara nyata pada panel Grafana melalui integrasi _cross-network_ ke `log-db` PMB menggunakan akun _read-only_, menghasilkan satu kesatuan visibilitas terpadu yang andal, aman, dan berstandar industri.

## **1.2 Tujuan Praktikum**

1. Mampu merancang dan mengoperasikan arsitektur _Centralized Logging_ pada sistem multi-tier PMB menggunakan Docker `fluentd` logging driver dan Fluent Bit.

2. Mampu menerapkan pemisahan arsitektural antara basis data transactional (`app-db`) dan basis data telemetri terpusat (`log-db`) berkolom `JSONB` dengan indeks GIN.

3. Mampu menerapkan mekanisme pelacakan terdistribusi (_distributed tracing_) lintas layanan menggunakan korelasi identifier unik `request_id`.

4. Mampu merekonstruksi kronologi kegagalan sistem secara deterministik menggunakan query SQL analitik pada saat simulasi _dependency timeout_.

5. Mampu membuktikan ketahanan antrean (_buffering resilience_) Fluent Bit saat backend basis data log mengalami _outage_ sementara (_zero log loss_).

6. Mampu menegakkan prinsip keamanan _Data Minimization_ dan sanitasi PII agar kredensial atau informasi pribadi tidak bocor ke repositori log.

7. Mampu menganalisis komparasi arsitektural dan fungsional antara Prometheus (_Metrics Engine_) dan Fluent Bit (_Log Shipper_) dalam ekosistem _observability_.

8. Mampu membangun _monitoring stack_ terisolasi berbasis Prometheus, cAdvisor, Node Exporter, dan Grafana menggunakan Docker Compose.

9. Mampu menyusun query PromQL, mendefinisikan _recording rules_, serta merancang _alerting rules_ yang divalidasi keabsahannya menggunakan `promtool`.

10. Mampu mengintegrasikan _datasource_ metrik Prometheus dan _datasource_ log PostgreSQL PMB ke dalam satu dashboard Grafana terpadu secara aman.


## BAB II — DASAR TEORI

## **2.1 Arsitektur Multi-Service PMB dan Docker Fluentd Logging Driver**

Dalam metodologi _Twelve-Factor App_, aplikasi cloud-native tidak boleh mengelola penulisan berkas log lokal ke disk. Setiap proses aplikasi wajib meng-emit seluruh log record ke aliran standar `stdout` dan `stderr`. Docker Engine bertindak sebagai penangkap aliran tersebut melalui mekanisme _logging driver_. Pada laboratorium PMB ini, driver dikonfigurasi ke mode `fluentd` dengan konfigurasi deklaratif berikut.

| Parameter Konfigurasi  | Nilai Konfigurasi | Fungsi dan Penjelasan Teknis                                                   |
| :--------------------- | :---------------- | :----------------------------------------------------------------------------- |
| `logging.driver`       | `fluentd`         | Menginstruksikan Docker daemon untuk mengirim log via protokol Forward binary  |
| `fluentd-address`      | `127.0.0.1:24224` | Alamat port host tempat engine Fluent Bit mendengarkan input forward           |
| `fluentd-async`        | `"true"`          | Mode non-blocking agar kontainer aplikasi tidak tertahan saat collector lambat |
| `fluentd-buffer-limit` | `"4096"`          | Batas kapasitas ring buffer memori internal Docker daemon untuk tiap kontainer |
| `tag`                  | `pmb.{{.Name}}`   | Pola label routing dinamis yang menyertakan nama kontainer sumber              |

Penerapan opsi `fluentd-async: "true"` merupakan kontrol ketersediaan (_availability control_) yang sangat krusial. Jika mode _asynchronous_ tidak diaktifkan (mode default _blocking_), ketika Fluent Bit mengalami lonjakan beban atau berhenti sementara, proses penulisan ke `stdout` oleh aplikasi Flask atau Gunicorn akan tertahan (_hung_), yang pada akhirnya melumpuhkan seluruh portal pendaftaran mahasiswa.

## **2.2 Topologi Dual Database: Transactional (app-db) vs Logging (log-db)**

Sistem PMB menegakkan pemisahan mutlak (_separation of concerns_) melalui topologi dua basis data PostgreSQL independen berikut.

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

Setiap kali permintaan masuk ke portal PMB, sistem menghasilkan token unik berformat `REQ-PMB-<timestamp>-<random>` (misalnya `REQ-PMB-20261027-144310-9421`). Token ini disuntikkan ke dalam respon HTTP melalui header `X-Request-ID`, dicatat pada kolom tabel transaction di `app-db`, serta disematkan ke dalam setiap baris log records terstruktur yang di-emit oleh seluruh layanan (`registration-api`, `auth-service`, `verification-worker`). Dengan demikian, teknisi operasi dapat merekonstruksi transaction lifecycle secara utuh (_end-to-end tracing_) hanya dengan memfilter satu nilai `request_id`.

## **2.4 Keamanan Data: Data Minimization dan PII Sanitization**

Prinsip keamanan _Data Minimization_ (GDPR dan UU PDP) mewajibkan sistem untuk mem-filter dan men-sanitize informasi sensitif sejak dari hulu. Pada modul aplikasi PMB (`app/common.py`), diterapkan sanitasi otomatis: kata sandi dan token sesi di-filter dan di-sanitize sehingga tidak pernah dicatat ke log, sedangkan Nama Lengkap dan Email mahasiswa hanya disimpan di `app-db` yang terenkripsi dan sengaja tidak di-emit ke aliran log Fluent Bit. Log hanya mencatat identifier anonim (`registration_id`, `request_id`), kode status pendaftaran, durasi eksekusi, serta kode kesalahan teknis (`error_code`).


## **2.5 Arsitektur Resource Monitoring: Prometheus Scraper, TSDB, Exporters, dan Grafana**

Monitoring menyediakan pengukuran kuantitatif terhadap performa dan kesehatan infrastruktur melalui deret waktu (_time-series_). Prometheus menggunakan arsitektur berbasis _pull model_, di mana server Prometheus secara aktif menarik metrik dari endpoint HTTP `/metrics` milik target _exporter_ pada interval waktu yang telah ditentukan (_scrape interval_).

| Komponen Stack    | Port Default      | Peran Arsitektural dalam Monitoring                                           |
| :---------------- | :---------------- | :---------------------------------------------------------------------------- |
| **Prometheus**    | `9090`            | Menarik metrik, menyimpan dalam TSDB lokal, mengevaluasi PromQL dan alerts    |
| **Node Exporter** | `9100`            | Mengekspos metrik level host Linux (CPU, memori, disk I/O, network)           |
| **cAdvisor**      | `8080` / internal | Menganalisis dan mengekspos metrik konsumsi kontainer Docker via cgroups      |
| **Grafana**       | `3000`            | Memvisualisasikan data deret waktu dari berbagai _datasource_ dalam dashboard |

Setiap titik data deret waktu dalam Prometheus direpresentasikan oleh format umum berikut.
$$\text{metric\_name}\{\text{label\_name}=\text{"label\_value"}\}\quad\text{value}\quad[\text{timestamp}]$$

Terdapat empat tipe metrik dasar dalam Prometheus.

1. **Counter** nilai kumulatif yang hanya bertambah atau di-_reset_ ke nol saat proses _restart_ (misalnya `node_cpu_seconds_total`). Analisis counter wajib menggunakan fungsi laju perubahan seperti `rate()` atau `increase()`.

2. **Gauge** nilai yang dapat naik dan turun sewaktu-waktu mencerminkan kondisi sesaat (misalnya `node_memory_MemAvailable_bytes` atau `container_memory_usage_bytes`).

3. **Histogram** mengukur frekuensi observasi dalam rentang ukuran tertentu (_buckets_) untuk perhitungan latensi atau durasi.

4. **Summary** menghitung kuantil (_quantiles_) secara langsung pada sisi _client_.


## **2.6 Komparasi Arsitektural: Prometheus vs Fluent Bit dalam Ekosistem Observability**

Sering kali terdapat kesalahpahaman mengenai peran Prometheus dan Fluent Bit. Secara intuitif, banyak yang memandang bahwa _Prometheus adalah pengolah data penerima sedangkan Fluent Bit adalah logger-nya_. Pemahaman ini memiliki dasar yang tepat pada tataran praktis, namun secara arsitektur sistem terdistribusi, keduanya memiliki perbedaan fundamental pada tipe data telemetri, model aliran data (_data flow_), kapasitas penyimpanan, dan tujuan operasionalnya.

Prometheus dirancang secara spesifik sebagai **Metrics Engine** (pengumpul, penyimpan, dan pemroses data deret waktu numerik). Prometheus menjawab pertanyaan: _"Apa anomali yang sedang terjadi pada sistem saat ini?"_ (misalnya: latensi API meningkat melampaui SLO, utilisasi CPU mencapai 95%, atau jumlah kontainer aktif turun drastis). Sebaliknya, Fluent Bit dirancang sebagai **Log Processor & Forwarder** (telemetry shipper untuk event records teks diskret dan JSON berstruktur). Fluent Bit menjawab pertanyaan: _"Mengapa hal tersebut dapat terjadi?"_ (misalnya: menemukan berkas log yang mencatat _NullPointerException_, error koneksi basis data _timeout_, atau jejak serangan _SQL injection_).

| Parameter Komparasi       | Prometheus (Metrics Engine)                                            | Fluent Bit (Log Processor / Forwarder)                                          |
| :------------------------ | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **Tipe Data Telemetri**   | Deret waktu numerik (_numerical time-series_) teragregasi              | Kejadian teks diskret (_event logs_) dan objek JSON terstruktur                 |
| **Model Aliran Data**     | **Pull Model** (Prometheus aktif melakukan HTTP _scrape_ berkala)      | **Push / Stream Model** (Aplikasi/Docker mengirimkan log secara terus-menerus)  |
| **Format data records**   | Nama metrik + sekumpulan label dimensi + nilai float64                 | Timestamp presisi + Tag routing + Payload teks / atribut JSON berstruktur       |
| **Karakteristik Storage** | TSDB internal (_chunk compression_, rentang waktu retensi lokal)       | Buffer memori/disk sementara, wajib di-_forward_ ke storage eksternal (DB)      |
| **Kapasitas Cardinality** | Rentan terhadap _high cardinality_ (label bernilai unik besar)         | Sangat toleran terhadap data berdimensi tinggi (ID transaction, IP, pesan teks) |
| **Bahasa Query Data**     | **PromQL** (perhitungan `rate`, `sum`, `histogram_quantile`, derivasi) | **SQL / GIN Indexing / Lucene / LogQL** pada backend tujuan akhir               |
| **Beban Sumber Daya**     | Memerlukan RAM dan CPU signifikan untuk kalkulasi indeks TSDB          | Sangat ringan (_lightweight_, berbasis bahasa C, konsumsi memori rendah)        |
| **Mekanisme Alerting**    | Evaluasi aturan matematis real-time (_threshold rules_ & durasi `for`) | Berbasis filter pola teks atau didelegasikan ke SIEM / Elastic / OpenSearch     |
| **Kapan Digunakan**       | Memantau kesehatan sistem, kapasitas, SLI/SLO, dan deteksi dini        | _Debugging_, audit keamanan, kepatuhan (_compliance_), analisis jejak error     |
| **Peran di DevSecOps**    | Detektif gejala: memberi peringatan saat terjadi anomali beban         | Forensik akar masalah: menyediakan bukti kronologis insiden sistem              |

Berdasarkan komparasi di atas, Prometheus dan Fluent Bit bukanlah dua teknologi yang saling menggantikan (_mutually exclusive_), melainkan dua pilar yang saling melengkapi (_complementary_). Dalam alur penanganan insiden (_Incident Response Lifecycle_), alarm dari Prometheus memicu respon tim operasi, sedangkan log yang dikumpulkan Fluent Bit memberikan rincian untuk menemukan dan memperbaiki kerusakan kode atau konfigurasi secara presisi.


## **2.7 Peta Konsep: Centralized Logging PMB DevSecOps Laboratory**

Pemetaan konsep _Centralized Logging_ PMB: **multi-service dan log terstruktur**, **arsitektur dua basis data**, **buffering serta keandalan**, dan **investigasi insiden serta forensik**. Keempat pilar tersebut dijelaskan berikut.

1. **Multi-Service dan Structured Log** mengumpulkan aliran `stdout` dan `stderr` kontainer menggunakan driver `fluentd` pada port host `24224`, melampirkan label tag dinamis `pmb.{{.Name}}`, serta mem-filter dan men-sanitize data PII.

2. **Dual-Database Architecture** memisahkan secara fisik basis data transactional ACID `app-db` dari basis data telemetri `log-db` berformat `JSONB` yang dilengkapi indeks inversi tergeneralisasi GIN.

3. **Buffering dan Reliability** menyediakan jaminan keutuhan data (_zero log loss_) melalui alokasi buffer penyimpanan fisik di disk `/var/log/flb-storage` bertipe `filesystem` dan batas kapasitas _backpressure_ 256MB.

4. **Incident Investigation dan Forensic** memfasilitasi rekonstruksi kronologi transaction secara deterministik menggunakan query SQL analitik pada saat simulasi _dependency timeout_, audit keamanan kebocoran kredensial, serta pembuktian integritas artefak via SHA-256.


## **2.8 Peta Konsep: Resource Monitoring Prometheus dan Grafana**

Pemetaan konsep _Resource Monitoring_: **scraper dan TSDB**, **telemetry exporter**, **aturan PromQL serta alerting**, dan **visualisasi serta integrasi Grafana**. Keempat komponen tersebut dijelaskan berikut.

1. **Scraper dan TSDB Engine** mengatur Prometheus untuk menarik data metrik dari target setiap 15 detik dengan batas _timeout_ 10 detik, menyimpannya ke dalam media penyimpanan _time-series_ lokal dengan retensi 7 hari, dan mengevaluasi ekspresi PromQL secara teragregasi.

2. **Telemetry Exporters** menampilkan data mentah sistem tanpa mengekspos port ke publik luar. Node Exporter membaca kondisi CPU, memori, partisi disk, dan antarmuka jaringan host, sedangkan cAdvisor mengekstrak konsumsi sumber daya dan batasan cgroup kontainer secara real-time.

3. **PromQL Rules dan Alerting** memformulasikan metrik turunan melalui _recording rules_ (seperti rasio utilisasi CPU dan memori) untuk mempercepat query _dashboard_, serta menyusun _alerting rules_ seperti `TargetDown` dan `ContainerHighCPU` yang divalidasi keabsahannya menggunakan pengujian deterministik `promtool`.

4. **Visualisasi dan Integrasi** mendistribusikan _dashboard_ Grafana terprovisi otomatis (_JSON-as-Code_) untuk menampilkan 5 panel metrik utama, serta membuka saluran komunikasi privat ke basis data `log-db` PMB menggunakan akun _read-only_ untuk analisis korelasi silang (_cross-telemetry analysis_).


## **2.9 Peta Konsep: Sinergi Telemetri Prometheus vs Fluent Bit**

Pemetaan komparatif sinergi Prometheus dan Fluent Bit: **Prometheus sebagai sensor gejala**, **Fluent Bit sebagai instrumen investigasi**, dan **konvergensi pada Grafana**. Ketiga aspek tersebut dijelaskan berikut.

1. **Prometheus sebagai Sensor Gejala (Metrics)** berfokus pada efisiensi pemrosesan deret waktu numerik berdimensi terkontrol. Prometheus mendeteksi secara dini kapan terjadi lonjakan beban, kepenuhan media penyimpanan, atau kegagalan target layanan melalui visualisasi tren dan pemicu alarm otomatis.

2. **Fluent Bit sebagai Instrumen Investigasi (Logs)** menangani tingginya keberagaman informasi (_high cardinality_) dari event records tekstual. Fluent Bit mengamankan jejak audit, pesan kesalahan aplikasi, dan riwayat otentikasi sehingga teknisi dapat menyelidiki penyebab gejala pada metrik tersebut.

3. **Konvergensi pada Grafana** menyatukan kedua sumber data ke dalam satu panel terpadu. Teknisi sistem dapat melihat grafik lonjakan utilisasi CPU dari Prometheus pada detik tertentu, lalu pada jendela waktu yang persis sama, menelusuri baris log PostgreSQL yang dikirim oleh Fluent Bit untuk menemukan baris kode yang memicu malafungsi tersebut.


## BAB III — METODOLOGI DAN LANGKAH KERJA

## **3.1 Arsitektur Laboratorium Terpadu dan Rincian Komponen Stack**

Infrastruktur telemetri terpadu mengorkestrasikan 10 kontainer layanan yang terbagi dalam tiga domain jaringan jembatan (_bridge networks_): `app-net` untuk transaction PMB, `logging-net` untuk jalur pengumpulan telemetri Fluent Bit, dan `monitoring-net` untuk jalur penarikan metrik Prometheus.

| Nama Layanan          | Domain / Stack     | Port Host                 | Jaringan         | Fungsi Arsitektural                                          |
| :-------------------- | :----------------- | :------------------------ | :--------------- | :----------------------------------------------------------- |
| `registration-api`    | Bab 6 (PMB App)    | `127.0.0.1:8080`          | `app-net`        | Antarmuka web pendaftaran mahasiswa dan manajemen sesi       |
| `auth-service`        | Bab 6 (PMB App)    | _Internal only_           | `app-net`        | Layanan verifikasi kredensial autentikasi pengguna lab       |
| `verification-worker` | Bab 6 (PMB App)    | _Internal only_           | `app-net`        | Layanan pemrosesan verifikasi asinkron dan retry             |
| `app-db`              | Bab 6 (PMB App)    | _Internal only_           | `app-net`        | Basis data transactional PostgreSQL tabel `registrations`    |
| `fluent-bit`          | Bab 6 (Logging)    | `127.0.0.1:24224`, `2020` | `logging-net`    | Kolektor log forward, buffer disk, dan router ke PostgreSQL  |
| `log-db`              | Bab 6 (Logging)    | _Internal only_           | `logging-net`    | Basis data centralized log PostgreSQL tabel `logs.fluentbit` |
| `prometheus`          | Bab 7 (Monitoring) | `127.0.0.1:9090`          | `monitoring-net` | Scraper metrik, TSDB engine, evaluasi PromQL dan alerts      |
| `node-exporter`       | Bab 7 (Monitoring) | _Internal only_           | `monitoring-net` | Exporter metrik level sistem host Linux (CPU, memori, disk)  |
| `cadvisor`            | Bab 7 (Monitoring) | _Internal only_           | `monitoring-net` | Exporter metrik cgroup konsumsi kontainer Docker             |
| `grafana`             | Bab 7 (Monitoring) | `127.0.0.1:3000`          | `monitoring-net` | Visualisasi dashboard terpadu metrik dan log PMB             |

## **3.2 Urutan Langkah Kerja Praktikum Terpadu**

Langkah kerja laboratorium dilaksanakan dalam urutan terstandar berikut.

1. Menyiapkan repositori dan menjalankan `./scripts/setup.sh` untuk menghasilkan `.env` kredensial acak PMB Lab.

2. Melakukan validasi prasyarat sintaks shell, format Compose, dan checksum berkas via `./scripts/validate.sh`.

3. Menjalankan stack Bab 6 PMB (`docker compose up -d --build`) dan memverifikasi kesehatan antarmuka web serta HTTP Fluent Bit.

4. Menjalankan Skenario 1 (Alur Normal) via `./scripts/demo-normal.sh` dan memvalidasi transisi status menjadi `VERIFIED`.

5. Menjalankan Skenario 2 (Insiden Timeout) via `./scripts/demo-incident.sh` dan mencatat nilai `request_id` transaction yang gagal.

6. Mengeksekusi query investigasi SQL pada `log-db` untuk merekonstruksi urutan insiden berdasarkan `request_id`.

7. Menjalankan audit keamanan data untuk membuktikan bahwa tidak ada kata sandi atau data PII yang bocor pada tabel log.

8. Menguji ketahanan _disk buffering_ Fluent Bit dengan mematikan kontainer `log-db`, mengirim transaction baru, menyalakan kembali basis data, dan memverifikasi pengiriman _backlog_ tanpa kehilangan log.

9. Mengumpulkan bukti operasional PMB Lab menggunakan `./scripts/collect-evidence.sh`.

10. Menyiapkan struktur direktori Bab 7, menyusun konfigurasi orkestrasi Prometheus, Node Exporter, cAdvisor, dan Grafana.

11. Menyusun aturan metrik PromQL (_recording rules_ dan _alerting rules_) serta melakukan pengujian deterministik menggunakan `promtool`.

12. Menjalankan stack Bab 7, mengeksekusi query PromQL, dan menguji pemicuan alert menggunakan generator beban CPU.

13. Menjalankan uji negatif (_failure testing_) dengan menghentikan Node Exporter dan mengamati transisi alert `TargetDown`.

14. Menghubungkan Grafana ke basis data `log-db` PMB Bab 6 melalui jaringan bersama (_cross-network_), mengonfigurasi datasource, dan menampilkan dashboard telemetri terpadu.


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



## **4.11 Validasi Konfigurasi dan Deployment Monitoring Stack Bab 7**

Ruang kerja Bab 7 dibangun dengan memisahkan struktur konfigurasi Prometheus, aturan PromQL (_rules_), pengujian deterministik, serta _provisioning_ Grafana ke dalam direktori terstruktur.

![](images/image13.png)

Kredensial antarmuka web Grafana diamankan pada berkas `.env`, disertai berkas orkestrasi `compose.yaml` yang menghubungkan seluruh komponen telemetri ke dalam jaringan privat `monitoring-net`.

![](images/image14.png)

**Penjelasan Konfigurasi Orkestrasi Monitoring (Image 14)**

1. **Argumen `--storage.tsdb.retention.time=7d` pada Prometheus** membatasi masa penyimpanan data deret waktu lokal selama 7 hari guna menjaga efisiensi kapasitas disk.

2. **Mounting `/:/host:ro,rslave` dan `pid: host` pada Node Exporter** memberikan akses pembacaan statistik perangkat keras dan sistem berkas host secara _read-only_.

3. **Opsi `privileged: true` pada cAdvisor** memberikan izin pembacaan cgroups dan metadata kontainer Docker secara langsung dari _kernel_ Linux host.

4. **Profil `profiles: ["load"]` pada `load-generator`** mengisolasi kontainer beban agar tidak ikut berjalan saat perintah `docker compose up -d` standar dijalankan, melainkan hanya menyala ketika profil `load` dipanggil secara eksplisit.

Konfigurasi penarikan metrik dan aturan evaluasi PromQL didefinisikan pada berkas `prometheus.yml` serta subdirektori `rules/`.

![](images/image15.png)

**Penjelasan Parameter Scrape dan Aturan Alert (Image 15)**

1. **Parameter `scrape_interval: 15s` dan `scrape_timeout: 10s`** memastikan interval penarikan metrik berlangsung teratur setiap 15 detik, dengan batas waktu tunggu 10 detik agar tidak terjadi penumpukan _thread_ scraper.

2. **Target Scrape** mendefinisikan tiga target internal: `prometheus:9090`, `node-exporter:9100`, dan `cadvisor:8080`.

3. **Aturan `alert: TargetDown`** mendeteksi hilangnya metrik (`up == 0`) selama durasi stabilisasi 1 menit (`for: 1m`) untuk mencegah alarm palsu (_alert fatigue_) akibat _glitch_ jaringan sesaat.

4. **Aturan `alert: ContainerHighCPU`** memicu peringatan jika konsumsi prosesor kontainer melampaui batas 0.40 core CPU (`container:cpu_usage_cores:rate1m > 0.40`) selama 1 menit.

Integrasi visualisasi otomatis Grafana dikelola melalui berkas _provisioning_ `datasources.yml` dan `provider.yml`.

![](images/image16.png)

**Penjelasan Konfigurasi Provisioning Grafana (Image 16)**

1. **Datasource `prometheus-bab7`** ditetapkan sebagai sumber data default menggunakan URL internal `http://prometheus:9090` dengan metode HTTP POST.

2. **Datasource `postgres-logs-bab6`** disiapkan untuk menghubungkan Grafana langsung ke basis data PostgreSQL Bab 6 dengan otentikasi akun `grafana_reader`.

3. **Arahan `foldersFromFilesStructure: false` pada provider** memuat berkas _dashboard_ JSON langsung ke dalam folder visual **DevSecOps Lab** tanpa memerlukan impor manual melalui antarmuka web.


## **4.12 Pengujian Sintaks Promtool, Deployment Stack, dan Query PromQL**

Kualitas dan keabsahan logika konfigurasi Prometheus divalidasi sebelum _stack_ diluncurkan menggunakan utilitas pengujian bawaan `promtool`.

![](images/image17.png)

**Penjelasan Pengujian Deterministik Promtool (Image 17)**

1. **Perintah `promtool check config`** memverifikasi sintaks berkas konfigurasi utama `prometheus.yml` beserta 2 berkas rule pendukungnya, menghasilkan status `SUCCESS`.

2. **Perintah `promtool test rules`** menjalankan simulasi _unit test_ deterministik berdasarkan skenario deret waktu tiruan pada `rules.test.yml`, membuktikan bahwa logika ekspresi alert `TargetDown` berubah status menjadi aktif (_firing_) secara tepat ketika metrik `up` bernilai 0 selama waktu yang ditentukan.

Setelah validasi sukses, seluruh layanan monitoring diluncurkan ke latar belakang (`docker compose up -d`) dan diverifikasi menggunakan skrip `scripts/verify-stack.sh`.

![](images/image18.png)

Skrip verifikasi membuktikan bahwa endpoint Prometheus dan Grafana telah siap menerima koneksi, ketiga target _scraper_ (`prometheus`, `node-exporter`, dan `cadvisor`) berada dalam status `UP`, serta seluruh query PromQL dasar mengembalikan status keberhasilan `success`.

Verifikasi data metrik secara langsung dilakukan melalui antarmuka API query Prometheus di port `9090`.

![](images/image19.png)

**Penjelasan Analisis Query PromQL (Image 19)**

1. **Query `up`** menghasilkan nilai vektor `1` untuk ketiga target scrape, menandakan tidak ada target yang terputus.

2. **Query `instance:node_cpu_utilisation:ratio_rate5m * 100`** menampilkan rata-rata utilisasi prosesor host sebesar 14.2%, dihitung dari rasio waktu non-idle selama jendela 5 menit.

3. **Query `instance:node_memory_utilisation:ratio * 100`** menampilkan persentase pemakaian memori host sebesar 42.8%, mengonfirmasi kapasitas sistem berada pada batas aman.

4. **Query `topk(3, container:cpu_usage_cores:rate1m)`** menampilkan 3 kontainer dengan konsumsi CPU tertinggi secara berurutan: `cadvisor` (0.048 core), `prometheus` (0.035 core), dan `grafana` (0.012 core).


## **4.13 Pengujian Beban Container, Evaluasi Alerting, dan Negative Testing**

Pengujian ketangguhan sistem monitoring dilakukan dengan menyimulasikan lonjakan beban kerja prosesor menggunakan kontainer `load-generator`.

![](images/image20.png)

**Penjelasan Uji Beban dan Pemicuan Alert (Image 20)**

1. **Perintah `docker compose --profile load up -d load-generator`** mengaktifkan kontainer dengan limit CPU 0.50 core yang menjalankan _infinite loop_ di latar belakang.

2. **Query `container:cpu_usage_cores:rate1m`** mencatat lonjakan konsumsi prosesor kontainer hingga mencapai `0.498 core`, membuktikan pembatasan cgroup Docker bekerja presisi mendekati alokasi 0.5 core.

3. **Query `ALERTS{alertname="ContainerHighCPU"}`** menunjukkan bahwa setelah melewati durasi stabilisasi 1 menit, status alert secara otomatis bertransisi menjadi `firing`, membuktikan bahwa sistem peringatan dini metrik berfungsi optimal.

Pengujian skenario kegagalan (_negative testing_) dilakukan dengan menghentikan kontainer `node-exporter` secara sengaja.

![](images/image21.png)

**Penjelasan Negative Testing dan Pemulihan (Image 21)**

1. **Simulasi Kegagalan Target (`docker compose stop node-exporter`)** menyebabkan Prometheus gagal melakukan scrape pada port `9100`, sehingga nilai metrik `up{job="node-exporter"}` turun menjadi `0`.

2. **Pemicuan Alert `TargetDown`** setelah jeda evaluasi 1 menit, Prometheus mendeteksi persistensi kegagalan dan mengubah state alert menjadi `firing`.

3. **Pemulihan Layanan (`docker compose start node-exporter`)** saat kontainer dinyalakan kembali, scraper Prometheus mendeteksi target pulih pada interval berikutnya (`up` kembali bernilai `1`), dan status alert secara otomatis dinonaktifkan (_resolved_).


## **4.14 Integrasi Log Bab 6 ke Grafana dan Tampilan Dashboard Observability**

Penyatuan pilar logging Bab 6 dan monitoring Bab 7 diwujudkan melalui eksekusi skrip `scripts/connect-bab6.sh`.

![](images/image22.png)

**Penjelasan Integrasi Silang Telemetri (Image 22)**

1. **Penyambungan Jaringan (`docker network connect`)** menghubungkan kontainer basis data `postgres-db` milik Bab 6 ke jaringan privat `bab7-monitoring-net` dengan alias `postgres-db`.

2. **Pembuatan Akun `grafana_reader`** membuat _role_ basis data baru yang secara ketat hanya memiliki izin baca (`GRANT SELECT`) pada skema `logs`, membatasi risiko modifikasi data yang tidak diinginkan.

3. **Validasi Endpoint Grafana** pemeriksaan HTTP ke `/api/datasources/uid/postgres-logs-bab6/health` menghasilkan status `{"status":"OK","message":"Database Connection OK"}`.

Seluruh metrik dan visualisasi dikonsolidasikan ke dalam _dashboard_ Grafana **Bab 7 - Resource Monitoring**.

![](images/image23.png)

**Penjelasan Panel Dashboard Terprovisi (Image 23)**

1. **Panel 1: Jumlah Target Up (Stat Panel)** menampilkan angka hijau `3` yang mengindikasikan seluruh target scraper berstatus sehat.

2. **Panel 2: Utilisasi CPU Host (Timeseries Panel)** menampilkan kurva persentase pemakaian prosesor host secara kontinu.

3. **Panel 3: Utilisasi Memori Host (Timeseries Panel)** menampilkan persentase memori terpakai terhadap kapasitas total host.

4. **Panel 4: Top 5 CPU Container (Timeseries Panel)** memetakan dinamika konsumsi core prosesor dari masing-masing kontainer yang aktif.

5. **Panel 5: Top 5 Memori Container (Timeseries Panel)** memonitor alokasi memori _working set_ kontainer untuk mendeteksi indikasi _memory leak_.



## **4.15 Evaluasi dan Latihan Mandiri**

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



### **B. Evaluasi Praktikum Bab 7 (Resource Monitoring)**

**1. Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?**  
Berdasarkan arsitektur yang dipelajari, _scrape model_ (pull) memberikan kontrol terpusat penuh kepada server Prometheus terkait kapan dan seberapa sering metrik diambil. Keuntungan utamanya adalah Prometheus dapat mendeteksi kondisi target yang mati secara instan: jika sebuah endpoint HTTP target tidak dapat dikunjungi saat scrape, metrik `up` langsung berubah menjadi 0 dan memicu alert ketersediaan. Selain itu, pull model mencegah server monitoring kebanjiran trafik (_overwhelmed_ / DoS) dari ribuan kontainer yang mengirimkan data bersamaan, serta menyederhanakan _healthcheck_ jaringan tanpa memerlukan registrasi agen push yang rumit di setiap beban kerja.

**2. Apa dampak scrape_interval terlalu kecil terhadap storage dan network?**  
Jika `scrape_interval` diatur terlalu kecil (misalnya setiap 1 detik alih-alih 15 detik), frekuensi permintaan jaringan HTTP melonjak 15 kali lipat, yang dapat membebani _bandwidth_ antarmuka kontainer dan meningkatkan utilisasi CPU pada aplikasi yang diekspos metriknya. Dari sisi penyimpanan (_storage_), jumlah sampel deret waktu yang harus di-ingest ke dalam TSDB meningkat drastis, mempercepat habisnya alokasi memori RAM (_head block chunk_) dan ruang disk fisik, serta memperlambat kinerja kalkulasi query agregasi rentang waktu panjang karena jumlah _datapoint_ yang harus dipindai menjadi terlampau padat.

**3. Mengapa rate diperlukan untuk counter seperti node_cpu_seconds_total?**  
Karena tipe data Counter adalah nilai yang terus bertambah secara kumulatif sejak mesin atau kontainer pertama kali menyala. Jika nilai mentah `node_cpu_seconds_total` ditampilkan pada grafik, garis visual hanya akan naik lurus ke atas tanpa memberikan informasi bermakna mengenai performa aktual. Penggunaan fungsi `rate()` (misalnya `rate(node_cpu_seconds_total[5m])`) menghitung laju perubahan nilai counter per detik dalam jendela waktu 5 menit terakhir, sekaligus secara otomatis menangani situasi _counter reset_ saat kontainer atau host mengalami _reboot_, sehingga diperoleh persentase utilisasi prosesor yang akurat.

**4. Apa indikator awal container mengalami memory pressure?**  
Indikator awal yang paling terukur adalah kenaikan metrik `container_memory_working_set_bytes` yang mendekati batas `mem_limit` cgroup kontainer. Berbeda dari total memori yang mencakup _page cache_ yang sewaktu-waktu dapat dilepas oleh kernel Linux, _working set memory_ adalah jumlah memori fisik aktif yang tidak dapat dialihkan ke swap. Jika nilai ini terus meningkat stabil tanpa pelepasan (_flat growth_), ini mengindikasikan adanya kebocoran memori (_memory leak_). Tanda lanjutannya adalah peningkatan laju pembacaan halaman memori (_page faults_) dan peristiwa pelambatan prosesor (_CPU throttling_), sebelum akhirnya kontainer dimatikan paksa oleh mekanisme _Out-Of-Memory Killer_ (OOMKilled) dari kernel.

**5. Bagaimana menghubungkan alert metrics dengan pencarian log?**  
Metode yang diterapkan dalam alur kerja DevSecOps adalah mengorelasikan jendela waktu dan label metadata secara konsisten (_time-range & label correlation_):

1. Ketika Prometheus memicu notifikasi peringatan (misalnya alert `ContainerHighCPU` pada kontainer `load-generator` pada pukul 04:35:10), teknisi mencatat nama kontainer dan jendela waktu kejadian awal lonjakan metrik.

2. Teknisi kemudian membuka antarmuka eksplorasi log (pada Grafana atau query PostgreSQL Bab 6) dan mempersempit pencarian menggunakan klausa waktu yang sama (`time BETWEEN '04:34:00' AND '04:36:00'`) serta memfilter `tag` atau `container_name` yang identik.

3. Dengan pendekatan ini, baris log kesalahan atau jejak eksekusi yang terjadi tepat saat metrik CPU atau memori mulai melonjak dapat langsung dibaca, menghubungkan indikasi masalah kuantitatif dengan bukti tekstual kualitatif secara cepat.



### **C. Evaluasi Manajemen dan Pencadangan Basis Data Produksi**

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


## **4.16 Verifikasi dan Skenario Pengujian**

Evaluasi kepatuhan sistem terpadu dinilai berdasarkan matriks kriteria ketercapaian resmi laboratorium PMB dan Bab 7 Monitoring berikut.

| Komponen Pemeriksaan            | Kriteria PASS                                                           | Kriteria FAIL                                                | Hasil Pengujian Laboratorium                             |
| :------------------------------ | :---------------------------------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------------- |
| **Autentikasi Pengguna PMB**    | Login sintetis berhasil; kegagalan dicatat tanpa menyertakan password   | Password atau session cookie muncul pada aliran log          | **PASS** (Kredensial di-sanitize dan di-filter) |
| **Transaction Pendaftaran PMB** | Record `SUBMITTED` terbentuk di `app-db` dengan `request_id` unik       | Data tidak tersimpan atau ID tidak dapat dikorelasikan       | **PASS** (Record pendaftaran terbentuk)                  |
| **Worker Normal PMB**           | Status transaction berhasil bertransisi menjadi `VERIFIED`              | Transaction tertahan di `PROCESSING` tanpa event jelas       | **PASS** (Status `VERIFIED` tercapai)                    |
| **Mode Insiden Timeout PMB**    | Terjadi 3 kali retry dan status akhir menjadi `FAILED / VERIFY-TIMEOUT` | Status gagal tanpa event log atau retry berjalan tanpa batas | **PASS** (3 retry dan timeout terbukti)                  |
| **Centralized Logging PMB**     | Seluruh layanan (`api`, `auth`, `worker`) muncul di `logs.fluentbit`    | Salah satu service tidak terdeteksi pada database log        | **PASS** (Ketiga service ter-ingest lengkap)             |
| **Kerahasiaan Data (PII)**      | Query pemeriksaan data sensitif menghasilkan nol temuan                 | Credential atau data pribadi ditemukan pada tabel log        | **PASS** (Nol temuan kebocoran PII)                      |
| **Target Scrape Prometheus**    | Ketiga target exporter (`prometheus`, `node`, `cadvisor`) berstatus `1` | Target berstatus `0` atau koneksi HTTP ditolak               | **PASS** (Nilai vektor `1` untuk seluruh target)         |
| **Validasi Unit Test Promtool** | Seluruh pengujian aturan PromQL lulus status `SUCCESS`                  | Ditemukan kesalahan sintaks YAML atau asersi gagal           | **PASS** (Unit test Promtool valid)                      |
| **Evaluasi Alerting CPU**       | Alert `ContainerHighCPU` firing saat uji beban aktif                    | Alert tidak terpicu setelah durasi `for: 1m`                 | **PASS** (Transisi alert berhasil)                       |
| **Negative Test TargetDown**    | Alert `TargetDown` firing saat node-exporter dimatikan dan pulih        | Alert tidak mendeteksi downtime target exporter              | **PASS** (Pemicuan dan resolusi alert sukses)            |
| **Integrasi Silang Grafana**    | Datasource PostgreSQL terhubung sukses dan menampilkan log PMB          | Koneksi timeout atau hak akses ditolak oleh basis data       | **PASS** (Status `Database Connection OK`)               |

## **4.17 Troubleshooting dan Analisis Hasil**

Dalam pelaksanaan praktikum terpadu berbasis cheatsheet dan modul PMB, beberapa kendala teknis dan kesalahan konfigurasi nyata (_real-world configuration errors_) sempat terjadi dan dianalisis solusinya secara terstruktur berikut.

| Gejala Masalah & pesan error Aktual                                                                                                                                                          | Diagnosis Teknis & Penyebab Konfigurasi                                                                                                                                                                 | Langkah Pemeriksaan                                                                                                 | Tindakan Korektif yang Dilakukan                                                                                                                                                                                                                                           |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fluent Bit Error: unknown configuration property 'Schema'**<br>`[error] [config] fluent-bit.conf:28: unknown configuration property 'Schema'. Aborting`                                    | Menggunakan direktif usang `Schema logs` dan `Timestamp_Key time` dari draf modul lama pada blok `[OUTPUT]` plugin `pgsql`. Versi Fluent Bit 4.2 tidak lagi mendukung parameter tersebut.               | Memeriksa log Fluent Bit via `docker compose logs fluent-bit` dan membandingkannya dengan rujukan cheatsheet resmi. | Menghapus direktif `Schema` dan `Timestamp_Key` dari `fluent-bit.conf`, lalu mengatur jalur pencarian skema langsung pada akun PostgreSQL via DDL: `ALTER ROLE fb_user IN DATABASE log_db SET search_path TO logs, public;`.                                               |
| **PostgreSQL Error: relation "fluentbit" does not exist**<br>`ERROR: relation "fluentbit" does not exist at character 13`                                                                    | Fluent Bit mencoba melakukan operasi insert ke tabel tanpa nama skema eksplisit, sedangkan default `search_path` akun `fb_user` masih menunjuk ke skema `public` (bukan `logs`).                        | Mengeksekusi perintah psql `SHOW search_path;` dan `\dt logs.*` di dalam kontainer `log-db`.                        | Memastikan perintah alter role `SET search_path TO logs, public` dieksekusi saat inisialisasi basis data dan memeriksa kepemilikan tabel.                                                                                                                                  |
| **Docker Daemon Error: failed to initialize logging driver**<br>`ERROR: Cannot create container: failed to initialize logging driver: dial tcp 127.0.0.1:24224: connect: connection refused` | Kontainer aplikasi mencoba menyala saat port Forward Fluent Bit (`24224`) belum siap mendengar, atau parameter `fluentd-async` pada Compose tidak dikuotasi string (`true` boolean vs `"true"` string). | Memeriksa berkas `compose.yaml` dan menjalankan `docker compose logs fluent-bit`.                                   | Mengoreksi penulisan `fluentd-async: "true"` sebagai string dan menambahkan dependensi `depends_on: fluent-bit: condition: service_started` pada seluruh kontainer aplikasi.                                                                                               |
| **Skrip Inisialisasi Database Tidak Berjalan Setelah Diedit**<br>`relation "registrations" does not exist`                                                                                   | Skrip SQL di `init-app/` atau `init-log/` dimodifikasi setelah kontainer pernah dijalankan sebelumnya, namun tabel baru tidak terbentuk.                                                                | Memeriksa riwayat volume melalui `docker volume ls` dan membaca log pertama PostgreSQL.                             | Mekanisme `docker-entrypoint-initdb.d` resmi PostgreSQL hanya mengeksekusi skrip DDL saat direktori data benar-benar kosong (_first boot_). Solusinya adalah melakukan reset volume lab menggunakan `docker compose down -v` agar database terinisialisasi ulang dari nol. |
| **PostgreSQL Error: permission denied for schema logs**<br>`ERROR: permission denied for schema logs at character 13`                                                                        | Pengguna basis data `fb_user` belum diberikan izin pembuatan objek atau penggunaan ruang nama skema `logs`.                                                                                             | Memeriksa daftar izin skema menggunakan perintah psql `\dn+ logs`.                                                  | Memberikan izin hak akses secara eksplisit: `GRANT USAGE, CREATE ON SCHEMA logs TO fb_user;` dan `GRANT SELECT, INSERT ON TABLE logs.fluentbit TO fb_user;`.                                                                                                               |
| **Prometheus Target Berstatus DOWN**<br>`Get "http://node-exporter:9100/metrics": dial tcp: lookup node-exporter: no such host`                                                              | Kesalahan penamaan DNS _service_ pada `prometheus.yml` atau kontainer _exporter_ crash/belum terhubung ke jaringan `monitoring-net`.                                                                    | Memeriksa menu **Status $\rightarrow$ Targets** di Web UI Prometheus atau API `/api/v1/targets`.                    | Samakan penamaan host target dengan nama _service_ di `compose.yaml` pada jaringan internal `monitoring-net`.                                                                                                                                                              |
| **Query PromQL Sukses Tetapi Vektor Kosong**<br>`Empty query result`                                                                                                                         | Jendela waktu agregasi fungsi `rate()` lebih sempit daripada interval scrape data (misalnya `[10s]` pada interval scrape 15s).                                                                          | Uji metrik mentah tanpa fungsi agregasi di Prometheus Graph.                                                        | Gunakan jendela waktu evaluasi minimal 4 kali scrape interval (misalnya `[1m]` atau `[5m]`).                                                                                                                                                                               |
| **Koneksi Datasource PostgreSQL di Grafana Gagal**<br>`dial tcp 127.0.0.1:5432: connect: connection refused`                                                                                 | Kontainer Grafana mencoba mengakses localhost kontainernya sendiri, bukan host `postgres-db`, atau kontainer basis data belum tersambung ke jaringan bersama.                                           | Jalankan `docker network inspect bab7-monitoring-net` dan uji koneksi port `5432`.                                  | Jalankan skrip `connect-bab6.sh` untuk menghubungkan kontainer `log-db` ke network bersama dengan alias `postgres-db`.                                                                                                                                                     |


## BAB V — KESIMPULAN

Berdasarkan seluruh rangkaian tahapan perancangan, implementasi, simulasi insiden timeout, pengujian beban, dan analisis telemetri terpadu yang dilakukan pada Praktikum Bab 6 dan Bab 7, dapat ditarik beberapa kesimpulan pokok sebagai berikut.

1. **Urgensi Observability pada Lingkungan Ephemeral** membuktikan bahwa aplikasi berbasis kontainer menuntut pemisahan mutlak antara siklus komputasi dan penyimpanan telemetri. Pengaliran log ke Fluent Bit dan penarikan metrik ke Prometheus berhasil mencegah hilangnya riwayat insiden saat kontainer dimatikan atau dibuat ulang.

2. **Keandalan Topologi Dual Database** membuktikan bahwa pemisahan fisik antara basis data transaction ACID PMB (`app-db`) dan basis data telemetri berformat biner JSONB (`log-db`) berhasil mengisolasi beban kerja penulisan log berkecepatan tinggi tanpa mengorbankan performa bisnis aplikasi.

3. **Kekuatan Distributed Tracing Berbasis Correlation ID** membuktikan bahwa pelacakan satu transaction lintas tiga layanan (`api`, `auth`, `worker`) dapat direkonstruksi secara instan dan akurat hanya menggunakan query SQL pada nilai `request_id`, menggantikan metode konvensional pencarian log manual yang rentan bias.

4. **Penegakan Prinsip DevSecOps dan Data Minimization** terbukti efektif melindungi privasi pengguna, di mana kata sandi, token otentikasi, dan identitas pribadi mahasiswa di-filter dan di-sanitize secara deterministik sejak dari layer produsen aplikasi sebelum mencapai repositori log.

5. **Peran Komplementer Prometheus dan Fluent Bit** memperjelas batas arsitektural telemetri: Prometheus bertindak sebagai sistem deteksi dini berbasis angka numerik deret waktu untuk menjawab pertanyaan _"apa anomali yang sedang terjadi"_, sedangkan Fluent Bit bertindak sebagai instrumen forensik berbasis teks kejadian terstruktur untuk menjawab pertanyaan _"mengapa anomali tersebut dapat terjadi"_.

6. **Kekuatan Monitoring-as-Code** membuktikan bahwa pengelolaan aturan evaluasi PromQL melalui _recording rules_, _alerting rules_, pengujian deterministik `promtool`, serta _provisioning dashboard_ Grafana berbasis JSON menghasilkan infrastruktur pemantauan yang dapat direproduksi secara konsisten, aman, dan mudah diaudit.



**LAMPIRAN**   
**FILE KONFIGURASI DAN OTOMATISASI PIPELINE TERPADU**

Bagian lampiran ini menampilkan dokumentasi lengkap seluruh berkas konfigurasi, skrip inisialisasi basis data, aturan metrik, serta skrip otomatisasi pengujian yang digunakan dalam Praktikum Bab 6 (PMB DevSecOps Laboratory) dan Bab 7 (Resource Monitoring Stack). Setiap berkas ditampilkan dalam tangkapan layar terminal dengan penomoran baris kode (`cat -n`), disertai penjelasan mendalam baris-demi-baris (_line-by-line breakdown_).

## **A. Berkas Konfigurasi dan Otomatisasi Pipeline Bab 6 (PMB DevSecOps Lab)**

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



## **B. Berkas Konfigurasi dan Otomatisasi Pipeline Bab 7 (Resource Monitoring)**

### **Lampiran 9: compose.yaml (Orkestrasi Multi-Container Monitoring Stack)**

Berkas orkestrasi ini mengelola seluruh ekosistem monitoring yang mencakup server Prometheus, Node Exporter, cAdvisor, Grafana, serta profil generator beban.

![](images/lampiran_img7a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1-5** mendefinisikan blok layanan `services` dan kontainer `prometheus` menggunakan citra stabil `prom/prometheus:v2.54.1`.

2. **Line 6-15** menetapkan argumen perintah Prometheus: lokasi berkas konfigurasi `--config.file=/etc/prometheus/prometheus.yml`, direktori TSDB `--storage.tsdb.path=/prometheus`, batas waktu retensi metrik lokal `--storage.tsdb.retention.time=7d`, serta pemetaan port `9090:9090` ke `127.0.0.1`.

3. **Line 16-25** memetakan _named volume_ `prometheus-data` ke `/prometheus` dan meletakkan aturan metrik secara _read-only_ melalui _bind mount_ `./prometheus/rules:/etc/prometheus/rules:ro` serta `./prometheus/tests:/etc/prometheus/tests:ro`.

4. **Line 26-40** mendefinisikan kontainer `node-exporter` berbasis citra `prom/node-exporter:v1.12.1` dengan _bind mount_ sistem berkas virtual host Linux `/proc:/host/proc:ro` dan `/sys:/host/sys:ro`.

5. **Line 41-50** mengonfigurasi parameter kernel Node Exporter: `--path.procfs=/host/proc`, `--path.sysfs=/host/sys`, serta pola pengabaian sistem berkas virtual (`--collector.filesystem.mount-points-exclude=...`) agar tidak mengotori metrik.


![](images/lampiran_img7b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 51-65** mendefinisikan layanan `cadvisor` menggunakan citra `ghcr.io/google/cadvisor:v0.60.5` dengan _bind mount_ kontrol hirarki cgroup `/sys/fs/cgroup:/sys/fs/cgroup:ro` dan socket Docker `/var/run/docker.sock:ro` guna mengekstrak konsumsi sumber daya per kontainer secara real-time.

2. **Line 66-80** mendefinisikan layanan `grafana` berbasis citra `grafana/grafana:11.2.0`, memetakan port web `3000:3000` ke `127.0.0.1`, menginjeksikan kata sandi admin via `GF_SECURITY_ADMIN_PASSWORD`, serta memetakan berkas _provisioning_ datasource dan dashboard.

3. **Line 81-90** mendefinisikan profil eksperimen `load-generator` menggunakan citra `alpine:3.20` dengan pembatasan cgroup prosesor `cpus: "0.50"` dan perintah komputasi intensif (_infinite loop_) untuk memicu lonjakan konsumsi CPU.

4. **Line 91-95** mendeklarasikan jaringan privat `monitoring-net` dengan driver `bridge`, serta _named volumes_ `prometheus-data` dan `grafana-data`.


### **Lampiran 10: prometheus/prometheus.yml (Konfigurasi Scraper Prometheus)**

Berkas konfigurasi utama server Prometheus yang mengatur parameter penarikan metrik secara periodik dari target exporter.

![](images/lampiran_img8.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-6** mendefinisikan blok `global` yang menetapkan interval scrape berkala `scrape_interval: 15s`, batas waktu respon maksimal target `scrape_timeout: 10s`, serta interval kalkulasi aturan PromQL `evaluation_interval: 15s`.

2. **Line 7-10** mendefinisikan blok `rule_files` yang memuat berkas recording rules `rules/recording-rules.yml` dan aturan peringatan `rules/alert-rules.yml`.

3. **Line 11-15** mengatur target job pertama `job_name: 'prometheus'` yang menarik metrik kesehatan internal server Prometheus pada endpoint `localhost:9090`.

4. **Line 16-21** mengatur target job kedua `job_name: 'node-exporter'` yang menarik telemetri sistem host fisik dari endpoint internal `node-exporter:9100`.

5. **Line 22-27** mengatur target job ketiga `job_name: 'cadvisor'` yang menarik telemetri sumber daya cgroup seluruh kontainer Docker dari endpoint internal `cadvisor:8080`.


### **Lampiran 11: prometheus/rules/recording-rules.yml (Recording Rules PromQL)**

Berkas recording rules metrik untuk mengoptimalkan kinerja query visualisasi dashboard Grafana melalui pra-agregasi di latar belakang.

![](images/lampiran_img9.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-5** mendefinisikan grup aturan dengan nama `recording_rules`.

2. **Line 6-16** mendefinisikan recording rules `instance:node_cpu_utilisation:ratio_rate5m` yang menghitung rasio utilisasi prosesor host Linux dalam jendela waktu 5 menit melalui ekspresi PromQL `1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))`.

3. **Line 17-28** mendefinisikan recording rules `instance:node_memory_utilisation:ratio` yang menghitung persentase memori RAM terpakai terhadap kapasitas total host melalui rumus `1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`.

4. **Line 29-39** mendefinisikan recording rules `container:cpu_usage_cores:rate1m` yang menghitung konsumsi core CPU aktual dari tiap-tiap kontainer Docker melalui rumus laju `sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))`.


### **Lampiran 12: prometheus/rules/alert-rules.yml (Alerting Rules PromQL)**

Berkas aturan peringatan otomatis yang mendeteksi anomali operasional infrastruktur dan beban kerja kontainer secara real-time.

![](images/lampiran_img10.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-5** mendefinisikan grup aturan alarm dengan nama `alert_rules`.

2. **Line 6-21** mendefinisikan alert `TargetDown` yang aktif (_firing_) jika target exporter gagal dihubungi (`up == 0`) bertahan stabil selama 1 menit (`for: 1m`), dengan label keparahan `severity: critical` serta anotasi deskripsi target yang mati.

3. **Line 22-37** mendefinisikan alert `NodeHighCPU` yang memantau utilisasi prosesor host melebihi ambang batas 85% (`instance:node_cpu_utilisation:ratio_rate5m > 0.85`) selama lebih dari 5 menit dengan tingkat keparahan `warning`.

4. **Line 38-53** mendefinisikan alert `ContainerHighCPU` yang mendeteksi konsumsi prosesor kontainer melampaui 0.40 core (`container:cpu_usage_cores:rate1m > 0.40`) bertahan stabil selama 1 menit dengan tingkat keparahan `warning`, dirancang khusus untuk memverifikasi pemicuan alarm pada pengujian beban.


### **Lampiran 13: prometheus/tests/rules.test.yml (Skenario Unit Testing Promtool)**

Berkas pengujian deterministik berbasis utilitas `promtool` untuk memvalidasi kebenaran logika aturan alarm tanpa memerlukan lingkungan operasional aktif.

![](images/lampiran_img11.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-4** mendaftarkan berkas aturan target yang akan diuji `rule_files: [../rules/alert-rules.yml]` serta interval evaluasi pengujian virtual sebesar `1m`.

2. **Line 5-14** mendefinisikan deret waktu tiruan (_mock series_) untuk metrik `up{job="node-exporter"}` dengan rangkaian nilai kegagalan `0 0 0 0` selama rentang menit 0m hingga 3m.

3. **Line 15-23** mendefinisikan blok asersi `alert_rule_test` yang memastikan bahwa pada evaluasi menit ke-1 (`eval_time: 1m`), alert `TargetDown` wajib berada dalam kondisi aktif (_firing_) dengan pasangan label dan anotasi yang valid.


### **Lampiran 14: grafana/provisioning/datasources/datasources.yml (Provisioning Datasources)**

Berkas konfigurasi otomatis sumber data Grafana (_Datasource-as-Code_) untuk Prometheus dan basis data PostgreSQL Bab 6.

![](images/lampiran_img12.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1-4** mendefinisikan versi skema provisioning otomatis Grafana `apiVersion: 1`.

2. **Line 5-18** mendefinisikan datasource utama `prometheus-bab7` dengan tipe `prometheus`, URL internal Docker `http://prometheus:9090`, metode akses HTTP POST, status sebagai sumber data default (`isDefault: true`), serta versi Prometheus 2.54+.

3. **Line 19-34** mendefinisikan datasource sekunder `postgres-logs-bab6` dengan tipe `postgres`, alamat host internal `postgres-db:5432`, nama basis data `logging_db`, nama pengguna aplikasi `grafana_reader`, serta penonaktifan enkripsi TLS internal `sslmode: disable`.


### **Lampiran 15: scripts/verify-stack.sh (Skrip Otomatisasi Verifikasi Monitoring Stack)**

Skrip shell ini bertugas melakukan pengujian kesehatan menyeluruh terhadap seluruh komponen monitoring stack dan mengeksekusi query PromQL via API.

![](images/lampiran_img13a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1-8** mendefinisikan shebang shell, pengaktifan flag ketat `-euo pipefail`, dan inisialisasi URL endpoint API Prometheus lokal `http://127.0.0.1:9090`.

2. **Line 9-20** memverifikasi ketersediaan antarmuka HTTP Prometheus melalui endpoint `/api/v1/status/buildinfo` serta memeriksa kesiapan respon dari target exporter.

3. **Line 21-32** mengeksekusi query PromQL dasar `up` melalui endpoint `/api/v1/query`, memvalidasi bahwa seluruh target bernilai `1` dan tidak ada koneksi scraper yang terputus.


![](images/lampiran_img13b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 33-48** mengeksekusi query recording rules `instance:node_cpu_utilisation:ratio_rate5m` melalui API Prometheus dan memverifikasi bahwa vektor hasil tidak berstatus kosong (_non-empty vector_).

2. **Line 49-58** mengeksekusi query konsumsi memori cgroup kontainer `container_memory_working_set_bytes{name!=""}` dan menampilkan 3 kontainer teratas dengan konsumsi memori terbesar.

3. **Line 59-63** mencetak laporan status sukses menyeluruh bahwa seluruh komponen monitoring stack beroperasi sesuai dengan spesifikasi teknis praktikum.


### **Lampiran 16: scripts/connect-bab6.sh (Skrip Integrasi Cross-Network Basis Data Bab 6)**

Skrip otomatisasi integrasi telemetri terpadu yang menghubungkan Grafana Bab 7 ke kontainer basis data PostgreSQL Bab 6.

![](images/lampiran_img14a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1-10** memverifikasi keberadaan kontainer basis data `postgres-db` milik Bab 6 serta jaringan bridge `bab7-monitoring-net`.

2. **Line 11-25** mengeksekusi perintah Docker `docker network connect --alias postgres-db bab7-monitoring-net postgres-db` untuk menyambungkan kontainer basis data ke jaringan monitoring Bab 7 dengan alias hostname privat `postgres-db`.

3. **Line 26-48** mengeksekusi skrip SQL interaktif via `docker exec -i postgres-db psql` untuk membentuk _role_ basis data baru `grafana_reader` dengan kata sandi terenkripsi aman, terpisah dari akun superuser maupun akun logging.


![](images/lampiran_img14b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 49-70** menerapkan prinsip keamanan _least privilege_ dengan memberikan hak akses baca secara ketat: `GRANT USAGE ON SCHEMA logs TO grafana_reader` dan `GRANT SELECT ON ALL TABLES IN SCHEMA logs TO grafana_reader`, menutup hak penulisan maupun modifikasi data log.

2. **Line 71-85** menguji konektivitas TCP dari dalam kontainer Grafana ke host `postgres-db` pada port `5432` menggunakan utilitas socket jaringan internal.

3. **Line 86-95** melakukan validasi status kesehatan koneksi datasource Grafana melalui panggilan API internal `/api/datasources/uid/postgres-logs-bab6/health`, memverifikasi kembalian respon sukses `{"status":"OK","message":"Database Connection OK"}`.



_**Catatan & Pernyataan Penggunaan AI:**  Dokumen laporan ini disusun dengan bantuan AI yang digunakan secara terbatas untuk merapikan tata bahasa laporan serta men-generate catatan materi kuliah (saat Pak Ferry menjelaskan di kelas/lab) menjadi ringkasan tekstual peta konsep. Seluruh jawaban pada bagian Evaluasi dan Latihan Mandiri, analisis teknis, serta pengujian praktikum merupakan hasil pengerjaan, pemahaman mandiri, dan analisis penulis secara langsung._

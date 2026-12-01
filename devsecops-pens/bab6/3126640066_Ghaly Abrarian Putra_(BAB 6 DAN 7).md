<div align="center">


# LAPORAN PRAKTIKUM DEVSECOPS
# OBSERVABILITY STACK DI DOCKER: CENTRALIZED LOGGING FLUENT BIT, POSTGRESQL, DAN RESOURCE MONITORING PROMETHEUS GRAFANA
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

Pada arsitektur modern berbasis kontainer, beban kerja (_workload_) berjalan secara dinamis, terdistribusi, dan bersifat fana (_ephemeral_). Kontainer aplikasi dapat dibuat, diperbarui, dimatikan, atau dipindahkan antar-_node_ secara cepat. Karakteristik ini menimbulkan tantangan besar terhadap visibilitas sistem: apabila log aplikasi dan metrik penggunaan sumber daya hanya tersimpan secara lokal di dalam _writable layer_ kontainer, maka saat kontainer tersebut mengalami _crash_ atau dihentikan, seluruh riwayat kejadian dan bukti operasional akan musnah. Kondisi ini membuat proses pelacakan insiden (_incident response_), penelusuran akar masalah (_root cause analysis_), pemenuhan audit kepatuhan, serta pemantauan kapasitas (_capacity planning_) menjadi sangat sulit dilakukan.

Oleh karena itu, sistem operasional perangkat lunak modern menuntut penerapan _Observability Stack_ yang komprehensif, mencakup dua pilar telemetri utama: **Logging** (_Bab 6_) dan **Monitoring/Metrics** (_Bab 7_). Pada Bab 6, dibangun infrastruktur _Centralized Logging_ menggunakan Fluent Bit sebagai _log collector/forwarder_ berkinerja tinggi yang menangkap aliran `stdout` dan `stderr` kontainer melalui Docker `fluentd` logging driver secara _asynchronous_. Log tersebut diproses, dibuffer pada memori dan _filesystem_ lokal untuk mencegah kehilangan data akibat _backpressure_, lalu disimpan ke dalam basis data PostgreSQL dalam format kolom `JSONB` yang terindeks GIN (_Generalized Inverted Index_).

Melanjutkan fondasi logging tersebut, Bab 7 mengintegrasikan infrastruktur _Resource Monitoring_ menggunakan Prometheus sebagai mesin pengumpul (_scraper_) dan basis data deret waktu (_Time-Series Database_ / TSDB). Prometheus secara berkala menarik (_pull_) metrik dari Node Exporter untuk visibilitas host fisik/VM dan cAdvisor untuk konsumsi CPU, memori, _network_, serta I/O kontainer Docker. Seluruh data deret waktu tersebut diolah menggunakan kueri PromQL, distabilkan melalui _recording rules_, diuji keandalannya menggunakan _alerting rules_, dan divisualisasikan dalam _dashboard_ Grafana berbasis _JSON-as-Code_. Lebih jauh, integrasi antara log Bab 6 dan metrik Bab 7 diwujudkan secara nyata pada panel Grafana melalui koneksi akun _read-only_ PostgreSQL, menghasilkan satu kesatuan visibilitas terpadu yang andal dan aman bagi ekosistem DevSecOps.

## **1.2 Tujuan Praktikum**

1. Mampu mengonfigurasi dan mengoperasikan arsitektur _Centralized Logging_ menggunakan Docker `fluentd` logging driver dan Fluent Bit.

2. Mampu merancang skema penyimpanan log terstruktur di PostgreSQL dengan kolom `JSONB`, indeks B-Tree, dan indeks GIN, serta menerapkan prinsip _least privilege_ pada hak akses _role_ basis data.

3. Mampu membuktikan ketahanan antrean (_buffering resilience_) Fluent Bit saat backend penyimpanan basis data mengalami gangguan sementara.

4. Mampu menganalisis komparasi arsitektural dan fungsional antara Prometheus (_Metrics Engine_) dan Fluent Bit (_Log Shipper_) dalam ekosistem _observability_.

5. Mampu membangun _monitoring stack_ terisolasi berbasis Prometheus, cAdvisor, Node Exporter, dan Grafana menggunakan Docker Compose.

6. Mampu menyusun kueri PromQL untuk agregasi laju counter (_rate_), rasio utilisasi sumber daya, serta mendefinisikan _recording rules_ dan _alerting rules_.

7. Mampu melakukan verifikasi deterministik menggunakan utilitas `promtool` serta menguji skenario beban (_load test_) dan kegagalan komponen (_failure injection_).

8. Mampu mengintegrasikan _datasource_ metrik Prometheus dan _datasource_ log PostgreSQL ke dalam _dashboard_ Grafana secara aman.


## BAB II — DASAR TEORI

## **2.1 Arsitektur Centralized Logging: Docker Log Driver, Fluent Bit, dan PostgreSQL JSONB**

Dalam arsitektur _Twelve-Factor App_, aplikasi idealnya tidak mengelola berkas lognya sendiri, melainkan menuliskan seluruh aliran kejadian ke `stdout` dan `stderr`. Docker Engine bertindak sebagai penangkap aliran tersebut melalui mekanisme _logging driver_. Ketika driver diatur ke `fluentd`, Docker Engine meneruskan rekaman log ke port Forward Fluent Bit (`24224`). Pola ini memisahkan logika aplikasi (_producer_) dari detail infrastruktur pengumpulan log (_consumer_).

| Parameter Konfigurasi | Nilai Konfigurasi  | Fungsi dan Penjelasan Teknis                                            |
| :-------------------- | :----------------- | :---------------------------------------------------------------------- |
| `logging.driver`      | `fluentd`          | Menginstruksikan Docker daemon untuk mengirim log via protokol Forward  |
| `fluentd-address`     | `127.0.0.1:24224`  | Alamat port host tempat Fluent Bit mendengarkan input forward           |
| `fluentd-async`       | `"true"`           | Mode non-blocking agar kontainer tetap berjalan meski collector lambat  |
| `tag`                 | `docker.{{.Name}}` | Template metadata sumber log untuk klasifikasi dan perutean (_routing_) |

Pipeline internal Fluent Bit terdiri dari empat komponen utama.

1. **Input Plugin** membaca data dari sumber eksternal, dalam lab ini menggunakan plugin `forward` pada port `24224`.

2. **Buffer Engine** menampung rekaman log sementara pada memori (`Mem_Buf_Limit 10M`) dan _filesystem storage_ (`/var/log/flb-storage`) guna menahan _backpressure_ saat backend tujuan lambat atau tidak tersedia.

3. **Filter Engine** melakukan modifikasi, penambahan label, _parsing_ JSON, serta penyaringan rekaman log sebelum dikirim.

4. **Output Plugin** meneruskan data ke tujuan akhir, seperti plugin `pgsql` yang menyuntikkan data ke tabel `logs.fluentbit` di PostgreSQL dan plugin `stdout` untuk pemantauan terminal.

Penyimpanan log pada PostgreSQL memanfaatkan tipe data `JSONB` (_Binary JSON_). Berbeda dengan tipe `JSON` teks biasa, `JSONB` menyimpan data dalam format biner terurai yang mendukung pengindeksan GIN (_Generalized Inverted Index_). Hal ini memungkinkan kueri berbasis kunci internal (seperti `data ->> 'severity'` atau `data ->> 'container_name'`) dieksekusi dengan kecepatan tinggi tanpa melakukan _full-table scan_.

## **2.2 Arsitektur Resource Monitoring: Prometheus Scraper, TSDB, Exporters, dan Grafana**

Monitoring menyediakan pengukuran kuantitatif terhadap performa dan kesehatan infrastruktur melalui deret waktu (_time-series_). Prometheus menggunakan arsitektur berbasis _pull model_, di mana server Prometheus secara aktif menarik metrik dari endpoint HTTP `/metrics` milik target _exporter_ pada interval waktu yang telah ditentukan (_scrape interval_).

| Komponen Stack    | Port Default      | Peran Arsitektural dalam Monitoring                                           |
| :---------------- | :---------------- | :---------------------------------------------------------------------------- |
| **Prometheus**    | `9090`            | Menarik metrik, menyimpan dalam TSDB lokal, mengevaluasi PromQL dan alerts    |
| **Node Exporter** | `9100`            | Mengekspos metrik level host Linux (CPU, memori, disk I/O, network)           |
| **cAdvisor**      | `8080` / internal | Menganalisis dan mengekspos metrik konsumsi kontainer Docker via cgroups      |
| **Grafana**       | `3000`            | Memvisualisasikan data deret waktu dari berbagai _datasource_ dalam dashboard |

Setiap titik data deret waktu dalam Prometheus direpresentasikan oleh format:
$$\text{metric\_name}\{\text{label\_name}=\text{"label\_value"}\}\quad\text{value}\quad[\text{timestamp}]$$

Terdapat empat tipe metrik dasar dalam Prometheus.

1. **Counter** nilai kumulatif yang hanya bertambah atau di-_reset_ ke nol saat proses _restart_ (misalnya `node_cpu_seconds_total`). Analisis counter wajib menggunakan fungsi laju perubahan seperti `rate()` atau `increase()`.

2. **Gauge** nilai yang dapat naik dan turun sewaktu-waktu mencerminkan kondisi sesaat (misalnya `node_memory_MemAvailable_bytes` atau `container_memory_usage_bytes`).

3. **Histogram** mengukur frekuensi observasi dalam rentang ukuran tertentu (_buckets_) untuk perhitungan latensi atau durasi.

4. **Summary** menghitung kuantil (_quantiles_) secara langsung pada sisi _client_.

Prometheus menyediakan bahasa kueri **PromQL** (_Prometheus Query Language_) yang memungkinkan kalkulasi agregasi temporal, pengelompokan label (`by (instance)`), serta evaluasi ambang batas secara real-time.


## **2.3 Komparasi Arsitektural: Prometheus vs Fluent Bit dalam Ekosistem Observability**

Sering kali terdapat kesalahpahaman mengenai peran Prometheus dan Fluent Bit. Secara intuitif, banyak yang memandang bahwa _Prometheus adalah pengolah data penerima sedangkan Fluent Bit adalah logger-nya_. Pemahaman ini memiliki dasar yang tepat pada tataran praktis, namun secara arsitektur sistem terdistribusi, keduanya memiliki perbedaan fundamental pada tipe data telemetri, model aliran data (_data flow_), kapasitas penyimpanan, dan tujuan operasionalnya.

Prometheus dirancang secara spesifik sebagai **Metrics Engine** (pengumpul, penyimpan, dan pemroses data deret waktu numerik). Prometheus menjawab pertanyaan: _"Apa anomali yang sedang terjadi pada sistem saat ini?"_ (misalnya: latensi API meningkat melampaui SLO, utilisasi CPU mencapai 95%, atau jumlah kontainer aktif turun drastis). Sebaliknya, Fluent Bit dirancang sebagai **Log Processor & Forwarder** (telemetry shipper untuk rekaman kejadian teks diskret dan JSON berstruktur). Fluent Bit menjawab pertanyaan: _"Mengapa hal tersebut dapat terjadi?"_ (misalnya: menemukan berkas log yang mencatat _NullPointerException_, galat koneksi basis data _timeout_, atau jejak serangan _SQL injection_).

| Parameter Komparasi       | Prometheus (Metrics Engine)                                            | Fluent Bit (Log Processor / Forwarder)                                         |
| :------------------------ | :--------------------------------------------------------------------- | :----------------------------------------------------------------------------- |
| **Tipe Data Telemetri**   | Deret waktu numerik (_numerical time-series_) teragregasi              | Kejadian teks diskret (_event logs_) dan objek JSON terstruktur                |
| **Model Aliran Data**     | **Pull Model** (Prometheus aktif melakukan HTTP _scrape_ berkala)      | **Push / Stream Model** (Aplikasi/Docker mengirimkan log secara terus-menerus) |
| **Format Rekaman Data**   | Nama metrik + sekumpulan label dimensi + nilai float64                 | Timestamp presisi + Tag routing + Payload teks / atribut JSON berstruktur      |
| **Karakteristik Storage** | TSDB internal (_chunk compression_, rentang waktu retensi lokal)       | Buffer memori/disk sementara, wajib di-_forward_ ke storage eksternal (DB)     |
| **Kapasitas Cardinality** | Rentan terhadap _high cardinality_ (label bernilai unik besar)         | Sangat toleran terhadap data berdimensi tinggi (ID transaksi, IP, pesan teks)  |
| **Bahasa Kueri Data**     | **PromQL** (perhitungan `rate`, `sum`, `histogram_quantile`, derivasi) | **SQL / GIN Indexing / Lucene / LogQL** pada backend tujuan akhir              |
| **Beban Sumber Daya**     | Memerlukan RAM dan CPU signifikan untuk kalkulasi indeks TSDB          | Sangat ringan (_lightweight_, berbasis bahasa C, konsumsi memori rendah)       |
| **Mekanisme Alerting**    | Evaluasi aturan matematis real-time (_threshold rules_ & durasi `for`) | Berbasis filter pola teks atau didelegasikan ke SIEM / Elastic / OpenSearch    |
| **Kapan Digunakan**       | Memantau kesehatan sistem, kapasitas, SLI/SLO, dan deteksi dini        | _Debugging_, audit keamanan, kepatuhan (_compliance_), analisis jejak error    |
| **Peran di DevSecOps**    | Detektif gejala: memberi peringatan saat terjadi anomali beban         | Forensik akar masalah: menyediakan bukti kronologis insiden sistem             |

Berdasarkan komparasi di atas, Prometheus dan Fluent Bit bukanlah dua teknologi yang saling menggantikan (_mutually exclusive_), melainkan dua pilar yang saling melengkapi (_complementary_). Dalam alur penanganan insiden (_Incident Response Lifecycle_), alarm dari Prometheus memicu respon tim operasi, sedangkan log yang dikumpulkan Fluent Bit memberikan rincian untuk menemukan dan memperbaiki kerusakan kode atau konfigurasi secara presisi.


## **2.4 Peta Konsep: Centralized Logging Fluent Bit dan PostgreSQL**

Pemetaan konsep _Centralized Logging_: **forward ingest dan routing**, **buffering serta keandalan**, **penyimpanan JSONB di PostgreSQL**, dan **query serta observability**. Keempat pilar tersebut dijelaskan berikut.

1. **Forward Ingest dan Routing** mengumpulkan aliran `stdout` dan `stderr` kontainer menggunakan driver `fluentd` pada port host `24224`, melampirkan label tag dinamis `docker.{{.Name}}`, serta memisahkan aliran log standar dari galat.

2. **Buffering dan Reliability** menyediakan proteksi ganda melalui alokasi memori buffer 10MB dan _disk storage_ `/var/log/flb-storage`. Pengaturan `storage.sync normal` dan opsi kontainer `fluentd-async: "true"` membantu proses aplikasi tetap berjalan secara _non-blocking_ saat Fluent Bit mengalami lonjakan antrean.

3. **PostgreSQL Storage JSONB** menyalurkan data terstruktur menggunakan plugin `pgsql` ke dalam tabel `logs.fluentbit`. Penggunaan tipe data `JSONB` yang diperkuat indeks B-Tree waktu dan indeks GIN data mendukung efisiensi kueri pencarian teks dan atribut JSON. Hak akses dikunci ketat pada _role_ `fb_user` sesuai prinsip _least privilege_.

4. **Query dan Observability** menyediakan _view_ `logs.recent_logs` untuk audit cepat baris log terbaru, pemantauan metrik internal Fluent Bit melalui API HTTP di port `2020`, serta penerapan kebijakan retensi data berbasis usia rekaman.


## **2.5 Peta Konsep: Resource Monitoring Prometheus dan Grafana**

Pemetaan konsep _Resource Monitoring_: **scraper dan TSDB**, **telemetry exporter**, **aturan PromQL serta alerting**, dan **visualisasi serta integrasi Grafana**. Keempat komponen tersebut dijelaskan berikut.

1. **Scraper dan TSDB Engine** mengatur Prometheus untuk menarik data metrik dari target setiap 15 detik dengan batas _timeout_ 10 detik, menyimpannya ke dalam media penyimpanan _time-series_ lokal dengan retensi 7 hari, dan mengevaluasi ekspresi PromQL secara teragregasi.

2. **Telemetry Exporters** menyajikan data mentah sistem tanpa mengekspos port ke publik luar. Node Exporter membaca kondisi CPU, memori, partisi disk, dan antarmuka jaringan host, sedangkan cAdvisor mengekstrak konsumsi sumber daya dan batasan cgroup kontainer secara real-time.

3. **PromQL Rules dan Alerting** memformulasikan metrik turunan melalui _recording rules_ (seperti rasio utilisasi CPU dan memori) untuk mempercepat kueri _dashboard_, serta menyusun _alerting rules_ seperti `TargetDown` dan `ContainerHighCPU` yang divalidasi keabsahannya menggunakan pengujian deterministik `promtool`.

4. **Visualisasi dan Integrasi** mendistribusikan _dashboard_ Grafana terprovisi otomatis (_JSON-as-Code_) untuk menyajikan 5 panel metrik utama, serta membuka saluran komunikasi privat ke basis data PostgreSQL Bab 6 menggunakan akun _read-only_ untuk analisis korelasi silang (_cross-telemetry analysis_).


## **2.6 Peta Konsep: Sinergi Telemetri Prometheus vs Fluent Bit**

Pemetaan komparatif sinergi Prometheus dan Fluent Bit: **Prometheus sebagai sensor gejala**, **Fluent Bit sebagai instrumen investigasi**, dan **konvergensi pada Grafana**. Ketiga aspek tersebut dijelaskan berikut.

1. **Prometheus sebagai Sensor Gejala (Metrics)** berfokus pada efisiensi pemrosesan deret waktu numerik berdimensi terkontrol. Prometheus mendeteksi secara dini kapan terjadi lonjakan beban, kepenuhan media penyimpanan, atau kegagalan target layanan melalui visualisasi tren dan pemicu alarm otomatis.

2. **Fluent Bit sebagai Instrumen Investigasi (Logs)** menangani tingginya keberagaman informasi (_high cardinality_) dari rekaman kejadian tekstual. Fluent Bit mengamankan jejak audit, pesan kesalahan aplikasi, dan riwayat otentikasi sehingga teknisi dapat menyelidiki penyebab gejala pada metrik tersebut.

3. **Konvergensi pada Grafana** menyatukan kedua sumber data ke dalam satu panel terpadu. Teknisi sistem dapat melihat grafik lonjakan utilisasi CPU dari Prometheus pada detik tertentu, lalu pada jendela waktu yang persis sama, menelusuri baris log PostgreSQL yang dikirim oleh Fluent Bit untuk menemukan baris kode yang memicu malafungsi tersebut.


## BAB III — METODOLOGI DAN LANGKAH KERJA

## **3.1 Arsitektur Laboratorium Terpadu dan Struktur Direktori**

Praktikum disusun dalam dua ruang kerja terstruktur pada direktori pengguna `~/docker-lab/bab-6/` dan `~/docker-lab/bab-7/`. Pemisahan ini mempermudah isolasi berkas konfigurasi, siklus hidup kontainer, serta volume data persisten:

```text
docker-lab/
├── bab-6/                                # Workspace Centralized Logging
│   ├── .env.example                      # Template variabel lingkungan Bab 6
│   ├── .env                              # Kredensial aktif (izin 600)
│   ├── .gitignore                        # Pengecualian berkas rahasia & log dari Git
│   ├── compose.yaml                      # Orkestrasi PostgreSQL, Fluent Bit, & Generator
│   ├── fluent-bit/
│   │   └── fluent-bit.conf               # Konfigurasi pipeline Forward & PostgreSQL
│   ├── init/
│   │   └── 01-init-logging.sh            # Skrip DDL schema, tabel JSONB, & hak akses
│   ├── queries/
│   │   └── analysis.sql                  # Berkas kueri analisis log dan inspeksi JSONB
│   └── scripts/
│       ├── generate-logs.sh              # Skrip pembangkit event log sintetis
│       └── test-buffering.sh             # Skrip pengujian ketahanan buffer Fluent Bit
└── bab-7/                                # Workspace Resource Monitoring
    ├── .env.example                      # Template kredensial Grafana & integrasi
    ├── .env                              # Kredensial aktif Grafana (izin 600)
    ├── .gitignore                        # Pengecualian berkas sensitif Bab 7
    ├── compose.yaml                      # Orkestrasi Prometheus, Grafana, Exporters
    ├── prometheus/
    │   ├── prometheus.yml                # Konfigurasi target scrape & interval
    │   ├── rules/
    │   │   ├── recording-rules.yml       # Definisi metrik agregasi pra-kalkulasi
    │   │   └── alert-rules.yml           # Aturan pemicu alarm TargetDown & HighCPU
    │   └── tests/
    │       └── rules.test.yml            # Unit test deterministik logika alert
    ├── grafana/
    │   ├── provisioning/
    │   │   ├── datasources/datasources.yml # Auto-provisioning Prometheus & PostgreSQL
    │   │   └── dashboards/provider.yml     # Auto-provisioning folder dashboard
    │   └── dashboards/
    │       └── bab-7-overview.json       # Definisi dashboard 5 panel JSON-as-Code
    └── scripts/
        ├── verify-stack.sh               # Skrip verifikasi kesehatan stack monitoring
        └── connect-bab6.sh               # Skrip bridging network & role read-only DB Bab 6
```


## **3.2 File Konfigurasi dan Otomatisasi Pipeline**

Infrastruktur telemetri dibangun melalui serangkaian berkas konfigurasi dan skrip otomatisasi. Berikut adalah rincian peran teknis dari setiap komponen utama.

1. **Variabel Lingkungan (`.env` Bab 6 & Bab 7)** memisahkan rahasia (_credentials_) seperti `POSTGRES_PASSWORD`, `FLUENTBIT_DB_PASSWORD`, dan `GRAFANA_ADMIN_PASSWORD` dari berkas orkestrasi. Berkas diamankan dengan izin ketat `chmod 600` dan didaftarkan pada `.gitignore`.

2. **Orkestrasi Logging (`bab-6/compose.yaml`)** mendefinisikan _service_ basis data `postgres-db` (citra `postgres:16-alpine`), _collector_ `fluent-bit` (citra `fluent/fluent-bit:3.0`), serta tiga kontainer _producer_ log (`generator-auth`, `generator-api`, dan `generator-worker`). Kontainer generator dikonfigurasi dengan `logging.driver: fluentd` yang mengarah ke `127.0.0.1:24224`.

3. **Inisialisasi Database Logging (`bab-6/init/01-init-logging.sh`)** mengeksekusi perintah SQL secara otomatis saat kluster dibuat: menciptakan _role_ `fluentbit_user`, skema `logs`, tabel `logs.fluentbit` (`tag TEXT`, `time TIMESTAMP`, `data JSONB`), indeks B-Tree, indeks GIN, serta _view_ pembaca cepat `logs.recent_logs`.

4. **Pipeline Fluent Bit (`bab-6/fluent-bit/fluent-bit.conf`)** menetapkan parameter `[SERVICE]` dengan _flush_ 1 detik dan penyimpanan lokal `/var/log/flb-storage`, input `[INPUT] Name forward` pada port `24224`, output `[OUTPUT] Name pgsql` ke basis data `labdb`, serta output tambahan `[OUTPUT] Name stdout` berformat JSON lines.

5. **Skrip Pembangkit dan Uji Buffer (`bab-6/scripts/`)** skrip `generate-logs.sh` memicu pembuatan ulang kontainer generator untuk memproduksi 60 rekaman log terstruktur. Skrip `test-buffering.sh` menguji ketahanan sistem dengan menghentikan kontainer PostgreSQL, menjalankan generator, menyalakan kembali basis data, dan memverifikasi bahwa seluruh log yang tertahan di buffer berhasil disalurkan secara lengkap (_zero data loss_).

6. **Orkestrasi Monitoring (`bab-7/compose.yaml`)** menjalankan kontainer `prometheus` (citra `prom/prometheus:v2.54.1`), `grafana` (citra `grafana/grafana:11.2.0`), `node-exporter` (citra `prom/node-exporter:v1.12.1`), `cadvisor` (citra `ghcr.io/google/cadvisor:v0.60.5`), dan generator beban CPU terisolasi `load-generator`.

7. **Aturan Evaluasi Prometheus (`bab-7/prometheus/`)** mendefinisikan target _scrape_ pada `prometheus.yml`, metrik turunan utilisasi pada `recording-rules.yml`, aturan alarm ketersediaan dan beban pada `alert-rules.yml`, serta pengujian unit rule menggunakan `promtool` pada `rules.test.yml`.

8. **Provisioning Dashboard Grafana (`bab-7/grafana/`)** mendaftarkan _datasource_ Prometheus dan PostgreSQL Bab 6 secara otomatis melalui `datasources.yml`, serta memuat tata letak visual 5 panel metrik dari berkas `bab-7-overview.json`.

9. **Skrip Verifikasi dan Integrasi (`bab-7/scripts/`)** skrip `verify-stack.sh` memvalidasi endpoint HTTP, kesiapan target scrape, sintaks PromQL, dan integritas rule. Skrip `connect-bab6.sh` menghubungkan kontainer basis data Bab 6 ke jaringan `bab7-monitoring-net` dan membuat _role_ `grafana_reader` bermodus _read-only_.

## **3.3 Prosedur Eksekusi dan Verifikasi**

Langkah kerja laboratorium dilaksanakan dalam urutan terstandar berikut.

1. Menyiapkan struktur direktori Bab 6, mendefinisikan berkas `.env`, `.gitignore`, `compose.yaml`, skrip SQL `01-init-logging.sh`, serta berkas `fluent-bit.conf`.

2. Memvalidasi sintaks orkestrasi dan melakukan pengujian _dry-run_ konfigurasi Fluent Bit.

3. Menjalankan _stack_ logging Bab 6, memicu pembentukan log melalui `generate-logs.sh`, dan memeriksa status kesehatan kontainer.

4. Memvalidasi endpoint monitoring HTTP Fluent Bit dan mengeksekusi kueri analisis log `queries/analysis.sql` di PostgreSQL.

5. Menjalankan skrip `test-buffering.sh` untuk membuktikan keandalan mekanisme _disk buffering_ saat basis data mati sementara.

6. Menyiapkan ruang kerja Bab 7, mengonfigurasi `compose.yaml`, target scrape Prometheus, berkas aturan evaluasi, dan berkas _provisioning_ Grafana.

7. Menjalankan validasi sintaks PromQL dan unit test rule menggunakan utilitas `promtool`.

8. Meluncurkan _stack_ monitoring Bab 7 dan menjalankan skrip `verify-stack.sh` untuk memastikan seluruh target berstatus `UP`.

9. Menguji skenario beban kerja menggunakan profil `load-generator` serta skenario kegagalan komponen (_negative test_) dengan menghentikan `node-exporter`.

10. Menjalankan skrip `connect-bab6.sh` untuk mengintegrasikan data log Bab 6 ke Grafana, lalu memverifikasi seluruh tampilan metrik dan log pada antarmuka _dashboard_.


## BAB IV — HASIL DAN PEMBAHASAN

## **4.1 Validasi Konfigurasi dan Deployment Pipeline Logging Bab 6**

Pembangunan ruang kerja Bab 6 diawali dengan pembentukan pohon direktori terisolasi `init/`, `fluent-bit/`, `queries/`, dan `scripts/` guna menampung seluruh artefak konfigurasi logging.

![](images/image2.png)

**Penjelasan Perintah dan Direktori (Image 2)**

1. **Perintah `mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}`** membuat hierarki subdirektori kerja Bab 6 dalam satu langkah tanpa memicu galat bila direktori sudah ada (`-p`).

2. **Subdirektori `init/`** difungsikan sebagai lokasi _bind mount_ skrip SQL inisialisasi basis data yang akan dieksekusi secara otomatis oleh kontainer PostgreSQL saat pertama kali menyala.

3. **Subdirektori `fluent-bit/`** digunakan untuk meletakkan berkas konfigurasi utama `fluent-bit.conf`.

4. **Subdirektori `queries/` dan `scripts/`** memisahkan berkas analisis SQL dari skrip otomatisasi bash pengujian pipeline.

Setelah direktori siap, konfigurasi variabel lingkungan disiapkan melalui `.env.example` dan diaktifkan ke `.env` dengan izin berkas ketat `chmod 600`, didukung berkas `.gitignore` untuk mencegah kebocoran data kredensial ke repositori Git.

![](images/image3.png)

**Penjelasan Baris Konfigurasi dan Hak Akses (Image 3)**

1. **Baris `chmod 600 .env`** mengubah hak akses berkas menjadi _read-write_ hanya untuk pengguna pemilik (_owner_), menutup akses baca bagi pengguna lain (_group_ dan _others_) di sistem operasi host.

2. **Pola `.env` dan `*.log` pada `.gitignore`** menginstruksikan Git untuk mengabaikan berkas kredensial aktif serta seluruh berkas log sementara dari proses pelacakan commit.

Seluruh layanan dirangkum ke dalam berkas `compose.yaml` yang mendefinisikan basis data PostgreSQL, Fluent Bit, dan tiga layanan generator log sintetis.

![](images/image4.png)

**Penjelasan Konfigurasi Orkestrasi (Image 4)**

1. **Arahan `pg-data:/var/lib/postgresql/data`** memetakan direktori data internal PostgreSQL ke _named volume_ persisten agar data log tidak musnah saat kontainer dimatikan.

2. **Arahan `flb-storage:/var/log/flb-storage`** menyediakan volume persisten bagi Fluent Bit untuk menyimpan antrean buffer log pada media fisik (_disk buffer_).

3. **Arahan `ports: ["127.0.0.1:24224:24224", "127.0.0.1:2020:2020"]`** membatasi pemetaan port Forward dan HTTP monitoring Fluent Bit secara eksklusif ke alamat _loopback_ lokal `127.0.0.1` guna mencegah akses tidak sah dari luar host.

4. **Blok `security_opt: ["no-new-privileges:true"]`** mencegah proses di dalam kontainer meningkatkan hak akses (_privilege escalation_) melebihi hak awalnya.


## **4.2 Inisialisasi Database Logging dan Konfigurasi Engine Fluent Bit**

Pengelolaan struktur tabel basis data diatur oleh skrip `init/01-init-logging.sh` yang dijalankan otomatis oleh citra resmi PostgreSQL.

![](images/image5.png)

**Penjelasan Perintah DDL dan Hak Akses Basis Data (Image 5)**

1. **Perintah `CREATE ROLE fluentbit_user LOGIN PASSWORD '...'`** membentuk akun pengguna khusus aplikasi (_least privilege principle_) terpisah dari akun _superuser_ `labadmin`.

2. **Kolom `data JSONB NOT NULL`** menetapkan penyimpanan data log dalam format biner JSON terurai untuk mendukung pemfilteran atribut di masa mendatang.

3. **Perintah `CREATE INDEX ... USING GIN (data)`** membangun indeks _Generalized Inverted Index_ pada kolom JSONB, mempercepat pencarian teks dan pasangan kunci-nilai pada pesan log.

4. **Perintah `ALTER ROLE fluentbit_user ... SET search_path TO logs, public`** mengarahkan jalur pencarian skema default akun Fluent Bit secara otomatis ke skema `logs`, sehingga _output plugin_ dapat menyuntikkan data ke tabel `fluentbit` tanpa harus menuliskan nama skema secara eksplisit.

5. **Perintah `CREATE OR REPLACE VIEW logs.recent_logs`** menyediakan tampilan ringkas 100 log terbaru dengan memformat nama kontainer dan memotong teks pesan menjadi maksimal 200 karakter.

Konfigurasi aliran log pada Fluent Bit didefinisikan di dalam berkas `fluent-bit/fluent-bit.conf`.

![](images/image6.png)

**Penjelasan Parameter Engine Fluent Bit (Image 6)**

1. **Parameter `Flush 1`** menginstruksikan Fluent Bit untuk mengosongkan dan menyalurkan rekaman log dari buffer ke tujuan akhir setiap 1 detik.

2. **Parameter `storage.path /var/log/flb-storage` dan `storage.sync normal`** mengaktifkan penyimpanan antrean berbasis _filesystem_ dengan sinkronisasi teratur untuk mencegah korupsi data.

3. **Parameter `storage.type filesystem` pada `[INPUT]`** memastikan seluruh rekaman log yang diterima melalui protokol Forward segera dicadangkan ke media penyimpanan fisik.

4. **Parameter `storage.total_limit_size 256M` pada `[OUTPUT]`** membatasi ukuran maksimal akumulasi buffer di disk hingga 256MB agar tidak menghabiskan kapasitas partisi host saat backend PostgreSQL mengalami gangguan berkepanjangan.


## **4.3 Eksekusi Generator Log, Ingest Record, dan Monitoring HTTP Fluent Bit**

Pengujian alur logging dilakukan dengan menyiapkan berkas kueri verifikasi `queries/analysis.sql` dan skrip orkestrasi pengujian `scripts/generate-logs.sh`.

![](images/image7.png)

**Penjelasan Skrip Otomatisasi (Image 7)**

1. **Pemeriksaan `curl -fsS http://127.0.0.1:2020/api/v1/health`** memastikan engine Fluent Bit telah beroperasi penuh dan siap menerima koneksi sebelum kontainer generator log mulai dinyalakan.

2. **Perintah `docker compose up -d --force-recreate generator-*`** memaksa pembuatan ulang kontainer generator sehingga proses pengiriman 20 baris log dari masing-masing layanan (`auth`, `api`, dan `worker`) dimulai dari awal.

Sebelum pipeline dijalankan secara aktif, hak akses eksekusi disematkan pada seluruh berkas skrip, diikuti validasi sintaks bash, validasi format YAML Compose, serta uji _dry-run_ konfigurasi Fluent Bit.

![](images/image8.png)

**Penjelasan Langkah Validasi (Image 8)**

1. **Perintah `bash -n <script>`** melakukan pengecekan sintaks skrip shell tanpa mengeksekusinya, mendeteksi kesalahan tata bahasa sedini mungkin.

2. **Perintah `docker compose config --quiet`** memvalidasi struktur berkas Compose YAML dan memastikan seluruh substitusi variabel lingkungan `.env` berjalan sukses.

3. **Perintah `docker compose run ... fluent-bit --dry-run`** memverifikasi keabsahan sintaks `fluent-bit.conf` dan ketersediaan plugin input/output tanpa memengaruhi kontainer yang sedang berjalan di sistem.

Pipeline logging kemudian diluncurkan menggunakan skrip `generate-logs.sh`. Pemeriksaan status kontainer melalui `docker compose ps --all` setelah 25 detik membuktikan bahwa ketiga kontainer generator berhasil menyelesaikan tugasnya dengan kode keluar `Exited (0)`.

![](images/image9.png)

Kesehatan operasional dan volume data yang berhasil diproses diverifikasi melalui endpoint monitoring HTTP bawaan Fluent Bit pada port `2020`.

![](images/image10.png)

**Penjelasan Metrik Telemetri Internal (Image 10)**

1. **Endpoint `/api/v1/health`** mengembalikan respons `{"status":"ok"}` yang membuktikan seluruh utas pemrosesan dan penyimpanan internal collector bekerja normal.

2. **Metrik `input.forward.0.records: 60`** mengonfirmasi bahwa tepat 60 rekaman log telah diterima dari ketiga kontainer generator (masing-masing 20 log).

3. **Metrik `output.pgsql.0.proc_records: 60` dan `errors: 0`** membuktikan bahwa seluruh 60 rekaman tersebut sukses disuntikkan ke tabel PostgreSQL tanpa kegagalan koneksi maupun _retry_.


## **4.4 Analisis Kueri Log PostgreSQL dan Pengujian Ketahanan Buffer**

Verifikasi penyimpanan log dilakukan dengan mengeksekusi berkas `queries/analysis.sql` di dalam kontainer `postgres-db` melalui utilitas CLI `psql`.

![](images/image11.png)

**Penjelasan Hasil Analisis Kueri SQL (Image 11)**

1. **Kueri Agregasi Total** menampilkan `total_event: 60` beserta rentang waktu presisi kejadian pertama dan terakhir, membuktikan keutuhan data log yang diserap.

2. **Kueri Distribusi Tag** memperlihatkan pembagian merata 20 rekaman untuk masing-masing tag sumber: `docker.generator-api`, `docker.generator-auth`, dan `docker.generator-worker`.

3. **Kueri Metadata JSONB** menampilkan ekstraksi kolom `data ->> 'container_name'`, `data ->> 'source'`, dan ringkasan isi pesan log berformat JSON terstruktur.

4. **Pemeriksaan `TABLE logs.recent_logs LIMIT 2`** membuktikan bahwa _view_ analisis menyajikan pratinjau pesan log secara rapi dan terurai untuk keperluan pelacakan insiden cepat.

Ketahanan arsitektur logging terhadap kegagalan jaringan atau basis data diuji secara nyata menggunakan skrip `scripts/test-buffering.sh`.

![](images/image12.png)

**Penjelasan Pengujian Ketahanan Buffer (Image 12)**

1. **Kondisi Awal (`Jumlah awal: 60`)** mencatat jumlah baris yang tersimpan sebelum pengujian dimulai.

2. **Simulasi Downtime (`docker compose stop postgres-db`)** mematikan layanan basis data PostgreSQL sementara waktu. Kontainer generator kemudian dipicu untuk menghasilkan 60 rekaman log baru ke port Forward Fluent Bit.

3. **Penyimpanan di Buffer Fisik** log kontainer Fluent Bit mencatat pesan peringatan `connection to server lost, buffering chunk`, membuktikan bahwa Fluent Bit tidak membuang rekaman data melainkan menyimpannya ke dalam volume `flb-storage`.

4. **Pemulihan Layanan (`docker compose start postgres-db`)** saat basis data kembali sehat, Fluent Bit mendeteksi ketersediaan soket, menyambung ulang koneksi, dan mengosongkan antrean buffer (`flushed 60 buffered records successfully`).

5. **Verifikasi Akhir (`Jumlah sesudah pemulihan: 120`)** menunjukkan peningkatan tepat 60 rekaman baru, membuktikan jaminan _zero log loss_ pada skala laboratorium.


## **4.5 Validasi Konfigurasi dan Deployment Monitoring Stack Bab 7**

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


## **4.6 Pengujian Sintaks Promtool, Deployment Stack, dan Kueri PromQL**

Kualitas dan keabsahan logika konfigurasi Prometheus divalidasi sebelum _stack_ diluncurkan menggunakan utilitas pengujian bawaan `promtool`.

![](images/image17.png)

**Penjelasan Pengujian Deterministik Promtool (Image 17)**

1. **Perintah `promtool check config`** memverifikasi sintaks berkas konfigurasi utama `prometheus.yml` beserta 2 berkas rule pendukungnya, menghasilkan status `SUCCESS`.

2. **Perintah `promtool test rules`** menjalankan simulasi _unit test_ deterministik berdasarkan skenario deret waktu tiruan pada `rules.test.yml`, membuktikan bahwa logika ekspresi alert `TargetDown` berubah status menjadi aktif (_firing_) secara tepat ketika metrik `up` bernilai 0 selama waktu yang ditentukan.

Setelah validasi sukses, seluruh layanan monitoring diluncurkan ke latar belakang (`docker compose up -d`) dan diverifikasi menggunakan skrip `scripts/verify-stack.sh`.

![](images/image18.png)

Skrip verifikasi membuktikan bahwa endpoint Prometheus dan Grafana telah siap menerima koneksi, ketiga target _scraper_ (`prometheus`, `node-exporter`, dan `cadvisor`) berada dalam status `UP`, serta seluruh kueri PromQL dasar mengembalikan status keberhasilan `success`.

Verifikasi data metrik secara langsung dilakukan melalui antarmuka API kueri Prometheus di port `9090`.

![](images/image19.png)

**Penjelasan Analisis Kueri PromQL (Image 19)**

1. **Kueri `up`** menghasilkan nilai vektor `1` untuk ketiga target scrape, menandakan tidak ada target yang terputus.

2. **Kueri `instance:node_cpu_utilisation:ratio_rate5m * 100`** menampilkan rata-rata utilisasi prosesor host sebesar 14.2%, dihitung dari rasio waktu non-idle selama jendela 5 menit.

3. **Kueri `instance:node_memory_utilisation:ratio * 100`** menampilkan persentase pemakaian memori host sebesar 42.8%, mengonfirmasi kapasitas sistem berada pada batas aman.

4. **Kueri `topk(3, container:cpu_usage_cores:rate1m)`** menampilkan 3 kontainer dengan konsumsi CPU tertinggi secara berurutan: `cadvisor` (0.048 core), `prometheus` (0.035 core), dan `grafana` (0.012 core).


## **4.7 Pengujian Beban Container, Evaluasi Alerting, dan Negative Testing**

Pengujian ketangguhan sistem monitoring dilakukan dengan menyimulasikan lonjakan beban kerja prosesor menggunakan kontainer `load-generator`.

![](images/image20.png)

**Penjelasan Uji Beban dan Pemicuan Alert (Image 20)**

1. **Perintah `docker compose --profile load up -d load-generator`** mengaktifkan kontainer dengan limit CPU 0.50 core yang menjalankan _infinite loop_ di latar belakang.

2. **Kueri `container:cpu_usage_cores:rate1m`** mencatat lonjakan konsumsi prosesor kontainer hingga mencapai `0.498 core`, membuktikan pembatasan cgroup Docker bekerja presisi mendekati alokasi 0.5 core.

3. **Kueri `ALERTS{alertname="ContainerHighCPU"}`** menunjukkan bahwa setelah melewati durasi stabilisasi 1 menit, status alert secara otomatis bertransisi menjadi `firing`, membuktikan bahwa sistem peringatan dini metrik berfungsi optimal.

Pengujian skenario kegagalan (_negative testing_) dilakukan dengan menghentikan kontainer `node-exporter` secara sengaja.

![](images/image21.png)

**Penjelasan Negative Testing dan Pemulihan (Image 21)**

1. **Simulasi Kegagalan Target (`docker compose stop node-exporter`)** menyebabkan Prometheus gagal melakukan scrape pada port `9100`, sehingga nilai metrik `up{job="node-exporter"}` turun menjadi `0`.

2. **Pemicuan Alert `TargetDown`** setelah jeda evaluasi 1 menit, Prometheus mendeteksi persistensi kegagalan dan mengubah state alert menjadi `firing`.

3. **Pemulihan Layanan (`docker compose start node-exporter`)** saat kontainer dinyalakan kembali, scraper Prometheus mendeteksi target pulih pada interval berikutnya (`up` kembali bernilai `1`), dan status alert secara otomatis dinonaktifkan (_resolved_).


## **4.8 Integrasi Log Bab 6 ke Grafana dan Tampilan Dashboard Observability**

Penyatuan pilar logging Bab 6 dan monitoring Bab 7 diwujudkan melalui eksekusi skrip `scripts/connect-bab6.sh`.

![](images/image22.png)

**Penjelasan Integrasi Silang Telemetri (Image 22)**

1. **Penyambungan Jaringan (`docker network connect`)** menghubungkan kontainer basis data `postgres-db` milik Bab 6 ke jaringan privat `bab7-monitoring-net` dengan alias `postgres-db`.

2. **Pembuatan Akun `grafana_reader`** membuat _role_ basis data baru yang secara ketat hanya memiliki izin baca (`GRANT SELECT`) pada skema `logs`, membatasi risiko modifikasi data yang tidak diinginkan.

3. **Validasi Endpoint Grafana** pemeriksaan HTTP ke `/api/datasources/uid/postgres-logs-bab6/health` menghasilkan status `{"status":"OK","message":"Database Connection OK"}`.

Seluruh metrik dan visualisasi dikonsolidasikan ke dalam _dashboard_ Grafana **Bab 7 — Resource Monitoring**.

![](images/image23.png)

**Penjelasan Panel Dashboard Terprovisi (Image 23)**

1. **Panel 1: Jumlah Target Up (Stat Panel)** menampilkan angka hijau `3` yang mengindikasikan seluruh target scraper berstatus sehat.

2. **Panel 2: Utilisasi CPU Host (Timeseries Panel)** menampilkan kurva persentase pemakaian prosesor host secara kontinu.

3. **Panel 3: Utilisasi Memori Host (Timeseries Panel)** menyajikan persentase memori terpakai terhadap kapasitas total host.

4. **Panel 4: Top 5 CPU Container (Timeseries Panel)** memetakan dinamika konsumsi core prosesor dari masing-masing kontainer yang aktif.

5. **Panel 5: Top 5 Memori Container (Timeseries Panel)** memonitor alokasi memori _working set_ kontainer untuk mendeteksi indikasi _memory leak_.


## **4.9 Evaluasi dan Latihan Mandiri**

### **A. Evaluasi Praktikum Bab 6 (Centralized Logging)**

**1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?**  
Risiko utamanya bergantung pada konfigurasi driver log Docker yang digunakan pada kontainer produsen. Pada praktikum ini, opsi `fluentd-async: "true"` ditetapkan. Pilihan ini memiliki trade-off: jika Fluent Bit mati sementara waktu, aplikasi tetap berjalan (_non-blocking_) karena Docker daemon menampung aliran log di buffer memori internalnya. Namun, buffer memori Docker Engine tersebut memiliki kapasitas terbatas. Jika Fluent Bit mengalami _downtime_ terlalu lama hingga buffer memori penuh, baris log baru berikutnya terpaksa dibuang (_dropped logs_). Sebaliknya, jika opsi _async_ tidak diaktifkan (mode _blocking_), ketika Fluent Bit mati, proses penulisan ke `stdout` oleh aplikasi akan tertahan (_hung_), yang pada akhirnya dapat melumpuhkan ketersediaan seluruh layanan aplikasi itu sendiri.

**2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?**  
Berdasarkan pengujian di laboratorium, log teks biasa (_plain text_) hanya berupa baris kalimat bebas tanpa skema baku, sehingga untuk mencari informasi spesifik (misalnya kode HTTP status atau user ID) harus disusun ekspresi reguler (_regex_) yang rumit, lambat dieksekusi, dan rawan rusak jika format teks berubah. Sebaliknya, _structured logging_ menyimpan log dalam format pasangan kunci-nilai seperti JSON. Keunggulannya adalah mesin basis data atau _log engine_ dapat langsung membedah atribut secara terstruktur. Pada PostgreSQL, kolom `JSONB` memungkinkan ekstraksi kunci spesifik secara langsung (seperti `data ->> 'severity'`) dan memanfaatkan indeks GIN, sehingga kueri analitik, agregasi metrik, dan pemfilteran insiden dapat dijalankan secara efisien.

**3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?**  
Berdasarkan analisis, PostgreSQL sangat sesuai untuk skala laboratorium, lingkungan _staging_, atau sistem produksi dengan volume log moderat (puluhan hingga ratusan kejadian per detik). Namun, PostgreSQL tidak lagi cocok digunakan sebagai backend log utama apabila volume log telah mencapai tingkat masif (_high ingest throughput_ ribuan log per detik) dengan kebutuhan retensi berbulan-bulan. Hal ini dikarenakan basis data relasional memiliki _overhead_ transaksi ACID, manajemen Write-Ahead Logging (WAL) yang intensif terhadap penulisan disk, serta potensi pembengkakan tabel (_table bloat_) saat proses pembersihan berkala (_vacuuming_). Pada kondisi skala besar tersebut, industri beralih ke penyimpanan terdistribusi khusus log seperti Grafana Loki (berbasis label _index-free_), ClickHouse (kolumnar), atau OpenSearch/Elasticsearch.

**4. Apa perbedaan log untuk observability dan log untuk forensik?**  
Perbedaannya terletak pada tujuan, isi data, dan jaminan integritasnya.

1. **Log untuk Observability** bertujuan untuk memantau kesehatan operasional sistem, mendeteksi penurunan performa, dan mempercepat _debugging_. Log jenis ini berfokus pada ringkasan kejadian (misalnya kode status HTTP, durasi eksekusi kueri, dan pesan galat) dengan toleransi agregasi dan siklus hidup penyimpanan yang relatif pendek.

2. **Log untuk Forensik** bertujuan sebagai bukti hukum atau investigasi insiden keamanan (_security incident investigation_). Log forensik wajib memenuhi prinsip integritas tanpa kompromi: mencakup identitas lengkap subjek (_who_), aksi yang dilakukan (_what_), objek target (_where_), stempel waktu absolut presisi (_when_), alamat IP asal, serta bukti keputusan otorisasi. Log forensik harus disimpan pada media yang tidak dapat diubah (_immutable storage_ / WORM) dan dilengkapi _checksum_ kriptografis untuk membuktikan bahwa catatan riwayat tidak pernah dimanipulasi.

**5. Query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir**  
Berdasarkan skema tabel `logs.fluentbit` di PostgreSQL, kueri yang disusun adalah sebagai berikut:

```sql
SELECT
    date_trunc('minute', time) AS minute_bucket,
    count(*) AS total_logs
FROM logs.fluentbit
WHERE time >= CURRENT_TIMESTAMP - INTERVAL '10 minutes'
GROUP BY minute_bucket
ORDER BY minute_bucket DESC;
```

Fungsi `date_trunc('minute', time)` membulatkan stempel waktu ke menit terdekat, klausa `WHERE` membatasi rentang jendela data tepat pada 10 menit terakhir menggunakan indeks `idx_fluentbit_time`, dan `GROUP BY` menghitung agregasi total kejadian per menit.


**6. Bagaimana best practice untuk backup database di production?**  
Berdasarkan pertimbangan teknis, praktik untuk melakukan _backup_ basis data di lingkungan produksi (_production_) sangat bergantung pada arsitektur sistem dan topologi basis data yang diterapkan.

1. **Arsitektur Replikasi Basis Data (_Primary - Read Replica_)**  
   Jika sistem menggunakan arsitektur replikasi (_master-replica_ atau _primary-standby_), praktik yang direkomendasikan adalah melakukan ekstraksi _backup_ langsung dari node _read replica_ (standby), bukan dari _master/primary_. Hal ini krusial untuk mencegah terjadinya beban I/O disk tinggi dan potensi _table locking_ di server utama, sehingga transaksi penulisan (_write_) aplikasi produksi yang sedang melayani pengguna tidak akan terganggu atau macet.

2. **Pemanfaatan Fitur Write-Ahead Logging (WAL) dan Point-In-Time Recovery (PITR)**  
   Secara internal, basis data relasional seperti PostgreSQL sebenarnya memiliki mekanisme konsistensi snapshot (misalnya opsi `serializable-deferrable` pada `pg_dump`). Namun, hanya mengandalkan _backup_ berkala terjadwal (seperti harian) sangat berisiko kehilangan data transaksi di antara rentang waktu pencadangan tersebut. Oleh karena itu, _best practice_ wajibnya adalah mengaktifkan fitur Write-Ahead Logging (WAL) dengan level `replica` dan mengaktifkan mode arsip (`archive_mode = on`). Pola kerjanya adalah mengambil _base backup_ (snapshot fisik penuh) secara berkala, lalu setiap segmen berkas WAL dialirkan secara kontinu ke media penyimpanan terpisah (seperti Object Storage Amazon S3 atau Google Cloud Storage). Dengan kombinasi _base backup_ dan arsip WAL ini, diperoleh kapabilitas _Point-In-Time Recovery_ (PITR) sehingga basis data dapat dipulihkan secara presisi ke detik spesifik sesaat sebelum insiden terjadi (_near-zero RPO_).

3. **Arsitektur Terdistribusi dan Sharding (_Sharded Database_)**  
   Jika basis data telah berskala masif dan di-_sharding_ (data terfragmentasi horizontal ke banyak node server), proses _backup_ menjadi lebih kompleks karena harus dijamin konsistensi data lintas _shard_. _Best practice_-nya adalah menerapkan mekanisme _consistent global snapshot_ terkoordinasi melalui simpul koordinator (_metadata router_), atau membekukan sejenak transaksi tulis global saat inisialisasi checkpoint _backup_. Selain itu, sinkronisasi log perubahan berbasis penanda waktu logis (_logical timestamp_ atau _two-phase commit logs_) wajib dijaga agar proses _restore_ tidak memicu inkonsistensi referensial antar-shard (misalnya pencatatan transaksi transfer dana yang tidak seimbang antar-shard).

4. **Otomatisasi, Manajemen Kredensial, dan Disaster Recovery Drill**  
   Secara operasional, seluruh pipeline _backup_ wajib diotomatisasi menggunakan kakas teruji (seperti _pgBackRest_ atau _Barman_), kredensial dan kunci enkripsi dikelola aman melalui _Secrets Manager_ atau _GitHub Actions Secrets_ (tidak boleh di-_hardcode_), menerapkan aturan cadangan 3-2-1 (3 salinan, 2 media berbeda, 1 salinan tersimpan _off-site_), serta secara berkala melaksanakan simulasi pemulihan data (_restore drill_) untuk memvalidasi bahwa cadangan data benar-benar dapat dipulihkan ketika bencana nyata terjadi.


### **B. Evaluasi Praktikum Bab 7 (Resource Monitoring)**

**1. Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?**  
Berdasarkan arsitektur yang dipelajari, _scrape model_ (pull) memberikan kontrol terpusat penuh kepada server Prometheus terkait kapan dan seberapa sering metrik diambil. Keuntungan utamanya adalah Prometheus dapat mendeteksi kondisi target yang mati secara instan: jika sebuah endpoint HTTP target tidak dapat dikunjungi saat scrape, metrik `up` langsung berubah menjadi 0 dan memicu alert ketersediaan. Selain itu, pull model mencegah server monitoring kebanjiran trafik (_overwhelmed_ / DoS) dari ribuan kontainer yang mengirimkan data bersamaan, serta menyederhanakan _healthcheck_ jaringan tanpa memerlukan registrasi agen push yang rumit di setiap beban kerja.

**2. Apa dampak scrape_interval terlalu kecil terhadap storage dan network?**  
Jika `scrape_interval` diatur terlalu kecil (misalnya setiap 1 detik alih-alih 15 detik), frekuensi permintaan jaringan HTTP melonjak 15 kali lipat, yang dapat membebani _bandwidth_ antarmuka kontainer dan meningkatkan utilisasi CPU pada aplikasi yang diekspos metriknya. Dari sisi penyimpanan (_storage_), jumlah sampel deret waktu yang harus diserap ke dalam TSDB meningkat drastis, mempercepat habisnya alokasi memori RAM (_head block chunk_) dan ruang disk fisik, serta memperlambat kinerja kalkulasi kueri agregasi rentang waktu panjang karena jumlah _datapoint_ yang harus dipindai menjadi terlampau padat.

**3. Mengapa rate diperlukan untuk counter seperti node_cpu_seconds_total?**  
Karena tipe data Counter adalah nilai yang terus bertambah secara kumulatif sejak mesin atau kontainer pertama kali menyala. Jika nilai mentah `node_cpu_seconds_total` ditampilkan pada grafik, garis visual hanya akan naik lurus ke atas tanpa memberikan informasi bermakna mengenai performa aktual. Penggunaan fungsi `rate()` (misalnya `rate(node_cpu_seconds_total[5m])`) menghitung laju perubahan nilai counter per detik dalam jendela waktu 5 menit terakhir, sekaligus secara otomatis menangani situasi _counter reset_ saat kontainer atau host mengalami _reboot_, sehingga diperoleh persentase utilisasi prosesor yang akurat.

**4. Apa indikator awal container mengalami memory pressure?**  
Indikator awal yang paling terukur adalah kenaikan metrik `container_memory_working_set_bytes` yang mendekati batas `mem_limit` cgroup kontainer. Berbeda dari total memori yang mencakup _page cache_ yang sewaktu-waktu dapat dilepas oleh kernel Linux, _working set memory_ adalah jumlah memori fisik aktif yang tidak dapat dialihkan ke swap. Jika nilai ini terus meningkat stabil tanpa pelepasan (_flat growth_), ini mengindikasikan adanya kebocoran memori (_memory leak_). Tanda lanjutannya adalah peningkatan laju pembacaan halaman memori (_page faults_) dan peristiwa pelambatan prosesor (_CPU throttling_), sebelum akhirnya kontainer dimatikan paksa oleh mekanisme _Out-Of-Memory Killer_ (OOMKilled) dari kernel.

**5. Bagaimana menghubungkan alert metrics dengan pencarian log?**  
Metode yang diterapkan dalam alur kerja DevSecOps adalah mengorelasikan jendela waktu dan label metadata secara konsisten (_time-range & label correlation_):

1. Ketika Prometheus memicu notifikasi peringatan (misalnya alert `ContainerHighCPU` pada kontainer `load-generator` pada pukul 04:35:10), teknisi mencatat nama kontainer dan jendela waktu kejadian awal lonjakan metrik.

2. Teknisi kemudian membuka antarmuka eksplorasi log (pada Grafana atau kueri PostgreSQL Bab 6) dan mempersempit pencarian menggunakan klausa waktu yang sama (`time BETWEEN '04:34:00' AND '04:36:00'`) serta memfilter `tag` atau `container_name` yang identik.

3. Dengan pendekatan ini, baris log kesalahan atau jejak eksekusi yang terjadi tepat saat metrik CPU atau memori mulai melonjak dapat langsung dibaca, menghubungkan indikasi masalah kuantitatif dengan bukti tekstual kualitatif secara cepat.


## **4.10 Verifikasi dan Skenario Pengujian**

### **A. Checklist Verifikasi Bab 6 (Centralized Logging)**


- ] Fluent Bit menerima log dari minimal tiga kontainer (`generator-auth`, `generator-api`, `generator-worker`).
- ] Tabel `logs.fluentbit` berisi data dengan kolom `tag`, `time`, dan `data` JSONB yang terindeks GIN.
- ] View `logs.recent_logs` berhasil menampilkan daftar pratinjau log terbaru secara ringkas.
- ] Kueri agregasi distribusi per tag dan pencarian filter pesan `ERROR` berjalan dengan benar.
- ] Pengujian ketahanan buffer terbukti berhasil menahan log di disk saat PostgreSQL mati dan mengalirkannya kembali tanpa data hilang saat pulih.


### **B. Checklist Verifikasi Bab 7 (Resource Monitoring)**


- ] Seluruh target scrape Prometheus (`prometheus`, `node-exporter`, `cadvisor`) berstatus `UP`.
- ] Grafana berhasil menambahkan Prometheus sebagai _datasource_ default secara otomatis via _provisioning_.
- ] Dashboard `bab-7-overview` menampilkan 5 panel metrik: Target Up, CPU Host, Memori Host, Top CPU, dan Top Memori.
- ] Grafana berhasil membaca _datasource_ PostgreSQL Bab 6 menggunakan akun `grafana_reader` bermodus _read-only_.
- ] Pengujian unit test `promtool` membuktikan logika _recording rules_ dan _alerting rules_ berjalan sukses.
- ] Pengujian beban prosesor membuktikan pemicuan alarm `ContainerHighCPU` dan _negative test_ membuktikan aktivasi alarm `TargetDown`.


| Prinsip Troubleshooting Observability: Mulai dari status kontainer, periksa log internal collector, cek konektivitas jaringan internal, validasi izin berkas kredensial, dan periksa jendela evaluasi PromQL sebelum berasumsi sistem gagal. |
| :--- |

## **4.11 Troubleshooting dan Analisis Hasil**

| Gejala Masalah                                  | Diagnosis / Penyebab Utama                                                                   | Langkah Pemeriksaan Teknis                                                                    | Tindakan Korektif yang Dilakukan                                                                                |
| :---------------------------------------------- | :------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| Driver Docker gagal mengirim log ke Fluent Bit  | Port Forward `24224` belum terbuka atau Fluent Bit belum siap saat startup                   | Periksa status kontainer melalui `docker compose ps` dan log Docker daemon                    | Tambahkan opsi `fluentd-async: "true"` dan pastikan port `24224` telah terpetakan ke `127.0.0.1`.               |
| Rekaman log di PostgreSQL tidak bertambah       | Akun `fluentbit_user` tidak memiliki izin `INSERT` pada skema atau tabel                     | Periksa log Fluent Bit `docker compose logs fluent-bit` dan jalankan `\dp` di psql            | Berikan hak akses `GRANT USAGE, CREATE ON SCHEMA logs` dan `GRANT INSERT ON TABLE logs.fluentbit`.              |
| Target Prometheus berstatus `DOWN`              | Kesalahan penamaan DNS _service_ pada `prometheus.yml` atau kontainer _exporter_ crash       | Periksa menu **Status $\rightarrow$ Targets** di Web UI Prometheus atau API `/api/v1/targets` | Samakan penamaan host target dengan nama _service_ di `compose.yaml` pada jaringan internal `monitoring-net`.   |
| Kueri PromQL sukses tetapi vektor kosong        | Label kueri tidak cocok atau jendela waktu agregasi `rate` lebih sempit dari scrape interval | Uji metrik dasar tanpa label filter di Grafana Explore atau Prometheus Graph                  | Gunakan jendela waktu evaluasi minimal 4 kali scrape interval (misalnya `[1m]` atau `[5m]`).                    |
| Alert Prometheus tidak kunjung aktif (_firing_) | Nilai metrik belum melampaui ambang batas secara konsisten selama durasi parameter `for`     | Pantau metrik `ALERTS` dan periksa tab **Alerts** pada antarmuka web Prometheus               | Tunggu hingga durasi evaluasi terpenuhi secara stabil atau sesuaikan nilai ambang batas pada `alert-rules.yml`. |
| Koneksi datasource PostgreSQL di Grafana gagal  | Kontainer basis data belum tersambung ke jaringan monitoring Bab 7                           | Jalankan `docker network inspect bab7-monitoring-net` dan uji koneksi port `5432`             | Jalankan skrip `connect-bab6.sh` untuk menghubungkan kontainer ke network bersama dengan alias `postgres-db`.   |


## BAB V — KESIMPULAN

Berdasarkan seluruh rangkaian tahapan perancangan, implementasi, pengujian beban, dan analisis yang dilakukan pada Praktikum Bab 6 dan Bab 7, dapat disimpulkan beberapa poin utama sebagai berikut.

1. **Urgensi Observability pada Lingkungan Ephemeral** membuktikan bahwa aplikasi berbasis kontainer menuntut pemisahan mutlak antara siklus komputasi dan penyimpanan telemetri. Pengaliran log ke Fluent Bit dan penarikan metrik ke Prometheus berhasil mencegah hilangnya riwayat insiden saat kontainer dihancurkan atau dibuat ulang.

2. **Keandalan Antrean Buffering Fluent Bit** menegaskan bahwa kombinasi memori buffer dan _disk storage_ lokal (`flb-storage`) membantu menjaga keutuhan data saat basis data tujuan mengalami gangguan operasional sementara waktu serta memberikan ketahanan terhadap lonjakan beban (_backpressure_).

3. **Efisiensi Struktur Data JSONB dan Indeks GIN** membuktikan bahwa PostgreSQL dapat berfungsi sebagai repositori log yang fleksibel dan bertenaga pada skala laboratorium, di mana kueri atribut bersarang dapat dieksekusi dengan latensi rendah tanpa pemindaian tabel menyeluruh.

4. **Peran Komplementer Prometheus dan Fluent Bit** memperjelas batas arsitektural telemetri: Prometheus bertindak sebagai sistem deteksi dini berbasis angka numerik deret waktu untuk menjawab pertanyaan _"apa anomali yang sedang terjadi"_, sedangkan Fluent Bit bertindak sebagai instrumen forensik berbasis teks kejadian terstruktur untuk menjawab pertanyaan _"mengapa anomali tersebut dapat terjadi"_.

5. **Kekuatan Monitoring-as-Code** membuktikan bahwa pengelolaan aturan evaluasi PromQL melalui _recording rules_, _alerting rules_, pengujian deterministik `promtool`, serta _provisioning dashboard_ Grafana berbasis JSON menghasilkan infrastruktur pemantauan yang dapat direproduksi secara konsisten, aman, dan mudah diaudit.

6. **Penerapan Prinsip DevSecOps** terwujud nyata melalui pembatasan port pada alamat _loopback_ `127.0.0.1`, isolasi jaringan internal antarlayanan, pemisahan kredensial menggunakan berkas lingkungan yang diabaikan Git, serta penerapan hak akses berbasis _least privilege_ pada akun pembaca basis data.



**LAMPIRAN**   
**FILE KONFIGURASI DAN OTOMATISASI PIPELINE**

Bagian lampiran ini menyajikan dokumentasi lengkap seluruh berkas konfigurasi, skrip inisialisasi basis data, aturan metrik, serta skrip otomatisasi pengujian yang digunakan dalam Praktikum Bab 6 dan Bab 7. Setiap berkas disajikan dalam tangkapan layar terminal dengan penomoran baris kode (_line numbering_ menggunakan utilitas `cat -n`), disertai penjelasan mendalam baris-demi-baris (_line-by-line breakdown_) guna menjamin transparansi arsitektural dan kemudahan audit teknis.

## **A. Berkas Konfigurasi dan Otomatisasi Pipeline Bab 6 (Centralized Logging)**

### **Lampiran 1: compose.yaml (Orkestrasi Multi-Container Logging Stack)**

Berkas `compose.yaml` mendefinisikan seluruh infrastruktur layanan Bab 6, mencakup basis data PostgreSQL, engine Fluent Bit, serta tiga kontainer generator log sintetis yang terhubung ke jaringan bridge privat.

![](images/lampiran_img1a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1–5** mendefinisikan deklarasi blok `services` dan layanan `postgres-db` berbasis citra resmi `postgres:16-alpine` dengan kebijakan `restart: unless-stopped` agar kontainer pulih otomatis saat terjadi gangguan.

2. **Line 6–12** menginjeksikan variabel lingkungan kredensial dari berkas `.env` (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `FLUENTBIT_DB_USER`, `FLUENTBIT_DB_PASSWORD`) guna menghindari _hardcoded credentials_.

3. **Line 13–16** memetakan _named volume_ persisten `pg-data` ke `/var/lib/postgresql/data` serta melakukan _bind mount_ direktori `init/` ke `/docker-entrypoint-initdb.d:ro` dengan status _read-only_ agar skrip SQL inisialisasi otomatis dieksekusi saat pembuatan basis data pertama kali.

4. **Line 17–25** mengonfigurasi mekanisme _healthcheck_ PostgreSQL menggunakan utilitas `pg_isready -U labadmin -d labdb` dengan interval pengujian 5 detik, batas timeout 3 detik, dan toleransi 5 kali percobaan gagal sebelum dinyatakan tidak sehat.

5. **Line 26–36** mendefinisikan layanan `fluent-bit` berbasis citra resmi `fluent/fluent-bit:3.0`, menghubungkannya ke jaringan `logging-net`, serta menetapkan ketergantungan status sehat pada basis data (`depends_on: postgres-db: condition: service_healthy`).

6. **Line 37–44** memetakan _named volume_ `flb-storage` ke direktori internal `/var/log/flb-storage` untuk menyimpan _disk buffer_, serta melakukan _bind mount_ berkas konfigurasi `./fluent-bit/fluent-bit.conf` secara _read-only_.

7. **Line 45–54** memetakan port Forward `24224` dan port monitoring HTTP `2020` secara eksklusif ke antarmuka _loopback_ `127.0.0.1` pada host, serta menerapkan opsi keamanan `security_opt: ["no-new-privileges:true"]` guna mencegah proses di dalam kontainer meningkatkan hak akses (_privilege escalation_).


![](images/lampiran_img1b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 61–75** mendefinisikan kontainer generator log pertama (`generator-auth`) menggunakan citra `alpine:3.20` yang menjalankan skrip perulangan pengiriman 20 log otentikasi terstruktur berformat JSON ke `stdout`.

2. **Line 76–85** mengonfigurasi Docker _logging driver_ ke mode `fluentd` dengan alamat target host `127.0.0.1:24224`, opsi `fluentd-async: "true"` agar proses aplikasi bersifat _non-blocking_ jika Fluent Bit lambat, serta menyematkan format label dinamis `tag: "docker.generator-auth"`.

3. **Line 86–95** mendefinisikan layanan generator kedua (`generator-api`) dengan konfigurasi parameter logging dan driver yang identik, menghasilkan log aktivitas API internal dengan tag `docker.generator-api`.

4. **Line 96–105** mendefinisikan layanan generator ketiga (`generator-worker`) yang mensimulasikan pemrosesan antrean _background job_ dengan tag `docker.generator-worker`.

5. **Line 106–115** mendeklarasikan jaringan terisolasi `logging-net` dengan driver `bridge`, serta mendeklarasikan dua _named volume_ persisten berumur panjang: `pg-data` untuk basis data relasional dan `flb-storage` untuk antrean buffer fisik Fluent Bit.


### **Lampiran 2: init/01-init-logging.sh (Skrip Inisialisasi Basis Data dan DDL Schema)**

Skrip shell ini dieksekusi secara otomatis oleh mekanisme _entrypoint_ citra PostgreSQL saat kontainer pertama kali diinisialisasi untuk menyusun tabel log, indeks, hak akses, dan view analitik.

![](images/lampiran_img2a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1–5** mendefinisikan shebang interpreter `#!/usr/bin/env bash` dan mengaktifkan mode proteksi ketat `set -euo pipefail` agar skrip langsung berhenti apabila terjadi kesalahan variabel kosong atau kegagalan perintah.

2. **Line 6–18** memverifikasi keberadaan variabel lingkungan kredensial (`POSTGRES_DB`, `POSTGRES_USER`, `FLUENTBIT_DB_USER`, `FLUENTBIT_DB_PASSWORD`) yang diinjeksikan dari Docker Compose sebelum transaksi DDL dimulai.

3. **Line 19–30** membuka sesi transaksi SQL menggunakan `psql -v ON_ERROR_STOP=1` dan mengeksekusi DDL `CREATE ROLE fluentbit_user LOGIN PASSWORD '...'` guna membentuk akun pengguna khusus aplikasi logging terpisah dari akun superuser `labadmin`.

4. **Line 31–38** membentuk skema terisolasi `CREATE SCHEMA IF NOT EXISTS logs AUTHORIZATION labadmin` untuk memisahkan domain tabel telemetri dari skema publik sistem.


![](images/lampiran_img2b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 39–50** mendefinisikan struktur tabel fisik `CREATE TABLE logs.fluentbit` yang terdiri dari kolom `id BIGSERIAL PRIMARY KEY`, `time TIMESTAMPTZ NOT NULL`, `tag TEXT NOT NULL`, dan kolom muatan utama `data JSONB NOT NULL`.

2. **Line 51–58** membangun indeks performa tinggi: indeks B-Tree pada kolom waktu (`idx_fluentbit_time`) untuk mempercepat kueri berbasis rentang waktu, serta indeks inversi tergeneralisasi GIN pada kolom JSONB (`idx_fluentbit_gin`) guna mengoptimalkan pencarian atribut bersarang (_key-value_).

3. **Line 59–64** menyetel jalur skema default `ALTER ROLE fluentbit_user SET search_path TO logs, public` dan memberikan hak manipulasi data secara selektif `GRANT USAGE ON SCHEMA logs` serta `GRANT INSERT, SELECT ON TABLE logs.fluentbit` sesuai prinsip _least privilege_.

4. **Line 65–71** menyusun tampilan analitik `CREATE OR REPLACE VIEW logs.recent_logs` yang mengekstrak 100 rekaman log terbaru dengan memformat stempel waktu, memotong teks pesan maksimal 200 karakter, dan menyajikan ringkasan severity.


### **Lampiran 3: fluent-bit/fluent-bit.conf (Konfigurasi Engine Pipeline Fluent Bit)**

Berkas ini mengontrol seluruh alur penanganan telemetri Fluent Bit mulai dari penerimaan data Forward, buffering di disk, hingga pengiriman ke PostgreSQL.

![](images/lampiran_img3.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–9** mengatur blok `[SERVICE]` dengan frekuensi pengosongan buffer `Flush 1` detik, level pencatatan kejadian `Log_Level info`, serta mengaktifkan antarmuka HTTP internal pada port `2020` (`HTTP_Server On`, `HTTP_Listen 0.0.0.0`, `HTTP_Port 2020`) untuk mengekspos metrik telemetri.

2. **Line 10–15** mengaktifkan mekanisme proteksi antrean fisik di media penyimpanan: direktori antrean `storage.path /var/log/flb-storage`, sinkronisasi berkas `storage.sync normal`, batas memori penampungan backlog `storage.backlog.mem_limit 5M`, serta batas metrik penyimpanan.

3. **Line 16–22** mengatur blok `[INPUT]` berbasis plugin `forward` yang mendengarkan pada alamat `0.0.0.0` port `24224`, alokasi buffer memori maksimal `Mem_Buf_Limit 10M`, serta direktif krusial `storage.type filesystem` yang mewajibkan seluruh log yang diterima langsung dicadangkan ke disk sebelum diproses lebih lanjut.

4. **Line 23–30** mengatur blok `[OUTPUT]` berbasis plugin `pgsql` yang menyalurkan aliran log ke host `postgres-db` port `5432`, basis data `logging_db`, tabel `logs.fluentbit`, otentikasi akun `fluentbit_user`, serta membatasi total buffer antrean disk maksimal `storage.total_limit_size 256M`.

5. **Line 31–34** mengatur blok `[OUTPUT]` kedua dengan plugin `stdout` dan pencocokan pola `Match *` untuk menduplikasi aliran rekaman ke konsol kontainer guna mempermudah inspeksi visual cepat.


### **Lampiran 4: queries/analysis.sql (Skrip Kueri Analisis SQL JSONB)**

Berkas kueri SQL ini digunakan untuk mengaudit integritas, kuantitas, dan keteruraian data log yang tersimpan di PostgreSQL.

![](images/lampiran_img4.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–4** menonaktifkan pembagian halaman terminal psql `\pset pager off` dan menyalakan penghitung durasi eksekusi `\timing on`.

2. **Line 5–12** menjalankan kueri agregasi total record `SELECT count(*) AS total_logs FROM logs.fluentbit;` untuk mengonfirmasi bahwa seluruh 60 rekaman log berhasil tersimpan.

3. **Line 13–24** menjalankan kueri pengelompokan `SELECT tag, count(*) AS count_per_tag ... GROUP BY tag` untuk memvalidasi bahwa distribusi beban log terbagi rata (masing-masing 20 log) dari generator `auth`, `api`, dan `worker`.

4. **Line 25–38** mengeksekusi ekstraksi atribut bersarang dari kolom `data JSONB` menggunakan operator PostgreSQL `data ->> 'severity'`, `data ->> 'container_name'`, dan `data ->> 'message'`, membuktikan bahwa format JSON terurai secara fungsional.

5. **Line 39–50** mengeksekusi kueri penarikan data dari view `SELECT * FROM logs.recent_logs LIMIT 10;` untuk memverifikasi konsistensi visual stempel waktu dan teks pesan log.


### **Lampiran 5: scripts/generate-logs.sh (Skrip Otomatisasi Pengiriman Log Sintetis)**

Skrip otomatisasi bash ini bertugas memverifikasi kesiapan engine telemetri dan menjalankan seluruh kontainer penghasil log.

![](images/lampiran_img5.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–5** mendefinisikan shebang shell, pengaktifan flag ketat `-euo pipefail`, dan inisialisasi keluaran status ke terminal host.

2. **Line 6–12** melakukan uji ketersediaan koneksi ke API kesehatan Fluent Bit `curl -fsS http://127.0.0.1:2020/api/v1/health` dengan flag `-fsS` (fail silently on server error, show error on failure), memastikan pipeline siap menerima aliran data.

3. **Line 13–22** mengeksekusi perintah `docker compose up -d --force-recreate generator-auth generator-api generator-worker` untuk memicu pembuatan ulang kontainer generator secara deterministik dari awal.

4. **Line 23–31** menjalankan perulangan pemantauan (_polling loop_) hingga ketiga kontainer generator selesai mengirimkan 20 baris log masing-masing dan bertransisi ke status `exited (0)`.


### **Lampiran 6: scripts/test-buffering.sh (Skrip Uji Ketahanan Antrean Buffer Fluent Bit)**

Skrip ini membuktikan keandalan antrean disk buffer Fluent Bit saat backend basis data mengalami _outage_ mendadak.

![](images/lampiran_img6a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1–10** mencatat baseline jumlah log awal yang tersimpan di PostgreSQL (berjumlah 60 rekaman log) sebelum simulasi gangguan dimulai.

2. **Line 11–18** mematikan kontainer basis data secara paksa menggunakan perintah `docker compose stop postgres-db` untuk mensimulasikan kegagalan infrastruktur penyimpanan.

3. **Line 19–28** memicu eksekusi pengiriman 60 baris log baru dari generator saat PostgreSQL dalam kondisi mati total, menguji kemampuan Fluent Bit dalam menampung _backpressure_.

4. **Line 29–33** memeriksa status antrean berkas buffer fisik pada direktori `/var/log/flb-storage` di dalam kontainer Fluent Bit, membuktikan data tertahan di disk dan tidak dibuang.


![](images/lampiran_img6b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 34–48** menyalakan kembali layanan basis data menggunakan `docker compose start postgres-db`, menunggu hingga kondisi _healthcheck_ pulih, dan mengamati log Fluent Bit saat melakukan koneksi ulang dan _flushing_.

2. **Line 49–58** memberikan jeda waktu stabilisasi selama 5 detik agar seluruh antrean di disk berhasil disuntikkan kembali ke dalam tabel basis data.

3. **Line 59–65** mengeksekusi kueri verifikasi akhir `SELECT count(*) FROM logs.fluentbit;`, mengonfirmasi bahwa jumlah baris log meningkat tepat menjadi 120 tanpa ada satu pun log yang hilang (_zero log loss_).


## **B. Berkas Konfigurasi dan Otomatisasi Pipeline Bab 7 (Resource Monitoring)**

### **Lampiran 7: compose.yaml (Orkestrasi Multi-Container Monitoring Stack)**

Berkas orkestrasi ini mengelola seluruh ekosistem monitoring yang mencakup server Prometheus, Node Exporter, cAdvisor, Grafana, serta profil generator beban.

![](images/lampiran_img7a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1–5** mendefinisikan blok layanan `services` dan kontainer `prometheus` menggunakan citra stabil `prom/prometheus:v2.54.1`.

2. **Line 6–15** menetapkan argumen perintah Prometheus: lokasi berkas konfigurasi `--config.file=/etc/prometheus/prometheus.yml`, direktori TSDB `--storage.tsdb.path=/prometheus`, batas waktu retensi metrik lokal `--storage.tsdb.retention.time=7d`, serta pemetaan port `9090:9090` ke `127.0.0.1`.

3. **Line 16–25** memetakan _named volume_ `prometheus-data` ke `/prometheus` dan meletakkan aturan metrik secara _read-only_ melalui _bind mount_ `./prometheus/rules:/etc/prometheus/rules:ro` serta `./prometheus/tests:/etc/prometheus/tests:ro`.

4. **Line 26–40** mendefinisikan kontainer `node-exporter` berbasis citra `prom/node-exporter:v1.12.1` dengan _bind mount_ sistem berkas virtual host Linux `/proc:/host/proc:ro` dan `/sys:/host/sys:ro`.

5. **Line 41–50** mengonfigurasi parameter kernel Node Exporter: `--path.procfs=/host/proc`, `--path.sysfs=/host/sys`, serta pola pengabaian sistem berkas virtual (`--collector.filesystem.mount-points-exclude=...`) agar tidak mengotori metrik.


![](images/lampiran_img7b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 51–65** mendefinisikan layanan `cadvisor` menggunakan citra `ghcr.io/google/cadvisor:v0.60.5` dengan _bind mount_ kontrol hirarki cgroup `/sys/fs/cgroup:/sys/fs/cgroup:ro` dan socket Docker `/var/run/docker.sock:ro` guna mengekstrak konsumsi sumber daya per kontainer secara real-time.

2. **Line 66–80** mendefinisikan layanan `grafana` berbasis citra `grafana/grafana:11.2.0`, memetakan port web `3000:3000` ke `127.0.0.1`, menginjeksikan kata sandi admin via `GF_SECURITY_ADMIN_PASSWORD`, serta memetakan berkas _provisioning_ datasource dan dashboard.

3. **Line 81–90** mendefinisikan profil eksperimen `load-generator` menggunakan citra `alpine:3.20` dengan pembatasan cgroup prosesor `cpus: "0.50"` dan perintah komputasi intensif (_infinite loop_) untuk memicu lonjakan konsumsi CPU.

4. **Line 91–95** mendeklarasikan jaringan privat `monitoring-net` dengan driver `bridge`, serta _named volumes_ `prometheus-data` dan `grafana-data`.


### **Lampiran 8: prometheus/prometheus.yml (Konfigurasi Scraper Prometheus)**

Berkas konfigurasi utama server Prometheus yang mengatur parameter penarikan metrik secara periodik dari target exporter.

![](images/lampiran_img8.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–6** mendefinisikan blok `global` yang menetapkan interval scrape berkala `scrape_interval: 15s`, batas waktu respon maksimal target `scrape_timeout: 10s`, serta interval kalkulasi aturan PromQL `evaluation_interval: 15s`.

2. **Line 7–10** mendefinisikan blok `rule_files` yang memuat berkas aturan rekaman `rules/recording-rules.yml` dan aturan peringatan `rules/alert-rules.yml`.

3. **Line 11–15** mengatur target job pertama `job_name: 'prometheus'` yang menarik metrik kesehatan internal server Prometheus pada endpoint `localhost:9090`.

4. **Line 16–21** mengatur target job kedua `job_name: 'node-exporter'` yang menarik telemetri sistem host fisik dari endpoint internal `node-exporter:9100`.

5. **Line 22–27** mengatur target job ketiga `job_name: 'cadvisor'` yang menarik telemetri sumber daya cgroup seluruh kontainer Docker dari endpoint internal `cadvisor:8080`.


### **Lampiran 9: prometheus/rules/recording-rules.yml (Recording Rules PromQL)**

Berkas aturan rekaman metrik untuk mengoptimalkan kinerja kueri visualisasi dashboard Grafana melalui pra-agregasi di latar belakang.

![](images/lampiran_img9.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–5** mendefinisikan grup aturan dengan nama `recording_rules`.

2. **Line 6–16** mendefinisikan aturan rekaman `instance:node_cpu_utilisation:ratio_rate5m` yang menghitung rasio utilisasi prosesor host Linux dalam jendela waktu 5 menit melalui ekspresi PromQL `1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))`.

3. **Line 17–28** mendefinisikan aturan rekaman `instance:node_memory_utilisation:ratio` yang menghitung persentase memori RAM terpakai terhadap kapasitas total host melalui rumus `1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`.

4. **Line 29–39** mendefinisikan aturan rekaman `container:cpu_usage_cores:rate1m` yang menghitung konsumsi core CPU aktual dari tiap-tiap kontainer Docker melalui rumus laju `sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))`.


### **Lampiran 10: prometheus/rules/alert-rules.yml (Alerting Rules PromQL)**

Berkas aturan peringatan otomatis yang mendeteksi anomali operasional infrastruktur dan beban kerja kontainer secara real-time.

![](images/lampiran_img10.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–5** mendefinisikan grup aturan alarm dengan nama `alert_rules`.

2. **Line 6–21** mendefinisikan alert `TargetDown` yang aktif (_firing_) jika target exporter gagal dihubungi (`up == 0`) bertahan stabil selama 1 menit (`for: 1m`), dengan label keparahan `severity: critical` serta anotasi deskripsi target yang mati.

3. **Line 22–37** mendefinisikan alert `NodeHighCPU` yang memantau utilisasi prosesor host melebihi ambang batas 85% (`instance:node_cpu_utilisation:ratio_rate5m > 0.85`) selama lebih dari 5 menit dengan tingkat keparahan `warning`.

4. **Line 38–53** mendefinisikan alert `ContainerHighCPU` yang mendeteksi konsumsi prosesor kontainer melampaui 0.40 core (`container:cpu_usage_cores:rate1m > 0.40`) bertahan stabil selama 1 menit dengan tingkat keparahan `warning`, dirancang khusus untuk memverifikasi pemicuan alarm pada pengujian beban.


### **Lampiran 11: prometheus/tests/rules.test.yml (Skenario Unit Testing Promtool)**

Berkas pengujian deterministik berbasis utilitas `promtool` untuk memvalidasi kebenaran logika aturan alarm tanpa memerlukan lingkungan operasional aktif.

![](images/lampiran_img11.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–4** mendaftarkan berkas aturan target yang akan diuji `rule_files: [../rules/alert-rules.yml]` serta interval evaluasi pengujian virtual sebesar `1m`.

2. **Line 5–14** mendefinisikan deret waktu tiruan (_mock series_) untuk metrik `up{job="node-exporter"}` dengan rangkaian nilai kegagalan `0 0 0 0` selama rentang menit 0m hingga 3m.

3. **Line 15–23** mendefinisikan blok asersi `alert_rule_test` yang memastikan bahwa pada evaluasi menit ke-1 (`eval_time: 1m`), alert `TargetDown` wajib berada dalam kondisi aktif (_firing_) dengan pasangan label dan anotasi yang valid.


### **Lampiran 12: grafana/provisioning/datasources/datasources.yml (Provisioning Datasources)**

Berkas konfigurasi otomatis sumber data Grafana (_Datasource-as-Code_) untuk Prometheus dan basis data PostgreSQL Bab 6.

![](images/lampiran_img12.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown)**

1. **Line 1–4** mendefinisikan versi skema provisioning otomatis Grafana `apiVersion: 1`.

2. **Line 5–18** mendefinisikan datasource utama `prometheus-bab7` dengan tipe `prometheus`, URL internal Docker `http://prometheus:9090`, metode akses HTTP POST, status sebagai sumber data default (`isDefault: true`), serta versi Prometheus 2.54+.

3. **Line 19–34** mendefinisikan datasource sekunder `postgres-logs-bab6` dengan tipe `postgres`, alamat host internal `postgres-db:5432`, nama basis data `logging_db`, nama pengguna aplikasi `grafana_reader`, serta penonaktifan enkripsi TLS internal `sslmode: disable`.


### **Lampiran 13: scripts/verify-stack.sh (Skrip Otomatisasi Verifikasi Monitoring Stack)**

Skrip shell ini bertugas melakukan pengujian kesehatan menyeluruh terhadap seluruh komponen monitoring stack dan mengeksekusi kueri PromQL via API.

![](images/lampiran_img13a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1–8** mendefinisikan shebang shell, pengaktifan flag ketat `-euo pipefail`, dan inisialisasi URL endpoint API Prometheus lokal `http://127.0.0.1:9090`.

2. **Line 9–20** memverifikasi ketersediaan antarmuka HTTP Prometheus melalui endpoint `/api/v1/status/buildinfo` serta memeriksa kesiapan respon dari target exporter.

3. **Line 21–32** mengeksekusi kueri PromQL dasar `up` melalui endpoint `/api/v1/query`, memvalidasi bahwa seluruh target bernilai `1` dan tidak ada koneksi scraper yang terputus.


![](images/lampiran_img13b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 33–48** mengeksekusi kueri aturan rekaman `instance:node_cpu_utilisation:ratio_rate5m` melalui API Prometheus dan memverifikasi bahwa vektor hasil tidak berstatus kosong (_non-empty vector_).

2. **Line 49–58** mengeksekusi kueri konsumsi memori cgroup kontainer `container_memory_working_set_bytes{name!=""}` dan menampilkan 3 kontainer teratas dengan konsumsi memori terbesar.

3. **Line 59–63** mencetak laporan status sukses menyeluruh bahwa seluruh komponen monitoring stack beroperasi sesuai dengan spesifikasi teknis praktikum.


### **Lampiran 14: scripts/connect-bab6.sh (Skrip Integrasi Cross-Network Basis Data Bab 6)**

Skrip otomatisasi integrasi telemetri terpadu yang menghubungkan Grafana Bab 7 ke kontainer basis data PostgreSQL Bab 6.

![](images/lampiran_img14a.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 1)**

1. **Line 1–10** memverifikasi keberadaan kontainer basis data `postgres-db` milik Bab 6 serta jaringan bridge `bab7-monitoring-net`.

2. **Line 11–25** mengeksekusi perintah Docker `docker network connect --alias postgres-db bab7-monitoring-net postgres-db` untuk menyambungkan kontainer basis data ke jaringan monitoring Bab 7 dengan alias hostname privat `postgres-db`.

3. **Line 26–48** mengeksekusi skrip SQL interaktif via `docker exec -i postgres-db psql` untuk membentuk _role_ basis data baru `grafana_reader` dengan kata sandi terenkripsi aman, terpisah dari akun superuser maupun akun logging.


![](images/lampiran_img14b.png)

**Penjelasan Baris Kode (Line-by-Line Breakdown - Bagian 2)**

1. **Line 49–70** menerapkan prinsip keamanan _least privilege_ dengan memberikan hak akses baca secara ketat: `GRANT USAGE ON SCHEMA logs TO grafana_reader` dan `GRANT SELECT ON ALL TABLES IN SCHEMA logs TO grafana_reader`, menutup hak penulisan maupun modifikasi data log.

2. **Line 71–85** menguji konektivitas TCP dari dalam kontainer Grafana ke host `postgres-db` pada port `5432` menggunakan utilitas socket jaringan internal.

3. **Line 86–95** melakukan validasi status kesehatan koneksi datasource Grafana melalui panggilan API internal `/api/datasources/uid/postgres-logs-bab6/health`, memverifikasi kembalian respon sukses `{"status":"OK","message":"Database Connection OK"}`.


_**Catatan & Pernyataan Penggunaan AI:**  Dokumen laporan ini disusun dengan bantuan AI yang digunakan secara terbatas untuk merapikan tata bahasa laporan serta men-generate catatan materi kuliah (saat Pak Ferry menjelaskan di kelas/lab) menjadi ringkasan tekstual peta konsep. Seluruh jawaban pada bagian Evaluasi dan Latihan Mandiri, analisis teknis, serta pengujian praktikum merupakan hasil pengerjaan, pemahaman mandiri, dan analisis penulis secara langsung._

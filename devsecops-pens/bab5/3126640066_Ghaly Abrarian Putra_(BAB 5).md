<div align="center">


# LAPORAN PRAKTIKUM DEVSECOPS
# DATABASE SERVICE DI DOCKER: POSTGRESQL, PGADMIN, VOLUME, BACKUP, DAN RESTORE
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

Penerapan database di dalam arsitektur kontainer memiliki paradigma yang mendasar dan berbeda dibandingkan dengan layanan tanpa _state_ (_stateless services_) seperti _web server_ atau _reverse proxy_. Pada aplikasi _stateless_, kontainer dapat di-_destroy_ dan di-_recreate_ kapan saja tanpa risiko hilangnya data. Sebaliknya, pada layanan _database_ (_stateful_), data merupakan aset inti sistem yang harus memiliki jaminan persistensi, integritas, dan ketersediaan tinggi melampaui siklus hidup (_lifecycle_) kontainer itu sendiri.

Pada praktikum Bab 5 ini, dibangun infrastruktur database relasional menggunakan PostgreSQL 16 Alpine dan pgAdmin 4 berbasis Docker Compose. Infrastruktur ini mengintegrasikan mekanisme _named volume_ untuk persistensi direktori data `/var/lib/postgresql/data`, inisialisasi skema dan data awal otomatis melalui `/docker-entrypoint-initdb.d`, isolasi _private network_ `data-net`, _healthcheck_ berkala berbasis utilitas `pg_isready`, serta integrasi antarmuka visual pgAdmin dengan konfigurasi _pre-registered server_. Selain itu, praktikum ini memprioritaskan aspek _Disaster Recovery_ melalui otomatisasi _logical backup_ dengan utilitas `pg_dump` berformat _custom_, verifikasi integritas berkas menggunakan _cryptographic hash_ SHA-256, serta pengujian pemulihan data (_restore testing_) pada database terpisah untuk membuktikan keabsahan _backup_ data secara nyata.

## **1.2 Tujuan**

1. Mampu mengonfigurasi dan menjalankan _multi-container orchestration_ PostgreSQL 16 dan pgAdmin 4 menggunakan Docker Compose secara terisolasi dan terintegrasi.
2. Mampu merancang skema database relasional serta mengotomatisasi inisialisasi tabel dan data awal memanfaatkan direktori `/docker-entrypoint-initdb.d`.
3. Mampu membuktikan persistensi data melintasi siklus hidup (_lifecycle_) kontainer menggunakan _named volume_.
4. Mampu menyusun skrip otomatisasi _logical backup_ berbasis `pg_dump` dengan validasi integritas _hash_ SHA-256.
5. Mampu melakukan prosedur _restore testing_ pada database terpisah guna menjamin keandalan _disaster recovery_.
6. Mampu menganalisis prinsip _least privilege_, manajemen rahasia (_secret management_), isolasi port, serta tata kelola data operasional.


## BAB II — DASAR TEORI

## **2.1 Analisis Arsitektur: Database Container vs Stateless Service & Persistensi**

Kontainerisasi menyatukan _runtime engine_ dan dependensi aplikasi ke dalam unit yang portabel dan terisolasi. Ketika diterapkan pada database seperti PostgreSQL, _engine_ Docker mengelola proses komputasi, namun lapisan _writable layer_ kontainer bersifat fana (_ephemeral_). Setiap perubahan data yang disimpan langsung pada lapisan kontainer akan musnah saat kontainer dihapus. Oleh karena itu, arsitektur database memerlukan pemisahan ketat antara lapisan _compute_ (kontainer PostgreSQL) dan lapisan _storage_ (Docker Volume).

| Environment Variables  | Fungsi Operasional                                                                    |
| :--------------------- | :------------------------------------------------------------------------------------ |
| `POSTGRES_DB`          | Nama database awal yang dibuat ketika inisialisasi kluster pertama kali               |
| `POSTGRES_USER`        | Initial user / superuser pengelola kontainer database                                 |
| `POSTGRES_PASSWORD`    | Initial password untuk autentikasi pengguna database                                  |
| `PGDATA`               | Path direktori penyimpanan data internal PostgreSQL di dalam kontainer                |
| `POSTGRES_INITDB_ARGS` | Argumen tambahan untuk perintah `initdb`, seperti pengaturan _encoding_ atau _locale_ |

| Tipe Storage     | Path Host                   | Karakteristik Lifecycle                                                 | Rekomendasi Penggunaan                                         |
| :--------------- | :-------------------------- | :---------------------------------------------------------------------- | :------------------------------------------------------------- |
| **Named Volume** | `/var/lib/docker/volumes/`  | Dikelola penuh Docker, persisten melintasi _recreate_ kontainer         | Standar utama persistensi database produksi dan lab            |
| **Bind Mount**   | Sembarang direktori di Host | Bergantung pada struktur direktori host dan izin berkas (_permissions_) | Inisialisasi konfigurasi, skrip SQL init, atau berkas _backup_ |
| **tmpfs Mount**  | Memori Utama (RAM) Host     | Bersifat volatil, data musnah saat kontainer berhenti (_stop_)          | Data sangat sensitif sementara atau _temporary cache_ cepat    |

Empat pilar utama persistensi data database mencakup:

1. **Durability Transaksi** diwujudkan melalui mekanisme _Write-Ahead Logging_ (WAL) internal PostgreSQL yang memastikan setiap transaksi terkomit dicatat secara permanen sebelum dituliskan ke blok tabel.
2. **Keberlangsungan Media** diwujudkan melalui pemasangan _named volume_ yang terpisah dari _writable layer_ kontainer.
3. **Kemampuan Backup** diwujudkan melalui ekstraksi data yang konsisten dan portabel menggunakan utilitas `pg_dump`.
4. **Kemampuan Restore** diwujudkan melalui pembuktian nyata pemulihan data pada target database yang teruji secara fungsional.


## **2.2 Peta Konsep: Manajemen Database Container dan Persistensi Volume**

Penerapan database di Docker mengintegrasikan _storage_, siklus inisialisasi, _network_, dan pemantauan. Pemetaan konsepnya: **named volume**, **inisialisasi skema**, **isolasi jaringan**, dan **healthcheck serta integrasi pgAdmin**. Keempat aspek tersebut dijelaskan berikut:

1. **Named Volume dan Storage** memisahkan direktori penyimpanan internal `/var/lib/postgresql/data` ke dalam _named volume_ `pg-data`. Pengaturan ini memungkinkan data tetap tersedia meskipun kontainer dimatikan, dihapus, atau diperbarui versinya.
2. **Inisialisasi Skema Initdb** memanfaatkan mekanisme bawaan citra resmi PostgreSQL yang secara otomatis mengeksekusi berkas `.sql` atau `.sh` pada direktori `/docker-entrypoint-initdb.d/` hanya saat volume data dalam kondisi kosong.
3. **Isolasi Network dan Port** menempatkan PostgreSQL dan pgAdmin pada _bridge network_ privat `data-net`, serta membatasi pemetaan port host ke alamat _loopback_ `127.0.0.1` sehingga database terlindung dari akses publik luar.
4. **Healthcheck dan Integrasi pgAdmin** menerapkan pemeriksaan kesiapan berkala melalui utilitas `pg_isready` serta melakukan _pre-registration_ server PostgreSQL melalui berkas `servers.json` bermodus _read-only_.


## **2.3 Peta Konsep: Strategi Backup Logical dan Restore Testing**

Pencadangan data tidak memiliki nilai apabila tidak dapat di-_restore_. Pemetaan konsepnya: **pg_dump**, **integritas data dan proteksi secret**, **restore testing**, serta **verifikasi dan tata kelola**. Keempat mekanisme tersebut dijelaskan berikut:

1. **Logical Backup pg_dump** mengekstrak struktur skema dan data ke dalam format _custom archive_ (`-Fc`) yang ringkas dan terkompresi. Opsi `--no-owner --no-privileges` menghilangkan metadata kepemilikan lokal sehingga berkas dapat dipulihkan ke lingkungan dengan peran pengguna yang berbeda.
2. **Integritas Data dan Proteksi Secret** memvalidasi keberadaan dan ukuran berkas menggunakan perintah pengujian ukuran, membangkitkan _cryptographic hash_ SHA-256 untuk mendeteksi perubahan berkas, serta mengamankan kredensial dalam berkas `.env` yang diabaikan oleh Git.
3. **Prosedur Restore Testing** menjalankan uji pemulihan berkas _dump_ ke database pengujian terpisah (`labdb_restore_test`). Database uji dibuat ulang terlebih dahulu dengan `dropdb --if-exists`, kemudian berkas dipulihkan menggunakan `pg_restore`, tanpa mengganggu database utama.
4. **Verifikasi dan Tata Kelola** memvalidasi jumlah baris data hasil _restore_ melalui kueri agregasi. Evaluasi _Recovery Point Objective_ (RPO) dan _Recovery Time Objective_ (RTO) serta pembersihan database uji setelah verifikasi merupakan langkah tata kelola lanjutan yang belum dilakukan pada praktikum ini.


## BAB III — METODOLOGI DAN LANGKAH KERJA

## **3.1 Arsitektur Laboratorium dan Struktur Direktori**

Praktikum disusun dalam satu _workspace_ terstruktur `~/docker-lab/bab-5/` untuk memisahkan skrip konfigurasi, inisialisasi skema, dan arsip _backup_:

```text
bab-5/
├── .env.example              # Template konfigurasi environment variables
├── .env                      # Environment variables aktif (permissions ketat 600)
├── .gitignore                # Pengecualian berkas kredensial dan dump dari Git
├── compose.yaml              # Multi-container orchestration PostgreSQL & pgAdmin
├── init/
│   └── 01-schema.sql         # Skrip inisialisasi tabel students dan seed data
├── pgadmin/
│   └── servers.json          # Konfigurasi pre-registrasi koneksi pgAdmin
├── scripts/
│   ├── backup.sh             # Skrip otomatisasi logical dump & SHA-256
│   └── restore-test.sh       # Skrip restore testing ke database terpisah
└── backup/                   # Direktori penampung berkas dump dan checksum
```

## **3.2 File Konfigurasi dan Otomatisasi Skrip**

Infrastruktur praktikum dibangun melalui berkas-berkas konfigurasi berikut:

1. **Berkas Environment Variables (`.env` dan `.gitignore`)** menampung variabel `POSTGRES_DB=labdb`, `POSTGRES_USER=labuser`, `POSTGRES_PASSWORD=labpass123`, serta kredensial akun pgAdmin. Berkas `.gitignore` memastikan `.env` serta berkas dump, checksum, dan log di dalam direktori `backup/` tidak terunggah ke _version control_.
2. **Berkas Orchestration (`compose.yaml`)** mendefinisikan _service_ `postgres-db` (citra `postgres:16-alpine`, _named volume_ `pg-data`, _mount_ `./init` bermodus `:ro`, serta _healthcheck_ `pg_isready`) dan _service_ `pgadmin` (citra `dpage/pgadmin4:latest` dengan _dependency condition_ `service_healthy`).
3. **Skrip Inisialisasi (`init/01-schema.sql`)** membangun tabel `students` dengan _constraint_ `PRIMARY KEY`, `UNIQUE (nrp)`, `NOT NULL`, serta indeks `idx_students_name` dan pengisian 2 baris data awal.
4. **Konfigurasi Server GUI (`pgadmin/servers.json`)** mendaftarkan server database dengan _hostname_ internal kontainer `postgres-db`, port `5432`, dan database `labdb`.
5. **Skrip Backup dan Restore Test (`scripts/backup.sh` dan `scripts/restore-test.sh`)** mengotomatisasi eksekusi `pg_dump` format _custom_, kalkulasi _checksum_ SHA-256, serta pemulihan ke database `labdb_restore_test`.

## **3.3 Prosedur Eksekusi dan Pengujian**

Tahapan praktikum dijalankan melalui urutan operasional terstandar:

1. Menyiapkan struktur direktori dan menetapkan izin eksekusi (`chmod +x scripts/*.sh`).
2. Melakukan validasi sintaks _orchestration_ menggunakan perintah `docker compose config`.
3. Menjalankan _stack_ layanan dalam mode latar belakang (`docker compose up -d`) dan memeriksa _health status_ kontainer.
4. Melakukan verifikasi inisialisasi skema melalui utilitas interaktif `psql`.
5. Menguji persistensi volume dengan menyisipkan baris data baru, mematikan kontainer (`down`), menyalakan kembali (`up`), dan memverifikasi ketersediaan data.
6. Menjalankan skrip _backup_ data, memverifikasi nilai _checksum_ SHA-256, dan mengeksekusi uji _restore_ ke database terpisah.


## BAB IV — HASIL DAN PEMBAHASAN

## **4.1 Validasi Konfigurasi dan Deployment Multi-Container**

Pembangunan lingkungan laboratorium diawali dengan pembuatan struktur direktori `~/docker-lab/bab-5/`, berkas _environment variables_ `.env`, konfigurasi pengabaian Git `.gitignore`, serta berkas _orchestration_ `compose.yaml`.

![](images/image2.png)

Setelah struktur direktori siap, konfigurasi _environment variables_ didefinisikan untuk memisahkan kredensial dari berkas _orchestration_, disertai pembuatan berkas `.gitignore` untuk mencegah kredensial dan berkas _backup_ ikut terunggah ke _version control_.

![](images/image3.png)


Seluruh dependensi layanan, volume persisten, aturan jaringan terisolasi, serta mekanisme _healthcheck_ diintegrasikan ke dalam berkas `compose.yaml`.

![](images/image4.png)

Hak akses eksekusi kemudian diberikan kepada seluruh skrip otomatisasi, dilanjutkan dengan validasi sintaks _orchestration_ menggunakan perintah `docker compose config` guna memastikan tidak ada kesalahan format YAML sebelum kontainer dijalankan.

![](images/image9.png)


Setelah konfigurasi dinyatakan valid, _stack multi-container_ diluncurkan ke latar belakang menggunakan perintah `docker compose up -d`. Sistem secara otomatis membuat jaringan `data-net`, menginisialisasi volume `pg-data` dan `pgadmin-data`, serta menjalankan kontainer database dan antarmuka web.

![](images/image10.png)

Pemantauan status kontainer melalui `docker compose ps` menunjukkan bahwa kontainer `postgres-db` mencapai status `healthy` setelah melewati pemeriksaan kesiapan `pg_isready`, sehingga kondisi `service_healthy` pada `pgadmin` terpenuhi dan kontainer tersebut dapat berjalan.

![](images/image11.png)


## **4.2 Inisialisasi Skema Otomatis dan Akses CLI psql**

Inisialisasi tabel dan data awal dikelola melalui berkas `init/01-schema.sql` yang dimuat secara _read-only_ ke dalam direktori `/docker-entrypoint-initdb.d/`.

![](images/image5.png)

Pemeriksaan log kontainer `postgres-db` menunjukkan bahwa _entrypoint script_ mendeteksi ketiadaan data pada volume baru, lalu mengeksekusi skrip `01-schema.sql` hingga sistem siap menerima koneksi klien.

![](images/image12.png)


Verifikasi struktur tabel dan data awal dilakukan melalui CLI `psql`. Perintah `\dt` mengonfirmasi keberadaan relasi tabel `students`, dan kueri `SELECT` menampilkan dua baris data mahasiswa yang terinisialisasi secara otomatis.

![](images/image13.png)

## **4.3 Pengujian Persistensi Volume Data**

Pengujian persistensi dilakukan dengan menyisipkan baris data ketiga (`31230003`, `Mahasiswa Tiga`) ke dalam database utama melalui perintah `INSERT`.

![](images/image14.png)


Untuk membuktikan bahwa data tidak terikat pada siklus hidup kontainer, seluruh kontainer dihentikan dan dihapus menggunakan perintah `docker compose down`, kemudian dinyalakan kembali dengan `docker compose up -d`. Hasil kueri membuktikan ketiga baris data tetap utuh tersimpan di dalam _named volume_ `pg-data`.

![](images/image15.png)

## **4.4 Otomatisasi Backup Logical dan Validasi Checksum SHA-256**

Pencadangan data logis diotomatisasi melalui skrip `scripts/backup.sh` yang memanfaatkan utilitas `pg_dump` dengan format _custom_ (`-Fc`) dan membangkitkan berkas _checksum_ SHA-256.

![](images/image7.png)


Eksekusi skrip pencadangan menghasilkan berkas arsip `labdb-*.dump` dan berkas integritas `.sha256`. Verifikasi menggunakan perintah `sha256sum --check` memberikan status `OK`, yang menunjukkan berkas cadangan sesuai dengan checksum yang dihasilkan saat pembuatan.

![](images/image16.png)

## **4.5 Pengujian Restore Data ke Database Terpisah**

Pengujian pemulihan diatur oleh skrip `scripts/restore-test.sh` yang melakukan validasi _hash_, menghapus database uji lama jika ada, membuat database `labdb_restore_test`, lalu memulihkan data menggunakan `pg_restore`.

![](images/image8.png)


Eksekusi skrip pemulihan menunjukkan keberhasilan uji pemulihan, di mana kueri agregasi `SELECT COUNT(*)` menghasilkan nilai 3 yang sesuai dengan kondisi database saat dicadangkan.

![](images/image17.png)

Pemeriksaan terhadap tabel `students` pada database `labdb_restore_test` menampilkan tiga baris data dengan nilai `id`, `nrp`, dan `name` yang sesuai dengan data pada database sumber.

![](images/image18.png)


## **4.6 Monitoring Kesiapan Database dan Manajemen Resource**

Pemantauan status operasional dilakukan melalui utilitas `pg_isready` untuk memastikan soket PostgreSQL menerima koneksi, didukung pemeriksaan alokasi penyimpanan volume fisik melalui `docker volume ls` dan `docker system df -v`.

![](images/image19.png)

Integrasi antarmuka web pgAdmin 4 didukung oleh berkas konfigurasi `pgadmin/servers.json` yang secara otomatis mendaftarkan server `postgres-db` ke dalam panel navigasi pengguna.

![](images/image6.png)


## **4.7 Evaluasi dan Latihan Mandiri**

**1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**  
Citra resmi PostgreSQL merancang mekanisme ini untuk melindungi data yang telah ada. Skrip SQL atau shell di direktori `/docker-entrypoint-initdb.d` dieksekusi hanya sekali, yaitu ketika direktori data `/var/lib/postgresql/data` masih kosong (proses _initdb_ awal). Apabila volume `pg-data` telah berisi kluster database, skrip _entrypoint_ melewati tahap inisialisasi dan langsung menjalankan layanan database. Pendekatan ini mencegah data yang sudah berjalan tertimpa atau mengalami konflik akibat pembuatan tabel ganda. Apabila skema perlu diubah setelah database berisi data, perubahan tersebut sebaiknya dilakukan melalui skrip migrasi SQL manual.

**2. Apa risiko menaruh password database pada docker-compose.yml?**  
Risiko utamanya adalah kredensial dapat terekspos apabila dituliskan langsung di dalam berkas konfigurasi. Berkas `compose.yaml` umumnya disimpan dan dibagikan melalui _version control_, sehingga pihak yang memiliki akses baca dapat melihat nama pengguna dan kata sandi tersebut. Selain itu, variabel lingkungan kontainer dapat terbaca melalui perintah `docker inspect <container>` oleh pengguna yang memiliki akses shell pada host. Praktik yang diterapkan pada laboratorium ini adalah memisahkan nilai rahasia ke berkas `.env` lokal, membatasi izin akses berkas tersebut, dan memasukkannya ke dalam `.gitignore` agar tidak terunggah.

**3. Bagaimana cara membuktikan backup dapat dipulihkan?**  
Keberadaan berkas `.dump` dengan ukuran tidak nol saja belum menjadi bukti bahwa data dapat dipulihkan. Pembuktian dilakukan dengan uji _restore_ ke database terpisah, seperti `labdb_restore_test` pada praktikum ini. Setelah proses `pg_restore` selesai, perlu dijalankan kueri verifikasi seperti `SELECT COUNT(*)` serta pemeriksaan terhadap isi tabel. Apabila jumlah baris dan nilainya sesuai dengan database sumber tanpa pesan error, berkas cadangan dapat dinyatakan berhasil diuji pemulihannya.

**4. Apa bedanya logical backup pg_dump dan backup filesystem volume mentah?**  
Perbedaan terletak pada level data yang dicadangkan. `pg_dump` menghasilkan _logical backup_ dengan mengekstrak perintah DDL skema dan baris data tabel ke dalam berkas arsip terstruktur. Keunggulannya adalah fleksibilitas dan portabilitas, sehingga berkas dump dapat dipulihkan ke server dengan arsitektur CPU berbeda atau versi PostgreSQL yang kompatibel. Sebaliknya, cadangan filesystem mentah menyalin langsung folder fisik `/var/lib/postgresql/data`. Cadangan fisik ini berisiko rusak apabila disalin saat database masih aktif melayani transaksi penulisan tanpa _checkpoint_ yang tepat, serta terikat pada versi biner dan sistem berkas mesin asal.

**5. Apa dampak docker compose down -v terhadap database?**  
Perintah `docker compose down -v` menghapus kontainer, jaringan, dan seluruh _named volume_ yang terdaftar (yaitu `pg-data` dan `pgadmin-data`) dari penyimpanan Docker host. Akibatnya, tabel, data mahasiswa, dan konfigurasi database yang tersimpan di dalam volume tersebut hilang dan hanya dapat dipulihkan dari berkas cadangan _dump_. Perintah `docker compose down` tanpa opsi `-v` menghapus kontainer dan jaringan, tetapi mempertahankan _named volume_ beserta isinya.


**6. Bagaimana cara terbaik mengelola dan menyimpan credentials database di lingkungan production?**  
Pada lingkungan produksi, penyimpanan kata sandi dalam berkas `.env` di server, apalagi penyisipan langsung ke dalam berkas konfigurasi, tidak dianjurkan. Praktik yang umum diterapkan mencakup beberapa lapisan:

1. **GitHub Actions Secrets pada CI/CD** mengamankan seluruh nilai sensitif (seperti kredensial koneksi DB, token deployment, atau master key) pada fitur rahasia repositori (_Repository Secrets_). Nilai ini dienkripsi dan di-_inject_ secara dinamis hanya saat _job deployment_ berjalan tanpa pernah terekspos di log console pipeline.
2. **Dedicated Secrets Manager** mengamankan kredensial untuk penyimpanan terpusat tingkat _enterprise_ pada _cloud secret manager_ (seperti HashiCorp Vault, AWS Secrets Manager, atau GCP Secret Manager). Layanan ini menyediakan kontrol hak akses tersentralisasi (_least privilege_), pencatatan audit akses (_access logs_), serta kemampuan rotasi kata sandi otomatis secara berkala (_automatic credential rotation_).
3. **Mekanisme Secret Injection di Kubernetes** menyuntikkan kredensial secara dinamis saat _pod_ dibuat (_on-deploy injection_) menggunakan Kubernetes Secrets atau operator khusus seperti _Vault Agent Injector_ dan _External Secrets Operator_. Mekanisme ini menyuntikkan kredensial langsung ke _environment variables runtime_ kontainer atau ke berkas berbasis memori RAM (`tmpfs`), sehingga kredensial sama sekali tidak pernah tersimpan di _disk storage_ fisik, tidak meninggalkan jejak pada citra Docker (_image layer_), dan bebas dari risiko kebocoran di Git.


## **4.8 Verifikasi dan Skenario Pengujian**


- ] Layanan `postgres-db` berjalan dengan _named volume_ `pg-data`.
- ] Tabel `students` terbentuk otomatis dari skrip inisialisasi `01-schema.sql`.
- ] Server `postgres-db` telah didaftarkan pada konfigurasi pgAdmin melalui berkas `pgadmin/servers.json`.
- ] Proses _backup_ menghasilkan berkas _dump_ beserta berkas checksum di direktori `backup/` pada host.
- ] Prosedur _restore_ telah diuji dengan memulihkan data ke database `labdb_restore_test`.



| Prinsip troubleshooting: periksa status kontainer, baca log, periksa jaringan dan volume, lalu validasi konfigurasi. Hindari penghapusan volume sebelum memastikan bahwa data di dalamnya tidak lagi diperlukan. |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |


## **4.9 Troubleshooting dan Analisis Hasil**

| Gejala                                   | Penyebab yang Mungkin                                  | Tindakan Korektif                                                       |
| :--------------------------------------- | :----------------------------------------------------- | :---------------------------------------------------------------------- |
| `pgadmin` gagal terhubung ke database                | Layanan `postgres-db` belum mencapai status `healthy` sehingga kondisi kesiapan belum terpenuhi | Periksa status kontainer dan log database, lalu tunggu hingga healthcheck berhasil sebelum mencoba kembali |
| Tabel `students` tidak terbentuk otomatis            | Volume data sudah berisi kluster lama sehingga skrip inisialisasi dilewati                     | Periksa log entrypoint dan gunakan migrasi skema manual apabila struktur perlu diubah                     |
| Data tidak persisten setelah kontainer dibuat ulang  | Volume `pg-data` tidak terpasang atau ikut terhapus saat pembersihan stack                      | Periksa daftar volume dan hindari penghapusan volume tanpa berkas cadangan                               |
| Jumlah baris hasil uji pulih tidak sesuai            | Berkas cadangan gagal diverifikasi atau database uji masih berisi data lama                     | Periksa integritas berkas cadangan, buat ulang database uji, lalu ulangi pemulihan                       |


## BAB V — KESIMPULAN

Berdasarkan seluruh tahapan praktikum dan analisis yang telah dilakukan pada Bab 5, dapat disimpulkan bahwa:

1. **Pemisahan Lapisan Compute dan Storage** menunjukkan bahwa kontainerisasi database relasional menuntut pemisahan antara siklus hidup kontainer (_compute_) yang bersifat fana dan media penyimpanan data (_storage_). Penggunaan _named volume_ Docker terbukti memungkinkan data tetap persisten meskipun kontainer dimatikan, dihapus, atau diperbarui versinya.
2. **Otomatisasi Skema Initdb** menyediakan mekanisme inisialisasi skema dan data awal yang konsisten saat kluster database pertama kali dibuat, sekaligus melindungi data yang sudah ada agar tidak tertimpa pada siklus _startup_ berikutnya.
3. **Pentingnya Restore Testing pada Disaster Recovery** menegaskan bahwa keberhasilan proses _backup_ dibuktikan melalui tahapan uji pemulihan (_restore testing_). Pada praktikum ini, validasi _checksum_ SHA-256 dan pemulihan ke database pengujian terpisah menunjukkan bahwa prosedur pemulihan telah diuji dan dapat menjadi dasar kesiapan menghadapi insiden kehilangan data.
4. **Penerapan Prinsip DevSecOps** pada praktikum ini mencakup isolasi port pada antarmuka _loopback_ `127.0.0.1`, jaringan internal `data-net`, pemisahan kredensial menggunakan berkas _environment variables_ yang diabaikan oleh Git, serta penerapan _healthcheck_ berkala.


_**Catatan & Pernyataan Penggunaan AI:**  Dokumen laporan ini disusun dengan bantuan AI yang digunakan secara terbatas untuk merapikan tata bahasa laporan serta men-generate catatan materi kuliah (saat Pak Ferry menjelaskan di kelas/lab) menjadi ringkasan tekstual peta konsep. Seluruh jawaban pada bagian Evaluasi dan Latihan Mandiri, analisis teknis, serta pengujian praktikum merupakan hasil pengerjaan, pemahaman mandiri, dan analisis penulis secara langsung._

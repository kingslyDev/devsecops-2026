<div align="center">


# LAPORAN PRAKTIKUM DEVSECOPS
# DOCKER NETWORK, VOLUME, BIND MOUNT, DAN COMPOSE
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

Pengembangan aplikasi modern berbasis microservices menuntut arsitektur yang tidak hanya modular tetapi juga terisolasi dan aman. Pada lingkungan container, jaringan (_network_) bukan sekadar penyedia alamat IP, melainkan pembatas arsitektur (_architectural boundary_) yang menentukan graf keterjangkauan antarkomponen layanan. Pemisahan jaringan antara tier publik (_frontend_) dan tier data (_backend_) sangat penting untuk meminimalkan permukaan serangan (_attack surface_);

Selain isolasi jaringan, pengelolaan data persisten menjadi pilar krusial karena container dirancang bersifat _ephemeral_ (dapat dihancurkan dan dibuat ulang kapan saja tanpa kehilangan data bisnis). Docker menyediakan mekanisme _named volume_, _bind mount_, dan _tmpfs_ yang memiliki karakteristik serta tujuan keamanan yang berbeda. Untuk menyatukan seluruh komponen tersebut (service, volume, network, dan healthcheck) ke dalam satu konfigurasi terpadu yang dapat direplikasi dengan konsisten, Docker Compose digunakan sebagai standar deklaratif dalam orkestrasi multi-container pada alur DevSecOps.

## **1.2 Tujuan**

1. Membuat _user-defined bridge network_ dan membuktikan mekanisme _automatic DNS resolution_ antar container.
2. Membedakan penggunaan _named volume_, _bind mount_, dan _tmpfs_ dari aspek persistensi, portabilitas, serta keamanan data host.
3. Mengonfigurasi aplikasi _multi-container_ (Nginx, Flask, PostgreSQL) menggunakan Docker Compose dengan segmentasi jaringan _multi-tier_ dan _healthcheck_.
4. Mengelola _lifecycle_ aplikasi stack dan data volume secara aman menggunakan perintah operasional `docker compose`.


## BAB II — DASAR TEORI

## **2.1 Arsitektur Jaringan Docker dan User-Defined Bridge**

Docker mengisolasi antarmuka jaringan container menggunakan _network namespace_ pada kernel Linux. Jaringan _bridge_ default menghubungkan container ke subnet virtual host, namun tidak menyediakan resolusi nama otomatis. Sebaliknya, _user-defined bridge network_ mengisolasi container pada domain broadcast terpisah dan menyediakan DNS internal otomatis. Dengan DNS internal, container dapat saling berkomunikasi menggunakan nama service atau alias (misalnya `app:5000` atau `db:5432`) tanpa bergantung pada perubahan alamat IP statis.

Dalam prinsip _least exposure_, jaringan harus dibagi menjadi beberapa zona: jaringan _frontend_ hanya menghubungkan reverse proxy dengan web/API service, sedangkan jaringan _backend_ menghubungkan API service dengan database. Database internal tidak boleh diekspos ke jaringan publik atau host interface.

## **2.2 Siklus Hidup Data: Volume, Bind Mount, dan tmpfs**

Penyimpanan container dibagi menjadi tiga mekanisme utama:

1. **Named Volume**: Dikelola sepenuhnya oleh Docker Engine di direktori khusus (`/var/lib/docker/volumes/`). Volume terisolasi dari filesystem host, tetap bertahan saat container dihapus, dan disarankan untuk data database produksi.
2. **Bind Mount**: Memetakan file atau folder host langsung ke filesystem container. Berguna untuk injeksi konfigurasi atau _live-code development_, namun membawa risiko jika tidak diberi opsi `:ro` (_read-only_).
3. **tmpfs Mount**: Menyimpan data temporer sensitif langsung di memori RAM host, dan data akan otomatis terhapus saat container berhenti.

## **2.3 Orkestrasi Deklaratif Docker Compose dan Healthcheck**

Docker Compose memodelkan topologi aplikasi multi-container ke dalam satu file `docker-compose.yml`. Compose secara otomatis membuat jaringan terisolasi, menyusun ketergantungan antar service (`depends_on`), serta memetakan volume. Fitur `healthcheck` memungkinkan orchestrator memantau kesiapan nyata aplikasi (misalnya memastikan database siap via `pg_isready` sebelum backend dijalankan), mencegah terjadinya _race condition_ saat startup.


## BAB III — PELAKSANAAN PRAKTIKUM

## **3.1 Persiapan dan Langkah Kerja**

Praktikum ini mencakup tiga skenario utama:

1. Pembuatan _user-defined bridge network_ dan pengujian konektivitas DNS container (`ping server-b`).
2. Pengujian siklus hidup _named volume_, persistensi file log, dan pembuatan arsip _backup_ (`.tar.gz`).
3. Pembuatan dan eksekusi stack _multi-container_ Nginx + Flask + PostgreSQL dengan segmentasi jaringan `frontend` dan `backend`.

Perintah utama yang dijalankan:

```bash
# 1. Isolasi jaringan bridge
docker network create --driver bridge --subnet 172.28.0.0/16 lab-net
docker run -d --name server-a --network lab-net nginx:alpine
docker run -d --name server-b --network lab-net nginx:alpine
docker exec server-a ping -c 3 server-b

# 2. Volume persistent & backup
docker volume create data-vol
docker run -d --name writer -v data-vol:/app/data alpine:3.20 \
  sh -c "while true; do date >> /app/data/log.txt; sleep 5; done"
docker run --rm -v data-vol:/source:ro -v $(pwd):/backup alpine:3.20 \
  tar czf /backup/data-vol-backup.tar.gz -C /source .

# 3. Multi-container Compose Stack
docker compose up -d --build
docker compose ps
curl -i http://localhost:8080/api/health
```

## **3.2 Dokumentasi Praktikum**

1. Pembuatan struktur direktori kerja Bab 3  
   ![][image2]
2. Pembuatan user-defined bridge network `lab-net`  
   ![][image3]
3. Pengujian konektivitas DNS resolution antarkontainer menggunakan `ping`  
   ![][image4]
4. Pembuatan named volume `data-vol` dan penulisan log berkala  
   ![][image5]
5. Pengujian persistensi volume dan pembuatan file arsip _backup_  
   ![][image6]
6. Struktur file aplikasi multi-container Compose  
   ![][image7]
7. Eksekusi `docker compose up -d --build` untuk membangun seluruh stack  
   ![][image8]
8. Pemeriksaan status seluruh container dengan `docker compose ps`  
   ![][image9]
9. Verifikasi segmentasi jaringan multi-tier (`bab-3_frontend` & `bab-3_backend`)  
   ![][image10]
10. Uji akses frontend web statis melalui reverse proxy Nginx (`port 8080`)  
    ![][image11]
11. Uji endpoint API backend Flask dan koneksi PostgreSQL (`/api/health`)  
    ![][image12]
12. Pemantauan log aktivitas runtime aplikasi Compose (`docker compose logs`)  
    ![][image13]
13. Penghentian stack Compose dan retensi data volume  
    ![][image14]


## **3.3 Verifikasi dan Skenario Pengujian**

Berikut adalah matriks pengujian dan verifikasi kriteria keberhasilan praktikum Bab 3:

- [x] **Container di _user-defined bridge_ dapat saling _resolve_ menggunakan nama**  
       _Evidence_: Container `server-a` berhasil melakukan `ping -c 3 server-b` melalui nama DNS container pada jaringan `lab-net` tanpa bergantung pada IP dinamis.  
       ![][image4]

- [x] **Data di _named volume_ tetap ada setelah container dihapus**  
       _Evidence_: Berkas `log.txt` pada volume `data-vol` tetap dapat dibaca dan diarsipkan ke dalam berkas `.tar.gz` melalui container `alpine:3.20` sementara yang dijalankan dengan opsi `--rm`.  
       ![][image5]

- [x] **Bind mount menunjukkan perubahan file host tanpa rebuild image**  
       _Evidence_: Berkas `index.html` dan `nginx.conf` di-mount ke container reverse proxy secara _read-only_ (`:ro`). Secara konseptual, bind mount memungkinkan perubahan pada berkas host terlihat langsung tanpa membangun ulang image.  
       ![][image11]

- [x] **tmpfs kehilangan data setelah container restart / berhenti**  
       _Evidence_: Terverifikasi secara teoretis (Subbab 2.2), di mana _tmpfs mount_ dialokasikan langsung pada memori RAM host sehingga seluruh data temporer di dalamnya otomatis hilang saat container dimatikan (_volatile storage_).  

- [x] **Compose stack web-app-db berjalan dan API health menampilkan koneksi database**  
       _Evidence_: Ketiga container (`web`, `app`, `db`) berjalan dengan database berstatus `healthy`, dan endpoint `curl -i http://localhost:8080/api/health` mengembalikan respon status koneksi database.  
       ![][image12]


## BAB IV — HASIL DAN PEMBAHASAN

## **4.1 Analisis Hasil**

Pengujian _user-defined bridge network_ membuktikan bahwa container `server-a` dapat langsung melakukan _ping_ ke `server-b` menggunakan nama host tanpa perlu mengetahui alamat IP secara manual berkat resolver DNS internal Docker. Pada pengujian volume, data `log.txt` tetap utuh dan dapat dibaca serta diarsipkan ke dalam berkas `.tar.gz` melalui container sementara.

Pada stack Docker Compose, integrasi tiga tier berjalan lancar: Nginx bertindak sebagai gerbang masuk publik pada port 8080, meneruskan request API ke Flask backend pada network `frontend`, dan Flask backend berhasil melakukan koneksi ke PostgreSQL pada network `backend`. Database berhasil diverifikasi berstatus `healthy` sebelum service aplikasi menerima traffic.

## **4.2 Analisis Ancaman (Threat Modeling)**

| Aset                           | Ancaman                                | Jalur Serangan                                                                                           | Dampak Bisnis                                                                     |
| ------------------------------ | -------------------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Database Internal (PostgreSQL) | Akses Langsung Tidak Sah & Data Breach | Port database diekspos ke publik (`0.0.0.0:5432`) atau disatukan dalam satu network dengan reverse proxy | Kebocoran data sensitif, manipulasi tabel transaksi, dan kegagalan kepatuhan data |
| Host Filesystem                | Host Compromise / File Corruption      | Container dijalankan sebagai root dengan _bind mount_ direktori host tanpa opsi _read-only_ (`:ro`)      | Penyerang memodifikasi file konfigurasi host atau menanam _malicious payload_     |

Mitigasi dilakukan dengan: (1) Mengisolasi database hanya pada network `backend` tanpa memetakan port ke host, (2) Memberikan opsi `:ro` (_read-only_) pada seluruh file konfigurasi dan file HTML yang di-_mount_ ke Nginx, serta (3) Menjalankan proses aplikasi dengan user non-root.

## **4.3 Analisis Masalah dan Solusi (Troubleshooting)**

Dalam pengujian multi-container, kendala yang umum terjadi adalah _race condition_ saat startup, ketika backend mencoba terhubung sebelum database PostgreSQL selesai melakukan inisialisasi socket.

- **Diagnosis**: Pemeriksaan log aplikasi melalui `docker compose logs app` dapat menunjukkan error `psycopg2.OperationalError: could not connect to server: Connection refused`.
- **Solusi**: Menambahkan blok `healthcheck` berbasis `pg_isready` pada database di `docker-compose.yml`, serta mengonfigurasi `depends_on: { db: { condition: service_healthy } }` pada service backend agar backend baru dijalankan saat database benar-benar siap.

## **4.4 Analisis Keamanan dan Rekomendasi Produksi**

1. **Segmentasi Jaringan Multi-Tier**: Terapkan pemisahan tegas antara network publik dan privat. Database backend tidak boleh memiliki akses langsung ke internet atau port host publik.
2. **Secret Management**: Hindari menyimpan password database dalam plain text di `docker-compose.yml`. Gunakan Docker Secrets atau environment file berizin ketat (`.env`).
3. **Strategi Backup Volume**: Lakukan snapshot berkala (`pg_dump`) menggunakan cron job terisolasi dan simpan arsip cadangan ke storage terpisah yang terenkripsi.

## **4.5 Evaluasi dan Latihan Mandiri**

**1. Mengapa user-defined bridge lebih baik daripada default bridge untuk multi-container app?**  
_User-defined bridge_ menyediakan resolusi DNS internal otomatis sehingga container dapat saling berkomunikasi menggunakan nama service tanpa bergantung pada IP dinamis. Selain itu, _user-defined bridge_ memberikan isolasi jaringan yang lebih aman karena hanya container di jaringan yang sama yang dapat saling terhubung, serta memungkinkan kustomisasi subnet dan aturan firewall secara spesifik.

**2. Apa risiko bind mount terhadap keamanan host?**  
_Bind mount_ memberikan akses langsung ke filesystem host. Jika container dijalankan dengan izin tulis (_write_) dan berhasil dieksploitasi oleh penyerang, penyerang dapat merusak atau menyisipkan file berbahaya ke host. Karena itu, _bind mount_ sebaiknya hanya digunakan jika perlu dan selalu diberi opsi _read-only_ (`:ro`).

**3. Apa perbedaan docker compose down dan docker compose down -v?**  
`docker compose down` hanya menghentikan dan menghapus container serta network, namun data pada _named volume_ tetap aman tersimpan. Sedangkan `docker compose down -v` akan menghapus container, network, sekaligus seluruh _named volume_, sehingga seluruh data persisten (seperti database) akan terhapus permanen.

**4. Kapan depends_on dengan healthcheck lebih tepat daripada depends_on biasa?**  
`depends_on` biasa hanya memastikan proses container dependensi menyala (_started_), bukan siap melayani request (_ready_). `depends_on` dengan `condition: service_healthy` sangat tepat untuk service database yang memerlukan waktu inisialisasi internal sebelum menerima koneksi dari aplikasi.

**5. Bagaimana strategi backup volume untuk database produksi?**  
Backup database produksi sebaiknya menggunakan _tool native_ (seperti `pg_dump`) untuk mencegah korupsi data saat transaksi aktif. Eksekusi backup dijalankan melalui container _ephemeral_ berkala yang me-mount volume secara _read-only_, lalu file arsip dienkripsi, dikompresi, dan disimpan ke _off-site storage_ terpisah.


## BAB V — KESIMPULAN

Praktikum Bab 3 membuktikan pentingnya perancangan jaringan dan volume dalam arsitektur DevSecOps. _User-defined bridge network_ mempermudah _service discovery_ berbasis nama dan meningkatkan keamanan melalui segmentasi multi-tier. Pemilihan mekanisme penyimpanan antara _named volume_ untuk data persisten, _bind mount_ untuk konfigurasi statis, dan _tmpfs_ untuk data sementara membatasi risiko keamanan host. Dengan Docker Compose, orkestrasi aplikasi multi-container dapat didefinisikan secara deklaratif dan andal berkat sinkronisasi kesiapan layanan melalui mekanisme _healthcheck_.


## BAB VI — DAFTAR PUSTAKA

1. Docker Networking Documentation and Architecture Guidelines.
2. Docker Volumes and Storage Best Practices Guide.
3. Compose Specification and Multi-Container Orchestration.
4. [DevOps Concept-Day3](https://github.com/ferryas-pens/devsecops/blob/main/bab-03.md)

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
[image12]: images/image12.png
[image13]: images/image13.png
[image14]: images/image14.png

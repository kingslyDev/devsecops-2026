<div align="center">


# LAPORAN PRAKTIKUM DEVSECOPS
# WEB SERVICE CONTAINER: APACHE, NGINX, REVERSE PROXY, DAN TLS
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

Penerapan arsitektur web modern menuntut integrasi antara kinerja penyajian konten, keamanan komunikasi data, dan efisiensi pengelolaan sumber daya komputasi. Dalam praktiknya, satu jenis web server sering kali tidak cukup untuk menangani semua kebutuhan aplikasi secara optimal. Apache HTTP Server dan Nginx merupakan dua teknologi web server terkemuka yang memiliki karakteristik arsitektur berbeda.

Untuk membangun infrastruktur web yang tangguh dan aman, pendekatan _reverse proxy_ dipadukan dengan enkripsi _Transport Layer Security_ (TLS) menjadi standar industri. Pendekatan ini memungkinkan Nginx bertindak sebagai gerbang tunggal yang menangani terminasi TLS, memvalidasi dan memfilter permintaan client, menerapkan header keamanan, serta mendistribusikan trafik ke service backend seperti Apache untuk konten statis dan Flask Python untuk REST API. Dengan kontainerisasi Docker Compose, seluruh komponen dapat diisolasi dalam jaringan privat sehingga backend tidak terekspos langsung ke jaringan publik.

## **1.2 Tujuan**

1. Menjalankan Apache dan Nginx sebagai web server container dengan konfigurasi custom.
2. Mengonfigurasi Nginx sebagai reverse proxy ke backend service Apache dan Flask.
3. Menerapkan sertifikat TLS self-signed untuk simulasi HTTPS dan TLS offloading.
4. Mengamankan berkas kunci privat di storage host dan menerapkannya secara read-only.
5. Membaca access log dan error log web service secara persisten dari bind mount host.
6. Memvalidasi mekanisme redirect HTTP ke HTTPS, normalisasi path, dan isolasi port jaringan privat.


## BAB II — DASAR TEORI

## **2.1 Analisis Arsitektur: Nginx vs Apache HTTP Server**

Perbedaan utama antara Apache HTTP Server dan Nginx terletak pada model arsitektur dalam menangani koneksi konkuren dari client.

### Apache HTTP Server: Model Process dan Thread (MPM)

Apache secara tradisional menggunakan _Multi-Processing Modules_ (MPM) seperti _prefork_ atau _worker_. Pada model ini, setiap koneksi client yang masuk dialokasikan ke satu proses atau satu thread terdedikasi.

Sebagai analogi, model ini menyerupai kantor pelayanan bank konvensional di mana setiap nasabah dilayani oleh satu teller khusus sejak awal hingga selesai transaksi. Apabila seorang nasabah memerlukan konsultasi selama 45 menit hingga 1 jam, teller tersebut tetap terikat melayani nasabah itu saja sepanjang waktu tersebut. Akibatnya, nasabah lain yang hanya memerlukan transaksi singkat selama 2 menit terpaksa mengantre lebih lama. Apabila seluruh teller yang tersedia terikat dalam waktu lama, antrean nasabah baru akan macet dan alokasi memori ruang tunggu terus bertambah seiring banyaknya koneksi yang tertahan.

### Nginx: Model Asynchronous Event-Driven dan Arsitektur Worker

Nginx dirancang dari awal menggunakan arsitektur _asynchronous_, _non-blocking_, dan _event-driven_. Struktur internal Nginx dijalankan oleh satu _master process_ dan sejumlah _worker process_ independen. Master process bertugas membaca berkas konfigurasi, mengelola port soket jaringan, dan mengatur siklus hidup worker. Jumlah worker umumnya disesuaikan dengan jumlah core CPU (melalui direktif `worker_processes auto;`).

Setiap worker process berjalan secara _single-threaded_ dan mengeksekusi _event loop_ non-blocking yang terhubung langsung ke mekanisme notifikasi kernel Linux (_epoll_). Dengan arsitektur ini, satu worker mampu menangani puluhan ribu koneksi secara simultan dalam hitungan milidetik tanpa perlu membuat thread baru ataupun memicu beban _context switching_ CPU.

Sebagai analogi, model ini menyerupai pelayan restoran dengan buku catatan pesanan digital. Pelayan tidak menunggu secara pasif selama koki memasak sekitar 20 menit untuk satu meja. Setelah mencatat pesanan Meja 1 dalam 30 detik dan meneruskannya ke dapur, pelayan segera melayani Meja 2 dan Meja 3. Begitu bel dapur berbunyi (_event notification_) menandakan masakan Meja 1 siap dalam beberapa menit, pelayan menyajikannya. Model worker ini menjaga penggunaan memori dan CPU Nginx tetap rendah dan relatif stabil meskipun menghadapi ribuan permintaan bersamaan.

| Parameter            | Apache HTTP Server                      | Nginx                                     |
| -------------------- | --------------------------------------- | ----------------------------------------- |
| **Model Konkurensi** | Process / Thread per Connection         | Asynchronous Event-Driven Non-blocking    |
| **Konsumsi Memori**  | Tumbuh linier seiring jumlah koneksi    | Rendah dan stabil konstan per worker      |
| **Penyajian Statis** | Cepat dengan overhead per thread        | Sangat cepat (_zero-copy sendfile_)       |
| **Modul Dinamis**    | Eksekusi internal (_mod_php_, dsb)      | Reverse proxy ke upstream (WSGI/FastCGI)  |
| **Peran Terbaik**    | Origin server aplikasi dinamis kompleks | Reverse proxy, Load Balancer, TLS Gateway |


## **2.2 Peta Konsep: Manajemen TLS, Penyimpanan Private Key, dan TLS Offloading**

Penerapan TLS pada arsitektur multi-container memisahkan zona enkripsi publik dengan zona komunikasi backend. Pemetaan konsepnya: **proteksi private key**, **standar sertifikat TLS**, **terminasi reverse proxy**, dan **TLS offloading ke backend**. Keempat mekanisme tersebut dijelaskan berikut:

1. **Proteksi Private Key** diwujudkan dengan menyimpan berkas kunci privat (`lab.key`) pada direktori host dengan hak akses ketat `chmod 600`. Pengaturan ini membatasi hak baca dan tulis hanya kepada pemilik berkas, yaitu akun pengguna yang menjalankan praktikum. Kunci privat kemudian dipasang ke container Nginx melalui bind mount dengan atribut _read-only_ (`:ro`), serta tidak disertakan ke dalam Docker image maupun repository Git.
2. **Standar Sertifikat TLS** diterapkan menggunakan sertifikat laboratorium dengan kunci RSA 2048-bit dan ekstensi _Subject Alternative Name_ (SAN) untuk domain `localhost` serta IP `127.0.0.1`. Konfigurasi Nginx membatasi negosiasi hanya pada protokol TLSv1.2 dan TLSv1.3, sehingga protokol lawas tidak digunakan.
3. **Terminasi Reverse Proxy** memusatkan beban dekripsi data HTTPS pada Nginx di port 8443. Nginx menyuntikkan header keamanan pada respons serta mengalihkan permintaan HTTP dari port 8080 menuju port 8443 melalui kode status 301.
4. **TLS Offloading ke Backend** meneruskan data yang telah didekripsi oleh Nginx menuju service origin Apache pada port 80 dan service Flask pada port 5000. Komunikasi internal berlangsung melalui HTTP biasa di dalam jaringan privat `web-net`, sehingga beban dekripsi pada backend berkurang dan paparan langsung ke jaringan publik dapat dihindari.


## **2.3 Peta Konsep: Cara Kerja Reverse Proxy, Routing, dan Filter Keamanan**

Reverse proxy berperan sebagai pemeriksa lalu lintas dan pelindung integritas backend sebelum permintaan diteruskan ke layanan internal. Pemetaan konsepnya: **gerbang akses client**, **filter keamanan dan header**, **routing upstream**, dan **penanganan status HTTP**. Keempat aspek tersebut dijelaskan berikut:

1. **Gerbang Akses Client** memposisikan reverse proxy sebagai _Single Point of Ingress_. Hanya Nginx yang memetakan port ke host (`127.0.0.1:8080` dan `127.0.0.1:8443`). Container backend (Apache dan Flask) tidak mempublikasikan port ke antarmuka host publik, sehingga akses langsung dari luar host dibatasi melalui proxy.
2. **Filter Keamanan dan Header** mencakup penanganan URI yang masuk; secara konseptual, normalisasi terhadap pola seperti `/../` dan `//` menjadi bagian dari peran lapisan proxy. Pada praktikum ini, perlindungan yang diterapkan berupa penyuntikan header identitas klien (`Host`, `X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto: https`) agar backend mengenali asal permintaan, disertai pencatatan aktivitas pada access log persisten.
3. **Location Routing Upstream** memetakan URI path ke backend yang sesuai melalui nama service pada jaringan internal Docker. Permintaan root (`/`) diarahkan ke upstream `apache_backend` (Apache HTTP Server port 80), sedangkan permintaan API (`/api/`) diarahkan ke upstream `flask_backend` (Gunicorn Flask port 5000) yang berstatus _healthy_.
4. **Penanganan Status HTTP** mengikuti perilaku standar proxy. Status **200 OK** dikembalikan ketika permintaan valid berhasil disajikan oleh backend, dan status **301 Moved Permanently** diterbitkan saat mengalihkan HTTP port 8080 ke HTTPS port 8443; kedua kondisi tersebut teramati pada pengujian. Status **400 Bad Request**, **404 Not Found**, dan **502 Bad Gateway** merupakan respons untuk permintaan tidak valid atau backend yang tidak dapat dihubungi; ketiga kondisi ini tidak diuji secara terpisah pada praktikum ini.


## BAB III — PELAKSANAAN PRAKTIKUM

## **3.1 Persiapan dan Langkah Kerja**

Praktikum ini disusun dalam satu direktori kerja terpadu `~/docker-lab/bab-4` dengan struktur sebagai berikut:

```text
bab-4/
├── compose.yaml
├── nginx/conf/default.conf
├── apache/sites/index.html
├── app/Dockerfile
├── app/requirements.txt
├── app/app.py
├── certs/lab.crt
├── certs/lab.key
└── logs/nginx/
```

Perintah utama yang dijalankan:

```bash
# 1. Pembuatan direktori dan sertifikat TLS
mkdir -p ~/docker-lab/bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}
cd ~/docker-lab/bab-4

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key \
  -out certs/lab.crt \
  -subj "/CN=localhost/O=DevSecOps Docker Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

chmod 600 certs/lab.key
chmod 644 certs/lab.crt

# 2. Validasi dan eksekusi stack
find . -maxdepth 3 -type f | sort
docker compose config
docker compose up -d --build
docker compose ps

# 3. Pengujian akses dan protokol
curl -I http://localhost:8080/
curl -k -i https://localhost:8443/
curl -k https://localhost:8443/api/
curl -k -i https://localhost:8443/api/health
openssl s_client -connect localhost:8443 -servername localhost -brief </dev/null
```


## **3.2 Dokumentasi Praktikum**

1. Pembuatan struktur direktori praktikum `bab-4`  
   ![][image2]
2. Pembuatan sertifikat TLS laboratorium dan proteksi izin berkas kunci  
   ![][image3]
3. Konfigurasi multi-container pada file `compose.yaml`  
   ![][image4]
4. Konfigurasi reverse proxy, SSL termination, dan routing pada `nginx/conf/default.conf`  
   ![][image5]
5. Berkas halaman statis `apache/sites/index.html`  
   ![][image6]
6. Konfigurasi aplikasi backend Flask (`requirements.txt`, `app.py`, `Dockerfile`)  
   ![][image7]
7. Validasi struktur file proyek dan daftar service (`docker compose config --services`)  
   ![][image8]
8. Validasi sintaks konfigurasi Docker Compose (`docker compose config`)  
   ![][image9]
9. Build image Flask dan eksekusi stack container (`docker compose up -d --build`)  
   ![][image10]
10. Verifikasi status operasional container dan healthcheck (`docker compose ps`)  
    ![][image11]
11. Pengujian pengalihan HTTP port 8080 ke HTTPS 8443 (Redirect 301)  
    ![][image12]
12. Pengujian akses layanan statis Apache melalui Nginx HTTPS port 8443  
    ![][image13]
13. Pengujian routing endpoint API Flask dan healthcheck  
    ![][image14]
14. Validasi handshake dan negosiasi protokol TLS (`openssl s_client -brief`)  
    ![][image15]
15. Pengujian akses jaringan privat internal (`web-net`) dari container proxy  
    ![][image16]
16. Pemeriksaan konfigurasi isolasi jaringan Docker Compose (`docker network inspect`)  
    ![][image17]
17. Pemeriksaan persistensi access log dan error log Nginx pada storage host  
    ![][image18]
18. Penghentian stack container dan pembersihan jaringan (`docker compose down`)  
    ![][image19]


## **3.3 Verifikasi dan Skenario Pengujian**

Berikut adalah matriks pengujian dan verifikasi kriteria keberhasilan praktikum Bab 4:

- [x] **Validasi konfigurasi `docker compose config` bebas dari kesalahan sintaks**  
       Hasil verifikasi menunjukkan bahwa seluruh service (`proxy`, `apache-web`, `flask-app`), dependensi startup, pemetaan volume read-only, dan jaringan privat `web-net` terkonfigurasi dengan benar.  
       ![][image9]

- [x] **Service backend `flask-app` mencapai status `healthy`**  
       Hasil pengujian memvalidasi bahwa probe healthcheck otomatis melalui library urllib pada endpoint internal `/health` berhasil merespon dalam batas interval 5 detik.  
       ![][image11]

- [x] **Permintaan HTTP port 8080 dialihkan ke HTTPS port 8443 (Redirect 301)**  
       Hasil pengujian mengonfirmasi Nginx mengembalikan respon `HTTP/1.1 301 Moved Permanently` beserta header pengalihan `Location: https://localhost:8443/`.  
       ![][image12]


- [x] **Layanan dokumen statis Apache berhasil disajikan melalui HTTPS port 8443**  
       Hasil pengujian menunjukkan Nginx berhasil mendekripsi paket data client dan meneruskannya ke container Apache untuk menampilkan halaman web `index.html`.  
       ![][image13]

- [x] **Endpoint API `/api/` mengembalikan respon JSON dari backend Flask**  
       Hasil pengujian menunjukkan permintaan API diteruskan ke service Flask yang dijalankan Gunicorn, dengan respon JSON memuat nilai `forwarded_proto` sebesar `https` yang berasal dari header `X-Forwarded-Proto`.  
       ![][image14]

- [x] **Negosiasi protokol TLSv1.2 atau TLSv1.3 berhasil terbentuk**  
       Hasil pengujian via `openssl s_client -brief` mengonfirmasi jabat tangan kriptografi berjalan menggunakan cipher suite `TLS_AES_256_GCM_SHA384` pada protokol `TLSv1.3`.  
       ![][image15]


- [x] **Service backend Apache dan Flask terisolasi tanpa published port ke host**  
       Hasil pengujian membuktikan hanya container `proxy` yang memetakan port ke host (`8080` dan `8443`), sementara backend hanya dapat dijangkau dari jaringan internal `web-net`.  
       ![][image16]

- [x] **Aktivitas request client tercatat secara persisten pada access log Nginx**  
       Hasil pemeriksaan direktori `./logs/nginx/` pada storage host memastikan berkas `access.log` mencatat riwayat method, path, IP, kode status, dan waktu akses secara utuh.  
       ![][image18]


## BAB IV — HASIL DAN PEMBAHASAN

## **4.1 Analisis Hasil**

Praktikum Web Service Container menunjukkan bahwa kombinasi Nginx dan Apache menghasilkan arsitektur dengan pembagian peran yang jelas antara gerbang depan dan origin server. Nginx bertindak sebagai _reverse proxy_ yang menangani terminasi koneksi HTTPS klien pada port 8443. Pengalihan dari HTTP port 8080 ke HTTPS port 8443 memastikan setiap permintaan yang masuk melalui port 8080 diarahkan ke port 8443, sehingga lalu lintas aplikasi setelah pengalihan disampaikan melalui koneksi terenkripsi.

Pada sisi backend, pemisahan peran berjalan sesuai konfigurasi. Apache HTTP Server melayani permintaan dokumen statis pada path `/`, sementara Flask melayani permintaan data dinamis pada path `/api/`. Mekanisme _TLS offloading_ menempatkan beban dekripsi pada Nginx sehingga backend dapat memproses permintaan melalui HTTP biasa; komunikasi antar-container dibatasi dalam jaringan bridge privat `web-net`.

## **4.2 Analisis Ancaman (Threat Modeling)**

| Aset                                          | Ancaman                                   | Jalur Serangan                                                                                 | Dampak Bisnis                                                                                    |
| --------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Private Key TLS (`lab.key`)**               | Kunci privat bocor atau dicuri            | Disimpan dalam image Docker publik, di-commit ke Git, atau izin berkas terlalu longgar di host | Penyerang dapat melakukan _Man-in-the-Middle_ (MitM) dan mendekripsi seluruh data rahasia client |
| **Service Backend Internal (Flask & Apache)** | Akses langsung tanpa melalui filter proxy | Port 80 atau 5000 dipublikasikan ke host interface (`0.0.0.0`)                                 | Penyerang dapat melewati filter keamanan proxy dan mengeksploitasi celah internal backend        |
| **Filesystem Host**                           | Modifikasi file konfigurasi host          | Container berjalan sebagai root dan me-mount file konfigurasi tanpa opsi _read-only_           | Penyerang merusak file host atau menanamkan konfigurasi berbahaya                                |

Mitigasi yang diterapkan pada praktikum ini mencakup pengaturan izin berkas kunci privat `chmod 600` di host dan me-mount secara `:ro`, meniadakan published port pada seluruh backend internal, serta menjalankan proses backend Flask menggunakan user non-root (`UID 10001`).

## **4.3 Analisis Masalah dan Solusi (Troubleshooting)**

Dalam implementasi multi-container, kendala yang dapat terjadi adalah kemunculan respons `502 Bad Gateway` pada Nginx ketika backend belum siap menerima permintaan.

Diagnosis terhadap kondisi tersebut dapat dilakukan dengan memeriksa log proxy melalui `docker compose logs proxy` dan log backend melalui `docker compose logs flask-app`. Kondisi ini dapat muncul apabila Nginx meneruskan permintaan sebelum worker Gunicorn selesai mengikat port 5000.

Langkah perbaikan yang diterapkan pada praktikum ini adalah menambahkan konfigurasi `healthcheck` pada service `flask-app` di `compose.yaml` menggunakan pustaka internal Python (`urllib.request`), serta menambahkan kondisi `depends_on: { flask-app: { condition: service_healthy } }` pada service `proxy`.

## **4.4 Analisis Keamanan dan Rekomendasi Produksi**

1. **Penggunaan Sertifikat Resmi dari CA Terpercaya** menggantikan sertifikat self-signed pada lingkungan produksi dengan sertifikat yang diterbitkan oleh CA resmi seperti Let's Encrypt melalui Certbot yang diperbarui secara otomatis.
2. **Penerapan Header Keamanan Komprehensif** melengkapi konfigurasi dengan `Strict-Transport-Security` (HSTS) dan `Content-Security-Policy` (CSP) untuk memitigasi serangan downgrade HTTP dan manipulasi skrip.
3. **Pengelolaan Secret Terpadu** memanfaatkan Docker Secrets atau HashiCorp Vault guna mendistribusikan sertifikat dan kredensial API secara aman saat runtime tanpa meninggalkan jejak pada filesystem host.

## **4.5 Evaluasi dan Latihan Mandiri**

**1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**  
Pemisahan fungsi diperlukan karena reverse proxy dirancang untuk menangani I/O jaringan, routing trafik, terminasi TLS, dan caching. Menggabungkan logika bisnis aplikasi ke dalam proxy melanggar prinsip _Separation of Concerns_, membebani proses _event loop_, memperbesar bidang serangan (_attack surface_), dan mempersulit skalabilitas independen antarlayanan.

**2. Apa perbedaan TLS termination dan end-to-end TLS?**  
Pada mekanisme _TLS termination_, paket data dienkripsi antara klien dan reverse proxy, lalu didekripsi di proxy dan diteruskan ke backend sebagai HTTP biasa di dalam jaringan privat. Pada _end-to-end TLS_, enkripsi dipertahankan dari klien hingga ke container backend tujuan, sehingga perlindungan enkripsi mencapai backend pada lingkungan _zero-trust_ dengan konsekuensi timbulnya beban komputasi enkripsi ganda pada setiap service backend.

**3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**  
Isolasi dilakukan dengan tidak menyertakan blok pemetaan `ports` pada service backend di file `compose.yaml`, melainkan hanya menghubungkannya ke jaringan bridge privat (`networks: [web-net]`). Dengan cara ini, port backend hanya dapat dijangkau oleh container lain yang berada di dalam jaringan yang sama.

**4. Apa konsekuensi menyimpan private key TLS di bind mount?**  
Konsekuensinya adalah tingkat keamanan kunci privat sangat bergantung pada konfigurasi hak akses filesystem host. Apabila izin berkas di host terlalu longgar, pengguna lain di host dapat membacanya. Kunci harus diberi izin ketat `chmod 600` di host dan dipasang dengan opsi `:ro` (_read-only_) ke container agar tidak dapat dimodifikasi dari dalam container.

**5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.**  
Log Nginx secara default menggunakan format _combined_ yang ringkas dan memuat informasi waktu, alamat IP klien, method, URI, status HTTP, jumlah bytes, referrer, serta agen pengguna, sehingga efektif untuk audit akses dan analisis trafik. Sementara itu, log Apache memisahkan _access log_ dan _error log_ dengan rincian level keparahan (sebagai ilustrasi, `[mpm_event:notice]` atau `[core:warn]`) yang berguna untuk menelusuri modul internal dan status siklus hidup thread server.


## BAB V — KESIMPULAN

Berdasarkan praktikum yang telah dilaksanakan pada Bab 4, dapat diambil beberapa kesimpulan:

1. Perbedaan arsitektur antara Apache (MPM process/thread) dan Nginx (asynchronous event-driven dengan arsitektur worker) menjadikan kombinasi keduanya saling melengkapi: Nginx bertindak sebagai reverse proxy dan terminator TLS, sedangkan Apache berfungsi sebagai origin server konten statis.
2. Konfigurasi Nginx Reverse Proxy berhasil mengarahkan trafik klien berdasarkan path URL (`/` ke Apache HTTP Server dan `/api/` ke backend Flask Python) dengan tetap menyuntikkan header identitas asli klien (`X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto`).
3. Mekanisme TLS Termination dan TLS Offloading berhasil diterapkan, di mana komunikasi publik dienkripsi menggunakan protokol TLSv1.3 pada port 8443, sedangkan komunikasi internal antar-container berlangsung melalui jaringan bridge privat `web-net`.
4. Seluruh kriteria verifikasi pada checklist telah terpenuhi dan didokumentasikan melalui tangkapan layar terminal, menunjukkan bahwa stack multi-container berjalan sesuai dengan konfigurasi yang direncanakan.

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
[image15]: images/image15.png
[image16]: images/image16.png
[image17]: images/image17.png
[image18]: images/image18.png
[image19]: images/image19.png

# 🩸 Smart Blood Link

**Smart Blood Link** adalah aplikasi web sistem manajemen stok, distribusi, dan jaringan donor darah berbasis *cloud* yang menghubungkan **Admin PMI**, **Rumah Sakit**, dan **Pendonor Siaga** dalam satu ekosistem waktu nyata (*real-time*).

🔗 **Link Aplikasi Live:** `https://kurakuraninja-67.github.io/smart-blood-link/`  

---

## 1. Masalah (Problem Statement)
Dalam kondisi darurat medis, kecepatan pemenuhan kebutuhan kantong darah sangat menentukan keselamatan pasien. Namun, proses koordinasi konvensional masih menghadapi beberapa kendala utama:
1. **Keterbatasan visibilitas stok darah:** Rumah sakit sering kesulitan mengetahui ketersediaan golongan darah tertentu (`A`, `B`, `AB`, `O`) di unit PMI atau rumah sakit terdekat secara langsung.
2. **Pemilihan sumber distribusi yang belum optimal:** Tanpa perhitungan jarak jaringan, permintaan darah berisiko dikirim dari lokasi yang jauh sehingga memakan waktu tempuh lebih lama.
3. **Antrean permintaan tidak terprioritaskan:** Permintaan darah darurat (*kritis*) dan permintaan rutin belum tersusun otomatis berdasarkan tingkat urgensi.
4. **Mobilisasi pendonor cadangan lambat:** Ketika stok menipis, pencarian pendonor siaga yang sesuai golongan darah dan lokasi terdekat masih dilakukan secara manual.

---

## 2. Tujuan (Objectives)
1. Menyediakan platform terpadu untuk memantau ketersediaan stok darah per golongan maupun per hierarki wilayah secara *real-time*.
2. Mempercepat pencarian sumber darah terdekat dan rute pengiriman terpendek antara PMI dan Rumah Sakit.
3. Mengotomatisasi pengelolaan antrean permintaan darah berdasarkan tingkat urgensi (*Kritis*, *Mendesak*, *Biasa*).
4. Mempermudah pendonor mendaftarkan diri sebagai pendonor siaga dan melihat permintaan darah yang cocok dengan golongan darahnya.

---

## 3. Solusi (Solution)
**Smart Blood Link** hadir sebagai aplikasi web responsif (*Single-Page Web Application*) yang terintegrasi langsung dengan database *cloud* **Supabase (PostgreSQL)** dan di-hosting melalui **GitHub Pages**. Fitur utama berdasarkan peran pengguna meliputi:
- **Panel Admin PMI:** Memantau total stok darah jaringan, menambah stok darah baru, memproses antrean permintaan dari prioritas tertinggi, mengelola daftar pendonor, serta membatalkan riwayat aktivitas terakhir (*undo*).
- **Panel Rumah Sakit:** Mencari sumber darah terdekat di peta jaringan interaktif, menghitung jarak tempuh terpendek, dan mengajukan permintaan stok darah sesuai tingkat kebutuhan.
- **Panel Pendonor:** Mendaftar sebagai pendonor siaga berdasarkan lokasi dan golongan darah, serta memantau daftar permintaan darurat yang membutuhkan golongan darah tersebut.

---

## 4. Cara Menjalankan Aplikasi

### A. Menjalankan Secara Online (Direkomendasikan)
1. Buka tautan website yang di-hosting pada **GitHub Pages** melalui browser di perangkat komputer maupun ponsel.
2. Masuk (*Login*) menggunakan salah satu akun uji coba di bawah ini, atau klik **Belum punya akun? Daftar** untuk membuat akun baru.

### B. Menjalankan Secara Lokal di Komputer
1. Unduh file `index.html` dari repository ini.
2. Klik kanan pada file `index.html` > pilih **Open with** > pilih browser (**Google Chrome**, **Microsoft Edge**, atau **Firefox**).
3. Pastikan perangkat terhubung ke internet agar aplikasi dapat memuat data dari server **Supabase**.

### C. Akun Uji Coba (Demo Accounts)
| Peran (Role) | Email | Kata Sandi | Hak Akses Utama |
| :--- | :--- | :--- | :--- |
| **Admin PMI** | `admin@bloodlink.id` | `admin123` | Proses antrean, tambah stok, hapus pendonor |
| **Rumah Sakit** | `rs@bloodlink.id` | `rs123` | Cari rute terdekat, ajukan permintaan darah |
| **Pendonor** | `donor@bloodlink.id` | `donor123` | Daftar pendonor siaga, lihat kebutuhan darah |

---

## 5. Penjelasan Struktur Data

Aplikasi ini menggabungkan **struktur data basis data relasional (PostgreSQL/Supabase)** untuk penyimpanan persisten dan **struktur data algoritmik di sisi klien (JavaScript)** untuk pemrosesan jaringan dan prioritas.

### A. Struktur Tabel Database (Supabase)
1. **`users` (Tabel Akun Pengguna)**
   - `id` (`int4`, Primary Key): Identitas unik pengguna.
   - `name` (`text`): Nama lengkap pengguna atau instansi rumah sakit.
   - `email` (`text`): Alamat email untuk autentikasi masuk.
   - `password` (`text`): Kata sandi akun pengguna.
   - `role` (`text`): Peran akses sistem (`admin`, `hospital`, atau `donor`).
   - `photo` (`text`): Data avatar atau foto profil pengguna (format Base64/URL).

2. **`nodes` (Tabel Titik Lokasi / Graph Vertices)**
   - `id` (`int4`, Primary Key): Identitas unik lokasi PMI atau Rumah Sakit.
   - `name` (`text`): Nama unit PMI atau Rumah Sakit.
   - `type` (`text`): Jenis fasilitas (`PMI` atau `RS`).
   - `x`, `y` (`numeric`): Koordinat posisi titik pada kanvas peta jaringan SVG.
   - `region` (`text`): Jalur hierarki wilayah (contoh: `Jawa Timur > Kota Surabaya`).
   - `stock` (`jsonb`): Objek key-value jumlah kantong per golongan darah, contoh: `{"A": 12, "B": 8, "AB": 4, "O": 15}`.

3. **`edges` (Tabel Jalur Penghubung / Graph Edges)**
   - `id` (`int4`, Primary Key): Identitas unik jalur.
   - `a`, `b` (`int4`, Foreign Key ke `nodes.id`): Dua titik lokasi yang saling terhubung.
   - `km` (`numeric`): Bobot jarak antar titik dalam satuan kilometer (`km`).

4. **`requests` (Tabel Antrean Permintaan Darah)**
   - `id` (`int4`, Primary Key): Nomor tiket permintaan.
   - `user_id` (`int4`, Foreign Key ke `users.id`): Pemohon (Rumah Sakit).
   - `node_id` (`int4`, Foreign Key ke `nodes.id`): Lokasi tujuan pengiriman darah.
   - `blood` (`text`): Golongan darah yang dibutuhkan (`A`, `B`, `AB`, `O`).
   - `units` (`int4`): Jumlah kantong darah yang diminta.
   - `urgency` (`int4`): Tingkat prioritas (`0` = Kritis, `1` = Mendesak, `2` = Biasa).
   - `status` (`text`): Status permintaan (`pending` atau `fulfilled`).

5. **`donors` (Tabel Pendonor Siaga)**
   - `id` (`int4`, Primary Key): Identitas unik pendonor.
   - `user_id` (`int4`, Foreign Key ke `users.id`): Relasi ke akun pendonor.
   - `node_id` (`int4`, Foreign Key ke `nodes.id`): Lokasi PMI/RS terdekat dari pendonor.
   - `blood` (`text`): Golongan darah pendonor.

6. **`history` (Tabel Log Riwayat Aktivitas)**
   - `id` (`int4`, Primary Key): Urutan kronologis aktivitas.
   - `label` (`text`): Deskripsi aktivitas yang tercatat di sistem.

### B. Struktur Data Algoritmik & Pemrosesan Logika
- **Weighted Undirected Graph & Algoritma Dijkstra:** Titik fasilitas (`nodes`) dan jalur jarak (`edges`) direpresentasikan sebagai *graph* berbobot. Saat pengguna mencari stok darah, algoritma **Dijkstra** menelusuri jalur dengan akumulasi jarak (`km`) terpendek menuju titik yang memiliki stok mencukupi.
- **Priority Queue (Antrean Berprioritas):** Daftar permintaan (`requests`) diurutkan secara bertingkat berdasarkan nilai `urgency` terkecil terlebih dahulu (`0: Kritis` → `1: Mendesak` → `2: Biasa`), kemudian berdasarkan urutan waktu masuk (`id` ascending / FIFO).
- **N-ary Tree (Pohon Hierarki Wilayah):** String atribut `region` dipecah menjadi struktur pohon bertingkat (*Provinsi → Kota/Kabupaten*) untuk mengakumulasi total stok darah di setiap tingkatan wilayah secara rekursif.
- **Stack (LIFO) pada Riwayat Aktivitas:** Pencatatan log (`history`) menampilkan aktivitas terbaru di posisi teratas dan mendukung pembatalan aktivitas terakhir secara berurutan.

🌐 **Bahasa:**

[English](README.md) | Bahasa Indonesia

# Memory Matching Card Game - Game Desktop Java Swing dengan MySQL

**Memory Matching Card Game** adalah aplikasi desktop Java Swing yang dibangun menggunakan Apache NetBeans dan MySQL (JDBC), menggabungkan permainan klasik mencocokkan pasangan kartu dalam tiga tingkat kesulitan dengan autentikasi pengguna SHA-256, leaderboard Top 10 yang dapat difilter, aset kartu PNG kustom, serta dashboard admin berbasis peran.

---

## Daftar Isi

- [Ringkasan & Fitur Utama](#ringkasan--fitur-utama)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Proyek](#struktur-proyek)
- [Persyaratan](#persyaratan)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Konfigurasi Database](#konfigurasi-database)
- [Pengaturan Database](#pengaturan-database)
- [Kustomisasi Aset Kartu](#kustomisasi-aset-kartu)
- [Catatan Keamanan](#catatan-keamanan)

---

## Ringkasan & Fitur Utama

- **Autentikasi Pengguna & Routing Berbasis Peran:** Mendukung registrasi dan login pengguna (`LoginForm`) yang terhubung ke MySQL dengan hashing kata sandi SHA-256 (`PasswordUtil`). Akun baru yang terdaftar otomatis mendapat peran `user` (minimal 4 karakter kata sandi, validasi username duplikat), sedangkan akun `admin` langsung diarahkan ke `AdminDashboard`.
- **Manajemen Sesi In-Memory:** Menyimpan data pengguna yang sedang login menggunakan singleton thread-safe (`SessionManager`) dan membersihkan sesi saat logout atau keluar dari aplikasi.
- **Tiga Tingkat Kesulitan Grid:** Pemain memilih tingkat kesulitan dari `MainMenu` sebelum memulai permainan:
  - **Easy:** Grid `4x4` (16 kartu / 8 pasangan)
  - **Medium:** Grid `4x6` (24 kartu / 12 pasangan)
  - **Hard:** Grid `6x6` (36 kartu / 18 pasangan)
- **Gameplay Memori Berwaktu & Penilaian Skor:** Setiap ronde diawali **preview kartu terbuka selama 3 detik** (`3000 ms`) sebelum kartu ditutup dan timer berjalan (`MM:SS`). Setiap pasangan yang cocok menambah **+100 poin**, pasangan yang tidak cocok tetap terbuka selama **800 ms** sebelum tertutup kembali, dan kemenangan otomatis menyimpan skor, durasi, serta tingkat kesulitan ke tabel `play_history`.
- **Tata Letak Kartu Persegi Responsif:** Menggunakan layout manager kustom `SquareCardGridLayout` untuk memusatkan papan permainan dan menyesuaikan ukuran tombol kartu secara proporsional saat jendela diubah ukurannya.
- **Kartu PNG Kustom dengan Auto-Fallback:** Memuat gambar PNG sisi depan dan belakang dari `assets/cards/front/` dan `assets/cards/back/card_back.png`. Secara otomatis membuat 18 gambar PNG sampel bernomor dan gambar belakang `?` jika folder kosong, serta menggunakan fallback simbol huruf (`A`–`R`) dan `❓` apabila gambar tidak tersedia.
- **Leaderboard Top 10:** Menampilkan 10 hasil permainan terbaik (`LeaderboardForm`) dengan filter `All`, `Easy`, `Medium`, atau `Hard`, diurutkan berdasarkan skor tertinggi, durasi tercepat, dan waktu bermain terbaru.
- **Dashboard Admin:** Menyediakan pengelolaan pengguna lengkap (`CREATE`, `UPDATE`, `DELETE` dengan pilihan peran `admin`/`user`) serta pengelolaan seluruh riwayat permainan beserta fitur hapus data (`AdminDashboard`).

---

## Teknologi yang Digunakan

| Lapisan | Teknologi |
| :--- | :--- |
| Bahasa & Runtime | Java SE 8 (`javac.source=1.8`, `javac.target=1.8`, UTF-8) |
| Antarmuka Desktop | Java Swing (`javax.swing.*`), Nimbus Look & Feel, NetBeans GUI Builder (`.form`) |
| Database | MySQL / MariaDB (`InnoDB`, `utf8mb4_general_ci`) |
| Driver Database | MySQL Connector/J `9.6.0` (`com.mysql.cj.jdbc.Driver`) |
| Build & IDE | Apache Ant (`build.xml`), Apache NetBeans (`nbproject/`) |
| Hashing Kata Sandi | Java `MessageDigest` (`SHA-256`, encoding hex UTF-8) |

---

## Struktur Proyek

```text
memory-matching-card-game-main/
├── assets/
│   └── cards/
│       ├── back/
│       │   └── card_back.png                       # Gambar PNG sisi belakang kartu
│       └── front/
│           └── card_01.png ... card_08.png         # Gambar PNG sisi depan kartu (8 desain bawaan)
├── dist/
│   ├── lib/
│   │   └── mysql-connector-j-9.6.0.jar             # Driver JDBC MySQL bawaan
│   ├── memory-matching-card-game.jar               # File JAR siap dijalankan
│   └── README.TXT                                  # Catatan output build otomatis dari NetBeans
├── nbproject/
│   ├── build-impl.xml                              # Implementasi build Ant dari NetBeans
│   ├── project.properties                          # Metadata proyek, target Java 8, konfigurasi classpath
│   └── project.xml                                 # Definisi proyek NetBeans
├── sql/
│   └── memorycard_game.sql                         # Dump skema MySQL (tabel users & play_history)
├── src/
│   └── memorymatchingcardgame/
│       ├── AdminDashboard.java (.form)             # UI Admin untuk CRUD pengguna dan hapus riwayat main
│       ├── ConnectionHelper.java                   # Singleton helper koneksi JDBC MySQL
│       ├── GameForm.java (.form)                   # Logika utama permainan, timer, dan skor
│       ├── LeaderboardForm.java (.form)            # Leaderboard Top 10 dengan filter tingkat kesulitan
│       ├── LoginForm.java (.form)                  # Entrypoint utama: jendela login & registrasi
│       ├── MainMenu.java (.form)                   # Menu utama pemain: pilih level, leaderboard, logout
│       ├── dao/
│       │   ├── PlayHistoryDAO.java                 # Operasi SQL untuk skor, Top 10, dan riwayat
│       │   └── UserDAO.java                        # Operasi SQL untuk autentikasi dan CRUD pengguna
│       ├── model/
│       │   ├── LeaderboardEntry.java               # Model satu baris data leaderboard
│       │   ├── PlayHistory.java                    # Model entitas riwayat permainan
│       │   ├── SessionManager.java                 # Singleton penyimpan sesi login in-memory
│       │   └── User.java                           # Model entitas pengguna
│       └── util/
│           ├── CardImageConfig.java                # Loader, penskalaan, dan generator sampel PNG kartu
│           └── PasswordUtil.java                   # Utilitas hashing dan verifikasi SHA-256
├── build.xml                                       # Skrip utama build Apache Ant
├── manifest.mf                                     # Template manifest JAR
├── README.md                                       # Dokumentasi Bahasa Inggris
└── README-ID.md                                    # Dokumentasi Bahasa Indonesia
```

---

## Persyaratan

- **Java Development Kit (JDK) 8 atau lebih baru** (proyek dikompilasi dengan target Java `1.8`).
- **MySQL 8+ atau MariaDB 10.4+** (misalnya melalui XAMPP, Laragon, atau server MySQL mandiri) yang berjalan lokal di port `3306`.
- **Apache NetBeans** *(Opsional — direkomendasikan untuk mengedit layout GUI `.form` dan build dengan Ant)*.
- **phpMyAdmin atau `mysql` CLI** *(Opsional — untuk mengimpor `sql/memorycard_game.sql`)*.

---

## Menjalankan Secara Lokal

1. **Jalankan layanan MySQL dan impor skema database** mengikuti langkah pada bagian [Pengaturan Database](#pengaturan-database) di bawah.
2. **Periksa kredensial database** di `src/memorymatchingcardgame/ConnectionHelper.java` apabila server MySQL lokal Anda menggunakan host, port, username, atau password berbeda (default: `localhost:3306`, database `memorycard_game`, user `root`, password kosong).
3. **Jalankan file JAR bawaan dari direktori root repositori** agar path relatif `assets/cards/` terbaca dengan benar:

   ```bash
   # macOS / Linux (Bash)
   java -jar dist/memory-matching-card-game.jar

   # Windows (PowerShell)
   java -jar .\dist\memory-matching-card-game.jar
   ```

   > **Penting:** Jalankan JAR dari **direktori root proyek**, bukan dari dalam folder `dist/`. Menjalankan dari dalam `dist/` membuat `CardImageConfig` tidak menemukan folder `assets/cards/` di root dan malah membuat gambar sampel bernomor di `dist/assets/cards/`.

4. **Build dan jalankan di Apache NetBeans *(Opsional — wajib dilakukan setelah mengubah kode Java)*:**
   - Buka folder proyek di NetBeans (`File -> Open Project`).
   - Perbarui referensi library JDBC bawaan: klik kanan proyek -> **Properties -> Libraries -> Classpath**, hapus referensi path lokal lama untuk `mysql-connector-j-9.6.0.jar`, lalu tambahkan `dist/lib/mysql-connector-j-9.6.0.jar` dari repositori ini.
   - Klik **Clean and Build**, lalu **Run** (main class: `memorymatchingcardgame.LoginForm`).

5. **Kompilasi dan jalankan manual melalui CLI *(Opsional)*:**

   ```bash
   # macOS / Linux (Bash)
   javac -encoding UTF-8 -cp "dist/lib/mysql-connector-j-9.6.0.jar" -d build/classes $(find src -name "*.java")
   java -cp "build/classes:dist/lib/mysql-connector-j-9.6.0.jar" memorymatchingcardgame.LoginForm

   # Windows (PowerShell)
   $files = Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName }
   javac -encoding UTF-8 -cp "dist\lib\mysql-connector-j-9.6.0.jar" -d build\classes $files
   java -cp "build\classes;dist\lib\mysql-connector-j-9.6.0.jar" memorymatchingcardgame.LoginForm
   ```

6. **Login atau daftar akun:** Aplikasi akan membuka `LoginForm`. Daftarkan akun pemain baru (minimal 4 karakter kata sandi) untuk masuk ke `MainMenu`, atau login dengan akun `admin` untuk membuka `AdminDashboard`.

---

## Konfigurasi Database

Proyek ini tidak memuat file `.env` maupun variabel lingkungan sistem. Seluruh parameter koneksi database didefinisikan sebagai konstanta statis di dalam `src/memorymatchingcardgame/ConnectionHelper.java`:

| Konstanta | Wajib | Deskripsi |
| :--- | :---: | :--- |
| `HOST` | Ya | Hostname server MySQL (default: `localhost`). |
| `PORT` | Ya | Port server MySQL (default: `3306`). |
| `DATABASE` | Ya | Nama skema target (default: `memorycard_game`). |
| `USER` | Ya | Username MySQL (default: `root`). |
| `PASSWORD` | Tidak | Kata sandi MySQL (default: `""` string kosong untuk instalasi lokal XAMPP/MariaDB). |
| `JDBC_URL` | Ya | Dibentuk otomatis dengan parameter `?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Jakarta`. |

Setelah mengubah konstanta apa pun di `ConnectionHelper.java`, lakukan kompilasi ulang sebelum menjalankan aplikasi.

---

## Pengaturan Database

File dump `sql/memorycard_game.sql` mendefinisikan dua tabel InnoDB (`users` dan `play_history` dengan foreign key cascading `fk_play_history_user`), indeks leaderboard, serta satu akun `admin` bawaan. Karena file SQL tersebut **tidak** menyertakan perintah `CREATE DATABASE`, buat database terlebih dahulu:

### Opsi A: Menggunakan `mysql` CLI

```bash
# macOS / Linux (Bash)
mysql -u root -e "CREATE DATABASE IF NOT EXISTS memorycard_game CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u root memorycard_game < sql/memorycard_game.sql

# Windows (PowerShell)
mysql -u root -e "CREATE DATABASE IF NOT EXISTS memorycard_game CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
Get-Content .\sql\memorycard_game.sql | mysql -u root memorycard_game
```

### Opsi B: Menggunakan phpMyAdmin

1. Buka phpMyAdmin dan buat database baru bernama `memorycard_game` (`utf8mb4_general_ci`).
2. Pilih database `memorycard_game`, buka tab **Import**, pilih file `sql/memorycard_game.sql`, lalu klik **Import**.

### Ringkasan Skema Database

- **`users`:** `id` (PK, `AUTO_INCREMENT`), `username` (`VARCHAR(100)`), `password` (`VARCHAR(100)`, hex SHA-256), `role` (`VARCHAR(10)`, `admin` atau `user`).
- **`play_history`:** `id` (PK, `AUTO_INCREMENT`), `user_id` (FK -> `users.id`, `ON DELETE CASCADE`), `score` (`INT`), `duration_seconds` (`INT`), `difficulty` (`ENUM('Easy','Medium','Hard')`), `played_at` (`TIMESTAMP`).

---

## Kustomisasi Aset Kartu

Gambar kartu dikelola oleh `CardImageConfig` menggunakan path relatif terhadap direktori kerja:

- **Gambar sisi depan:** Letakkan file `.png` di dalam `assets/cards/front/`. File akan diurutkan secara alfabetis berdasarkan nama file.
- **Gambar sisi belakang:** Ganti file `assets/cards/back/card_back.png` dengan file `.png` lain.
- **Catatan jumlah kartu:** Repositori ini menyertakan 8 desain depan (`card_01.png`–`card_08.png`), cukup untuk 8 pasangan unik pada mode **Easy** (`4x4`). Untuk mode **Medium** (12 pasangan) dan **Hard** (18 pasangan), `CardImageConfig` akan mengulang gambar PNG yang tersedia kecuali Anda menambahkan hingga 18 file `.png` unik ke dalam `assets/cards/front/`.

---

## Catatan Keamanan

- **Eksternalisasi kredensial database yang di-hardcode:** `ConnectionHelper.java` menyimpan `USER`, `PASSWORD`, dan `useSSL=false` langsung di dalam kode sumber untuk pengembangan lokal. Pindahkan kredensial ke variabel lingkungan atau file konfigurasi yang tidak di-commit serta aktifkan TLS/SSL sebelum terhubung ke database jarak jauh atau bersama.
- **Tingkatkan hashing kata sandi untuk produksi:** `PasswordUtil.java` menggunakan `SHA-256` tanpa salt yang rentan terhadap serangan brute-force offline dan rainbow table. Gunakan algoritma adaptif dengan salt (`bcrypt`, `PBKDF2`, atau `Argon2`) untuk deployment produksi.
- **Ganti kata sandi akun admin bawaan:** `sql/memorycard_game.sql` menyertakan akun `admin` bawaan untuk pengujian lokal. Segera ubah kata sandinya setelah mengimpor database.
- **Hindari double-hashing saat pembaruan pengguna di Admin Dashboard:** Mengklik baris di `AdminDashboard` akan mengisi kolom password dengan hash SHA-256 yang tersimpan, dan menekan `UPDATE` akan melakukan hash ulang melalui `PasswordUtil.hash()`. Selalu masukkan kata sandi plaintext baru saat memperbarui pengguna, atau ubah `UserDAO.updateUser()` agar melewati proses hash jika kata sandi tidak diubah.
- **Terapkan constraint unik username di SQL:** Pengecekan username duplikat hanya dilakukan di `LoginForm`, belum di `AdminDashboard` maupun pada skema SQL. Tambahkan constraint `UNIQUE` pada kolom `users.username` jika aplikasi digunakan di luar kebutuhan praktikum lokal.
- **Jangan commit file build dan konfigurasi lokal IDE:** Tambahkan file `.gitignore` yang mengecualikan `build/`, `dist/`, dan `nbproject/private/` agar path lokal mesin pengembang dan hasil kompilasi tidak ikut masuk ke repositori.
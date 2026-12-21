# WangunsariVerse - Kelas 3B

Game belajar 3D untuk **Kelas 3B SD Wangunsari** - Semester 2 (11 Januari - 4 Juni 2027).
Materi dibuka otomatis tiap pekan sesuai tanggal, tanpa perlu edit game tiap minggu.
Dikembangkan oleh **Pak Iman Ridwan**.

## Isi folder

| File / folder | Fungsi |
|---|---|
| `index.html` | Seluruh game (offline, tanpa server) |
| `paket/` | Jadwal pekan + materi & soal tiap pekan (bisa di-update tanpa menyentuh game) |
| `assets/` | Font, ikon, dan aset pendukung |
| `.nojekyll` | Penanda agar GitHub Pages tidak memproses ulang file |

Tidak ada login, tidak ada iklan, dan tidak ada tautan layanan eksternal di tampilan
siswa. Semua progres siswa disimpan di browser perangkat masing-masing
(`localStorage`). Papan peringkat kelas **sudah aktif** lewat backend kecil
gratis, jadi poin terlihat sama di semua HP.

## Cara upload ke GitHub Pages (lewat browser, tanpa Git)

1. Buat akun di https://github.com (gratis).
2. Klik **New repository**.
   - Repository name: `wangunsariverse`
   - Pilih **Public** (wajib untuk GitHub Pages gratis)
   - Klik **Create repository**.
3. Klik **uploading an existing file** (atau menu **Add file > Upload files**).
4. Seret **semua isi folder ini** ke halaman upload:
   `index.html`, folder `paket`, folder `assets`, `.nojekyll`, `README.md`.
   > Penting: `index.html` harus berada di paling atas repo, bukan di dalam sub-folder.
   > Folder `paket` juga harus di paling atas (berisi `index.json` dan `pekan-01.json`, dst.).
5. Klik **Commit changes**.
6. Buka **Settings > Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main** dan folder **/ (root)**
   - Klik **Save**.
7. Tunggu 1-2 menit, lalu buka:
   `https://NAMA-AKUN.github.io/wangunsariverse/`

Tempel link itu di website kelas / grup WhatsApp orang tua.

## Catatan penting untuk orang tua

- **Bisa dimainkan di rumah** lewat HP, tablet, atau laptop yang ada browsernya.
- **Butuh internet saat membuka link** (game diambil dari GitHub Pages).
  Setelah terbuka, game tetap berjalan walau koneksi putus di tengah jalan.
- **Progres & poin tersimpan di perangkat itu saja.** Jika anak bermain di HP berbeda,
  progres lokalnya terpisah. Jangan pakai mode Incognito/Private karena data akan hilang.
- **Papan peringkat kelas aktif** dan menyatukan poin semua siswa. Butuh internet
  saat mengirim/melihat poin; game tetap jalan walau koneksi putus.
- **Jangan hapus data browser** untuk situs ini, agar progres tidak hilang.
- Font memakai Google Fonts; jika offline, tampilan memakai font cadangan (tetap terbaca).

## Papan peringkat kelas lintas HP

Sudah terpasang dan aktif otomatis. Di `index.html` ada baris:

```js
window.ZV_RANK_API_DEFAULT="https://wangunsari-papan.pages.dev";
```

Backend-nya Cloudflare Pages + KV (gratis), kode kelas `K3B-PEKAN1`, dan hanya
menyimpan **nama, poin, level, waktu**. Poin yang disimpan adalah poin
tertinggi per nama, jadi menghapus progres di satu HP tidak menghapus poin di
papan kelas.

Kalau ingin mematikan papan kelas (mode lokal saja), kosongkan URL-nya:

```js
window.ZV_RANK_API_DEFAULT="";
```

Cara mengelola backend (deploy ulang, reset poin, ganti kode kelas) ada di
folder `wangunsariverse-leaderboard/README.md`.

## Materi 19 pekan yang terbuka otomatis

Semua materi semester 2 disiapkan sekarang, tetapi **terbuka bertahap sesuai tanggal**.
Siswa tidak perlu menunggu upload ulang tiap minggu.

| File | Isi |
|---|---|
| `paket/index.json` | Daftar 19 pekan: nomor, tanggal buka/tutup, tema, dan mapel apa saja |
| `paket/pekan-01.json` ... `pekan-19.json` | Materi + 10 soal untuk tiap mapel di pekan itu |

Semua 19 file sudah terisi lengkap: **1.230 soal** (16 pekan × 7 mapel × 10 soal,
ditambah pekan 4, 9, dan 10 yang mapelnya lebih sedikit sesuai jadwal).
Jadi tidak ada lagi pekan yang menunggu diisi.

Cara kerjanya:

- Game membaca `paket/index.json`, membandingkan dengan tanggal di HP, lalu memuat
  pekan yang sedang berjalan.
- Pekan yang **belum waktunya** tampil terkunci (🔒 beserta tanggal bukanya).
- Pekan yang **sudah lewat tetap terbuka** sebagai arsip, jadi anak yang sakit atau
  tertinggal tetap bisa mengejar.
- Setelah pekan dimuat sekali, materinya disimpan di HP (`localStorage`), sehingga
  tetap bisa dibuka walau internet mati.
- Progres disimpan **terpisah per pekan**, jadi gedung pekan baru tidak langsung
  dianggap selesai karena pekan lalu.

### Tombol "Semua pekan"

Ada di halaman depan dan di menu **▶ Main**. Isinya daftar 19 pekan, statusnya,
dan progres tiap pekan.

### Kunci guru (PIN)

Default PIN: **2468**. Fungsinya membuka pekan lebih awal (kalau jadwal kelas maju)
atau membuka semua pekan untuk latihan. PIN hanya berlaku di HP yang dipakai.

Mengganti PIN: cari baris ini di `index.html`, ganti angkanya, lalu upload ulang.

```js
var PIN_FALLBACK="2468";
```

Cara cepat untuk guru (tanpa PIN, cukup tambahkan di alamat):

- `?pekan=5` — langsung buka Pekan 5 di perangkat itu.
- `?buka=all` — buka semua pekan di perangkat itu.
- `?pin=1234` — memakai PIN lain untuk sekali buka.

### Menambah / memperbaiki materi

Cukup edit file JSON di folder `paket`, lalu upload file itu saja. `index.html`
tidak perlu disentuh. Setelah edit `index.json`, naikkan angka `"versi"` supaya
HP siswa mengambil jadwal baru (materi pekan yang sudah tersimpan tetap dipakai).

### Kalau materi pekan ini belum ada

Game tetap bisa dimainkan memakai materi pekan terakhir yang tersedia, dan
menampilkan catatan "materi pekan ini sedang disiapkan". Jadi tidak pernah
blank/layar kosong.

## Update game nanti

- **Materi/soal:** ganti file di folder `paket` lewat **Add file > Upload files**.
- **Tampilan/game:** ganti `index.html` dengan versi baru.
- **Jadwal pekan:** edit `paket/index.json` (tanggal & tema), naikkan `versi`.

GitHub Pages memperbarui otomatis dalam 1-2 menit. Tidak perlu install apa pun.

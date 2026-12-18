# KasUMKM 📱💳
> **Aplikasi Kasir Pintar, Pembayaran Digital (QRIS) & Pembukuan Keuangan UMKM**

**KasUMKM** adalah aplikasi Point of Sale (POS) dan pencatatan keuangan digital berbasis *offline-first* yang dirancang untuk mendukung digitalisasi dan inklusi keuangan pelaku UMKM. Proyek ini dikembangkan sebagai implementasi nyata untuk mendukung tugas mata kuliah **Financial Technology** (Universitas Siber Asia / UNSIA), selaras dengan rancangan aplikasi **KasUMKM** pada dokumen UTS FinTech.

---

## 🌟 Fitur Utama KasUMKM

### 1. 📊 Beranda & Ringkasan Kanal Pembayaran
* **Metrik Real-Time Hari Ini**: Menampilkan Omset Hari Ini, Profit Hari Ini, serta rincian pemasukan per kanal (**Tunai**, **QRIS**, dan **Kasbon**).
* **Badge Skor UMKM**: Indikator langsung skor kesehatan & kelayakan pembiayaan usaha (skala 0–100).
* **Mode Demo FinTech**: Tombol 1-klik (*Muat Demo*) untuk mengisi contoh produk, transaksi QRIS/Tunai, pengeluaran, piutang, dan supplier guna keperluan presentasi atau pengujian.
* **12 Modul Menu Utama (Grid 4×3)**:
  * 📦 **Produk** — Manajemen katalog barang, foto, HPP/modal, harga jual, dan stok.
  * 📥 **Stok Masuk** — Pencatatan restock barang masuk secara cepat.
  * ⚖️ **Stok Opname** — Penyesuaian stok fisik toko dengan data sistem.
  * 📜 **Riwayat Stok** — Log audit otomatis seluruh mutasi stok.
  * ⚠️ **Expired** — Pemantauan tanggal kedaluwarsa produk dengan indikator status.
  * 🏷️ **Kategori** & 📏 **Satuan** — Manajemen kategori dan unit satuan barang.
  * 🧮 **Kalkulator** — Kalkulator kasir terintegrasi.
  * 🔍 **Cek Harga** — Lookup cepat harga modal, harga jual, margin laba (Rp & %), dan stok.
  * 👥 **Pelanggan** — Pencatatan piutang/kasbon pelanggan lengkap dengan pengingat WhatsApp.
  * 🏬 **Supplier** — Daftar kontak pemasok/agen grosir dengan pintasan WhatsApp.
  * 🏆 **Skor UMKM** — Analitik kelayakan pembiayaan (*Alternative Credit Scoring*).

### 2. 🛒 Mesin Kasir POS + Pembayaran Digital QRIS
* Pencarian produk cepat, keranjang interaktif (`+`/`-`), edit harga satuan langsung di keranjang, diskon transaksi, dan catatan belanja.
* **3 Metode Pembayaran**:
  * **💵 Tunai (Cash)** — Tombol nominal cepat (5rb–200rb & Uang Pas) + hitung kembalian otomatis.
  * **📱 QRIS Dinamis (Nontunai)** — Menampilkan QR Code QRIS dinamis sesuai nominal tagihan & NMID merchant, mendukung pencatatan e-wallet (GoPay, OVO, DANA, ShopeePay, Mobile Banking).
  * **📕 Kasbon (Piutang)** — Langsung tercatat otomatis ke Buku Hutang & Neraca Piutang Dagang.
* **Struk Digital (PNG)**: Cetak struk, simpan gambar, atau bagikan langsung ke WhatsApp pelanggan.

### 3. 🏆 Analitik FinTech — Alternative Credit Scoring
* Menghitung **Skor Kesehatan & Kelayakan Pembiayaan UMKM (0–100, Grade A–D)** secara dinamis berdasarkan 4 indikator:
  1. Aktivitas & Volume Transaksi
  2. Margin Laba & Profitabilitas
  3. Adopsi Pembayaran Digital (Rasio QRIS)
  4. Kesehatan Arus Kas & Rasio Piutang
* Dilengkapi **Asisten Rekomendasi Keuangan** otomatis berdasarkan kondisi usaha saat ini.

### 4. 📈 Laporan Keuangan Standar UMKM
* Filter periode: *Semua Periode*, *Hari Ini*, *7 Hari Terakhir*, dan *30 Hari Terakhir*.
* **Laporan Laba Rugi** (Pendapatan, HPP, Laba Kotor, Beban Operasional, Laba Bersih).
* **Laporan Neraca** (Aktiva: Kas/QRIS, Piutang, Persediaan; Pasiva: Hutang, Modal Awal, Laba Berjalan).
* **Laporan Arus Kas (Cash Flow)** (Aktivitas Operasional, Investasi, dan Pendanaan).
* **Ekspor & Bagikan**: Gambar PNG siap kirim ke WhatsApp, Ekspor PDF, dan Ekspor CSV transaksi.

### 5. 🔒 Keamanan & Manajemen Data
* **Kunci PIN Aplikasi** (Username + PIN).
* **Mode Gelap & Terang** (*Dark/Light Mode*) tersimpan otomatis.
* **Backup & Restore JSON** secara lokal tanpa ketergantungan server, serta fitur **Reset Data**.

---

## 🚀 Cara Menjalankan Aplikasi

### Opsi 1 — Langsung di Browser (Paling Cepat untuk Demo/Presentasi)
1. Buka file `index.html` di folder `KasUMKM/` menggunakan Chrome, Edge, atau Firefox.
2. Klik tombol **Muat Demo** pada banner di halaman Beranda (atau di tab **Pengaturan → Muat Data Contoh**) agar katalog, transaksi QRIS, laporan, dan Skor UMKM langsung terisi untuk demonstrasi.

### Opsi 2 — Build APK Android (Android Studio)
1. Buka folder `KasUMKM/` di **Android Studio**.
2. Tunggu proses *Gradle Sync* selesai (pastikan SDK API 34 & JDK 17/21 tersedia).
3. Jalankan menu **Build → Build Bundle(s) / APK(s) → Build APK(s)** untuk menghasilkan berkas APK Android dengan Package ID `id.kasumkm.app`.

---

## 📂 Struktur Folder
```text
KasUMKM/
├── index.html                          # Aplikasi web standalone (HTML5/CSS3/JS)
├── icon-kasumkm.png                    # Ikon aplikasi KasUMKM (512x512)
├── README.md                           # Dokumentasi proyek
├── build.gradle                        # Konfigurasi Gradle proyek Android
├── settings.gradle                     # Nama proyek Gradle (KasUMKM)
├── gradle.properties                   # Properti AndroidX
├── local.properties                    # Path Android SDK lokal
├── gradle/wrapper/                     # Konfigurasi Gradle Wrapper
└── app/
    ├── build.gradle                    # Konfigurasi modul Android (id.kasumkm.app)
    └── src/main/
        ├── AndroidManifest.xml         # Manifest & FileProvider KasUMKM
        ├── assets/
        │   ├── index.html              # Sinkron dengan index.html utama
        │   └── icon-kasumkm.png
        ├── java/id/kasumkm/app/
        │   └── MainActivity.kt         # Wrapper WebView + Bridge Storage & WA Share
        └── res/                        # Ikon mipmap, vector foreground, strings, styles
```

---

©2026 **KasUMKM** — Proyek Mata Kuliah Financial Technology, Universitas Siber Asia (UNSIA).

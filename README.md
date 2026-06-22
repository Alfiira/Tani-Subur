# PupukTani - Sistem Informasi Manajemen Pupuk

## 📋 Deskripsi Aplikasi

**PupukTani** adalah sistem informasi manajemen pupuk yang dirancang untuk membantu petani dan distributor dalam mengelola stok, distribusi, dan pemesanan pupuk secara efisien dan terorganisir.

## 🎯 Permasalahan yang Diselesaikan

1. **Kesulitan Manajemen Stok**: Petani dan distributor sering kesulitan memantau ketersediaan stok pupuk
2. **Proses Pemesanan Manual**: Pemesanan pupuk yang masih manual memakan waktu dan rawan kesalahan
3. **Tracking Distribusi**: Sulit melacak status distribusi pupuk ke petani
4. **Tidak Ada Visualisasi Data**: Tidak ada sistem pelaporan yang memberikan insight tentang pola distribusi dan penjualan

## 👥 Target Pengguna

### 1. Petani
- Memesan pupuk sesuai kebutuhan
- Melihat katalog dan harga pupuk
- Melacak riwayat pemesanan
- Melihat status distribusi

### 2. Admin/Distributor
- Mengelola stok pupuk
- Memproses dan melacak distribusi
- Melihat laporan dan statistik
- Mengelola data petani

## ✨ Fitur Utama

### 1. 🔐 Halaman Login
- Autentikasi pengguna
- Validasi input
- Error handling untuk kredensial salah
- Session management

### 2. 📊 Dashboard/Home
- Ringkasan statistik (Total Stok, Distribusi, Pemesanan Pending, Petani Terdaftar)
- Grafik distribusi 6 bulan terakhir
- Tabel pemesanan terbaru
- Quick access ke semua fitur

### 3. 📦 Manajemen Stok Pupuk
- Melihat stok pupuk dengan visual card
- Indikator status stok (Aman/Sedang/Rendah)
- Progress bar kapasitas gudang
- Fitur tambah stok dengan validasi
- Search/filter pupuk

### 4. 🚚 Distribusi Pupuk
- Tracking distribusi pupuk
- Status distribusi (Pending/Proses/Selesai)
- Buat distribusi baru
- Filter berdasarkan status
- Detail informasi distribusi

### 5. 🛒 Pemesanan Pupuk
- Katalog pupuk dengan harga
- Sistem pemesanan interaktif
- Kalkulasi otomatis total harga
- Riwayat pemesanan
- Validasi form pemesanan

### 6. 📄 Laporan & Statistik
- Visualisasi data dengan berbagai chart:
  - Pie chart distribusi per jenis pupuk
  - Line chart tren bulanan
  - Bar chart perbandingan pendapatan
  - Donut chart status pemesanan
- Top 5 petani bulan ini
- Export laporan ke PDF
- Filter periode laporan

### 7. ❓ Help System & FAQ
- Panduan penggunaan aplikasi
- FAQ untuk setiap fitur
- Kontak support
- Video tutorial

## 🎨 Komponen IMK (Interaksi Manusia Komputer)

### 1. Analisis Pengguna

**Pengguna Utama:**
- **Petani**: Membutuhkan cara mudah memesan pupuk, tidak terlalu familiar dengan teknologi
- **Admin/Distributor**: Perlu tools manajemen yang efisien, familiar dengan sistem

**Kebutuhan Pengguna:**
- Interface yang sederhana dan intuitif
- Feedback yang jelas pada setiap aksi
- Visualisasi data yang mudah dipahami
- Proses yang cepat dan efisien
- Bantuan/panduan yang mudah diakses

### 2. Prinsip IMK

✅ **Konsistensi**
- Layout dan navigasi konsisten di semua halaman
- Warna yang konsisten untuk status (hijau=sukses, merah=error, kuning=warning)
- Penempatan tombol yang konsisten
- Format data yang seragam

✅ **Feedback**
- Pesan konfirmasi setelah aksi berhasil
- Alert untuk notifikasi penting
- Loading state saat proses
- Hover effects pada interactive elements
- Perubahan warna tombol saat diklik

✅ **Visibilitas**
- Status stok yang jelas dengan warna dan progress bar
- Badge untuk status pemesanan
- Icon yang meaningful
- Menu navigasi yang jelas
- Breadcrumb untuk orientasi

✅ **Kemudahan Navigasi**
- Sidebar menu dengan icon
- Navigasi 1-2 klik ke fitur utama
- Breadcrumb navigation
- Link "Kembali" yang jelas
- Search dan filter di setiap halaman

### 3. Error Handling

**Contoh 1: Login - Kredensial Salah**
```
❌ Username atau password salah!
```
- Pesan error ditampilkan dengan jelas
- Animasi shake untuk feedback visual
- Field tidak di-reset (user-friendly)

**Contoh 2: Form Pemesanan - Data Tidak Lengkap**
```
⚠️ Jumlah harus lebih dari 0
⚠️ Alamat tidak boleh kosong
```
- Error muncul pada field yang bermasalah
- Warna merah untuk highlight
- Pesan spesifik tentang masalahnya
- Form tidak submit sampai valid

**Contoh 3: Validasi Stok**
```
⚠️ Pilih jenis pupuk
⚠️ Jumlah harus lebih dari 0
```

### 4. Help System

**FAQ Lengkap:**
- Login & Akses
- Stok Pupuk
- Pemesanan
- Distribusi

**Panduan:**
- Panduan umum sistem
- Step-by-step untuk setiap fitur
- Penjelasan status dan badge

**Support:**
- Kontak email: support@pupuktani.com
- Telepon: 0812-3456-7890
- Jam operasional
- Alamat kantor

**Video Tutorial:**
- Cara Login & Navigasi (3 menit)
- Cara Memesan Pupuk (5 menit)
- Mengelola Stok Pupuk (7 menit)

### 5. Visualisasi Informasi

**Dashboard:**
- 4 Card metrics dengan icon dan warna berbeda
- Bar chart distribusi 6 bulan
- Tabel data interaktif

**Laporan:**
- Pie Chart: Distribusi per jenis pupuk
- Line Chart: Tren distribusi bulanan
- Bar Chart: Perbandingan pendapatan
- Donut Chart: Status pemesanan
- Ranking table: Top 5 petani

**Stok:**
- Progress bar kapasitas
- Color coding (hijau/kuning/merah)
- Visual cards dengan icon

## 🛠️ Teknologi yang Digunakan

- **HTML5**: Struktur aplikasi
- **CSS3**: Styling dan responsive design
- **JavaScript**: Interaktivitas dan validasi
- **Canvas API**: Untuk drawing charts
- **LocalStorage**: Session management

## 📁 Struktur File

```
pupuktani/
├── index.html          # Halaman Login
├── dashboard.html      # Dashboard utama
├── stok-pupuk.html    # Manajemen stok
├── distribusi.html    # Tracking distribusi
├── pemesanan.html     # Pemesanan pupuk
├── laporan.html       # Laporan & statistik
├── help.html          # Help & FAQ
├── styles.css         # Global styles
├── login.js           # Login logic
├── dashboard.js       # Dashboard logic
├── stok-pupuk.js      # Stock management logic
├── distribusi.js      # Distribution logic
├── pemesanan.js       # Order logic
├── laporan.js         # Report & charts logic
└── README.md          # Dokumentasi
```

## 🚀 Cara Menjalankan

1. **Download/Clone** semua file ke satu folder
2. **Buka** file `index.html` di browser
3. **Login** dengan akun demo:
   - Username: `admin` | Password: `admin123`
   - Username: `petani` | Password: `petani123`

## 🎨 Fitur Desain

- **Responsive Design**: Dapat diakses di desktop, tablet, dan mobile
- **Modern UI**: Clean dan profesional
- **Color Scheme**: Hijau (primary), biru, orange, purple
- **Typography**: Segoe UI untuk readability
- **Icons**: Emoji icons untuk simplicity
- **Animations**: Smooth transitions dan hover effects

## 📱 Compatibility

- ✅ Chrome (Recommended)
- ✅ Firefox
- ✅ Edge
- ✅ Safari
- ✅ Mobile browsers

## 👨‍💻 Developer

Prototype dibuat untuk memenuhi tugas mata kuliah **Interaksi Manusia Komputer (IMK)**
**Universitas Bahaudin Mudhary Madura**

## 📝 Lisensi

Prototype ini dibuat untuk keperluan pendidikan.

---

**© 2026 PupukTani - Sistem Informasi Manajemen Pupuk**

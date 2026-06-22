# Presentasi PupukTani
## Sistem Informasi Manajemen Pupuk

---

## Slide 1: Cover
### PupukTani
**Sistem Informasi Manajemen Pupuk**

Solusi Digital untuk Manajemen Pupuk Pertanian

🌾 Universitas Bahaudin Mudhary Madura
📅 Mata Kuliah: Interaksi Manusia Komputer (IMK)

---

## Slide 2: Latar Belakang

### Kondisi Saat Ini
- ❌ Manajemen stok pupuk masih manual
- ❌ Proses pemesanan yang lambat
- ❌ Sulit melacak distribusi
- ❌ Tidak ada laporan dan analisis data

### Dampak
- Keterlambatan distribusi pupuk ke petani
- Stok pupuk tidak terkontrol
- Data pemesanan tidak terorganisir

---

## Slide 3: Permasalahan yang Diselesaikan

### 🎯 Masalah Utama

1. **Kesulitan Manajemen Stok**
   - Tidak tahu berapa stok tersisa
   - Tidak ada alert stok rendah

2. **Proses Pemesanan Manual**
   - Pemesanan via telepon/SMS
   - Rawan kesalahan input

3. **Tracking Distribusi**
   - Sulit melacak status pengiriman
   - Tidak transparan

4. **Tidak Ada Visualisasi Data**
   - Tidak ada insight bisnis
   - Sulit membuat keputusan

---

## Slide 4: Solusi - PupukTani

### ✨ Fitur Unggulan

📊 **Dashboard Interaktif**
- Monitoring real-time stok dan distribusi

📦 **Manajemen Stok**
- Tracking stok dengan alert otomatis

🛒 **Pemesanan Online**
- Pemesanan mudah dan cepat

🚚 **Tracking Distribusi**
- Update status real-time

📈 **Laporan & Analitik**
- Visualisasi data dengan charts

---

## Slide 5: Target Pengguna

### 👥 Pengguna Sistem

#### 1. Petani (User)
- Memesan pupuk online
- Melihat katalog dan harga
- Tracking pesanan
- Melihat riwayat

#### 2. Admin/Distributor
- Kelola stok pupuk
- Proses distribusi
- Generate laporan
- Monitor sistem

---

## Slide 6: Desain Aplikasi - Login

### 🔐 Halaman Login

**Fitur:**
- Form username & password
- Validasi input
- Error handling
- Session management

**Prinsip IMK:**
- ✅ Feedback jelas saat error
- ✅ Pesan error spesifik
- ✅ User-friendly

**Demo Akun:**
- Admin: admin / admin123
- Petani: petani / petani123

---

## Slide 7: Desain Aplikasi - Dashboard

### 📊 Dashboard

**Komponen:**
- 4 Card Metrics:
  - Total Stok: 15,420 Kg
  - Distribusi Bulan Ini: 3,250 Kg
  - Pemesanan Pending: 12
  - Petani Terdaftar: 248

- Chart Distribusi 6 Bulan
- Tabel Pemesanan Terbaru

**Prinsip IMK:**
- ✅ Visibilitas informasi penting
- ✅ Visualisasi data
- ✅ Navigasi mudah

---

## Slide 8: Desain Aplikasi - Stok Pupuk

### 📦 Manajemen Stok

**Fitur:**
- Visual card setiap jenis pupuk
- Progress bar kapasitas
- Status stok (Aman/Sedang/Rendah)
- Tambah stok dengan validasi
- Search & filter

**Jenis Pupuk:**
- Urea, NPK, TSP, KCL, Organik

**Prinsip IMK:**
- ✅ Konsistensi warna status
- ✅ Visibilitas dengan progress bar
- ✅ Feedback saat input

---

## Slide 9: Desain Aplikasi - Pemesanan

### 🛒 Pemesanan Pupuk

**Fitur:**
- Katalog pupuk dengan harga
- Detail setiap produk
- Form pemesanan interaktif
- Kalkulasi otomatis
- Riwayat pemesanan

**Flow Pemesanan:**
1. Pilih pupuk
2. Input jumlah
3. Kalkulasi otomatis
4. Konfirmasi pesanan
5. Success notification

**Prinsip IMK:**
- ✅ Kemudahan navigasi
- ✅ Feedback immediate
- ✅ Error handling

---

## Slide 10: Desain Aplikasi - Distribusi

### 🚚 Distribusi Pupuk

**Fitur:**
- Tracking distribusi
- Status real-time:
  - 🔴 Pending
  - 🟡 Dalam Proses
  - 🟢 Selesai
- Buat distribusi baru
- Filter status
- Detail tracking

**Prinsip IMK:**
- ✅ Konsistensi warna
- ✅ Visibilitas status
- ✅ Feedback jelas

---

## Slide 11: Desain Aplikasi - Laporan

### 📄 Laporan & Statistik

**Visualisasi Data:**

1. **Pie Chart**: Distribusi per jenis pupuk
2. **Line Chart**: Tren distribusi bulanan
3. **Bar Chart**: Perbandingan pendapatan
4. **Donut Chart**: Status pemesanan

**Fitur Tambahan:**
- Filter periode
- Export PDF
- Top 5 petani
- Summary metrics

---

## Slide 12: Prinsip IMK - Konsistensi

### ✅ Konsistensi

**Layout:**
- Navbar dan sidebar sama di semua halaman
- Struktur halaman konsisten

**Warna:**
- 🟢 Hijau = Sukses/Aman
- 🔴 Merah = Error/Bahaya
- 🟡 Kuning = Warning/Sedang

**Interaksi:**
- Tombol di posisi yang sama
- Form pattern yang seragam
- Icon yang meaningful

---

## Slide 13: Prinsip IMK - Feedback

### ✅ Feedback

**Visual Feedback:**
- Hover effect pada button
- Loading state
- Animasi transisi
- Perubahan warna

**Message Feedback:**
- ✓ Sukses: "Data berhasil disimpan"
- ❌ Error: "Username atau password salah"
- ⚠️ Warning: "Stok rendah, segera restock"

**Interactive Feedback:**
- Button state (normal/hover/active)
- Form validation real-time
- Progress indicators

---

## Slide 14: Prinsip IMK - Visibilitas

### ✅ Visibilitas

**Status Visualization:**
- Badge untuk status pemesanan
- Progress bar untuk kapasitas stok
- Color coding yang jelas

**Navigation:**
- Breadcrumb di setiap halaman
- Active menu highlight
- Icon yang deskriptif

**Data Presentation:**
- Charts untuk data kompleks
- Tables untuk detail
- Cards untuk summary

---

## Slide 15: Prinsip IMK - Error Handling

### ✅ Error Handling

**Contoh 1: Login Error**
```
❌ Username atau password salah!
```
- Pesan jelas dan spesifik
- Animasi shake untuk perhatian
- Field tidak di-reset

**Contoh 2: Form Validation**
```
⚠️ Jumlah harus lebih dari 0
⚠️ Alamat tidak boleh kosong
```
- Error di setiap field bermasalah
- Warna merah untuk highlight
- Prevent submit sampai valid

---

## Slide 16: Prinsip IMK - Help System

### ✅ Help System

**FAQ Section:**
- Login & Akses
- Stok Pupuk
- Pemesanan
- Distribusi

**Panduan:**
- Step-by-step guide
- Screenshots
- Video tutorial

**Support Contact:**
- 📧 Email: support@pupuktani.com
- 📱 Phone: 0812-3456-7890
- ⏰ Senin-Jumat, 08:00-17:00 WIB

---

## Slide 17: Analisis Pengguna

### 👥 User Analysis

**Petani:**
- **Profil**: Usia 25-60 tahun, tidak terlalu tech-savvy
- **Kebutuhan**: Interface sederhana, proses cepat
- **Pain Point**: Kesulitan akses informasi stok
- **Solusi**: UI minimalis, tutorial lengkap

**Admin/Distributor:**
- **Profil**: Staff operasional, familiar dengan sistem
- **Kebutuhan**: Tools manajemen efisien, laporan detail
- **Pain Point**: Data tidak terorganisir
- **Solusi**: Dashboard comprehensive, export data

---

## Slide 18: Teknologi & Tools

### 🛠️ Technology Stack

**Frontend:**
- HTML5 - Struktur aplikasi
- CSS3 - Styling & responsive
- JavaScript - Interaktivity
- Canvas API - Charts

**Features:**
- LocalStorage - Session management
- Responsive Design - Multi-device
- No external dependencies
- Lightweight & fast

---

## Slide 19: Keunggulan PupukTani

### 💪 Competitive Advantages

1. **User-Friendly Interface**
   - Sederhana dan intuitif
   - Minimal learning curve

2. **Real-Time Updates**
   - Status tracking langsung
   - Notifikasi instant

3. **Comprehensive Reports**
   - Visualisasi data lengkap
   - Export ke PDF

4. **Responsive Design**
   - Akses dari device apapun
   - Mobile-friendly

5. **Help System**
   - FAQ lengkap
   - Support 24/7

---

## Slide 20: Demo & Live Prototype

### 🎯 Demo Aplikasi

**Link Prototype:**
Buka file `index.html` di browser

**Credentials:**
- Admin: admin / admin123
- Petani: petani / petani123

**Test Scenario:**
1. Login sebagai admin
2. Lihat dashboard
3. Kelola stok pupuk
4. Lihat laporan
5. Akses help system

---

## Slide 21: Future Development

### 🚀 Pengembangan Selanjutnya

**Phase 2:**
- ☁️ Cloud-based system
- 📱 Mobile app (iOS & Android)
- 💳 Payment gateway integration
- 🔔 Push notifications

**Phase 3:**
- 🤖 AI untuk prediksi demand
- 📍 GPS tracking pengiriman
- 💬 Chat support real-time
- 📊 Advanced analytics

---

## Slide 22: Kesimpulan

### 📝 Conclusion

**PupukTani berhasil:**
- ✅ Menerapkan prinsip-prinsip IMK
- ✅ Menyediakan solusi manajemen pupuk
- ✅ User-friendly untuk semua kalangan
- ✅ Visualisasi data yang informatif
- ✅ Error handling yang baik
- ✅ Help system yang lengkap

**Impact:**
- Efisiensi operasional meningkat
- Data terorganisir dengan baik
- Kepuasan pengguna lebih tinggi

---

## Slide 23: Q&A

### ❓ Questions & Answers

**Terima kasih atas perhatiannya!**

Ada pertanyaan?

---

**Contact:**
📧 Email: support@pupuktani.com
📱 Phone: 0812-3456-7890
🌐 Website: www.pupuktani.com

---

## Slide 24: Credits

### 👏 Tim Pengembang

**Prototype Developer:**
[Nama Mahasiswa]
[NIM]

**Dosen Pembimbing:**
[Nama Dosen]

**Institusi:**
Universitas Bahaudin Mudhary Madura
Program Studi: [Program Studi]
Mata Kuliah: Interaksi Manusia Komputer

**© 2026 PupukTani**

---

## Catatan Presentasi

### Tips Presentasi:
1. Mulai dengan demo langsung
2. Tunjukkan setiap fitur secara interaktif
3. Highlight prinsip IMK di setiap slide
4. Gunakan contoh real-case
5. Siapkan untuk Q&A

### Demo Flow:
1. Login → Dashboard
2. Stok Pupuk → Tambah stok (validasi)
3. Pemesanan → Buat pesanan
4. Distribusi → Track status
5. Laporan → Visualisasi
6. Help → FAQ

### Durasi: 15-20 menit
- Intro: 2 menit
- Demo: 10 menit
- Penjelasan IMK: 5 menit
- Q&A: 3 menit

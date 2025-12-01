# 🏥 SIMORPA – **Sistem Monitoring Ruang Rawat Pasien**

**Real-time Room Environment & Emergency Monitor Dashboard**

SIMORPA adalah aplikasi dashboard berbasis web untuk memonitor kondisi lingkungan ruang perawatan seperti **suhu**, **kelembapan**, serta status **tombol darurat** secara real-time.
Dashboard ini dirancang dengan antarmuka modern menggunakan **TailwindCSS**, **Lucide Icons**, dan **Chart.js**.

---

## 🚀 **Fitur Utama**

### 1. **Monitoring Suhu & Kelembapan**

* Menampilkan suhu ruangan (°C)
* Menampilkan kelembapan ruangan (% RH)
* Rentang ideal ditandai dengan visual yang jelas

### 2. **Deteksi Tombol Darurat**

* Card status akan berubah menjadi **merah berkedip (flashing)** saat darurat
* Teks status berubah otomatis: **AMAN → DARURAT**
* Log aktivitas otomatis masuk ke panel

### 3. **Daftar Ruangan Aktif**

* Setiap kartu ruangan menampilkan:

  * Nama ruangan
  * ID ruangan
  * Indikator **emergency ping** bila darurat
* Klik ruangan untuk mengganti fokus dashboard

### 4. **Grafik Suhu 24 Jam**

* Line chart dengan gradasi
* Menggunakan **Chart.js**
* Menampilkan riwayat suhu ruangan terpilih

### 5. **UI Modern & Responsif**

* Desain dashboard rapih dan bersih
* Sidebar otomatis menjadi **slide-in** pada mode mobile
* Scrollbar custom minimalis
* Font Inter untuk tampilan profesional

---

## 🛠️ **Teknologi yang Digunakan**

| Teknologi             | Fungsi                      |
| --------------------- | --------------------------- |
| **HTML5**             | Struktur halaman            |
| **TailwindCSS (CDN)** | Styling cepat dan responsif |
| **Lucide Icons**      | Ikon minimalis              |
| **Chart.js**          | Visualisasi data suhu       |
| **JavaScript**        | Logika UI dan simulasi data |
| **CSS Custom**        | Animasi & styling tambahan  |

---

## 📁 **Struktur File (Single Page App)**

```
/
├── index.html        # File utama (berisi HTML + CSS + JS)
├── README.md         # Dokumentasi
```

*Catatan:* Seluruh script sudah inline dalam HTML untuk memudahkan demo/testing.

---

## 🔧 **Cara Menjalankan Project**

Karena project ini berbasis HTML + JS murni, cukup:

1. Download / clone project:

   ```bash
   git clone <repository_url>
   ```
2. Buka file:

   ```
   index.html
   ```
3. Dashboard langsung berjalan di browser tanpa konfigurasi tambahan.

> Tidak perlu npm, build tools, ataupun server.

---

## 📡 **Integrasi dengan Data IoT Nyata**

Saat ini data ruangan bersifat **dummy**:

```js
const ROOM_DATA = [
    { id: 'R-101', name: 'Ruang VIP A', temp: 24.5, humidity: 55, emergency: false, history: [] },
    ...
];
```

Untuk menghubungkan ke backend atau MQTT:

* Ganti nilai `ROOM_DATA`
* Update chart via `updateChartData(history)`
* Kirim event emergency dari API/MQTT ke handler JS

---

## 🎨 **Fitur UI Kustom**

### 🔴 Flashing Emergency Alert

Efek berkedip dibuat lewat:

```css
@keyframes flash-red {
    0%, 100% { background-color: #f87171; }
    50% { background-color: #ef4444; }
}
.flashing {
    animation: flash-red 0.8s infinite alternate;
}
```

### 📱 Mobile Sidebar

Transisi smooth:

```css
#main-content {
    transition: margin-left 0.3s ease-in-out;
}
```

---

## 📋 **Preview UI (Deskripsi)**

* Sidebar kiri berisi logo, navigasi, dan daftar ruangan
* Bagian utama menampilkan 3 card monitoring + log aktivitas + chart suhu
* Warna dominan: **primary-blue (#0e7490)**
* Indikator darurat: **ikon berwarna merah + ping animasi**

---

# **KELOMPOK 4**

**1. Nabila Choirunisa**
NIM: 232410102059

**2. Febriani M. Sitanggang**
NIM: 232410102062

**3. Linatul Habibah**
NIM: 232410102037

---

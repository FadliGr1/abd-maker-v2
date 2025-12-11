# Review Kode: Orbit KMZ Processor (abd-maker-v2)

Berikut adalah hasil tinjauan (review) terhadap repositori ini. Repositori ini berisi sekumpulan alat berbasis web (Single Page Applications) untuk memproses file KMZ, khususnya untuk data jaringan telekomunikasi (POLE, FAT, FDT, HOME, dll).

## 1. Ringkasan Proyek

- **Tujuan**: Memproses file KMZ untuk memperkaya data placemark dengan informasi spasial (seperti *Nearest Pole*, *Point in Polygon* untuk FAT) dan data alamat jalan (menggunakan Geocoding API).
- **Teknologi**: HTML5, CSS3, JavaScript (Vanilla).
- **Library Eksternal**: `jszip` (untuk membaca/menulis KMZ), `turf.js` (untuk analisis spasial).
- **Arsitektur**: Client-side only. Semua pemrosesan terjadi di browser pengguna.

## 2. Temuan Kritis

### a. Pengalihan Otomatis (Immediate Redirect)
File `index.html` dan `tocsv.html` mengandung tag meta yang langsung mengalihkan pengguna ke URL eksternal:
```html
<meta http-equiv="refresh" content="0; url=https://sndapp.com/abd-maker-ln.html">
```
**Dampak**: Jika pengguna mencoba membuka file ini secara lokal untuk pengembangan atau penggunaan offline, halaman akan segera berpindah.
**Saran**: Hapus baris ini jika repositori ini dimaksudkan untuk digunakan atau dikembangkan secara mandiri.

### b. Duplikasi Kode yang Masif
Terdapat duplikasi logika yang sangat besar antara file-file berikut:
- `index.html` (Versi gabungan/terbaru)
- `mapsapi.html` (Versi Google Maps)
- `mapsbox.html` (Versi Mapbox)
- `street.html` (Versi Nominatim)

Logic inti seperti parsing KML, definisi Schema/Style XML, logika spasial (`processKMZ`), dan penanganan UI disalin-tempel di setiap file.
**Dampak**: Perbaikan bug di satu file tidak otomatis memperbaiki file lain. Sangat sulit untuk dipelihara.
**Saran**: Refactoring kode JavaScript yang sama ke dalam satu file terpisah (misalnya `js/processor.js`) dan file CSS ke `css/style.css`.

## 3. Kualitas Kode & Performa

### a. Eksekusi API Berurutan (Sequential)
Pada proses pengambilan nama jalan (`getStreetName`), kode menggunakan `await` di dalam loop `for`.
```javascript
for (const pm of placemarks) {
    // ...
    rawStreetName = await getStreetName(...);
}
```
**Masalah**: Request dilakukan satu per satu. Jika ada 1000 titik dan setiap request butuh 0.2 detik, total waktu tunggu adalah 200 detik.
**Saran**: Gunakan `Promise.all` dengan pembatasan konkurensi (concurrency limit, misal 5-10 request paralel) untuk penyedia yang mengizinkannya (Google Maps, Mapbox). Untuk Nominatim, pendekatan *sleep* saat ini sudah benar karena aturan rate limit 1 req/detik yang ketat.

### b. Struktur File Tunggal
Semua kode (HTML, CSS, JS) berada dalam satu file.
**Pros**: Mudah didistribusikan (cukup kirim 1 file HTML).
**Cons**: Sulit dibaca dan di-debug. IDE tidak dapat memberikan *linting* atau *autocomplete* yang optimal untuk blok script yang panjang.

### c. Penanganan CSV (`tocsv.html`)
Kode pembuatan CSV saat ini:
```javascript
if (value.includes(',')) {
    value = `"${value}"`;
}
```
**Masalah**: Ini tidak menangani karakter kutip dua (`"`) di dalam data itu sendiri. Jika data adalah `Jalan "Anggrek"`, hasilnya di CSV akan rusak.
**Saran**: Standar CSV mengharuskan escape kutip dua menjadi dua kali (`""`).
```javascript
if (value.includes('"') || value.includes(',')) {
    value = `"${value.replace(/"/g, '""')}"`;
}
```

### d. Keamanan
Aplikasi meminta API Key (Google Maps / Mapbox) dari pengguna via input form.
**Status**: Ini aman karena aplikasi berjalan di *client-side* dan key tidak dikirim ke server pihak ketiga (selain ke provider API itu sendiri). Peringatan yang diberikan di UI sudah cukup baik.

## 4. Rekomendasi Langkah Selanjutnya

1.  **Konsolidasi**: Fokus pengembangan pada satu versi utama (`index.html`) dan pertimbangkan untuk menghapus atau mengarsipkan versi lain (`street.html`, dll) jika fiturnya sudah tercakup di `index.html`.
2.  **Refactoring**: Pecah kode menjadi modul JavaScript terpisah untuk logika bisnis (pemrosesan KML) dan logika UI.
3.  **Optimasi**: Implementasikan *request throttling* atau *concurrency queue* untuk mempercepat proses Geocoding.
4.  **Perbaikan CSV**: Perbaiki logika *escaping* CSV di `tocsv.html`.

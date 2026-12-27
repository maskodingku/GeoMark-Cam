<div align="center">

# GeoMark Cam

**Aplikasi kamera Android modern berbasis Jetpack Compose & Material 3 untuk foto ber-watermark peta GPS real-time, dokumentasi lapangan, dan survei lokasi.**

<p>
  <a href="README.md">🇬🇧 English</a> | <strong>🇮🇩 Bahasa Indonesia</strong>
</p>

<p>
  <a href="https://github.com/maskodingku/GeoMark-Cam/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/release-v1.5.0-10B981?style=flat-square" alt="Release v1.5.0"></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-EF4444?style=flat-square" alt="All Rights Reserved">
  <img src="https://img.shields.io/badge/CameraX-1.4.2%20(16%20KB)-0F766E?style=flat-square" alt="CameraX 1.4.2 16 KB">
</p>

<p>
  <a href="https://github.com/maskodingku/GeoMark-Cam/releases/latest"><strong>⬇ Unduh APK</strong></a> ·
  <a href="https://github.com/maskodingku/GeoMark-Cam/wiki/Home-ID"><strong>📖 Wiki Dokumentasi</strong></a> ·
  <a href="https://github.com/maskodingku/GeoMark-Cam/issues"><strong>🐞 Laporkan Bug</strong></a>
</p>

</div>

---

> **Pusat Rilis Resmi & Dokumentasi.** Source code GeoMark Cam bersifat **privat dan proprietary** (bukan open source). APK resmi hanya didistribusikan melalui [GitHub Releases](https://github.com/maskodingku/GeoMark-Cam/releases). Lihat [LICENSE](LICENSE) untuk detail hak cipta.

---

## ✨ Fitur Utama

- **Watermark Peta & Lokasi Real-Time** — Peta mini (Jalan, Satelit, Terang, Gelap), koordinat (Desimal, DMS, Berlabel), alamat otomatis, ketinggian (Altitude), akurasi GPS, arah kompas, kecepatan, dan tekanan udara (barometer).
- **Kustomisasi Mark Lengkap** — 4 gaya template (`Klasik GPS`, `Modern Card`, `Minimalis`, `Laporan Proyek`), posisi atas/bawah, warna aksen, transparansi & skala kartu, teks brand & logo custom, kode foto otomatis (`GM-0001`), serta field custom tanpa batas.
- **Efek Kamera Real-Time & Engine GPU 1:1** — 12 preset filter warna, 5 preset kecantikan (*Beauty*), slider manual (kecerahan, kontras, saturasi, suhu warna, vignette), auto cerah, tombol *tahan untuk bandingkan foto asli*, render GPU *preview-match* (`Identik 1:1` JPEG 100%), serta tab **Gaya / Detail / Koreksi** dengan ikon squircle yang rapi.
- **Dropdown Preset Kamera Global (12 Kombinasi Kamera + Efek)** — Tombol preset di pojok kiri atas yang menggabungkan profil performa/ISP hasil scan perangkat (`Rekomendasi HP`, `Instan`, `Kualitas Maksimal`) dengan kombinasi efek siap pakai dalam 4 grup (*Dasar*, *Survei & Outdoor*, *Portrait & Malam*, *Film & Estetik*) berikon unik.
- **Export & Import Preset (`.geomark`)** — Cadangkan atau bagikan seluruh konfigurasi watermark, efek, pengaturan kamera, dan logo (auto-resize maks `512px` PNG transparan) dalam 1 file arsip ZIP bertanggal dengan checksum SHA-256, validasi berlapis, serta dialog konfirmasi per bagian (**Abaikan** / **Keluar**).
- **Pengaturan Kamera, Fitur Perangkat & Kualitas Gambar** — Tombol gear di samping **Mark** dengan pilihan kamera default (`Depan`/`Belakang`), preset pengambilan gambar pintar (`Maksimal`, `Seimbang`, `Hemat & Cepat`, `Ringan`, `Kustom`), deteksi resolusi Camera2 terpisah belakang/depan dengan model **select dropdown** ringkas, tab **Fitur Perangkat** khusus (kontrol ISP Camera2 Interop, CameraX Extensions, Ultra HDR JPEG Gain Map dengan deteksi dukungan perangkat), format output (`JPEG`/`WebP`/`PNG`), kualitas kompresi, target ukuran maks (`≤ 1 MB` / `≤ 500 KB`), pola nama file, sub-folder album, mirror selfie, simpan foto asli (`_ORIG`), catatan EXIF, suara shutter, haptic getar, kilatan layar, dan tombol volume sebagai shutter.
- **Galeri GeoMark Lengkap** — Multi-select bagikan & hapus (termasuk konfirmasi MediaStore Android 11+), pencarian nama file/proyek, urutan (`Terbaru`/`Terlama`/`Nama`), filter (`Semua`/`Watermark`/`Asli` & rentang waktu `Semua`/`Hari Ini`/`7 Hari`), pengelompokan tanggal Indonesia, toggle kolom grid (`2`/`3`/`4`), ringkasan jumlah foto & ukuran penyimpanan, badge sudut `ORIG`/format, empty state dengan CTA aksi cepat, dan pull-to-refresh.
- **Tampilan Modern & Smooth** — Dynamic Color (Android 12+), *Predictive Back*, gestur *swipe-down to dismiss*, *double-tap zoom* di Photo Viewer, `LruCache` thumbnail galeri, optimasi performa bottom sheet, baris bawah kamera simetris 3 tombol, dan inset watermark responsif di semua ukuran layar.
- **EXIF Metadata Embedding** — Metadata lokasi tertanam langsung di file JPG yang disimpan.
- **Siap 16 KB Page Size** — Seluruh native library `.so` (CameraX `1.4.2`) selaras `16 KB` (`0x4000`).

---

## 📥 Unduh APK

Unduh APK resmi terbaru di **[GitHub Releases](https://github.com/maskodingku/GeoMark-Cam/releases/tag/v1.5.0)**:

- `app-release-v1.5.0.apk`

---

## 📖 Dokumentasi (Wiki)

Panduan penggunaan lengkap tersedia di **[Wiki GeoMarkCam (Bahasa Indonesia)](https://github.com/maskodingku/GeoMark-Cam/wiki/Home-ID)**:

- **[Panduan Penggunaan](https://github.com/maskodingku/GeoMark-Cam/wiki/Panduan-Penggunaan)** — Kontrol kamera, efek, kustomisasi watermark, pengaturan, galeri & viewer.
- **[Format Preset `.geomark`](https://github.com/maskodingku/GeoMark-Cam/wiki/Format-Preset-Geomark)** — Struktur arsip, skema JSON, validasi & keamanan.
- **[FAQ & Troubleshooting](https://github.com/maskodingku/GeoMark-Cam/wiki/FAQ-dan-Troubleshooting-ID)** — Pertanyaan umum & solusi kendala.

---

## © Lisensi & Hak Cipta

Hak Cipta © 2026 **Abdi Syahputra Harahap (`maskodingku`)**. **All Rights Reserved (Seluruh Hak Dilindungi).**
Dilarang menyalin, mendekompilasi, memodifikasi, mendistribusikan ulang, atau mengunggah ke toko aplikasi mana pun (termasuk Google Play Store) tanpa izin tertulis. Lihat [LICENSE](LICENSE).

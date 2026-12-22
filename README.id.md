<p align="center"><img src="images/icon.png" width="112" alt="Ikon MadNotch"></p>

<h1 align="center">MadNotch</h1>

<p align="center"><b>Notch ala iPhone untuk Windows 10 dan 11, dibuat dengan Rust.</b><br>Lagu, lirik, alarm, jam, dan cuaca di atas layar.</p>

<p align="center">
  <a href="https://github.com/madriztra/MadNotch/releases/latest/download/MadNotch-Setup.exe"><b>Unduh untuk Windows</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/madriztra/MadNotch-Source">Kode sumber</a>
  &nbsp;·&nbsp; <a href="README.md">English</a>
</p>

![MadNotch dalam Bahasa Indonesia](images/indonesian.png)

**MadNotch adalah aplikasi notch gratis untuk Windows.** Letaknya di tengah atas layar dengan satu warna transparan. Arahkan mouse ke notch, lalu panelnya terbuka.

## Fitur

- **Lagu yang sedang diputar** dari Spotify, YouTube di browser, dan aplikasi lain yang memakai kontrol media Windows
- **Kontrol pemutar:** putar, jeda, berikutnya, sebelumnya, lompat posisi, dan buka file lagu sendiri
- **Lirik** yang mengikuti lagu dan bergeser ke atas baris demi baris
- **Alarm** harian dengan tunda 5 menit
- **Cuaca** dan prakiraan 5 hari sesuai GPS atau kota pilihan
- **Atur UI:** warna, kepekatan, lengkungan, ukuran, lebar, posisi, dan animasi
- **Ikon tray** untuk membuka panel, menyembunyikan notch, mengganti bahasa, atau mematikan aplikasi

## Pasang

1. Unduh **MadNotch-Setup.exe** dari [rilis terbaru](https://github.com/madriztra/MadNotch/releases/latest).
2. Buka, pilih **ID** di kiri atas, lalu klik **Pasang**. Tidak perlu hak admin.
3. Arahkan mouse ke tengah atas layar.

MadNotch belum ditandatangani, jadi SmartScreen mungkin menampilkan peringatan. Cocokkan SHA-256 file dengan yang ada di halaman rilis sebelum memilih **More info → Run anyway**.

**Kebutuhan:** Windows 10 atau 11 64-bit dan [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/), yang sudah ada di Windows 11.

## Privasi

Pengaturan dan alarm tetap di komputer Anda. Judul lagu dan nama artis dikirim ke LRCLIB untuk mencari lirik. Koordinat atau nama kota dikirim ke Open-Meteo untuk cuaca. Koordinat dikirim ke BigDataCloud untuk nama tempat. Supaya GPS tidak dipakai, isi nama kota di **Atur UI → Kota**.

---

© 2026 madriztra. Hak cipta dilindungi. Repositori ini berisi rilis dan dokumentasi; source code tidak dipublikasikan.

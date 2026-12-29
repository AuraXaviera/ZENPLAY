<div align="center">

**Indonesia** · [English](README.en.md)

<img src="ikon.svg" width="96" alt="">

# ZENPLAY

**Pemutar video dan musik yang ringan untuk Windows dan Linux.**<br>
Menerjemahkan subtitle Inggris ke Indonesia tanpa internet. Gratis, tanpa iklan, tanpa akun.

[**Unduh untuk Windows**](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Pemasang.exe) ·
[Windows portabel](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Portabel.zip) ·
[Linux](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Linux.zip) ·
[Website](https://zenplay-app.github.io/)

<img src="gambar/utama.webp" alt="ZENPLAY memutar film dengan subtitle dan bilah kontrol yang melayang">

</div>

## Yang bisa dilakukan

- **Subtitle Inggris jadi Indonesia** dengan `Shift+J`, satu film atau satu folder, tanpa internet.
- **Cari dialog di semua film** dengan `Ctrl+/`, lalu langsung ke adegannya.
- **Belajar bahasa**: tekan `D`, pilih kata, lihat artinya dari kamus yang kamu tambahkan sendiri, simpan, lalu latih lagi.
- **Lewati lagu pembuka dan penutup** dengan `K`.
- **Pustaka serial** yang mengingat episode dan menit terakhir.
- **HP jadi remote** lewat Wi-Fi yang sama.
- **Putar di TV**: Chromecast, Google TV, Android TV, atau TV yang mengenal DLNA, dan ZENPLAY menjadi remotenya.
- **Simpan klip** dengan `Ctrl+B` sebagai MP4, GIF, atau suaranya saja, dan **ubah format** filmmu.
- **DVD, Blu-ray, dan CD audio**, dari cakram, ISO, atau foldernya. Cakram yang terkunci tidak dibuka.
- **Subtitle Jepang, Korea, dan Mandarin** jadi Indonesia atau Inggris, sesudah kamusnya diunduh sekali.
- **123 bahasa tampilan**: delapan lengkap (Indonesia, Inggris, Melayu, Spanyol, Portugis, Jepang, Korea, dan Mandarin), dan 115 lainnya menu, tombol, dan pengaturan utamanya, termasuk Jawa, Jawa Surabaya, Sunda, Minangkabau, dan Bali. Selain Indonesia dan Inggris, terjemahannya dibantu mesin dan belum diperiksa penutur aslinya.
- **Hampir semua format**, termasuk HEVC, AV1, HDR10, dan Dolby Vision. Sudah diuji sampai 8K.

<sub>"Putar di TV" dan pemutaran cakram baru diuji dengan TV dan cakram tiruan. Kalau ada yang aneh di tempatmu, [laporkan](https://github.com/AuraXaviera/ZENPLAY/issues).</sub>

| Terjemahan di komputer sendiri | Cari dialog |
|---|---|
| ![Subtitle yang sudah diterjemahkan](gambar/baca.webp) | ![Hasil pencarian dialog](gambar/kalimat.webp) |
| **Arti kata** | **Mode terang** |
| ![Kartu arti kata](gambar/kata.webp) | ![Panel suara dan equalizer](gambar/suara-terang.webp) |

## Dibanding PotPlayer

Diukur bergantian di satu komputer, dengan akselerasi kartu grafis PotPlayer dinyalakan.

| | ZENPLAY | PotPlayer |
|---|---|---|
| Memori saat memutar 4K HDR | **80 MB** | 202 MB |
| Memori saat memutar 1080p | **46 MB** | 66 MB |
| Memori kartu grafis saat 4K HDR | **289 MB** | 648 MB |
| Sampai gambar pertama tampil | **0,46 detik** | 1,9 detik |
| Beban satu inti prosesor saat 4K HDR | **8,2%** | 12,3% |
| Beban satu inti prosesor saat 1080p | **2,9%** | 16,9% |

<sub>28 Desember 2026, ZENPLAY 0.6.0 dan PotPlayer 26.10.21, Core i5-10500, GTX 1650 SUPER, Windows 11, video uji 60 fps tanpa suara, jendela sama besar, nilai tengah dari 4 sampai 8 putaran. Daftar putar PotPlayer terbuka seperti bawaannya, jadi videonya tampil lebih kecil. Hasil di komputermu bisa berbeda. Perbandingan fitur dengan VLC ada di [website](https://zenplay-app.github.io/#pilih).</sub>

## Memasang

**Windows 10 dan 11 (64-bit).** Jalankan `ZENPLAY-Pemasang.exe`. Pemasangnya belum bertanda tangan digital, jadi Windows bisa memberi peringatan: pilih "Info selengkapnya", lalu "Tetap jalankan".

**Ubuntu 26.04 (Intel atau AMD 64-bit).** Ekstrak `ZENPLAY-Linux.zip`, buka terminal di foldernya, lalu:

    bash pasang.sh

**Memperbarui.** Tekan `F5`, buka Tentang, lalu "Cek" di baris Pembaruan.

## Lisensi

ZENPLAY gratis untuk dipakai sendiri dan untuk keperluan nonkomersial, menurut [PolyForm Strict 1.0.0 dan ketentuan tambahannya](LICENSE).

| | |
|---|---|
| Memakainya di rumah, sekolah, atau lembaga nirlaba | Boleh, gratis |
| Membagikan tautan unduhan resminya | Selalu boleh |
| Membagikan ulang berkasnya, menjualnya, mengubahnya, atau memasukkannya ke produk lain | Perlu izin tertulis dan lisensi berbayar |
| Memakainya untuk usaha | Perlu izin tertulis dan lisensi berbayar |

Mau memakainya untuk usaha? [Tanyakan di sini](https://github.com/AuraXaviera/ZENPLAY/issues). Versi 0.8.0 dan sebelumnya tetap berlisensi GPL-3.0.

Dibuat dengan [mpv](https://mpv.io) dan [FFmpeg](https://ffmpeg.org) (LGPL 2.1; kode sumbernya ada di setiap rilis). Kamus terjemahannya dari [Mozilla](https://github.com/mozilla/translations). Film di gambar adalah ilustrasi buatan sendiri.

Menemukan masalah? [Laporkan di sini](https://github.com/AuraXaviera/ZENPLAY/issues).

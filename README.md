<div align="center">

<img src="ikon.svg" width="96" alt="">

# ZENPLAY

**Pemutar video dan musik yang ringan untuk Windows dan Linux.**<br>
Menerjemahkan subtitle Inggris ke Indonesia tanpa internet. Gratis, tanpa iklan, tanpa akun.

[**Unduh untuk Windows**](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Pemasang.exe) ·
[Windows portabel](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Portabel.zip) ·
[Linux](https://github.com/AuraXaviera/ZENPLAY/releases/latest/download/ZENPLAY-Linux.zip) ·
[Website](https://auraxaviera.github.io/ZENPLAY/)

<img src="gambar/utama.webp" alt="ZENPLAY memutar film dengan subtitle dan bilah kontrol yang melayang">

</div>

## Yang bisa dilakukan

- **Subtitle Inggris jadi Indonesia** dengan `Shift+J`, satu film atau satu folder, tanpa internet.
- **Cari dialog di semua film** dengan `Ctrl+/`, lalu langsung ke adegannya.
- **Belajar bahasa**: tekan `D`, pilih kata, lihat artinya dari kamus yang kamu tambahkan sendiri, simpan, lalu latih lagi.
- **Lewati lagu pembuka dan penutup** dengan `K`.
- **Pustaka serial** yang mengingat episode dan menit terakhir.
- **HP jadi remote** lewat Wi-Fi yang sama.
- **Bahasa Indonesia dan Inggris**, bisa diganti kapan saja di Pengaturan.
- **Hampir semua format**, termasuk HEVC, AV1, HDR10, dan Dolby Vision. Sudah diuji sampai 8K.

| Terjemahan di komputer sendiri | Cari dialog |
|---|---|
| ![Subtitle yang sudah diterjemahkan](gambar/baca.webp) | ![Hasil pencarian dialog](gambar/kalimat.webp) |
| **Arti kata** | **Mode terang** |
| ![Kartu arti kata](gambar/kata.webp) | ![Panel suara dan equalizer](gambar/suara-terang.webp) |

## Dibanding PotPlayer

Diukur bergantian di satu komputer, dengan akselerasi kartu grafis PotPlayer dinyalakan.

| | ZENPLAY | PotPlayer |
|---|---|---|
| Memori saat memutar 4K | **143 sampai 155 MB** | 435 sampai 447 MB |
| Memori saat memutar 1080p | **55 MB** | 112 MB |
| Memori kartu grafis saat 4K | **395 MB** | 640 MB |
| Sampai gambar pertama tampil | **0,44 detik** | 1,8 detik |
| Beban satu inti prosesor saat 4K | 6% | 5 sampai 10% |
| Beban satu inti prosesor saat 1080p | 5,4% | **3,4 sampai 3,8%** |

<sub>25 Desember 2026, ZENPLAY 0.3.0 dan PotPlayer 26.10.21, Core i5-10500, GTX 1650 SUPER, Windows 11, video uji tanpa suara. Jendela PotPlayer sedikit lebih besar saat diukur. Hasil di komputermu bisa berbeda. Perbandingan fitur dengan VLC ada di [website](https://auraxaviera.github.io/ZENPLAY/#banding).</sub>

## Memasang

**Windows 10 dan 11 (64-bit).** Jalankan `ZENPLAY-Pemasang.exe`. Pemasangnya belum bertanda tangan digital, jadi Windows bisa memberi peringatan: pilih "Info selengkapnya", lalu "Tetap jalankan".

**Ubuntu 26.04 (Intel atau AMD 64-bit).** Ekstrak `ZENPLAY-Linux.zip`, buka terminal di foldernya, lalu:

    bash pasang.sh

**Memperbarui.** Tekan `F5`, buka Tentang, lalu "Cek" di baris Pembaruan.

## Lisensi

GPL-3.0. Kode sumber ZENPLAY ikut di dalam setiap paket: folder `sumber` di Windows, dan `..._sumber.tar.gz` di ZIP Linux. Dibuat dengan [mpv](https://mpv.io) dan [FFmpeg](https://ffmpeg.org); kamus terjemahannya dari [Mozilla](https://github.com/mozilla/translations). Film di gambar adalah ilustrasi buatan sendiri.

Menemukan masalah? [Laporkan di sini](https://github.com/AuraXaviera/ZENPLAY/issues).

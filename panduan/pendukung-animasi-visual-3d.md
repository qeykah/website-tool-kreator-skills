# Pendukung Animasi Visual dan Produksi Video 3D untuk Website Tool Kreator

Panduan ini adaptasi metode dari lima library terbuka yaitu anime.js dan react-spring dan PixiJS dan p5.js dan D3.
Isi panduan ini tulisan sendiri untuk repo Website Tool Kreator.
Kode repo asing tidak dijalankan dan tidak disalin ke repo ini.
Agent hanya memakai panduan ini untuk memilih alat dan merancang gerakan.
Kode produksi ditulis sendiri atau memakai library resmi sesudah lisensinya dicek ulang pada tanggal pemakaian.

## Kejujuran soal 3D

Kelima library ini bukan mesin model 3D sejati seperti pembuat objek bervolume dengan kamera mengelilingi model.
Perannya pendukung produksi video 3D dan visual berdimensi yaitu gerakan halus dan lapisan kedalaman dan partikel dan simulasi dan visual data.
Hasil terasa 3D bisa dibantu parallax lapisan dan bayangan dan skala dan partikel depan belakang.
Bila tugas benar benar butuh model 3D berputar maka agent wajib menyatakan batas ini dan meminta persetujuan pemilik sebelum memilih mesin 3D lain.
Jangan mengklaim hasil 2D atau pseudo 3D sebagai render 3D sejati.

## Fokus repo ini

Fokus pendukungnya adalah antarmuka tool yang hidup cepat dan responsif.
Urutan pilihan awal untuk repo ini adalah react-spring atau anime.js lalu D3 atau PixiJS sesuai jenis tool.

## Pemakaian yang relevan

- react-spring untuk gerak pegas tombol kartu dan panel React.
- anime.js untuk animasi halaman non React dan urutan elemen.
- PixiJS untuk kanvas tool gambar stiker dan partikel.
- p5.js untuk tool generatif dan pratinjau pola.
- D3 untuk dashboard grafik dan hasil analisa tool.

## Tabel memilih library

| Library | Kekuatan utama | Cocok untuk | Bukan untuk | Lisensi yang wajib dicek ulang |
|---|---|---|---|---|
| anime.js https://github.com/juliangarnier/anime | Timeline dan easing halus untuk DOM dan SVG dan objek | Teks masuk transisi sorotan urutan adegan | Ribuan partikel dan model 3D | MIT pada repo saat panduan dibuat |
| react-spring https://github.com/pmndrs/react-spring | Gerak pegas fisika yang terasa alami di React | Kartu panel tombol dan pratinjau interaktif React | Video render non React dan partikel besar | MIT pada repo saat panduan dibuat |
| PixiJS https://github.com/pixijs/pixijs | Renderer 2D WebGL cepat untuk sprite dan partikel | Partikel latar bergerak lapisan kedalaman pseudo 3D | Model 3D sejati dan diagram data | MIT pada repo saat panduan dibuat |
| p5.js https://github.com/processing/p5.js | Sketsa kreatif dan simulasi cepat di kanvas | Pola generatif simulasi uji adegan visual eksperimen | Antarmuka produksi besar tanpa optimasi | LGPL-2.1 pada repo saat panduan dibuat dan kewajiban lisensinya wajib dipahami sebelum dipakai komersial |
| D3 https://github.com/d3/d3 | Mengikat data ke SVG dan grafik | Grafik tren diagram peta visual angka | Partikel dan animasi tokoh | ISC pada repo saat panduan dibuat |

## Alur kerja agent

1. Tulis tujuan adegan dalam satu kalimat dan tentukan apakah kebutuhan utamanya gerakan atau partikel atau simulasi atau data atau antarmuka.
2. Pilih satu library utama dari tabel dan tulis alasan pilihannya.
3. Buat demo satu adegan pendek dulu sebelum produksi penuh kecuali pemilik eksplisit memilih langsung.
4. Kunci durasi dan rasio dan zona aman teks dan kecepatan gerak sebelum render.
5. Untuk video render frame demi frame dengan waktu tetap per frame agar gerakan tidak bergantung kecepatan komputer.
6. Catat benih acak untuk partikel atau pola acak agar hasil bisa diulang sama.
7. Periksa hasil di ukuran HP dan matikan atau kurangi gerak bila teks sulit dibaca.
8. Catat nama library dan versi dan lisensi dan tautan sumber pada arsip produksi.
9. Publikasi dan biaya dan pemakaian akun menunggu persetujuan pemilik.

## Aturan gerak yang enak ditonton

- Satu adegan cukup satu gerakan utama dan satu gerakan pendukung.
- Teks penting masuk lalu diam cukup lama untuk dibaca dan baru keluar.
- Easing masuk lebih lembut daripada easing keluar agar mata tidak kaget.
- Partikel berada di belakang teks utama atau sangat tipis di depan.
- Kedalaman pseudo 3D memakai tiga lapisan yaitu latar tengah dan depan dengan kecepatan parallax berbeda.
- Hindari kedip cepat dan guncangan berulang dan gerakan yang memicu pusing.
- Sediakan versi gerak dikurangi untuk halaman web dan aplikasi.

## Batas khusus repo ini

Pilih satu mesin animasi utama per halaman agar bundle tidak berat. Sediakan pilihan gerak dikurangi dan uji di HP kelas bawah.

## Prompt siap tempel untuk agent

```text
Pakai panduan pendukung animasi visual repo ini.
Tujuan adegan saya adalah [isi tujuan].
Formatnya [9:16 atau 16:9 atau halaman web] dan durasinya [isi durasi].
Pilih satu library utama dari anime.js react-spring PixiJS p5.js atau D3 dan jelaskan alasannya.
Jangan menjalankan atau menyalin kode repo asing dan cek lisensi library sebelum memakai.
Buat demo satu adegan dulu lalu laporkan hasil uji dan batasnya dengan jujur.
Jangan mengklaim pseudo 3D sebagai model 3D sejati.
```

## Ceklis QC

- Library utama hanya satu dan alasannya tertulis.
- Lisensi dan versi library sudah dicek ulang.
- Demo satu adegan sudah dilihat sebelum produksi penuh.
- Teks terbaca di HP dan tidak tertutup efek atau tombol platform.
- Gerakan tidak berkedip cepat dan tidak membuat pusing.
- Data pada grafik sama dengan sumbernya.
- Benih acak dan pengaturan render tercatat.
- Status dilaporkan jujur sebagai rencana atau demo atau sudah dibuat atau sudah diuji atau belum diuji.

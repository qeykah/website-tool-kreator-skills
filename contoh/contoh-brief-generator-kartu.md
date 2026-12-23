# Contoh Brief Generator Kartu Anggota

Contoh ini fiktif dan aman dipakai sebagai latihan. Nama dan nomor pada
contoh hasil harus dibuat sebagai data contoh bukan data orang nyata.

## Satu kalimat manfaat

Tool ini membantu komunitas membuat kartu anggota digital dari nama peran
dan foto pilihan menjadi gambar PNG siap unduh tanpa aplikasi desain.

## Pengguna dan masalah

Pengurus komunitas kecil membutuhkan kartu yang seragam untuk anggota baru.
Cara manual di aplikasi desain memakan waktu dan hasilnya tidak konsisten.

## Masukan

- Nama tampil maksimal 40 karakter.
- Peran atau jabatan maksimal 30 karakter.
- Foto opsional berformat JPG PNG atau WebP.
- Pilihan tema warna yang sudah ditentukan.
- Nomor anggota dibuat sistem bila fitur itu disetujui pemilik.

## Keluaran

- Pratinjau kartu yang sama persis dengan hasil unduh.
- File PNG berukuran cukup tajam untuk dibagikan.
- Tombol unduh dan buat kartu lain.
- Pesan jelas bila foto terlalu besar atau format tidak didukung.

## Alur

1. Pengguna mengisi nama dan peran.
2. Pengguna memilih foto atau memakai inisial.
3. Pratinjau berubah langsung.
4. Pengguna menekan Unduh PNG.
5. File hasil terbuka dan teksnya terbaca.

## Keputusan teknis

Proses gambar dilakukan di peramban agar foto tidak perlu diunggah.
Nomor unik yang harus tidak bentrok membutuhkan server dan persetujuan
pemilik karena ada penyimpanan serta aturan penerbitan nomor.

## Batas versi pertama

- Satu ukuran kartu.
- Empat tema warna.
- Tanpa akun dan tanpa riwayat server.
- Tanpa penghapusan latar otomatis.

## Uji wajib

- Nama panjang tidak keluar kartu.
- Foto tegak dan mendatar tidak terdistorsi parah.
- Tanpa foto tetap menghasilkan kartu rapi.
- PNG hasil unduhan sama dengan pratinjau.
- Lebar HP 360 piksel tidak memotong tombol unduh.
- Teks kecil tetap terbaca sesudah diunduh.

## SEO

Halaman menjelaskan cara membuat kartu anggota komunitas contoh tema dan
tanya jawab privasi foto. Local hanya disebut bila komunitas punya wilayah
layanan nyata; jangan mengarang alamat sekretariat.

## Gerbang rilis

Demo tema dan hasil PNG disetujui pemilik sebelum deploy. Penerbitan nomor
resmi dan penyimpanan data anggota adalah keputusan terpisah.

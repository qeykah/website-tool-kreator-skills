# 05 Keamanan dan Privasi

Tool publik akan dicoba dengan masukan aneh. Keamanan dirancang sejak awal
terutama bila tool menerima file teks bebas atau memanggil API luar.

## Prinsip data minimal

- Minta hanya data yang dibutuhkan untuk menghasilkan keluaran.
- Proses di perangkat bila memungkinkan.
- Simpan data sesingkat mungkin.
- Jelaskan tujuan penyimpanan sebelum pengguna mengunggah.
- Beri cara menghapus hasil atau riwayat lokal bila fitur itu ada.

## Validasi masukan

- Periksa tipe ukuran jumlah dan panjang masukan.
- Jangan percaya ekstensi nama file atau tipe yang diklaim peramban saja.
- Tolak file yang rusak dengan pesan aman.
- Batasi dimensi gambar dan durasi media untuk mencegah beban berlebih.
- Normalisasi teks sebelum diproses dan escape saat ditampilkan.

## Keluaran aman

- Teks dari pengguna tidak boleh dijalankan sebagai HTML atau skrip.
- Nama file unduhan dibersihkan dari karakter berbahaya.
- Tautan buatan pengguna divalidasi skemanya.
- Hasil yang dibagikan tidak memuat data pengguna lain.

## Server dan API

- Rahasia hanya berada di penyimpanan rahasia server.
- Kunci publik dibatasi domain dan kuota bila layanan mendukung.
- Terapkan batas laju dan batas ukuran permintaan.
- Catat kesalahan tanpa mencatat isi file atau data sensitif.
- Perbarui dependensi dan hapus paket yang tidak dipakai.
- Gunakan HTTPS untuk halaman dan API.

## Akun dan izin

Fitur akun hanya ditambah bila manfaatnya jelas. Kata sandi tidak pernah
diminta lewat chat atau formulir buatan sendiri yang tidak aman. Gunakan
penyedia identitas tepercaya dan prinsip izin paling kecil.

## Penyalahgunaan

Siapkan batas untuk spam unggahan berulang dan permintaan mahal. Bila tool
memakai API berbayar hitung biaya per permintaan dan tetapkan pagar sebelum
publikasi. Pembukaan kuota besar membutuhkan persetujuan pemilik.

## Respons insiden sederhana

1. Hentikan fitur yang bermasalah bila risiko berlanjut.
2. Catat waktu gejala dan ruang lingkup tanpa menyebar data sensitif.
3. Perbaiki penyebab dan uji ulang jalur yang terdampak.
4. Beri tahu pemilik dengan fakta yang terbukti dan yang belum diketahui.
5. Ubah rahasia yang mungkin bocor melalui jalur resmi layanan.

Jangan mengklaim aman mutlak. Laporkan kontrol yang diterapkan dan risiko
sisa dengan bahasa yang jujur.

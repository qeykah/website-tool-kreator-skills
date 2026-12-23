# 02 Arsitektur Tool Web

Pilih arsitektur paling sederhana yang sanggup menyelesaikan pekerjaan
dengan aman. Kompleksitas tambahan harus membayar dirinya dengan manfaat
yang terlihat.

## Tiga pola utama

### Proses di peramban

Cocok untuk penghitung teks generator sederhana kompresor gambar ringan
dan konverter format kecil.

Kelebihan:

- Cepat karena tidak menunggu server.
- Privasi lebih baik karena file tetap di perangkat.
- Biaya hosting rendah.

Batas:

- Perangkat lemah bisa lambat untuk file besar.
- Kode publik tidak boleh memuat rahasia.
- Hasil bergantung pada kemampuan peramban.

### Proses di server

Cocok untuk video besar antrean panjang integrasi API rahasia dan pekerjaan
yang butuh perangkat lunak khusus.

Kelebihan:

- Konsisten di banyak perangkat.
- Rahasia API bisa disimpan di server.
- Proses berat tidak membebani HP pengguna.

Batas:

- Ada biaya dan risiko penyalahgunaan.
- Perlu batas laju antrean dan pembersihan file sementara.
- Privasi harus dijelaskan dengan jujur.

### Pola campuran

Peramban memeriksa dan menyiapkan masukan lalu server melakukan bagian
berat. Pola ini baik bila validasi awal menghemat unggahan yang pasti gagal.

## Lapisan halaman

1. Antarmuka: label input tombol status dan hasil.
2. Validasi: format ukuran dan kelengkapan.
3. Proses inti: fungsi murni yang mudah diuji.
4. Keluaran: pratinjau salin unduh atau bagikan.
5. Penanganan gagal: pesan penyebab dan langkah perbaikan.

Pisahkan proses inti dari tampilan agar logika bisa diuji tanpa mengklik
seluruh halaman berulang kali.

## Keadaan antarmuka

Setiap tool wajib punya keadaan berikut:

- Awal: siap menerima masukan.
- Terisi: masukan valid dan aksi utama aktif.
- Memproses: indikator jelas dan tombol dicegah klik ganda.
- Berhasil: hasil terlihat dan aksi lanjutan tersedia.
- Gagal: masukan tetap ada dan penyebab dijelaskan.
- Kosong: belum ada hasil dan pengguna tahu langkah pertama.

## Batas dan perlindungan beban

- Tetapkan ukuran dan jumlah maksimum.
- Beri batas waktu proses.
- Gunakan antrean untuk pekerjaan server yang lama.
- Batasi permintaan berulang dari satu pengguna.
- Hapus file sementara sesudah selesai atau kedaluwarsa.

## Uji arsitektur

Uji fungsi inti dengan masukan normal batas maksimum masukan rusak dan
masukan kosong. Uji antarmuka dengan klik nyata sampai hasil akhir.
Keduanya dibutuhkan; lulus salah satu belum berarti tool siap rilis.

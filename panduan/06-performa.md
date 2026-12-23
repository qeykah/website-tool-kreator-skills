# 06 Performa

Tool yang lambat terasa rusak walaupun fungsinya benar. Performa diukur pada
perangkat dan koneksi yang mirip pengguna nyata bukan hanya komputer pembuat.

## Anggaran awal

Tetapkan anggaran sebelum memilih pustaka:

- Halaman tool bisa berinteraksi secepat mungkin pada HP kelas menengah.
- JavaScript awal hanya untuk fungsi yang terlihat dan dibutuhkan.
- Gambar hero tidak menghalangi area tool.
- Font dibatasi jumlah dan ketebalannya.
- Skrip pihak ketiga harus punya pemilik manfaat dan alasan jelas.

Angka anggaran disesuaikan dengan tool. Yang penting anggaran ditulis lalu
diukur bukan sekadar berharap halaman terasa ringan.

## Teknik muat cepat

- Tulis HTML yang bermakna sebelum JavaScript berjalan.
- Muat modul berat saat fitur dipilih.
- Kompres dan ubah ukuran gambar sesuai tampilannya.
- Gunakan format gambar modern dengan cadangan yang masuk akal.
- Hindari animasi yang memicu tata letak berulang.
- Simpan aset statis dengan cache yang benar dan nama versi.

## Proses berat

- Jalankan pekerjaan peramban yang lama di worker bila cocok.
- Pecah proses besar dan tampilkan kemajuan.
- Beri tombol batal untuk proses panjang.
- Di server gunakan antrean dan batas waktu.
- Jangan mengunggah file yang sudah pasti ditolak validasi awal.

## Pengukuran

Ukur sekurang-kurangnya:

1. Waktu sampai tool bisa dipakai.
2. Waktu proses contoh kecil dan contoh besar.
3. Ukuran unduhan awal halaman.
4. Pergeseran tata letak saat hasil muncul.
5. Perilaku pada koneksi lambat dan mode hemat data.

Skor laboratorium berguna sebagai petunjuk tetapi bukan bukti tunggal.
Tampilan dan kecepatan di HP nyata tetap penentu akhir.

## Kebersihan berkala

- Hapus pustaka dan gambar yang tidak dipakai.
- Periksa skrip pihak ketiga yang sudah tidak memberi nilai.
- Uji ulang sesudah menambah fitur besar.
- Catat regresi performa bersama perubahan yang menyebabkannya.

# Skills Website Tool Kreator

Paket skill publik berbahasa Indonesia untuk membuat tool web yang ringan
responsif aman cepat mudah diakses dan benar-benar berfungsi.

Paket ini ditujukan untuk kreator pemilik situs dan agent AI yang membantu
membangun halaman tool seperti generator kartu kompresor gambar pembuat
judul penghitung karakter konverter format dan tool utilitas lain.

## Prinsip utama

1. Tool harus menyelesaikan pekerjaan nyata bukan tombol pajangan.
2. Pengguna HP adalah prioritas pertama.
3. Demo dan uji ujung ke ujung mendahului deploy.
4. Deploy publikasi biaya akun DNS dan produksi butuh persetujuan pemilik.
5. SEO dikerjakan dengan lima teknik sekaligus.
6. Data pengguna diproses seminimal mungkin dan tidak dikirim diam-diam.
7. Klaim selesai hanya sesudah bukti uji dicatat jujur.

## Cara memakai paket ini

- Tempel isi `SKILL.md` ke agent AI agar aturan topik ini dipakai otomatis.
- Isi `template/template-brief-tool.md` sebelum mulai membuat tool.
- Ikuti urutan folder `panduan` dari brief sampai performa.
- Gunakan `seo/lima-teknik-seo.md` untuk rencana penemuan di mesin pencari.
- Salin prompt di folder `prompt` untuk membuat atau mengaudit tool.
- Tutup pekerjaan dengan checklist di folder `qc`.

## Struktur paket

```text
.
|-- README.md
|-- SKILL.md
|-- .gitignore
|-- panduan/
|   |-- 01-brief-dan-ruang-lingkup.md
|   |-- 02-arsitektur-tool-web.md
|   |-- 03-ui-ux-responsif.md
|   |-- 04-aksesibilitas.md
|   |-- 05-keamanan.md
|   `-- 06-performa.md
|-- seo/
|   `-- lima-teknik-seo.md
|-- template/
|   |-- struktur-halaman.md
|   `-- template-brief-tool.md
|-- contoh/
|   |-- contoh-brief-generator-kartu.md
|   `-- contoh-brief-kompres-gambar.md
|-- prompt/
|   |-- prompt-agent-pembuat-tool.md
|   `-- prompt-audit-tool.md
`-- qc/
    |-- checklist-qc-hp.md
    `-- checklist-rilis.md
```

## Alur kerja ringkas

1. Brief jelas: masalah pengguna masukan keluaran dan batas tool.
2. Prototipe demo yang bisa diklik dan menghasilkan keluaran nyata.
3. Uji fungsi utama kasus kosong kasus salah dan file besar.
4. Uji tampilan HP sempit tablet dan desktop.
5. Audit aksesibilitas keamanan performa dan SEO.
6. Minta persetujuan pemilik sebelum deploy atau publikasi.
7. Sesudah tayang verifikasi alamat publik dan catat hasilnya.

## Batas paket ini

Paket ini adalah panduan dan template. Paket ini tidak menjanjikan peringkat
mesin pencari tidak menggantikan uji perangkat nyata dan tidak memberi izin
mengubah situs produksi. Setiap perubahan berisiko tetap menunggu persetujuan
pemilik situs.

## Lisensi penggunaan

Gunakan adaptasi dan bagikan paket ini untuk belajar dan membangun tool
dengan tetap menjaga atribusi sumber bila Anda menerbitkannya ulang.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk antarmuka tool yang hidup cepat dan responsif.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.

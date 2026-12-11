# Nulis — design

## Tujuan
Aplikasi catatan tulisan tangan mirip GoodNotes, dipakai sendiri, di Xiaomi Pad 6S Pro dengan Xiaomi Focus Pen. Yang paling penting: enak buat nulis, goresan melebar mengikuti tekanan, catatan tidak hilang.

**Bukan tujuan:** multi-user/login, iOS, rilis Play Store, kolaborasi, server.
**Gagal kalau:** nulis terasa lag, telapak tangan ikut mencoret, atau catatan hilang.

## Pendekatan
| Pilihan | Untung / rugi |
|---|---|
| **Android native (Kotlin, Compose, Jetpack Ink)** — dipilih | Ink sudah menyediakan goresan peka tekanan dan low-latency. Android saja. |
| React Native | Kanvas tetap harus native (Kotlin + Ink) plus jembatan ke JS. Untungnya (iOS) tidak dipakai. |
| Flutter | Mesin goresan dan penghapus ditulis sendiri. |
| Hybrid Flutter + native view | Dua bahasa, gestur bentrok. |

## Perilaku

### Notebook
- Buat baru: nama, cover (sekitar 8 bawaan atau foto sendiri), jenis halaman: bergaris, kotak, polos.
- Jarak garis/kotak: rapat, sedang, lebar, atau angka mm sendiri.
- Daftar notebook: buka, ganti nama, hapus (dengan konfirmasi).

### Halaman
- Halaman seukuran kertas, bersusun ke bawah.
- Tarik melewati halaman terakhir menambah halaman baru.
- Jari hanya untuk geser dan cubit-zoom, tidak pernah menulis. Hanya pena yang menulis.

### Alat
- Pena peka tekanan, pensil bertekstur, stabilo transparan, kaligrafi, pena tebal tetap.
- Penghapus dua mode: satu goresan utuh, atau hanya bagian yang digosok.
- Warna: roda warna bebas, input hex, simpan favorit.
- Ketebalan: slider, plus 3 preset yang bisa diubah. Berlaku untuk semua alat tulis dan penghapus (ukurannya diingat per alat).
- Pensil: warna bisa diganti, plus pengatur kepekatan (opacity). Default lebih gelap daripada abu-abu di tes pena (terlalu pudar di kertas putih).
- Warna kertas per notebook, dipilih saat membuat dan bisa diganti: putih, kuning, biru, merah muda, hijau (warna kertas binder).
- Undo/redo.
- Tombol Focus Pen untuk ganti ke penghapus (tergantung hasil tes perangkat; kalau sistem tidak meneruskan tombolnya, pakai tombol di toolbar).
- Simpan otomatis, tanpa tombol simpan.

## Navigasi ala GoodNotes (permintaan user dengan screenshot referensi; menang atas bagian di atas kalau beda)

### Beranda
- Sidebar kiri: Dokumen, Favorit, Sampah. Atas: cari judul, pengaturan.
- Tombol "+ Baru" (notebook, folder), urutkan (tanggal/nama), mode pilih banyak.
- Kartu: cover, bintang favorit, nama + menu, tanggal. Folder bisa berisi notebook.
- Sampah: bisa dipulihkan atau dihapus permanen (konfirmasi).

### Tab
- Notebook yang dibuka menjadi tab di atas; tab beranda selalu ada; tab bisa ditutup. Tab terbuka diingat.

### Pengaturan
- Tema terang atau gelap.

### Notebook baru
- Dialog: judul, pratinjau cover dan kertas di kiri, galeri template berkategori di kanan.
- Dropdown ukuran (A7, A6, A5, A4, A3, Letter, Tabloid), orientasi tegak/mendatar, warna kertas (tambah gelap).
- Template kertas: polos, titik, bergaris rapat/lebar, kotak, Cornell, legal, satu kolom, planner bulanan, daftar tugas. Jarak mm sendiri tetap ada.
- Cover jauh lebih banyak, berkategori (polos, simpel, cerah, perayaan, motif), digambar sendiri dengan gaya serupa referensi (bukan menyalin gambar GoodNotes), plus foto sendiri.

### Editor
- Cover tampil sebagai halaman pertama dan bisa ditulisi.
- Baris atas: panel halaman, alat (pena, penghapus), tambah halaman, menu.
- Toolbar melayang: undo/redo, jenis pena, ketebalan, titik warna cepat.
- Tata letak persis mengikuti screenshot referensi user: bar atas biru tua di bawah tab (kiri: tombol panel halaman; tengah: alat berikon, alat aktif berlatar terang; kanan: tambah halaman, bagikan/ekspor, menu), lalu dua pil gelap melayang (undo/redo terpisah; ikon jenis pena, pemisah, 3 ketebalan, titik warna, "+" warna). Ikon, bukan teks. Tombol lasso/teks/bentuk muncul saat fiturnya dibuat (jangan pasang tombol mati). Tanpa AI dan mikrofon.
- Panel kiri: miniatur halaman. Indikator "1 dari 3" dan tombol zoom dengan persen.

### Tidak dibuat
Berbagi/kolaborasi, toko, fitur AI, rekam suara, whiteboard, pilihan bahasa. Impor PDF (buka PDF lalu ditulisi) **masuk sebagai fitur**, tapi dikerjakan belakangan, setelah tampilan dan editor selesai dicoba; tidak ikut ronde tes sekarang.

## Urutan pengerjaan (usulanku)
0. **Tes perangkat:** tekanan dan tombol Focus Pen sampai ke aplikasi; brush pensil dan kaligrafi bisa dibuat. Gagal di sini berarti desain dibahas lagi.
1. **Inti:** notebook, halaman, semua alat di atas.
2. **Aman:** ekspor PDF, backup dan pulihkan ke satu file. Lewat pemilih file Android, jadi bisa juga disimpan manual ke folder Google Drive.
3. **Tambahan:** lasso, garis lurus dan bentuk otomatis, kotak teks, tempel foto.
4. **Nanti:** cari tulisan tangan, sambungan Google Drive di pengaturan (backup otomatis).

Versi pertama yang dipakai harian = tahap 0–2.

## Teknis
- Kotlin, Jetpack Compose, androidx.ink, Room. minSdk 29.
- Penghapus sebagian butuh androidx.ink 1.1 (masih alpha): kunci versinya.
- Tabel `notebook` (nama, cover, jenis halaman, jarak) dan `page` (notebook, urutan, goresan sebagai blob).
- Latar kertas digambar dari setelan, tidak disimpan sebagai gambar.
- PDF pakai `android.graphics.pdf.PdfDocument` bawaan.

## Keputusanku (koreksi kalau salah)
- Kertas satu ukuran: A4 tegak.
- Google Drive: backup supaya catatan selamat kalau aplikasi terhapus. Android tidak memberi aplikasi kesempatan bertanya saat di-uninstall, jadi opsinya ada di pengaturan.
- Fitur tambahan dari nomor 8 semua masuk, tapi setelah inti dan backup.

## Belum diverifikasi
- Tekanan dan tombol Focus Pen di HyperOS.
- Tekstur pensil dan bentuk kaligrafi di Jetpack Ink (bukan brush siap pakai).
- Pengenalan tulisan tangan bahasa Indonesia (kandidat: ML Kit Digital Ink Recognition).
- Latensi nyata di perangkat.

## Diserahkan ke builder
Desain visual (Nara), struktur kode, skema detail dan migrasi.

## Tim
Rani (rencana), Galih (editor), Bima (layar di luar editor), Wulan (database), Nara (desain), Dimas (build), Laras (review), Sekar (tes). Semua coding pakai `ponytail:ponytail`.

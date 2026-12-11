# Checkpoint 2026-12-10 (kuota 5 jam ~89%, batas user 93%)

Spec: specs/2026-12-10-nulis-design.md · Rencana: plans/2026-12-10-nulis.md · Belum ada commit.

## Selesai
- T1 setup, T2 tes pena (GO), T4 database, T5 daftar notebook + ikon, T6 editor + autosave (user: aman).
- U1 skema v2 + migrasi (38 tes lulus). Cadangan data v1 tablet: backup-device/before-v2.tar.

## Sedang / terpotong
- U2 Bima (beranda, tab, tema gelap, cover, dialog baru): **selesai dan terpasang**, build + 46 tes lulus; detail di CHECKPOINT-bima.md. Baru beranda yang dilihat di tablet; sisanya belum dicoba/direview.

## Berikutnya (urut)
1. Cek `gradlew assembleDebug`, selesaikan sisa U2, pasang dengan `adb install -r` (device c5cbe8e3).
2. U3 Galih: **bug** setelah tambah halaman, latar bisa di-scroll tapi tulisan diam di tengah (notebook "Miaw"). Lalu toolbar, template/ukuran kertas, miniatur, ukuran/warna alat, undo/redo.
3. Ekspor PDF, backup/restore, review (Laras), tes (Sekar), APK rilis. Impor PDF belakangan.

## Update terbaru (menggantikan "Berikutnya" butir 1-2)
- Bug tulisan diam diperbaiki; U3 (toolbar, undo, ukuran/warna, template, cover halaman 1, miniatur, tambah halaman mulus) selesai ter-build, **belum dipasang/dicek di tablet**.
- Berikutnya: pasang `install -r` app + test APK, `am instrument`, user coba; lalu U4 (di plan).

## Aturan
- Semua coding pakai ponytail. Jangan uninstall, `pm clear`, atau connectedAndroidTest (data user).
- Belum terjawab: setelah buka ulang notebook yang kena bug, tulisan di posisi semula atau bergeser?

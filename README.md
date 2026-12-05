# Pendidikan Pancasila SMP (Fase D, Kelas VII–IX)

Aplikasi administrasi guru Pendidikan Pancasila: modul ajar (26 modul), LKPD, prota/prosem/ATP/kalender, soal + kunci (156 soal) dan rubrik, jurnal, presensi, nilai, kelas, MGMP, peran tambahan, dokumen tersimpan, cadangan data. Semua dokumen A4, bisa diunduh PDF/Word/Excel dan diedit ulang. Struktur sama dengan proyek PJOK Guru SD.

## Cara pakai di GitHub
1. Buat repositori baru, unggah seluruh isi folder ini (termasuk `.github`).
2. Tab **Actions** > workflow **Build APK** berjalan otomatis (atau *Run workflow*).
3. Unduh artifact `Pancasila-Guru-SMP-debug-apk`, ekstrak, pasang `app-debug.apk`.

## Struktur
- `www/index.html` antarmuka dan generator dokumen
- `www/data-pp.js` katalog modul, ATP/TP, rubrik, bank soal, kelengkapan modul (dari master)
- `www/master-data.js` isi dokumen master + 26 modul + skenario per pertemuan
- `www/skenario.js` 8 model skenario pembelajaran, kelengkapan modul, prompt visual
- `assets/` sumber ikon; ikon Android dibuat otomatis saat build

## Catatan
- Sumber isi: MASTER PENDIDIKAN PANCASILA SMP FASE D (VII–IX). Alokasi contoh: 2 pertemuan x 2 JP per modul; sesuaikan KOSP dan kalender sekolah.
- Soal dan pengayaan modul ditulis tambahan; guru perlu menelaah dan memeriksa rujukan peraturan pada sumber resmi terbaru.
- Data tersimpan di perangkat (localStorage); gunakan menu Cadangan Data sebelum mencopot aplikasi.

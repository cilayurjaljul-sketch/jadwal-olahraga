# Jadwal Olahraga (GerakYuk) - APK via GitHub Actions

## Cara membuat APK
1. Buat repository baru di GitHub (kosong).
2. Upload semua isi folder ini (termasuk folder `.github` dan `www`) ke branch `main`.
3. Buka tab **Actions**. Workflow **Build APK** jalan otomatis (sekitar 3-6 menit), atau klik **Run workflow**.
4. Setelah centang hijau, buka run tersebut, bagian **Artifacts**, unduh **JadwalOlahraga-APK** (zip berisi `app-debug.apk`).
5. Pindahkan APK ke HP, buka, izinkan install dari sumber tidak dikenal.

## Isi
- `www/index.html` : seluruh aplikasi (HTML + CSS + JS)
- `capacitor.config.json` : nama dan ID aplikasi
- `.github/workflows/build-apk.yml` : proses build otomatis
- `Kode Penting Jadwal Olahraga.md` : potongan kode inti untuk presentasi

Akun contoh: demo@olahraga.id / demo123

# Diary Kita

Web catatan pekerjaan dan file (Project 5).

## Fitur
- Login administrator dengan ID `admin`; password dibuat sendiri saat pertama dibuka dan hanya hash + salt yang disimpan di browser.
- Catatan pekerjaan: tambah, edit, hapus, duplikat, pin, cari, dan filter kategori/status/tanggal.
- Lampiran banyak file: foto, PDF, Word, Excel, dan file lain.
- Import backup JSON, CSV/TSV/TXT, serta foto/PDF/Word/Excel.
- Export backup JSON termasuk lampiran, Word, Excel, CSV, dan PDF lewat tampilan cetak.
- Tombol Logout dan ganti password di Pengaturan.

## Data
Versi GitHub Pages ini statis tanpa server. Catatan dan lampiran tersimpan di IndexedDB browser perangkat yang dipakai. Gunakan export/import backup JSON untuk memindahkan data ke perangkat lain.

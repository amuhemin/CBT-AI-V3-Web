# CBT-AI V3 — Web Edition

Versi web berbasis Flask dengan tampilan yang mengambil palet warna, layout, komponen, dan gaya visual dari `cbt-ai-v3-standalone.html`.

## Menjalankan

```bash
# Windows
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
py app.py

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Buka `http://127.0.0.1:5000`.

## Akun demo bawaan
- Dosen: `dosen` (password mengikuti data JSON awal)
- Mahasiswa: `mahasiswa`
- Admin Keuangan: `admin`

Password lama di `cbt_ai_data.json` di-hash otomatis saat pertama kali backend membaca data. File data sumber asli yang diunggah tidak ditimpa; aplikasi memakai salinan di folder proyek. Buat salinan cadangan `cbt_ai_data.json` sebelum uji coba.

## Fitur
- Login berbasis session dan role; pendaftaran mahasiswa dengan persetujuan admin.
- Admin: persetujuan mahasiswa, akun dosen, verifikasi pembayaran simulasi dan penerbitan token, riwayat pembayaran.
- Dosen: CRUD bank soal, buat/tutup/hapus ujian, rekap hasil, koreksi esai.
- Mahasiswa: daftar ujian, ajukan pembayaran simulasi, token tiga percobaan, pengerjaan, penyimpanan jawaban, timer server, submit otomatis saat waktu habis, riwayat hasil.
- PG dinilai server; esai menunggu dosen.

## Catatan penting
- Ini prototipe lokal. Pembayaran bukan transaksi uang sungguhan.
- Untuk deployment, atur `CBT_SECRET_KEY` dengan nilai acak rahasia, aktifkan HTTPS dan `COOKIE_SECURE=1`, gunakan database transaksional (mis. SQLite/PostgreSQL) dan backup berkala.
- Penyimpanan JSON cocok untuk pengembangan lokal/satu proses, bukan penggunaan serentak berskala besar.
- Aplikasi membatasi akses berdasarkan peran di server. Jangan jalankan mode debug di server publik.

## Perbaikan konsistensi data awal
Pada salinan data proyek, soal esai ID `3` yang dirujuk oleh ujian ID `1` tetapi tidak ada di JSON sumber dipulihkan berdasarkan definisi soal bawaan pada `main.py`. Berkas sumber unggahan tidak diubah. Soal ID `4` tetap dipertahankan untuk ujian VS Code.

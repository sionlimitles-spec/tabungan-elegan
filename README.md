# Tabungan Elegan

Dasbor tabungan pribadi satu halaman dengan tiga kantong: Dana Darurat, Liburan, dan Gadget. Dibuat dengan Tailwind CSS dan Alpine.js, tanpa server dan tanpa akun.

Demo langsung: https://tabungan-elegan.netlify.app

## Fitur

- Ringkasan total tabungan dengan progres terhadap target gabungan.
- Tiga kartu kantong dengan arc ring, persentase, saldo, dan target masing-masing.
- Tombol Tambah Transaksi yang selalu terlihat, dengan kontras tinggi.
- Modal setoran dengan validasi jumlah, keterangan, dan pilihan kantong.
- Saldo dan riwayat tersimpan di `localStorage` perangkat.
- Keadaan memuat, kosong, galat penyimpanan, dan galat boot.
- Data contoh pada kunjungan pertama, bisa dikosongkan lewat tombol Mulai dari nol.

## Menjalankan secara lokal

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`.

Tailwind dan Alpine dimuat dari CDN, jadi halaman membutuhkan koneksi internet saat pertama kali dibuka.

## Catatan data

Data contoh hanya untuk memperlihatkan tampilan. Setoran baru disimpan di perangkat yang sama dan tidak dikirim ke mana pun. Menghapus data situs di browser juga menghapus tabungan yang tersimpan.

## Aksesibilitas

- Semua teks memenuhi kontras WCAG AA terhadap permukaannya.
- Dialog memakai elemen native `dialog`, mendukung Escape, focus trap, dan pengembalian fokus.
- Form memiliki label, ringkasan galat yang dapat difokuskan, dan pesan galat inline.
- Target sentuh minimal 44px.
- Animasi berhenti saat `prefers-reduced-motion` aktif.
- Sudah diuji dengan axe untuk aturan WCAG A dan AA tanpa pelanggaran.

## Teknologi

- Tailwind CSS Play CDN
- Alpine.js 3.14
- Fraunces dan Plus Jakarta Sans dari Google Fonts

Tailwind Play CDN cocok untuk prototipe dan demo. Untuk produksi jangka panjang, pertimbangkan build Tailwind lokal agar tidak bergantung pada CDN.

# Draf Komentar Review GitHub — Belum Diposting

Komentar berikut adalah draf latihan. Komentar tidak diposting ke repository pihak lain agar tidak mengirim umpan balik tanpa koordinasi dengan maintainer atau pemilik PR.

1. **[Major] `scripts/serve.js:22-28`** Pemeriksaan containment menggunakan perbandingan awalan string, sehingga batas direktori yang dimaksud belum terjamin. **Saran:** hitung `path.relative(ROOT, resolved)` dan tolak path di luar root; tambahkan tes untuk direktori saudara. **Alasan:** server harus tetap membatasi file yang dapat dibaca ke direktori proyek.
2. **[Major] `scripts/validate-content.js:44-51`** Allowlist memeriksa subcommand awal, tetapi string command yang berisi operator shell masih lolos. **Saran:** validasi struktur command dan argumen, bukan string shell. **Alasan:** validator menyatakan perintah aman tanpa memastikan seluruh string hanya berisi satu operasi yang diizinkan.
3. **[Minor] `scripts/validate-content.js:138-144`** Check `command-matches` tanpa `pattern` saat ini lolos validasi. **Saran:** validasi field yang diwajibkan oleh masing-masing tipe check. **Alasan:** konten yang diterima sebaiknya dapat dijalankan oleh pemeriksa/simulator dan tidak gagal belakangan.
4. **[Minor] `src/app.js:38-40`** Semua error fetch ditampilkan seolah indeks belum dibuat. **Saran:** bedakan 404 dari error jaringan atau JSON. **Alasan:** pesan yang akurat mempercepat pengguna memperbaiki penyebab sebenarnya.
5. **[Nitpick] `scripts/build-index.js:34, 51-57`** Pengurutan memakai locale bawaan meskipun indeks disebut deterministik. **Saran:** gunakan aturan comparator yang eksplisit untuk key mesin. **Alasan:** hasil build lebih mudah direproduksi lintas lingkungan.

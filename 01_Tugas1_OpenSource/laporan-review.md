# Laporan Review Kode — Tugas 1 Open Source

## 1. Informasi Proyek

- **Nama reviewer:** Afreiza Danda Alfalah
- **Repository:** [MeridionLabs/OpenTrail](https://github.com/MeridionLabs/OpenTrail)
- **Commit yang ditinjau:** `1cf5e2f5fde914bba2a25c9d269c373f19188053`
- **Tanggal commit:** 18 Desember 2026
- **Bahasa:** JavaScript, HTML, dan CSS
- **Ukuran review:** 615 baris kode produksi (JS/HTML/CSS) dan 73 baris tes; total 688 baris. Data JSON, dokumentasi, konfigurasi, dan file dependensi tidak dihitung sebagai LOC kode.
- **Lisensi:** MIT
- **Aktivitas:** commit terakhir pada 18 Desember 2026; repository memiliki issue terbuka dan pull request terbuka saat dipilih.

Repository dipilih karena publik, berlisensi MIT, aktif, memiliki cakupan kode yang dapat ditinjau menyeluruh, dan menggunakan JavaScript/web yang sesuai dengan materi.

## 2. Metodologi

- Meninjau sumber aplikasi `scripts/`, `src/`, `styles/`, `index.html`, serta tes yang relevan.
- Menjalankan `npm run check`: validasi, pembuatan indeks, dan tes berhasil; 4 tes lulus.
- Menjalankan ESLint: tidak tersedia konfigurasi ESLint (`eslint.config.*` tidak ditemukan).
- Menjalankan Prettier: pemeriksaan menemukan 23 file belum sesuai format.
- `npm audit` tidak dapat menyelesaikan audit karena repository tidak menyertakan `package-lock.json`/lockfile.
- Menguji beberapa batas validator dengan fixture sementara; tidak mengubah atau menjalankan perintah yang dimasukkan ke fixture.

## 3. Ringkasan Temuan

| Severity | Jumlah |
|---|---:|
| Critical | 0 |
| Major | 3 |
| Minor | 6 |
| Nitpick | 1 |
| **Total** | **10** |

## 4. Tabel Temuan Lengkap

| No. | File:Baris | Kategori | Deskripsi temuan | Severity | Saran perbaikan |
|---:|---|---|---|---|---|
| 1 | `scripts/serve.js:22-28` | Keamanan / path | Pemeriksaan `resolved.startsWith(ROOT)` hanya membandingkan awalan teks. Direktori saudara yang namanya diawali path root dapat lolos pemeriksaan, sehingga batas direktori yang dimaksud tidak benar-benar dibuktikan. Server memang bind ke loopback, jadi paparan jaringan langsung dibatasi, tetapi pemeriksaan tetap perlu benar. | Major | Gunakan `path.relative(ROOT, resolved)` dan tolak hasil yang absolut atau dimulai segmen `..`; bila symlink dapat berada di bawah root, bandingkan juga hasil `realpath`. Tambahkan tes batas direktori. |
| 2 | `scripts/validate-content.js:44-51` | Keamanan / validasi perintah | Fungsi hanya memecah string berdasarkan whitespace dan memeriksa token pertama serta subcommand Git. Uji aman `isAllowlistedCommand("git status && echo ok")` menghasilkan `true`; tidak ada perintah yang dieksekusi. Ini berarti string yang menggabungkan lebih dari satu perintah dapat lolos dari validator allowlist. | Major | Representasikan perintah sebagai struktur argv/subcommand, bukan string shell bebas; tolak operator kontrol shell dan validasi setiap argumen sesuai subcommand. Jangan meneruskan string tervalidasi ke shell. |
| 3 | `scripts/validate-content.js:68-74, 84, 163` | Validasi data | `readJsonSafe` mengembalikan `null` baik untuk JSON valid bernilai `null` maupun setelah kesalahan parse. Kesalahan parse ditambahkan ke `errors`, tetapi `null` yang valid dilewati oleh pemanggil tanpa error. Fixture dengan satu quest `null` menghasilkan `valid: true`. | Major | Bedakan kegagalan parse dari nilai hasil parse; wajibkan setiap berkas berisi objek sesuai jenis koleksinya dan laporkan nilai top-level yang bukan objek. |
| 4 | `scripts/validate-content.js:138-144` | Validasi fungsional | Validasi `checks` hanya memastikan `type` ada di set yang dikenal. Check `command-matches` tanpa properti `pattern` tetap lolos (terverifikasi dengan fixture); check tersebut tidak punya pola untuk dicocokkan ketika kelak dipakai oleh simulator. | Minor | Validasi field wajib berdasarkan jenis check, misalnya `pattern` nonkosong untuk `command-matches`, dan tambahkan tes negatif untuk setiap jenis check. |
| 5 | `scripts/validate-content.js:108-110`; `schemas/quest.schema.json:16-20` | Konsistensi skema | Validator memeriksa panjang minimum `title`, tetapi tidak membatasi maksimum. Skema menyatakan `maxLength: 100`; fixture dengan judul 101 karakter tetap dinyatakan valid oleh validator manual. | Minor | Terapkan batas maksimum yang sama dalam validator atau jadikan JSON Schema sumber kebenaran tunggal agar aturan tidak menyimpang. |
| 6 | `scripts/build-index.js:34, 51-57` | Reproducibility | Indeks disebut deterministik, tetapi urutannya memakai `localeCompare` dengan locale bawaan runtime. Untuk identifier non-ASCII, hasil collation dapat bergantung pada konfigurasi locale/runtime. Data saat ini terutama ASCII, sehingga temuan ini bersifat pencegahan. | Nitpick | Gunakan comparator yang ditetapkan eksplisit untuk key mesin (misalnya urutan code point) dan uji hasil indeks dengan data karakter non-ASCII. |
| 7 | `src/app.js:5-11, 38-40` | Error handling / UX | Semua kegagalan—jaringan, HTTP non-2xx, JSON rusak, atau indeks belum dibuat—ditampilkan sebagai “Quest index not built yet”. Pengguna mendapat diagnosis yang sama untuk penyebab yang berbeda. | Minor | Tangani 404 sebagai indeks belum dibuat; tampilkan pesan umum untuk kegagalan lain dan catat detail diagnostik tanpa membocorkan data sensitif. |
| 8 | `scripts/serve.js:19-23, 41-43` | Protokol HTTP | Handler tidak memeriksa `req.method`, tetapi selalu mengirim file dan status 200. Permintaan selain GET/HEAD juga diperlakukan sebagai pembacaan file. | Minor | Terima GET dan HEAD secara eksplisit, jangan kirim body pada HEAD, dan jawab 405 untuk metode yang tidak didukung. |
| 9 | `scripts/serve.js:41-43` | Ketahanan server | File dicek keberadaannya lebih dahulu, baru dibuka dengan `createReadStream`; jika file hilang atau tidak dapat dibaca di antara dua langkah tersebut, stream dapat memancarkan `error` yang tidak ditangani. | Minor | Gunakan `stream.pipeline` atau tangani event `error`, lalu kirim status yang sesuai bila header belum dikirim. |
| 10 | `styles/tokens.css:61-82`; `index.html:15-28` | Responsivitas UI | `.header-inner` dapat membungkus item, tetapi `.nav-list` sendiri adalah flex satu baris tanpa `flex-wrap`. Empat tautan navigasi cenderung melampaui lebar container pada layar sempit. | Minor | Izinkan menu membungkus atau sediakan layout navigasi breakpoint kecil; periksa pada lebar ponsel dan pastikan tidak ada scroll horizontal. |

## 5. Analisis

Temuan berdampak tertinggi ada pada batas path server dan pemeriksaan allowlist. Keduanya terkait asumsi bahwa pemeriksaan berbasis string sudah cukup untuk membatasi sumber daya atau perintah. Temuan validator JSON juga penting karena konten yang dinyatakan valid dapat berisi nilai yang tidak sesuai bentuk data dan kemudian menghasilkan error di tahap berikutnya.

Kualitas dasar repository cukup baik: `npm run check` lulus, ada tes untuk validator dan pembuatan indeks, ada lisensi MIT, serta dokumentasi kontribusi yang jelas. Namun, belum ada konfigurasi ESLint; Prettier menemukan 23 file; dan audit dependency tidak dapat dilakukan tanpa lockfile. Tidak ada kerentanan yang dieksploitasi atau perintah pada konten yang dijalankan selama review.

## 6. Rekomendasi

1. Perketat validasi batas path dan perintah, dengan tes kasus negatif yang tidak menjalankan string masukan.
2. Tolak nilai JSON top-level yang bukan objek dan selaraskan validator manual dengan skema.
3. Tetapkan aturan pengurutan yang stabil untuk data indeks dan uji reproducibility.
4. Tambahkan tes langsung untuk server statis, metode HTTP, error stream, dan status UI ketika fetch gagal.
5. Tambahkan konfigurasi ESLint dan jalankan formatter bertahap melalui perubahan yang fokus.

## 7. Kontribusi

- **Issue/PR baru:** tidak dibuat.
- **Alasan:** kontribusi pada repository pihak lain bersifat opsional; tidak membuat issue atau komentar publik tanpa koordinasi agar tidak mengirim laporan yang tidak diminta. Tautan issue yang sudah ada dan relevan: [OpenTrail issue #47](https://github.com/MeridionLabs/OpenTrail/issues/47).
- **Status:** laporan review lokal saja; draf komentar untuk latihan kelas tersedia terpisah dan belum diposting.

## 8. Refleksi

**Draf untuk dipersonalisasi oleh mahasiswa:** Review menunjukkan bahwa komentar yang kuat perlu menyebut perilaku yang dapat diverifikasi, dampaknya, dan perbaikan yang bisa dilakukan. Saya juga perlu membedakan masalah yang berdampak langsung dari masukan format atau pencegahan, bukan memberi severity tinggi hanya agar terlihat penting. Sebelum dikumpulkan, tambahkan satu contoh spesifik dari proses review yang benar-benar Anda lakukan dan ubah kalimat refleksi ini sesuai pengalaman Anda sendiri.

## 9. Referensi

- MeridionLabs. (2026). *OpenTrail* (commit `1cf5e2f5fde914bba2a25c9d269c373f19188053`). GitHub. https://github.com/MeridionLabs/OpenTrail
- MeridionLabs. (2026). *Contributing to OpenTrail*. https://github.com/MeridionLabs/OpenTrail/blob/main/CONTRIBUTING.md

## Catatan Penggunaan AI

AI digunakan untuk membantu menelusuri source, menjalankan dan menafsirkan pemeriksaan otomatis, menyusun draf temuan, dan merapikan laporan. Temuan di atas adalah draf berbantuan AI yang telah dicek terhadap kode dan beberapa fixture; mahasiswa harus membaca, memahami, memverifikasi, dan mempersonalisasi analisis serta refleksinya sendiri sebelum menyerahkan tugas.

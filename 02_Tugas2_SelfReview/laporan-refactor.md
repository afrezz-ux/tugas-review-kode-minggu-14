# Laporan Self-Review dan Refactoring — Tugas 2

## 1. Informasi Proyek

- **Nama:** Afreiza Danda Alfalah
- **NIM:** E41250276
- **Repository:** [Minggu-13-Afreiza-Danda-latihan-dependensi-build](https://github.com/afrezz-ux/Minggu-13-Afreiza-Danda-latihan-dependensi-build)
- **Branch:** [refactor/standarisasi](https://github.com/afrezz-ux/Minggu-13-Afreiza-Danda-latihan-dependensi-build/tree/refactor/standarisasi)
- **Pull Request:** [PR #6](https://github.com/afrezz-ux/Minggu-13-Afreiza-Danda-latihan-dependensi-build/pull/6)
- **Commit refactor:** `1a2bd0ac9d38f56103e977e181dbc65ae27a08eb`
- **Bahasa:** JavaScript (CommonJS)

## 2. Baseline

Sebelum perubahan, `npm run lint`, `npm test`, dan `npm run build` berhasil. Satu tes aplikasi lulus. Pemeriksaan Prettier terarah pada empat file inti menemukan empat file yang perlu diformat. Semua output baseline disertakan sebagai `before-*.txt`.

Environment lokal menggunakan Node `v26.7.0`, sedangkan proyek menetapkan Node `20.11.1` pada `.nvmrc`. Karena versinya berbeda, hasil lokal bukan pengganti pemeriksaan CI pada versi yang dipin; perbedaan ini dicantumkan secara terbuka.

## 3. Fungsi/Modul yang Dipilih dan 9 Perbaikan

| Fungsi/modul | Aspek | Before | After | Dampak |
|---|---|---|---|---|
| Handler route di `index.js` | Naming | Callback route inline dengan parameter generik. | Handler bernama `handleRootRequest`. | Tujuan handler terbaca saat route didaftarkan. |
| Startup server di `index.js` | Struktur | Pemilihan port dan `app.listen` berada langsung di blok `require.main`. | Startup dipisahkan ke `startServer`; nilai default diberi nama `DEFAULT_PORT`. | Entry point lebih ringkas dan alur startup punya satu tempat. |
| Handler/startup di `index.js` | Dokumentasi | Tidak ada dokumentasi tipe request, response, port, dan nilai kembali. | JSDoc menjelaskan tujuan dan tipe parameter/hasil. | Pembaca mendapat konteks kontrak fungsi. |
| Build di `scripts/build.js` | Naming | Seluruh pekerjaan terjadi saat file dimuat dan `hash` berdiri sendiri. | Logika diekstrak ke `buildProject`. | Nama fungsi menjelaskan tanggung jawab build. |
| Build di `scripts/build.js` | Struktur/testability | Path `index.js` dan `dist/` bergantung pada current working directory. | Fungsi menerima `projectRoot` dan default ke root proyek. | Dapat diuji di direktori sementara; build tetap berfungsi saat dipanggil dari lokasi lain. |
| Build di `scripts/build.js` | Dokumentasi | Fungsi build tidak memiliki kontrak yang terdokumentasi. | JSDoc menjelaskan root proyek dan digest yang dikembalikan; CLI hanya berjalan saat file menjadi entry point. | Perilaku modul dan CLI lebih jelas serta dapat diimpor tanpa langsung membangun. |
| Checksum di `scripts/checksum.js` | Naming | Helper bernama singkat `sha` dan `walk`. | Helper dinamai `sha256` dan `listFiles`; orkestrasi menjadi `createChecksumManifest`. | Intent setiap fungsi lebih mudah dibaca. |
| Checksum di `scripts/checksum.js` | Struktur/testability | Pemindaian, hashing, dan output CLI terjadi di level modul. | Kalkulasi menerima root proyek dan mengembalikan `{ fileCount, checksum }`; output tetap di guard CLI. | Kalkulasi bisa diuji terpisah tanpa menjalankan log CLI. |
| Checksum di `scripts/checksum.js` | Dokumentasi/reproducibility | Kontrak hasil tidak didokumentasikan. | JSDoc menuliskan parameter/hasil; path dalam manifest relatif dan dinormalisasi ke `/`. | Hasil mudah diuji, dibaca, dan konsisten lintas Windows/Linux. |

## 4. Perbandingan Verifikasi

| Pemeriksaan | Sebelum | Sesudah |
|---|---|---|
| ESLint | Lulus, 0 error | Lulus, 0 error |
| Tes | 1 lulus | 3 lulus; dua tes baru menguji artifact build dan checksum dependency bertingkat |
| Build | Berhasil menghasilkan SHA-256 | Berhasil; hasil build tetap ditulis dan checksum dapat diuji |
| Checksum dependency | Belum punya pengujian fungsi terisolasi | CLI lulus; digest cocok dengan algoritme lama pada instalasi yang sama |
| Prettier pada file inti | 4 file perlu format | Semua 6 file terkait lulus |
| Git diff | Tidak ada perubahan | 6 file berubah/ditambah; `git diff --check` bersih |

Pemeriksaan CI pada PR #6 juga lulus seluruhnya: `lint`, `test`, `build`, dan `security-audit`. PR masih terbuka dan belum di-merge.

## 5. Before/After Ringkas

**Before:** build dan checksum dieksekusi langsung pada level modul; build mengasumsikan current working directory; handler root berupa callback inline; tes hanya menguji response route dan tidak membuktikan isi pesan maupun checksum.

**After:** handler route memiliki nama dan dokumentasi, startup server terpisah; build/checksum dapat dipanggil sebagai fungsi pada root sementara; test memeriksa isi response, file build, SHA-256 manifest, jumlah file, dan hasil checksum yang diharapkan.

### Contoh Fungsi 1 — Handler HTTP

**Before**

```javascript
app.get('/', (req, res) => {
  res.json({ message: 'Halo dari latihan dependensi & build', version: '1.0.0' });
});
```

**After**

```javascript
function handleRootRequest(request, response) {
  response.json({
    message: "Halo dari latihan dependensi & build",
    version: "1.0.0",
  });
}

app.get("/", handleRootRequest);
```

### Contoh Fungsi 2 — Build

**Before**

```javascript
fs.rmSync('dist', { recursive: true, force: true });
fs.mkdirSync('dist');
fs.copyFileSync('index.js', 'dist/index.js');
```

**After**

```javascript
function buildProject(projectRoot = PROJECT_ROOT) {
  const outputDirectory = path.join(projectRoot, "dist");
  const sourceFile = path.join(projectRoot, "index.js");
  const outputFile = path.join(outputDirectory, "index.js");

  fs.rmSync(outputDirectory, { recursive: true, force: true });
  fs.mkdirSync(outputDirectory, { recursive: true });
  fs.copyFileSync(sourceFile, outputFile);

  const hash = crypto
    .createHash("sha256")
    .update(fs.readFileSync(outputFile))
    .digest("hex");
  fs.writeFileSync(
    path.join(outputDirectory, "SHA256SUMS"),
    `${hash}  index.js\n`,
  );
  return hash;
}
```

### Contoh Fungsi 3 — Checksum

**Before**

```javascript
const lines = walk("node_modules")
  .map((file) => `${sha(fs.readFileSync(file))}  ${file.split(path.sep).join("/")}`)
  .sort();
console.log(`${lines.length} file, checksum gabungan: ${sha(lines.join("\n"))}`);
```

**After**

```javascript
function createChecksumManifest(projectRoot = PROJECT_ROOT) {
  const dependenciesDirectory = path.join(projectRoot, "node_modules");
  const lines = listFiles(dependenciesDirectory)
    .map((filePath) => {
      const relativePath = path
        .relative(projectRoot, filePath)
        .split(path.sep)
        .join("/");
      return `${sha256(fs.readFileSync(filePath))}  ${relativePath}`;
    })
    .sort();

  return {
    fileCount: lines.length,
    checksum: sha256(lines.join("\n")),
  };
}
```

## 6. Kesimpulan dan Refleksi

Refactor mempertahankan bentuk respons HTTP dan teks CLI checksum, tetapi memisahkan pekerjaan agar bisa diuji tanpa menjalankan proses CLI. Perubahan juga memperbaiki asumsi path saat membangun dan membuat perilaku checksum mudah diverifikasi. `npm run lint`, `npm test`, `npm run build`, `npm run checksum`, dan Prettier pada file terkait berhasil setelah perubahan.

**Draf refleksi untuk dipersonalisasi:** Saya belajar bahwa refactor yang baik bukan hanya mengganti nama, tetapi juga memperjelas batas tanggung jawab dan membuat perilaku dapat dibuktikan lewat tes. Tambahkan pengalaman pribadi Anda tentang bagian yang paling sulit dipahami atau keputusan desain yang Anda pilih sebelum mengumpulkan laporan ini.

## 7. Catatan Bantuan AI

AI digunakan untuk membantu membaca struktur repository, menyarankan refactor yang dapat diuji, membuat tes regresi, menjalankan pemeriksaan, dan menyusun draf laporan. Mahasiswa perlu membaca diff, memahami setiap perubahan, dan menyunting refleksi dengan pengalaman sendiri.

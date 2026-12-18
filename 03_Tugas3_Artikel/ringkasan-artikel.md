# Ringkasan Praktik Code Review — Tugas 3

## 1. Identitas Artikel

- **Organisasi/penulis:** Google Engineering Practices
- **Bab yang diringkas:**
  1. *The Standard of Code Review*
  2. *What to Look for in a Code Review*
- **URL:**
  - https://google.github.io/eng-practices/review/reviewer/standard.html
  - https://google.github.io/eng-practices/review/reviewer/looking-for.html
- **Tanggal akses:** 18 Desember 2026

## 2. Ringkasan Isi per Bab

### The Standard of Code Review

Bab ini menjelaskan tujuan utama review: menjaga dan meningkatkan kesehatan kode secara berkelanjutan. Reviewer menyeimbangkan kemajuan pekerjaan dengan tanggung jawab agar perubahan tidak menurunkan kualitas sistem. Standarnya bukan mencari kode sempurna; perubahan patut disetujui ketika sudah meningkatkan kualitas keseluruhan secara meyakinkan, walaupun masih ada hal kecil yang bisa diperbaiki.

Komentar minor sebaiknya ditandai sebagai nitpick atau saran opsional agar penulis tidak mengira setiap preferensi gaya adalah penghalang. Review juga merupakan proses mentoring, tetapi masukan edukatif yang tidak wajib perlu diberi label yang jelas. Dalam konflik, keputusan sebaiknya didasarkan pada fakta teknis dan dampak terhadap code health, bukan opini pribadi; jika tidak tercapai kesepakatan, eskalasi atau diskusi langsung dapat membantu.

### What to Look for in a Code Review

Bab ini memberi cakupan pemeriksaan yang luas: desain, fungsi, kompleksitas, tes, penamaan, komentar, gaya, konsistensi, dokumentasi, dan konteks perubahan. Reviewer diminta memikirkan edge case, pengguna, dan risiko concurrency, serta menilai apakah tes benar-benar gagal saat implementasi rusak. Kode yang terlalu kompleks atau over-engineered mengurangi keterbacaan dan meningkatkan peluang bug.

Reviewer sebaiknya membaca setiap baris yang ditugaskan dengan konteks file dan sistem, bukan hanya potongan diff. Perubahan untuk build, pengujian, interaksi, atau release perlu diikuti pembaruan dokumentasi. Gaya perlu mengikuti pedoman resmi dan konsistensi proyek, bukan preferensi pribadi. Selain kritik, reviewer juga sebaiknya menyampaikan hal yang dikerjakan dengan baik.

## 3. Konsep Kunci yang Dipelajari

1. **Code health lebih penting daripada kesempurnaan lokal.** Setiap perubahan perlu dinilai dari dampak jangka panjang terhadap maintainability.
2. **Severity membuat maksud komentar jelas.** Blocker harus dibedakan dari nitpick dan saran opsional.
3. **Temuan harus berbasis fakta.** Sertakan lokasi, kondisi, dampak, dan alasan teknis.
4. **Tes juga perlu direview.** Pastikan tes memiliki assertion bermakna dan dapat menangkap regresi.
5. **Review memeriksa konteks.** Baca alur sekitar perubahan dan periksa dokumentasi serta edge case yang terdampak.

## 4. Kaitan dengan Materi Kuliah

| Konsep artikel | Penerapan pada latihan/tugas |
|---|---|
| Review bertujuan menjaga code health | Temuan path dan validasi dinilai dari dampak fungsional/keamanan, bukan selera format. |
| Fakta teknis mengalahkan opini | Setiap temuan mencantumkan file/baris dan hasil cek atau perilaku yang dapat direproduksi. |
| Nitpick bukan blocker | Urutan collation lintas locale diberi label Nitpick karena data saat ini terutama ASCII; rekomendasi formatting tetap dipisahkan. |
| Periksa tes dan edge case | Self-review menambah tes untuk checksum bersarang dan output build, bukan hanya mengubah struktur fungsi. |
| Jelaskan alasan dan saran | Komentar draf menyebut dampak serta langkah perbaikan konkret dengan bahasa yang membahas kode, bukan orang. |

## 5. Refleksi Pribadi

**Draf untuk dipersonalisasi:** Saya memahami bahwa reviewer tidak perlu meminta semua hal kecil diperbaiki sebelum perubahan diterima. Saya akan memisahkan temuan yang benar-benar memblokir dari saran, menjelaskan dampaknya dengan bukti, dan mengakui bagian kode yang sudah baik. Sebelum submit, tambahkan kebiasaan review Anda sebelumnya dan satu perubahan spesifik yang benar-benar akan Anda praktikkan pada review berikutnya.

## 6. Kutipan Favorit

> “There is no such thing as perfect code—there is only better code.”

Kutipan ini mengingatkan bahwa review seharusnya mendorong perbaikan bertahap, bukan menahan kontribusi karena detail kecil.

> “Technical facts and data overrule opinions and personal preferences.”

Kutipan ini membantu membedakan temuan yang bisa dibuktikan dari selera reviewer, terutama saat memberi masukan tentang style atau desain.

## 7. Referensi (APA)

Google. (n.d.). *The standard of code review*. Google Engineering Practices. https://google.github.io/eng-practices/review/reviewer/standard.html

Google. (n.d.). *What to look for in a code review*. Google Engineering Practices. https://google.github.io/eng-practices/review/reviewer/looking-for.html

## Catatan Bantuan AI

AI digunakan untuk membantu menemukan sumber resmi, menyusun ringkasan dengan kata-kata sendiri, dan memeriksa tata bahasa. Ringkasan dan kutipan di atas perlu dibaca serta diverifikasi oleh mahasiswa; refleksi pribadi harus diedit berdasarkan pengalaman mahasiswa sendiri.

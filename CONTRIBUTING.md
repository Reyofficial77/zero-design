# Panduan Kontribusi

Terima kasih atas minat Anda untuk berkontribusi pada **Zero Design**. Panduan ini menjelaskan cara menambahkan template desain, menyempurnakan instruksi skill, dan mengajukan perubahan dengan rapi.

## Cara Berkontribusi

Anda dapat berkontribusi dalam beberapa bentuk:

1. **Menambahkan template `DESIGN.md` baru** di direktori `template/`.
2. **Memperbaiki atau memperkaya panduan** di [`SKILL.md`](SKILL.md) (misalnya prinsip desain, aturan efisiensi token, atau rekomendasi library).
3. **Melaporkan masalah** seperti tautan rusak, typo, atau instruksi yang ambigu melalui Issues.

## Menambahkan Template `DESIGN.md` Baru

Jika Anda ingin menambahkan template referensi baru:

1. Buat folder baru di dalam `template/` dengan nama huruf kecil (*lowercase*) dan gunakan tanda hubung (`-`) jika lebih dari satu kata, misalnya `template/nama-brand/`.
2. Tambahkan file `DESIGN.md` di dalam folder tersebut (`template/nama-brand/DESIGN.md`).
3. Pastikan isi `DESIGN.md` memuat informasi desain yang jelas dan konkret:
   - Palet warna spesifik (kode hex/HSL untuk background, surface, teks, aksen, dan border).
   - Tipografi (nama font, ukuran, ketebalan, dan *line-height*).
   - Spacing, *border-radius*, *shadow*, dan *breakpoint* responsif.
   - Gaya komponen utama beserta status interaksi (`hover`, `focus`, `active`, `disabled`).
4. Daftarkan template baru tersebut di bagian `### Daftar Template` pada [`SKILL.md`](SKILL.md) secara **alfabetis** dengan format:

```markdown
N. [nama-brand](template/nama-brand/DESIGN.md)
```

## Standar Penulisan

- Gunakan bahasa Indonesia yang jelas, ringkas, dan konsisten dengan gaya penulisan di [`SKILL.md`](SKILL.md).
- Jaga agar instruksi tetap **hemat token** bagi AI agent—hindari paragraf bertele-tele atau pengulangan.
- Bungkus kode warna, nama file, perintah CLI, dan properti teknis dengan backtick (`` `...` ``).
- Pastikan seluruh tautan relatif valid sebelum mengirim perubahan.

## Alur Pull Request

1. **Fork** repositori ini dan buat branch baru dari branch utama (contoh: `feat/template-baru` atau `docs/perbaikan-skill`).
2. Lakukan perubahan sesuai panduan di atas.
3. Verifikasi bahwa seluruh tautan template di [`SKILL.md`](SKILL.md) mengarah ke file yang benar.
4. Buat commit dengan pesan yang singkat dan deskriptif.
5. Buka **Pull Request** dengan penjelasan ringkas mengenai perubahan yang dibuat.

# Zero Design

<img src="zero/zero.png"></img>

**Zero Design** adalah skill untuk AI agent yang membantu merancang sistem desain antarmuka (UI/UX) dan menghasilkan dokumen `DESIGN.md` yang terstruktur, autentik, dan hemat token—baik secara langsung oleh AI maupun terintegrasi dengan **Figma MCP**.

## Fitur Utama

- **Alur Kerja Fleksibel:** Mendukung pembuatan desain melalui **Figma MCP** atau generate dokumen `DESIGN.md` secara langsung.
- **Panduan Desain Anti-Generik:** Dilengkapi aturan proporsi warna **60-30-10**, daftar kombinasi warna yang sebaiknya dihindari, panduan tata letak, pemilihan tech stack, serta rekomendasi library animasi.
- **Standar `DESIGN.md` Terukur:** Mengarahkan AI untuk menggunakan token desain yang spesifik (hex/HSL, skala tipografi, spacing, *breakpoint*, status komponen, dan kontras WCAG AA).
- **Efisien Token untuk AI Agent:** Berisi aturan khusus agar AI membatasi pembacaan template, menggabungkan pertanyaan dalam satu giliran, dan menghindari pembacaan ulang file yang tidak perlu.
- **84 Template `DESIGN.md`:** Koleksi referensi sistem desain siap pakai dari berbagai produk dan merek ternama di direktori [`template/`](template/).

## Struktur Proyek

```text
zero-design/
├── SKILL.md           # Instruksi utama skill untuk AI agent
├── README.md          # Dokumentasi proyek
├── CONTRIBUTING.md    # Panduan kontribusi
├── LICENSE            # Lisensi MIT
└── template/          # 84 template referensi DESIGN.md
    ├── 1win/
    ├── airbnb/
    ├── apple/
    └── ...
```

## Cara Penggunaan

1. Pasang atau arahkan AI coding agent Anda (seperti Antigravity, Claude Code, Cursor, atau agent lain yang mendukung format `SKILL.md`) ke folder `zero-design/` ini.
2. Minta AI untuk membuat desain website atau aplikasi dengan mengaktifkan skill `zero-design`.
3. AI akan menanyakan kebutuhan desain Anda dalam satu giliran—termasuk pilihan apakah ingin menggunakan **Figma MCP** atau langsung men-generate `DESIGN.md`.
4. Tinjau ringkasan `DESIGN.md` yang dihasilkan, lalu setujui sebelum AI melanjutkan ke tahap implementasi kode.

## Referensi

Sebagian referensi template `DESIGN.md` diadaptasi dan dikumpulkan dari [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md).

## Kontribusi

Kontribusi sangat terbuka—baik untuk menambahkan template `DESIGN.md` baru, menyempurnakan aturan di `SKILL.md`, maupun memperbaiki dokumentasi. Silakan baca [CONTRIBUTING.md](CONTRIBUTING.md) sebelum mengirim Pull Request.

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

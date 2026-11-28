---
name: zero-design
description: Skill yang berguna untuk AI agent membuat desain sesuai keinginan Anda.
---

# Zero Design

## Peraturan

### 1. Pertanyaan Wajib Sebelum Membuat `DESIGN.md`

Sebelum membuat `DESIGN.md`, tanyakan hal berikut kepada user agar arah desain jelas sejak awal:

1. **Alur kerja desain (Figma MCP vs Generate Langsung):** Apakah ingin menggunakan **Figma MCP** (membaca/membuat desain langsung melalui Figma) atau meminta AI langsung men-generate `DESIGN.md`? (contoh: generate `DESIGN.md` langsung, atau gunakan Figma MCP dengan link file Figma)
2. **Jenis website & tujuan utama:** Website apa yang akan dibuat? (contoh: landing page SaaS, portofolio, toko online, dashboard, atau blog)
3. **Target audiens & kesan merek (*brand tone*):** Siapa penggunanya dan kesan apa yang ingin ditampilkan? (contoh: profesional & terpercaya, kreatif & santai, atau editorial & mewah)
4. **Gaya desain:** Desain seperti apa yang diinginkan user? (contoh: minimalis dan elegan, brutalist, atau modern interaktif)
5. **Referensi desain:** Apakah ada referensi atau template dari direktori `template/` yang disukai? (contoh: `linear.app`, `stripe`, `apple`, atau URL referensi)
6. **Warna primer & tema:** Warna primer apa yang ingin dipakai dan tema apa yang digunakan? (contoh: biru muda `#0099FF`, dark mode / light mode / keduanya)
7. **Tipografi:** Gaya huruf apa yang diinginkan? (contoh: sans-serif modern seperti Inter/Plus Jakarta Sans, serif editorial, atau monospace teknis)
8. **Stack teknologi:** Stack apa yang ingin dipakai? (contoh: vanilla HTML/CSS/JS, React/Next.js + Tailwind CSS, atau Vue/Nuxt)
9. **Tingkat animasi & prioritas layar:** Seberapa banyak animasi yang diinginkan (statis, halus, atau interaktif 3D) dan perangkat apa yang menjadi prioritas (*mobile-first* atau *desktop-first*)?

### 2. Standar Penyusunan `DESIGN.md`

Agar dokumen `DESIGN.md` jelas, konsisten, dan langsung dapat diimplementasikan:

1. **Gunakan token desain yang spesifik (bukan deskripsi samar):** Wajib cantumkan kode warna pasti (hex/HSL) untuk latar belakang, permukaan (*surface/card*), teks utama, teks sekunder, warna aksen, dan border—mengikuti proporsi **60-30-10**.
2. **Definisikan skala tipografi & spacing secara tegas:** Sertakan nama font, *fallback*, ukuran dan ketebalan huruf (H1–H6, body, caption), *line-height*, serta sistem jarak (*spacing*, mis. kelipatan `4px`/`8px`), *border-radius*, dan bayangan (*shadow*).
3. **Jelaskan struktur layout & responsivitas:** Cantumkan *breakpoint* utama (mobile, tablet, desktop), lebar maksimum kontainer (*max-width*), serta susunan grid/section halaman.
4. **Sertakan gaya komponen & status interaksi:** Definisikan tampilan komponen utama (tombol, kartu, formulir, navigasi) lengkap dengan status `default`, `hover`, `active`, `focus`, dan `disabled`.
5. **Pastikan kontras & aksesibilitas:** Rasio kontras teks terhadap latar belakang harus memenuhi minimal standar WCAG AA (`4.5:1` untuk teks normal dan `3:1` untuk teks besar).
6. **Hindari estetika generik AI:** Patuhi daftar pada bagian *Kombinasi Warna yang Sebaiknya Dihindari* dan hindari penggunaan elemen dekoratif berlebihan tanpa fungsi.
7. **Konfirmasi sebelum implementasi:** Tampilkan ringkasan `DESIGN.md` untuk disetujui user terlebih dahulu sebelum mulai menulis kode UI.

### 3. Peraturan Efisiensi Token untuk AI Agent

Untuk meminimalkan pemborosan token saat membaca, menyusun, dan memverifikasi desain:

1. **Batasi pembacaan template (maksimal 1–2 file):** Pilih langsung dari *Daftar Template* tanpa memindai seluruh direktori `template/`. Baca hanya `template/<nama>/DESIGN.md` yang paling relevan; abaikan `README.md` atau file lain di dalam folder template.
2. **Gabungkan pertanyaan dalam 1 giliran (*single-turn*):** Ajukan pertanyaan wajib yang belum terjawab sekaligus dalam satu pesan singkat. Jangan menanyakan ulang informasi yang sudah disebutkan user.
3. **Tulis `DESIGN.md` secara ringkas & padat (*token-efficient*):** Gunakan format tabel atau poin langsung berisi nilai token (warna, tipografi, spacing, breakpoint, komponen). Hindari prosa panjang, pengulangan teori dari `SKILL.md`, atau contoh kode yang belum diminta.
4. **Hindari membaca ulang file yang belum berubah:** Jangan membaca ulang seluruh `SKILL.md` atau `DESIGN.md` di setiap langkah; cukup baca bagian/baris spesifik jika perlu rujukan.
5. **Verifikasi terarah dalam satu tahap:** Lakukan pengecekan kesesuaian token, kontras, dan responsivitas cukup sekali setelah implementasi selesai. Jangan mengulang verifikasi pada bagian yang sudah lolos tanpa ada perubahan baru.
6. **Ringkas saat konfirmasi:** Saat meminta persetujuan user, tampilkan ringkasan poin kunci `DESIGN.md` dan tautan filenya—jangan menempel ulang seluruh isi `DESIGN.md` di chat.

## Pemilihan Desain

Berikut pilihan gaya desain yang dapat Anda gunakan:

1. **Minimalis & Whitespace Luas:** Fokus pada ruang kosong, palet warna terbatas, dan tata letak bersih agar konten utama menonjol.
2. **Tipografi Tebal & Ekspresif:** Menggunakan ukuran huruf besar dan kontras tinggi sebagai elemen visual utama.
3. **Interaktif, 3D & Animasi Halus:** Memanfaatkan efek hover, parallax, transisi gerak, atau elemen 3D untuk pengalaman yang lebih hidup.
4. **Grid Dinamis & Split-Screen:** Membagi layar atau menyusun kartu konten secara asimetris untuk memandu mata pengunjung.

## Palet Warna

Palet warna desain website terbaik bergantung pada jenis merek dan kesan yang ingin dibangun, dengan aturan **60-30-10** sebagai panduan proporsi: **60% warna dominan/netral (latar belakang), 30% warna sekunder (elemen pendukung), dan 10% warna aksen (tombol CTA atau sorotan)**.

1. **Bisnis, Keuangan & Edukasi:** Biru sebagai warna utama, putih untuk latar belakang, dan abu-abu muda sebagai pembatas agar terlihat profesional dan terpercaya.
2. **Minimalis & Kreatif:** Putih, hitam, abu-abu, atau pastel lembut untuk menciptakan tampilan bersih, tenang, dan fokus.
3. **Modern & Berenergi:** Kombinasi warna gelap/kontras dengan aksen cerah atau gradien (seperti ungu, biru keunguan, atau merah muda lembut) untuk menonjolkan elemen penting.

> **Catatan:** Hindari kombinasi warna ungu-biru elektrik dengan latar gelap pekat dan efek gradien *glowing*.

## Kombinasi Warna yang Sebaiknya Dihindari

1. **Ungu-Biru Neon di Atas Hitam (Dark Mode Generik):** Kombinasi `#8B5CF6` (ungu terang) atau `#6366F1` (indigo) yang dipadukan dengan biru cyan `#06B6D4` di atas latar belakang `#09090B` atau `#0F172A`. Ini adalah palet paling klise untuk landing page produk teknologi AI.
2. **Gradien Pelangi atau Mesh Gradient Berlebihan:** Penggunaan gradien warna-warni mencolok (merah muda, ungu, biru, dan jingga sekaligus) pada teks judul (*gradient text*) maupun tombol Call-to-Action (CTA).
3. **Hitam Murni (`#000000`) & Putih Murni (`#FFFFFF`) Kontras Tinggi:** Penggunaan hitam pekat tanpa *undertone* dan putih menyilaukan secara mentah membuat halaman terasa kaku, melelahkan mata, dan kurang matang secara visual.
4. **Warna Primer Jenuh (*Oversaturated*):** Warna biru, hijau, atau merah standar bawaan CSS/Tailwind tanpa penyesuaian tingkat kecerahan (*lightness*) dan kejenuhan (*saturation*) membuat desain terlihat seperti wireframe kasar.

### Alternatif Agar Desain Terlihat Lebih Autentik

1. **Gunakan Netral Hangat atau Dingin (*Tinted Neutrals*):** Ganti putih murni dengan *off-white*, krem lembut (`#FAF9F6`), atau abu-abu hangat (`#F4F4F0`). Untuk mode gelap, gunakan abu-abu arang (*charcoal* `#18181B`) atau biru dongker sangat gelap daripada hitam murni.
2. **Pilih Warna *Earthy* atau *Muted*:** Warna dengan saturasi sedikit diturunkan—seperti hijau sage, terakota, biru slate, atau kuning ochre—memberikan kesan editorial yang dirancang khusus oleh manusia.
3. **Batasi Aksen pada Satu Warna Solid:** Alih-alih memakai gradien untuk menarik perhatian, gunakan satu warna aksen solid yang tegas dengan rasio kontras yang baik di atas latar netral.

## Pilihan Tata Letak Berdasarkan Jenis Website

1. **Toko Online / Katalog Produk (*Grid & Card Grid*):** Menyusun produk dalam baris dan kolom yang rapi agar mudah dipindai dan dibandingkan.
2. **Landing Page & Produk SaaS (*Zig-Zag / Alternating & Split Screen*):** Mengombinasikan blok teks dan visual secara bergantian untuk alur cerita dan Call-to-Action (CTA) yang jelas.
3. **Blog, Artikel & Portofolio (*Single Column & Asymmetrical*):** *Single column* cocok untuk fokus membaca dan tampilan mobile, sedangkan *asymmetrical* memberi kesan kreatif dan visual yang kuat.
4. **Portal Berita & Majalah (*Magazine / F-Shape & Multi-Column*):** Membantu pengunjung memindai banyak informasi atau kategori secara cepat.
5. **Aplikasi Web / Dashboard (*Fixed Sidebar & Grid*):** Memudahkan akses navigasi utama agar tetap terlihat saat pengguna berinteraksi dengan data atau fitur.

## Prinsip Agar Tata Letak Selaras dengan Desain

1. **Konsistensi Visual:** Samakan jarak antar-elemen (*spacing*), ukuran tipografi, dan palet warna di seluruh halaman.
2. **Hierarki & Ruang Kosong (*Whitespace*):** Tonjolkan informasi utama dan tombol CTA, serta beri ruang kosong agar tampilan tidak padat.
3. **Desain Responsif:** Pastikan struktur mudah beradaptasi dari layar desktop ke tablet dan ponsel menggunakan teknik tata letak modern seperti CSS Grid atau Flexbox.

## Pemilihan Stack

Pemilihan tech stack untuk desain dan tampilan antarmuka (UI/UX) website sebaiknya disesuaikan dengan kompleksitas animasi, kebutuhan responsivitas, dan ekosistem backend yang dipakai.

### 1. Website UI Modern & Interaktif

- **React / Next.js + Tailwind CSS:** Cocok untuk antarmuka modern, komponen yang dapat digunakan ulang, dan styling cepat.
- **Vue.js / Nuxt.js + Tailwind CSS:** Alternatif ringan dengan kurva belajar yang ramah dan transisi/animasi yang rapi.

### 2. Website Berbasis Konten, Landing Page & Bisnis

- **HTML5 + CSS3 + JavaScript (atau Alpine.js):** Ideal untuk halaman statis, landing page, atau desain sederhana yang butuh performa cepat tanpa overhead framework besar.
- **WordPress (Theme Builder / Gutenberg / Elementor):** Tepat jika fokusnya pada layout siap pakai, pengelolaan konten cepat, dan kemudahan ubah desain oleh tim non-teknis.

### 3. Desain Sistem & Prototyping (Sebelum Koding)

- **Figma:** Standar industri untuk membuat wireframe, design system, auto-layout, dan prototype interaktif sebelum diterjemahkan ke kode.
- **Storybook:** Berguna untuk mendokumentasikan dan menguji komponen UI secara terpisah agar konsistensi desain tetap terjaga.

## Pemilihan Library

Memilih library desain yang tepat bergantung pada gaya visual, stack teknologi (seperti React, Vue, atau Tailwind CSS), dan tingkat kustomisasi website Anda.

### Berdasarkan Gaya Desain & Kebutuhan

1. **Modern, bersih & mudah dikustomisasi (*copy-paste*):** Cocok untuk web modern berbasis Tailwind CSS dan React/Next.js, seperti shadcn/ui atau MagicUI untuk efek animasi dan komponen visual yang lebih playful.
2. **Cepat & terstruktur (siap pakai):** Cocok untuk prototipe cepat, dashboard, atau aplikasi bisnis dengan komponen standar yang rapi, seperti Bootstrap, Material UI (MUI), atau Ant Design.
3. **Eksperimental & animasi:** Cocok untuk landing page kreatif atau portofolio dengan transisi dan elemen interaktif.

### Library yang Disarankan

1. **[Motion](https://motion.dev):** Menyediakan banyak pilihan animasi *motion graphics*.
   - Instalasi: `npm install motion && npx motion-ai`
2. **[Anime.js](https://animejs.com):** Menyediakan banyak pilihan animasi 2D dan 3D.
   - Instalasi: `npm i animejs`
3. **[Motion Prompt](https://showheyohtaki.github.io/motion-prompt/):** Menyediakan template animasi untuk landing page, *motion graphics*, dan lainnya—lengkap dengan demo, dokumentasi, dan kode.
   - Instalasi: `npx skills add showheyohtaki/motion-prompt` atau jalankan prompt: `Read https://github.com/showheyohtaki/motion-prompt and install the motion-prompt skill in this environment. When it is installed, tell me how to use it in three lines.`

## Template `DESIGN.md`

Gunakan referensi desain dari [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md) atau direktori [template/](template/).

### Daftar Template

1. [1win](template/1win/DESIGN.md)
2. [airbnb](template/airbnb/DESIGN.md)
3. [airtable](template/airtable/DESIGN.md)
4. [aljazeera](template/aljazeera/DESIGN.md)
5. [apple](template/apple/DESIGN.md)
6. [binance](template/binance/DESIGN.md)
7. [bmw](template/bmw/DESIGN.md)
8. [bmw-m](template/bmw-m/DESIGN.md)
9. [bugatti](template/bugatti/DESIGN.md)
10. [cal](template/cal/DESIGN.md)
11. [claude](template/claude/DESIGN.md)
12. [clay](template/clay/DESIGN.md)
13. [clickhouse](template/clickhouse/DESIGN.md)
14. [cohere](template/cohere/DESIGN.md)
15. [coinbase](template/coinbase/DESIGN.md)
16. [composio](template/composio/DESIGN.md)
17. [cursor](template/cursor/DESIGN.md)
18. [dell-1996](template/dell-1996/DESIGN.md)
19. [dji](template/dji/DESIGN.md)
20. [elevenlabs](template/elevenlabs/DESIGN.md)
21. [expo](template/expo/DESIGN.md)
22. [ferrari](template/ferrari/DESIGN.md)
23. [figma](template/figma/DESIGN.md)
24. [framer](template/framer/DESIGN.md)
25. [hashicorp](template/hashicorp/DESIGN.md)
26. [hp](template/hp/DESIGN.md)
27. [ibm](template/ibm/DESIGN.md)
28. [intercom](template/intercom/DESIGN.md)
29. [jobright](template/jobright/DESIGN.md)
30. [kraken](template/kraken/DESIGN.md)
31. [lamborghini](template/lamborghini/DESIGN.md)
32. [linear.app](template/linear.app/DESIGN.md)
33. [lovable](template/lovable/DESIGN.md)
34. [mastercard](template/mastercard/DESIGN.md)
35. [mercury](template/mercury/DESIGN.md)
36. [meta](template/meta/DESIGN.md)
37. [minimax](template/minimax/DESIGN.md)
38. [mintlify](template/mintlify/DESIGN.md)
39. [miro](template/miro/DESIGN.md)
40. [mistral.ai](template/mistral.ai/DESIGN.md)
41. [mongodb](template/mongodb/DESIGN.md)
42. [mydealz](template/mydealz/DESIGN.md)
43. [nerdwallet](template/nerdwallet/DESIGN.md)
44. [nike](template/nike/DESIGN.md)
45. [nintendo-2001](template/nintendo-2001/DESIGN.md)
46. [notion](template/notion/DESIGN.md)
47. [nvidia](template/nvidia/DESIGN.md)
48. [ollama](template/ollama/DESIGN.md)
49. [opencode.ai](template/opencode.ai/DESIGN.md)
50. [oracle](template/oracle/DESIGN.md)
51. [oura](template/oura/DESIGN.md)
52. [pinterest](template/pinterest/DESIGN.md)
53. [playstation](template/playstation/DESIGN.md)
54. [posthog](template/posthog/DESIGN.md)
55. [raycast](template/raycast/DESIGN.md)
56. [renault](template/renault/DESIGN.md)
57. [replicate](template/replicate/DESIGN.md)
58. [resend](template/resend/DESIGN.md)
59. [revolut](template/revolut/DESIGN.md)
60. [runwayml](template/runwayml/DESIGN.md)
61. [sanity](template/sanity/DESIGN.md)
62. [sap](template/sap/DESIGN.md)
63. [sentry](template/sentry/DESIGN.md)
64. [shopify](template/shopify/DESIGN.md)
65. [slack](template/slack/DESIGN.md)
66. [spacex](template/spacex/DESIGN.md)
67. [spotify](template/spotify/DESIGN.md)
68. [starbucks](template/starbucks/DESIGN.md)
69. [stripe](template/stripe/DESIGN.md)
70. [supabase](template/supabase/DESIGN.md)
71. [superhuman](template/superhuman/DESIGN.md)
72. [tesla](template/tesla/DESIGN.md)
73. [theverge](template/theverge/DESIGN.md)
74. [together.ai](template/together.ai/DESIGN.md)
75. [uber](template/uber/DESIGN.md)
76. [vercel](template/vercel/DESIGN.md)
77. [vodafone](template/vodafone/DESIGN.md)
78. [voltagent](template/voltagent/DESIGN.md)
79. [warp](template/warp/DESIGN.md)
80. [webflow](template/webflow/DESIGN.md)
81. [wired](template/wired/DESIGN.md)
82. [wise](template/wise/DESIGN.md)
83. [x.ai](template/x.ai/DESIGN.md)
84. [zapier](template/zapier/DESIGN.md)

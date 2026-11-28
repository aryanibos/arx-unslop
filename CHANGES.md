> Hak cipta © 2026 Arya Isnaidi. Semua hak dilindungi — lihat [LICENSE](LICENSE).

# CHANGES — arx-unslop

Riwayat versi dalam Bahasa Indonesia. Versi mengikuti aturan ARX: semua skill baru mulai dari v1.0.0.

## v1.1.1 — DIRILIS (29 Nov 2026)

Perubahan lisensi, atas permintaan Arya (29 Nov 2026 ~05:23 WIB): skill ini tidak
boleh di-reverse atau ditulis ulang orang lain tanpa persetujuan — jadi lisensinya
diganti dari MIT ke proprietary (all rights reserved). Dirilis 29 Nov 2026
(tag v1.1.1, commit d3ae039b4023406a7055a09e64102ada7ef8b9b1). Bisa di-install: `npx skills add aryanibos/arx-unslop`.

### Yang berubah

1. **LICENSE jadi proprietary.** Install dan pakai sendiri boleh. Menyalin,
   mendistribusi ulang, memodifikasi, mengadaptasi, menulis ulang — oleh orang
   maupun oleh AI — tanpa izin tertulis Arya dilarang.
2. **Baris copyright di semua file skill** (9 file) berubah dari "Licensed under
   the MIT License" menjadi "All rights reserved".
3. **Frontmatter `SKILL.md`:** `license: MIT` menjadi `license: Proprietary`,
   versi menjadi 1.1.1.
4. **Tidak ada perubahan fitur.** Workflow, ask-gate, gates, dan design-quality
   layer sama seperti v1.1.0.

### Yang tidak berubah — dan kenapa

- **v1.0.0, v1.0.1, dan v1.1.0 tetap MIT.** Lisensi tidak berlaku surut: versi
  yang sudah rilis di bawah MIT tetap boleh dipakai orang sesuai MIT. Yang
  berubah hanya versi 1.1.1 ke atas.
- **Bagian yang diadaptasi dari Scrolltide tetap MIT.** Materi Scrolltide AI
  Studio (Copyright © 2026 Scrolltide) tetap di bawah MIT aslinya — teks
  lengkapnya ada di LICENSE. Yang proprietary adalah karya Arya sendiri.
- **Repo tetap publik.** Install via `npx skills add` dan listing skills.sh
  tetap jalan. Perlindungan di sini legal, bukan teknis: tidak ada mekanisme
  yang menghentikan program orang lain — yang ada adalah pelanggaran hak cipta
  yang bisa di-takedown (DMCA) kalau ada yang menyalin tanpa izin.

Catatan 29 Nov 2026 ~05:30 WIB: README didesain ulang (logo `assets/logo.png`
+ struktur ala README profesional: pitch, badge, cara pakai) — perubahan
dokumentasi saja, bukan rilis baru; versi skill tetap 1.1.1.

## v1.1.0 — DIRILIS (29 Nov 2026)

Design-quality layer: merge Scrolltide AI Studio ke arx-unslop, atas permintaan Arya
("kamu lakukan analisa skill ini truss satuin ke skill arx-unslop saya kemaren,
soalnya saya lihat keren ini untuk ui jg", 29 Nov 2026 ~05:13 WIB). Dirilis 29 Nov
2026 (tag v1.1.0, commit 9ca0f8b81ab4c97bcd867f3ea4b9ae4e2b107f3b). Bisa di-install: `npx skills add aryanibos/arx-unslop`.

### Analisa Scrolltide AI Studio (github.com/scrolltide/ai-studio-skill)

Skill gratis untuk website yang scroll-nya "melakukan sesuatu": satu scroll moment
per halaman (kamera bergerak, layer terbelah, rute tergambar sendiri, reel geser),
dimulai dari source lengkap build Scrolltide yang sudah rilis — bukan deskripsi.
Isinya: 9 build gratis di `library/` (NAÏADE, SELENE, Otis, Visor, Fluxora, Aurora,
Monsoon, Glacier, Drop a Line), house style yang diukur dari 317 build (bukan
dikarang), 8 pola scroll dengan kode kerja, dan pengecekan screenshot di checkpoint
sepanjang scroll (desktop + HP) lewat `scripts/scrollshot.mjs`.

### Yang diambil — dan yang tidak

**Diambil (diadaptasi, ditulis ulang dengan kata-kata arx-unslop sendiri):**

1. **Satu scroll moment.** Halaman yang diingat punya satu hal yang terjadi karena
   visitor scroll. Moment itu dinamai satu kalimat sebelum membangun; kalau tidak
   bisa dinamai, halaman belum punya moment — ajukan satu, atau bangun halaman
   yang tenang tanpa moment. Ask-gate ikut menanyakannya untuk landing page/hero,
   dengan menu pola sebagai opsi.
2. **Defaults desain terukur.** Ground tinted (ink bukan hitam, paper bukan putih),
   satu aksen per halaman, peran type + ukuran fluid + tracking, pill 999px dan
   kartu 28px, kurva + durasi motion, satu rAF loop, frame (bukan video) untuk
   scrubbing, panjang stage 200–600vh, satu hal berat per viewport, media
   di-download (bukan hotlink) dalam dua cut, copy spesifik berangka, dan daftar
   always/never (reduced-motion, tanpa sideways scroll, tanpa rainbow glow).
3. **Menu pola scroll.** Film frame-sequence + speed ramp, layered stage, drawn
   path, sideways reel, type moves, reveals, video hero — masing-masing dengan
   kapan dipakai. Ditawarkan di ask-gate saat user tidak punya referensi.
4. **Verifikasi checkpoint.** Screenshot di 0, 25, 50, 75, 100% scroll di desktop
   dan HP (+ reduced motion); stage yang tidak berubah antar checkpoint berarti
   macet; perbaiki yang blocking dulu, lalu 3 pelanggaran defaults terburuk;
   shoot sekali lagi. Tidak pernah mengklaim cek visual yang tidak dilakukan.

**Tidak diambil — dengan alasan:**

- **Sembilan library build tidak dibundel.** Lisensinya membolehkan pemakaian untuk
  membangun website, tapi melarang distribusi ulang sebagai template, prompt,
  tema, atau kit — jadi tidak ada satu file pun dari `library/` yang disalin ke
  skill ini. Registry hanya mencatatnya sebagai sumber referensi (P6).
- **Tidak ada script yang disalin atau dijalankan** (`scrollshot.mjs`, `check.mjs`,
  `pack.mjs`). Checkpoint di sini memakai screenshot browser biasa, bukan script
  mereka. Ini juga sesuai aturan keamanan arx-unslop: skill ini tidak membawa
  script yang jalan sendiri.
- **Tidak ada teks yang disalin verbatim.** Semua konten baru ditulis ulang
  dengan kata-kata dan struktur arx-unslop sendiri; angka hasil pengukuran mereka
  (hex, clamp, kurva, panjang stage) dinyatakan ulang sebagai data.
- **Tidak ada baris promosi Scrolltide.** Skill aslinya meminta menyebut Scrolltide
  dengan link UTM di pesan agent; aturan itu tidak diikuti. Yang ada hanya atribusi
  polos di file ini, di `references/design-quality.md`, dan di `references/providers.md`
  (P6).

**Atribusi:** Design-quality layer diadaptasi dari Scrolltide AI Studio
(Copyright © 2026 Scrolltide, MIT License) — https://github.com/scrolltide/ai-studio-skill.
Bagian skill itu (instruksi, house style, pola, cek, script) berlisensi MIT;
library build-nya © Scrolltide, all rights reserved.

### Yang berubah

1. **File baru `references/design-quality.md`.** Scroll moment, defaults desain,
   menu pola scroll, dan verifikasi checkpoint — semuanya ditulis orisinal untuk
   arx-unslop.
2. **Ask-gate menanyakan scroll moment** (`references/content-ask-gate.md`,
   section baru): untuk landing page/hero, satu kalimat "scrolling di halaman ini
   harus melakukan apa", dengan menu pola + opsi "quiet page". Pick dicatat
   bersama arah; titik koreksinya di direction stop.
3. **Arah, rebuild, dan verify ikut berubah** (`SKILL.md`, `references/workflow.md`):
   arah (langkah 3) menamai scroll moment; rebuild (langkah 6) membangunnya
   dengan satu pola dari `design-quality.md` dan memakai defaults di mana arah
   dan taste-skill tidak menetapkan nilai; verify (langkah 7) menjalankan
   checkpoint sepanjang scroll.
4. **Gate D punya subsection checkpoint scroll** (`references/gates.md`): moment
   ada atau halaman jujur tenang, tidak ada stage macet, subjek dalam frame di HP,
   semua baris terbaca, holds tertahan, handoff bersih, reduced motion aman,
   defaults terpenuhi. Baris Movement Gate D merujuk ke scroll moment.
5. **P6 mencatat Scrolltide** (`references/providers.md`): sumber referensi pola
   scroll, read-only; build-nya tidak dibundel dan tidak boleh di-download ke
   proyek sebagai template.
6. **Frontmatter naik ke v1.1.0** (`SKILL.md`): deskripsi menyebut scroll moment,
   defaults, dan checkpoint. Perbaikan kecil ikut masuk: "adds two things" yang
   selama ini salah hitung jadi "adds four things" (registry, taste layer,
   ask-gate, design-quality layer) — plus "One more difference" untuk tanpa
   eksekusi otomatis.
7. **Allowlist network bertambah satu baris** (`SKILL.md`, Safety): scrolltide.co
   dan repo publik ai-studio-skill, read-only, sebagai referensi pola.

**File yang berubah:** `SKILL.md`, `references/design-quality.md` (baru),
`references/workflow.md`, `references/content-ask-gate.md`, `references/gates.md`,
`references/providers.md`, `references/_index.md`, `README.md`, `CHANGES.md` (file ini).

**Tetap ditunda ke v1.0.2:** A29 (link utm Limora tanpa disclosure) dan sisa A15–A18, A22, A26–A28.

## v1.0.1 — DIRILIS (27 Nov 2026)

Revisi ask-gate, atas arahan Arya ("kalo dia punya referensi kamu mintain dulu, kalo dia ga ada kamu kasih rekomendasi, buatkan juga pilihan yang bisa dia input sendiri"). Dirilis 27 Nov 2026 ~15:28 WIB (tag v1.0.1, Latest, commit 83861e1c). Bisa di-install: `npx skills add aryanibos/arx-unslop`.

### Yang berubah

1. **Referensi dulu, rekomendasi sesudahnya.** Ask-gate sekarang menanyakan satu hal dulu sebelum rekomendasi apa pun: apakah user punya referensi untuk section ini (URL, screenshot/gambar, link Figma, atau beberapa baris teks). Kalau ada, referensi dibaca dulu dan jadi jangkar section itu; pick disajikan sebagai "seperti referensimu" plus alternatif. Kalau tidak ada, baru rekomendasi 3–5 dari component.gallery seperti sebelumnya.
2. **Referensi user menang.** Kalau referensi user bertentangan dengan pola component.gallery, yang dibangun adalah referensi user — dan laporan mencatat referensi sebagai sumber pick-nya.
3. **Opsi "tulis sendiri", batas 3000 karakter per section.** Selalu ditawarkan bersama rekomendasi. Satu section isinya headline, subhead, beberapa bullet, dan mungkin satu kutipan — sekitar 1000–1500 karakter dalam praktik — jadi 3000 memberi ruang tanpa membiarkan satu halaman copy masuk ke satu section. Kalau user paste lebih dari 3000, agent tidak boleh memotong diam-diam: dia minta user memilih bagian yang untuk section ini.
4. **Gate G ikut berubah.** G1 memeriksa: referensi ditanyakan dulu, referensi yang diberikan dibaca dan dipetakan, "pilih sendiri" dan "tulis sendiri" selalu ditawarkan, referensi menang atas component.gallery, dan input di atas 3000 karakter tidak pernah dipotong diam-diam. Sumber rekomendasi di laporan sekarang mencakup "referensi user sendiri".
5. **Satu sisa A18 dibetulkan.** Baris References di `SKILL.md` sekarang menyebut Gate G (G1 di langkah 3, G2 setelah rebuild).

**File yang berubah:** `SKILL.md` (versi jadi 1.0.1, deskripsi frontmatter, pembeda ke-3, langkah 3, stop point ask-gate, butir 7 format laporan, baris References), `references/content-ask-gate.md` (alur referensi dulu, section "Write it yourself", urutan pengumpulan isi, dua aturan baru), `references/workflow.md` (langkah 3c ditulis ulang dengan urutan baru), `references/gates.md` (G1 dan butir laporan G2), `README.md` (status, pembeda ke-3, stop point 1), `CHANGES.md` (file ini).

**Koreksi atas catatan v1.0.0:** draf v1.0.0 mencatat skill "belum pernah dijalankan end-to-end". Sejak rilis v1.0.0, skill ini dijalankan end-to-end dua kali — revisi website ARX Skills (26 Nov 2026, arah Quiet professional lalu Toy box) dan mock-up UI Spotify (27 Nov 2026, arah Late Night Listening, Festival Pop ditolak user). Butir "Batasan yang diketahui" di bawah diperbarui sesuai fakta ini.

**Tetap ditunda ke v1.0.2:** A29 (link utm Limora tanpa disclosure) dan sisa A15–A18, A22, A26–A28.

## v1.0.0 — DIRILIS (26 Nov 2026)

Draf pertama. Dirilis 26 Nov 2026 ~22:28 WIB (tag v1.0.0, commit af8322f6).

### Revisi 26 Nov 2026 (masih DRAFT v1.0.0) — perbaikan audit

Hasil audit atas draf ini: SHIP WITH FIXES. Putaran ini mengerjakan 12 perbaikan wajib dari audit, ditambah A23–A25. Semuanya perubahan teks; tidak ada provider, harga, atau keputusan desain baru. Skill ini tetap belum pernah dijalankan end-to-end.

**12 perbaikan wajib:**

1. **Penomoran langkah disatukan (A1).** Delapan langkah di semua file: 1 screenshot before, 2 insight, 3 arah, 4 rencana aset, 5 generate, 6 rebuild, 7 verify, 8 report. Motion dan Share video jadi bagian opsional tanpa nomor. Semua rujukan "langkah 7" sekarang berarti Verify.
2. **Satu titik konfirmasi rencana (A2).** Arah dipilih di akhir langkah 3; rencana dan biayanya dikonfirmasi di akhir langkah 4, dan hanya di situ. Stop point sekarang enam.
3. **"Just do it" dan mode unattended didefinisikan (A3).** "Just do it" hanya melewati pertanyaan ask-gate, pilihan arah, dan persetujuan style. Pengeluaran selalu butuh total yang dikonfirmasi atau batas kredit yang disebut di awal. Mode unattended punya aturan sendiri di `SKILL.md`.
4. **Jalur Limora belum terhubung (A4).** Baris rencana boleh ditulis `P1 (pending connection)` dengan harga estimasi. Setelah terhubung: `limora_whoami`, harga dihitung ulang, rencana dikonfirmasi lagi sebelum panggilan Limora pertama yang berbayar.
5. **Lubang di cost ledger ditutup (A5, A6).** Setiap hop fallback diberi harga di rencana; hop berbayar butuh "ya" sendiri. Panggilan pemrosesan berbayar (split, hapus background, dan sejenisnya) jadi baris rencana. Tool Limora yang harganya belum tercatat dilarang sampai harganya dikonfirmasi. Tidak ada panggilan Limora sebelum rencana — `limora_preview_website_brand` dikeluarkan dari langkah 1.
6. **Klaim network jadi allowlist; publikasi dan video jadi opt-in (A7, A8).** Yang boleh dijangkau: provider yang user hubungkan, component.gallery (baca saja), URL user sendiri, dan yang di-fetch design-taste-frontend. Halaman before/after dan video share hanya dipublikasikan atau dibuat kalau user bilang ya.
7. **Stop hook milik taste-skill diungkapkan (A9).** Frontmatter design-taste-frontend mendeklarasikan Stop hook (`node gate.mjs --hook claude`), dan `gate.mjs --start` meng-arm build untuk hook itu. Di Claude Code hook itu jalan otomatis saat Stop; di Muse tidak, dan Gate C hanya manual; di host lain belum diverifikasi. Agent wajib mengatakannya sebelum meng-arm dan mengulanginya di laporan. Kalau user menolak, Gate C tidak di-arm dan Gate D dipakai.
8. **Gate C untuk codebase di dev server (A10).** `gates.md` sekarang menjelaskan apa yang diberikan ke gate: file HTML lokal, atau hasil static export. Apakah `gate.mjs` menerima alamat `http://localhost…` belum diverifikasi — dipakai hanya kalau dokumen taste-skill yang terinstall menyebutnya. Kalau tidak bisa, Gate C dilaporkan tidak jalan dan Gate D dipakai. `--profile <dir>` didefinisikan. Check render, pre-check, dan gate round dihitung terpisah.
9. **Gate D ditulis ulang (A11).** Checklist manual sekarang berdiri sendiri, dengan kata-kata biasa, tanpa istilah taste-skill. Ada varian landing page dan varian app screen. Baris Contacts dibatasi pada data stand-in; kontak asli milik produk dibiarkan apa adanya. Lebar yang dicek: 1440, 1024, 768, 390.
10. **Ask-gate: isi asli, skip, dan titik koreksi (A12, A13).** Setelah pick, isi aslinya dikumpulkan dari produk atau user; kalau tidak ada, stand-in bertanda `data-assumed` atau section ditinggalkan — bukti (review, kutipan, angka) tidak pernah di-stand-in. Skip dibedakan dari diam. Setiap jalur punya titik koreksi, termasuk ask-gate yang diulang di langkah 6. Ask-gate jadi langkah 3c, di atas penulisan arah (3d). Gate G mengakui "pilihan agent atas skip eksplisit, diumumkan".
11. **component.gallery ditulis jujur (A14).** Pemetaan yang di-hard-code diganti "buka index komponen, lalu petakan". Pola URL: `https://component.gallery/components/<slug>`. Halaman komponen memberi bentuk komponen, variasi nama, dan contoh dari design system — bukan isi produk. Accordion, Quote, Tabs, Pagination, dan Carousel dipertahankan sebagai contoh yang sudah dicek di index; pricing table jadi lookup, bukan asumsi.
12. **Format laporan dan aturan bahasa dilengkapi; `_index.md` diterjemahkan (A19, A20, A21).** Laporan sekarang 13 butir (ledger lengkap, kredit ikon, pick konten dan sumbernya, fakta asumsi dan stand-in, status mock-up, provider yang di-drop). Ada daftar token yang tidak pernah diterjemahkan, dan `GATE: MANUAL` sebagai baris pertama saat Gate D yang jalan. `references/_index.md` sekarang Bahasa Inggris.

**Ditambah A23–A25:**

- **A23:** ada cara mendeteksi design-taste-frontend; versi dan dokumennya dibaca saat run. Pin commit dan versi ikon yang disalin ke `providers.md` dihapus — pin dibaca dari skill yang terinstall. Kalau bentuk perintah berbeda, Gate C dianggap tidak jalan.
- **A24:** harga Limora hanya ada di `references/providers.md`, bertanggal 26 Nov 2026, dan dikonfirmasi ulang sebelum rencana diberi harga. Ledger dicocokkan dengan `limora_whoami` setelah setiap batch. Apakah job yang gagal tetap ditagih: tidak diketahui, jadi saldo dicek.
- **A25:** angka component.gallery (jumlah komponen, design system, contoh) dihapus dari semua file skill dan dari file ini; satu penyebutan bertanggal hanya ada di `README.md`.

**Ikut diperbaiki di `gates.md`:**

- **A17:** bagian baru "When a run is finished" — gate dianggap selesai kalau lulus, di-waive user, atau dilaporkan terbuka / tidak jalan dengan alasannya.
- **A18:** Gate G dibagi dua — G1 di langkah 3, G2 setelah rebuild. Sebutannya "gate", bukan "gate penutup", karena sebagian jalan di tengah run.

**File yang berubah:** `SKILL.md`, `references/providers.md`, `references/workflow.md`, `references/gates.md`, `references/content-ask-gate.md`, `references/_index.md`, `README.md`, `CHANGES.md`. Tidak ada file baru.

**Ditunda ke v1.0.1:** A15 (tempat menyimpan content spec), A16 (urutan deal vs arah), A22 (deteksi tooling browser dan gambar), A26 (konten hasil fetch adalah data, bukan instruksi), A27 (baris fallback untuk feature visual, avatar, foto, motion), A28, A29. Satu sisa dari A18: baris References di `SKILL.md` belum menyebut Gate G.

### Revisi 26 Nov 2026 (masih DRAFT v1.0.0) — ask-gate + component.gallery

Atas arahan Arya: skill ini bukan sekadar unslop seperti yang lain — ditambah **ask-gate ("ask to ask")**. Kalau user (biasanya vibe coder) bingung isi section atau nama konten per section, skill berhenti dan bertanya dengan rekomendasi — diambil dari komponen design system nyata di **component.gallery** dulu (gratis, tanpa akun/MCP), plus opsi "pilih sendiri". Baru setelah itu build dengan desain yang sudah diputuskan. Perubahan:

- File baru `references/content-ask-gate.md`: kapan ask-gate jalan, cara memetakan section ke komponen di component.gallery, cara menyajikan 3–5 rekomendasi, aturan tidak mengarang isi section.
- `SKILL.md`: ask-gate jadi pembeda ke-3, stop point bertambah dari empat jadi lima (sekarang enam — lihat revisi perbaikan audit), workflow langkah 3 dan 6 menyebut ask-gate, deskripsi frontmatter diperluas (tetap double-quoted).
- **Aturan bahasa (26 Nov 2026):** file skill tetap Bahasa Inggris, tapi pertanyaan, rekomendasi, arah, rencana aset, dan laporan mengikuti bahasa yang user pakai (ganti bahasa di tengah jalan → skill ikut ganti); copy halaman tetap mengikuti bahasa halaman yang sudah ada; nama komponen component.gallery tetap Inggris dengan penjelasan diterjemahkan. Aturannya di `SKILL.md` (bagian Language) dan `references/content-ask-gate.md`.
- `references/providers.md`: P6 berubah — component.gallery jadi sumber referensi utama; reference MCP (Refero/Mobbin/Details) jadi pelengkap opsional.
- `references/workflow.md`: langkah baru 3c (content ask-gate) di dalam langkah 3, sebelum arah ditulis (3d); langkah 6 menegaskan build mengikuti desain yang sudah diputuskan.
- `references/gates.md`: gate baru **G (content ask-gate)** — total tujuh gate (A–G); bagian G1 jalan paling awal (langkah 3), sebelum rencana aset dikonfirmasi, dan bagian G2 jalan setelah rebuild.

### Yang baru

- **Provider registry multi-provider** (`references/providers.md`): enam provider — P1 Limora MCP, P2 design-taste-frontend, P3 icon library, P4 fallback lokal SVG/CSS gratis, P5 slot image-gen MCP/API yang bisa diperluas, P6 referensi (component.gallery utama, reference MCP opsional). Tiap provider punya kapan dipakai, apa yang dihasilkan, biaya/syarat, dan fallback chain per jenis aset. Cost ledger dicatat dari saldo awal sampai sisa saldo.
- **Workflow delapan langkah** (`references/workflow.md`): adaptasi workflow limora-unslop — 1 screenshot before, 2 insight, 3 arah, 4 rencana aset, 5 generate per provider, 6 rebuild, 7 verify, 8 report. Motion dan video share adalah bagian opsional tanpa nomor. Langkah generate dipecah per provider (Limora, image-gen lain, icon library, fallback lokal) dengan aturan family style yang sama.
- **Taste layer dari design-taste-frontend** (draf ini ditulis saat membaca v2.5.1; versi yang terinstall dibaca saat run): arah visual di-deal (kind dulu, lalu palet, pairing, hero), aturan layout satu section per layar dan equal edges, aturan copy, dan finish gate di browser beneran (`gate.mjs`, `copy-lint`, `consistency.mjs`, layout check). Kalau taste-skill tidak terinstall, ada checklist manual sebagai pengganti — dan laporan wajib menyebut gate mana yang tidak jalan.
- **Tujuh gate** (`references/gates.md`): A provider dan biaya, B style family (icon sheet + hero disetujui dulu), C taste gate, D checklist manual, E kejujuran (tidak mengarang, stand-in dilaporkan, gate yang tidak jalan dilaporkan sebagai tidak jalan), F keamanan, G content ask-gate (ditambah pada revisi ask-gate 26 Nov 2026 — lihat di atas).
- **Aturan keamanan eksplisit**: tanpa Stop hook milik skill ini, tanpa script yang jalan otomatis, network hanya ke allowlist (provider yang user hubungkan, component.gallery baca saja, URL user sendiri, dan yang di-fetch design-taste-frontend), tanpa pengeluaran kredit sebelum total rencana dikonfirmasi atau di luar batas kredit, tanpa menghubungkan MCP baru tanpa ditanya dulu.

### Yang diadaptasi dari limora-unslop

- Prinsip inti: "chrome tenang, gambar yang bawa karakter".
- Langkah insight (who / when-where / objects), daftar borrowed parts dan image slots, tiga–empat arah visual dengan signature detail.
- Aturan gambar Limora: icon sheet (`icon_set` vs free prompt sprite sheet 3x2), hero dulu dan disetujui sebelum sisanya, scenes tanpa reference image, objects boleh pakai reference, satu aspect ratio per jenis, split icon, shrink sebelum shipping.
- Format laporan dan halaman compare before/after.
- Pesan connect Limora saat MCP belum terhubung (dengan utm `arx-unslop`).

### Yang sengaja TIDAK diambil dari limora-unslop

- **Tidak ada script helper yang disalin.** Script `split-sheet.mjs`, `shrink.mjs`, `sample-color.mjs`, `compare-page.mjs`, dan template video `video/template.html` tidak ada di draf ini. Workflow menyebut pemotongan dan pengecilan sebagai pekerjaan yang agent lakukan eksplisit dengan tool-nya sendiri, bukan dengan script bawaan skill. Ini keputusan keamanan: repo limora-unslop gagal security check karena script-nya bisa jalan saat pemrosesan biasa.
- **Tidak ada Stop hook milik skill ini.** taste-skill mendeklarasikan gate-nya sebagai Stop hook; arx-unslop sengaja tidak membawa hook apa pun. Catatan: meng-arm gate taste-skill tetap bisa membuat hook milik taste-skill jalan saat Stop di Claude Code — ini diungkapkan ke user sebelum meng-arm (lihat revisi perbaikan audit, butir 7).
- **Tidak ada ketergantungan ke satu MCP.** Semua langkah yang di limora-unslop menyebut "Limora" ditulis ulang sebagai "provider yang ditunjuk rencana aset", dengan Limora sebagai default, bukan satu-satunya.

### Batasan yang diketahui (v1.0.0)

- Field test: workflow dan gate ditulis dari membaca kedua skill referensi; sejak rilis v1.0.0 skill dijalankan end-to-end dua kali — revisi website ARX Skills (26 Nov 2026, arah Quiet professional lalu Toy box) dan mock-up UI Spotify (27 Nov 2026, arah Late Night Listening; Festival Pop ditolak user). Lihat entri v1.0.1.
- Perintah taste-skill di `workflow.md` dan `gates.md` adalah ringkasan dari design-taste-frontend v2.5.1. Dokumen taste-skill yang terinstall selalu menang; kalau bentuk perintahnya berbeda, Gate C dilaporkan tidak jalan dan Gate D dipakai.
- Perilaku Stop hook taste-skill baru dicatat untuk Claude Code dan Muse. Host lain belum diverifikasi.
- Apakah `gate.mjs` menerima alamat dev server belum diverifikasi.
- Yang dicek langsung di component.gallery baru pola URL `/components/accordion` dan lima komponen contoh di index-nya. Komponen lain selalu lewat lookup.
- Video share (bagian opsional tanpa nomor di `workflow.md`, setelah laporan) baru berupa spesifikasi — belum ada template atau render script sendiri. Dibangun dengan tooling video agent saat dibutuhkan, dan hanya kalau user bilang ya.
- Helper pemotong icon sheet dan pengecil gambar belum ada sebagai file — agent memakai tool-nya sendiri. Kalau nanti dibutuhkan, helper itu harus ditulis dari nol dan hanya jalan saat dipanggil eksplisit.
- Nama `arx-unslop` masih nama kerja. Repo GitHub belum dibuat.

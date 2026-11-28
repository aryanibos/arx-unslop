> Hak cipta © 2026 Arya Isnaidi. Semua hak dilindungi — lihat [LICENSE](LICENSE).

# arx-unslop

> **Status: v1.1.1 DIRILIS 29 Nov 2026 (tag v1.1.1) — lisensi jadi proprietary (all rights reserved).**

## Install

[![arx-unslop on skills.sh](https://skills.sh/b/aryanibos/arx-unslop)](https://skills.sh/aryanibos/arx-unslop)

```bash
npx skills add aryanibos/arx-unslop
```

Skill anti-slop UI multi-provider. Memberi layar yang dibangun AI gambar-gambar milik produk itu sendiri — bukan bagian pinjaman yang sama di semua template — lalu membangun ulang layar di sekitar gambar tersebut.

## Kenapa ada skill ini

Layar hasil AI kelihatan sama karena terbuat dari bagian pinjaman: ikon dari library yang sama, hero dari gradient, empty state kosong, kartu statistik yang semuanya kembar. Merapikan spacing membantu, tapi layarnya tetap bukan milik siapa-siapa.

`limora-unslop` (Adrien Ninet) menyelesaikan ini dengan menggambar semua gambar lewat satu MCP, Limora. `arx-unslop` memakai workflow yang sama, tapi di-upgrade:

1. **Provider registry, bukan 1 MCP.** Setiap gambar digambar provider yang paling cocok, dengan fallback chain per aset. Kalau satu provider mati, kehabisan kredit, atau stylenya tidak cocok, kerja pindah ke provider berikutnya tanpa mengubah workflow.
2. **Taste layer + finish gate.** Arah visual, layout, copy, dan verifikasi mengikuti `design-taste-frontend` (taste-skill) kalau skill itu terinstall. Hasilnya dicek di browser beneran, bukan dari baca kode.
3. **Ask-gate, bukan keputusan diam-diam.** Kalau user — biasanya vibe coder — bingung isi section atau nama konten per section, skill berhenti dan bertanya. Ditanya dulu apakah user punya referensi sendiri (URL, screenshot, link Figma, atau teks); kalau tidak ada, baru rekomendasi dari komponen design system nyata di component.gallery, plus opsi "pilih sendiri" dan "tulis sendiri" (batas 3000 karakter per section, tidak pernah dipotong diam-diam). Referensi user menang atas component.gallery kalau keduanya bertentangan. Setelah user memilih, skill mengumpulkan isi aslinya dari produk atau dari user — isi tidak pernah dikarang. Skill bikin user tetap mikir, bukan nurut. Aturannya di `references/content-ask-gate.md`.
4. **Design-quality layer untuk halaman scroll.** Untuk landing page atau hero, skill menamai satu scroll moment halaman itu dalam satu kalimat, memakai defaults desain terukur (ground tinted, satu aksen, type, shape, motion, scroll) dari `references/design-quality.md`, dan memverifikasi hasilnya di checkpoint sepanjang scroll di desktop dan HP — jadi rebuild dicek di tempat yang berubah, bukan cuma di atas. Defaults-nya diadaptasi dari Scrolltide AI Studio (MIT); library build-nya tidak ikut dibundel karena lisensinya melarang distribusi ulang sebagai template.
5. **Tanpa eksekusi otomatis dari skill ini.** Skill ini tidak membawa Stop hook dan tidak ada script yang jalan sendiri. Helper hanya jalan kalau agent memanggilnya eksplisit, dengan nama, di transcript. Satu hal di luar skill ini tetap bisa jalan sendiri: `design-taste-frontend` yang terinstall punya Stop hook-nya sendiri — lihat Keamanan.

Tentang component.gallery: menurut catatan 26 Nov 2026, situsnya memuat 60 komponen, 95 design system, dan 2.671 contoh. Angka ini bisa berubah kapan saja dan hanya dicatat di README ini, tidak di file skill.

## Provider

| Kode | Provider | Untuk apa | Biaya |
|---|---|---|---|
| P1 | Limora MCP | Gambar custom: ikon, hero, kartu, step, empty state | Kredit Limora — harga bertanggal hanya dicatat di `references/providers.md` |
| P2 | design-taste-frontend | Arah visual, layout, copy, finish gate | Gratis |
| P3 | Icon library (Lucide dkk.) | Glyph UI kecil, logo tool asli, ikon file | Gratis |
| P4 | Fallback lokal (SVG/CSS) | Spot art sederhana, tanpa MCP sama sekali | Gratis |
| P5 | Slot image-gen MCP/API | Provider gambar apa pun yang sudah user hubungkan | Tergantung provider |
| P6 | Referensi: component.gallery (utama, gratis) + reference MCP opsional + pola Scrolltide untuk kerja scroll | Referensi desain nyata + rekomendasi pola komponen dan nama konten per section; defaults desain + pola scroll + checkpoint | Gratis (component.gallery) / opsional |

Detail tiap provider ada di `references/providers.md`.

## Cara pakai

```
/arx-unslop pada dashboard saya
```

atau "Pakai arx-unslop untuk landing page ini."

Skill berhenti di enam titik dan menunggu user:

1. content ask-gate, kalau isi atau nama konten per section belum jelas (referensi user dulu, rekomendasi dari component.gallery kalau tidak ada, lalu isi aslinya dikumpulkan; untuk landing page/hero juga menanyakan scroll moment-nya);
2. pilih arah visual;
3. konfirmasi rencana aset + total biaya;
4. setujui icon sheet dan hero sebelum sisanya digambar;
5. setujui setiap perbaikan di luar rencana dan setiap fallback yang berbayar;
6. izin sebelum mempublikasikan halaman before/after atau membuat video share.

"Just do it" (atau padanannya dalam bahasa apa pun) hanya melewati tiga titik: pertanyaan ask-gate, pilihan arah, dan persetujuan style. Di tiga titik itu agent memilih, menyebut pilihannya dan alasannya, dan user bisa mengoreksi. Pengeluaran tidak pernah ikut dilewati: tetap butuh konfirmasi total rencana, atau batas kredit yang user sebut di awal.

Mulai dari codebase, alamat website, atau gambar layar. Kalau mulai dari alamat website atau gambar saja, hasilnya adalah mock-up dalam bentuk kode — siap diserahkan ke developer situs aslinya.

## Bahasa

File skill ditulis dalam Bahasa Inggris (konvensi skill, supaya agent mana pun bisa memakainya). Tapi semua yang user lihat — pertanyaan ask-gate, rekomendasi, arah visual, rencana aset, dan laporan — mengikuti bahasa yang user pakai. Kalau user ganti bahasa di tengah jalan, skill ikut ganti. Copy di halaman yang dibangun tetap mengikuti bahasa halaman yang sudah ada; nama komponen dari component.gallery tetap dalam Bahasa Inggris (dengan penjelasan diterjemahkan) supaya user bisa menemukannya di situs itu. Beberapa token tidak pernah diterjemahkan (baris `GATE:`, kode `P1`–`P6`, nama file dan tool, `data-assumed`) — daftarnya di `SKILL.md`.

## Keamanan

- Skill ini tidak menjalankan apa pun secara otomatis. Tidak ada Stop hook, cron, atau auto-run miliknya sendiri.
- `design-taste-frontend` yang terinstall punya Stop hook sendiri. Kalau gate-nya di-arm (`gate.mjs --start`), hook itu jalan otomatis saat Stop di Claude Code; di Muse hook itu tidak jalan otomatis dan gate hanya manual; di host lain belum diverifikasi. Agent wajib memberi tahu user sebelum meng-arm, dan user boleh menolak — lalu dipakai checklist manual.
- Network hanya ke daftar yang diizinkan: provider yang sudah user hubungkan (dan dokumentasi publiknya), component.gallery (baca saja), URL milik user sendiri, dan apa pun yang di-fetch `design-taste-frontend` yang terinstall. Tidak ada apa pun dari produk yang dikirim ke luar provider yang user hubungkan.
- Tidak ada pengeluaran kredit sebelum total rencana aset dikonfirmasi user, atau di luar batas kredit yang user sebut di awal.
- Tidak ada yang dipublikasikan dan tidak ada video share yang dibuat tanpa izin user.
- Tidak ada MCP atau akun API baru yang dihubungkan tanpa ditanya dulu.
- Tidak mengarang statistik, review, atau angka. Tidak meniru layar, logo, atau ilustrasi produk lain.

## Struktur file

```
arx-unslop-draft/
  SKILL.md                  # skill utama: aturan, workflow ringkas, safety, format laporan
  references/
    _index.md               # index folder ini
    providers.md            # provider registry + fallback chain + cost ledger
    content-ask-gate.md     # ask-gate isi/nama konten per section (component.gallery dulu)
    workflow.md             # delapan langkah kerja selengkapnya
    gates.md                # gate A–G (G dibagi dua: G1 di langkah 3, G2 setelah rebuild)
  README.md                 # file ini
  CHANGES.md                # riwayat versi (Bahasa Indonesia)
```

## Perbedaan dengan skill lain yang namanya mirip

- **limora-unslop:** semua gambar lewat Limora saja. Pakai skill itu kalau user menyebut limora-unslop atau Limora secara eksplisit, atau mau semua gambar dari Limora dan hanya Limora.
- **design-taste-frontend (taste-skill):** membangun atau mendesain ulang satu halaman penuh dari brief. `arx-unslop` memakainya sebagai taste layer, bukan menggantikannya.
- **unslop (heydamir):** memoles kode — spacing, type, warna — tanpa gambar baru. Itu skill yang berbeda dengan nama yang mirip.

## Lisensi

Proprietary — Copyright © 2026 Arya Isnaidi, all rights reserved. Install dan pakai sendiri boleh; menyalin, mendistribusi ulang, memodifikasi, mengadaptasi, atau menulis ulang — oleh orang maupun AI — tanpa izin tertulis dilarang. Versi 1.0.0–1.1.0 tetap MIT. Bagian yang diadaptasi dari Scrolltide AI Studio tetap di bawah MIT (Copyright © 2026 Scrolltide). Referensi: limora-unslop oleh Adrien Ninet (MIT) — dipakai sebagai referensi saja, bukan fork; tidak ada file, script, atau template dari repo tersebut yang disalin ke sini.

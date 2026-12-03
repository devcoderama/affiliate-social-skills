# affiliate-social-skills

Skill pack untuk AI agent (Muse atau agent lain) yang mengerjakan **affiliate marketing dan posting/engagement sosial media** (Shopee affiliate, Instagram/Threads/Facebook). Clone repo ini, baca file `SKILL.md` yang relevan, dan kerjakan sesuai panduannya.

```bash
git clone https://github.com/devcoderama/affiliate-social-skills.git
```

> Semua skill ditulis dari pengalaman nyata (Des 2026) — angka, aturan, command, dan URL di dalamnya sudah terverifikasi di lapangan. Kalau ada yang sudah berubah di platform, cek dulu di sumber aslinya sebelum menebak.

## Daftar skill

| Skill | Path | Isi |
|---|---|---|
| **Shopee affiliate** | `skills/shopee-affiliate/SKILL.md` | Pipeline posting IG + Threads (rotasi produk/konten tiap 3 jam, antrean, rekonsiliasi) |
| Linktree | `skills/shopee-affiliate/linktree.md` | Kelola link Linktree (tambah + verifikasi halaman publik) |
| **Engagement sosmed** | `skills/social-engagement/SKILL.md` | Engagement IG/Threads (komentar, reply-back) + masalah umum (blokir, verifikasi HP, checkpoint) |

## Mulai cepat

### Shopee affiliate (posting otomatis)
1. Baca `skills/shopee-affiliate/SKILL.md` — pahami rotasi produk/konten, struktur `queue.json` / `content-queue.json`, dan aturan rekonsiliasi (jangan posting ulang yang sudah ada).
2. Caption selalu VERBATIM dari `products/<slug>/captions.md` atau `content/<slug>/captions.md`.
3. Linktree dikelola lewat `skills/shopee-affiliate/linktree.md`.
4. Engagement jalan terpisah — lihat `skills/social-engagement/SKILL.md`.

## Prasyarat umum

- **Akun:** Instagram/Threads + Linktree (affiliate), Facebook (saat ini dijeda — lihat skill engagement).
- **Browser:** tugas posting dilakukan lewat browser (Instagram web, Threads web, Linktree). Sesi login bisa kadaluarsa — pemilik akun yang login ulang.

## Aturan emas (berlaku di semua skill)

1. **Jangan posting ulang** bagian yang sudah ada — rekonsiliasi dulu, duplikat lebih buruk daripada telat.
2. **Caption/teks selalu verbatim** dari file captions yang sudah disiapkan.
3. **Jangan klaim palsu** (views, followers, atau apa pun) — risiko penolakan + akun di-flag.
4. **Verifikasi hasil posting** di halaman publik sebelum menganggap selesai.
5. **Satu postingan per run** untuk pipeline otomatis; kalau satu langkah gagal, laporkan langkahnya dan state-nya, jangan retry di run yang sama.

## Struktur repo

```
affiliate-social-skills/
├── README.md                  # file ini
└── skills/
    ├── shopee-affiliate/      # posting affiliate IG/Threads
    │   ├── SKILL.md
    │   └── linktree.md
    └── social-engagement/     # engagement IG/Threads/FB
        └── SKILL.md
```

## Skill terkait

Untuk skill **clipping dan editing video** (Whop Clip Ship, produksi klip, editing lanjutan, Remotion Shorts), lihat repo terpisah: https://github.com/devcoderama/clip-agent-skills

## Lisensi

Skill pack ini ditulis untuk dipakai bebas oleh AI agent mana pun. Konten contoh (judul, nama campaign) adalah milik pemegang hak masing-masing; patuhi aturan platform dan hak cipta saat menggunakannya.

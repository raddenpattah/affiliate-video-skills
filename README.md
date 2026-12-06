# Affiliate Video Skills

Kumpulan skill produksi video affiliate (TikTok / Shopee Video / Shorts) untuk kanal Rianticare (Kak Rara) dan kanal Bos Alto (Bang Dika). Repo privat — berisi catatan khas setup produksi sendiri.

## Isi

| Skill | Fungsi |
|---|---|
| `video-afiliasi-lokal` | Resep baku produksi lokal Muse: karakter bicara Bahasa Indonesia langsung di klip, caption karaoke dari Whisper, tanpa voice-over gTTS. Termasuk teknik yang diadaptasi dari repo luar (lihat atribusi di dalam file). |
| `flow-affiliate-video` | Format paket video affiliate untuk Google Flow. |
| `flow-affiliate-skincare` | Angle konten skincare + daftar klaim aman/terlarang. |
| `flow-affiliate-gaya-video` | 5 gaya video (review, demo, unboxing, dll). |
| `karakter-tetap-affiliate` | Sistem karakter tetap yang konsisten antar video. |
| `flow-durasi-klip` | Pembagian durasi klip + anggaran kata dialog. |
| `flow-kontinuitas-gerak` | Menyambung gerak antar klip (pose akhir = pose awal). |
| `flow-suara-konsisten` | Strategi menjaga suara karakter konsisten antar klip. |
| `flow-broll-produk` | Paket shot B-roll produk. |

## Aturan yang berlaku di semua skill

- CTA TikTok selalu "keranjang kiri bawah" (bukan "keranjang kuning").
- Klaim produk: tanpa klaim absolut/medis; klaim produsen diatribusikan; anjuran patch test & konsultasi dokter bila relevan.
- Foto produk asli wajib jadi referensi generate — jangan mengarang kemasan.
- Deskripsi posting: tanpa emoticon/simbol; video AI memakai hook tebak-tebakan.

## Atribusi

Sebagian teknik di `video-afiliasi-lokal` ditulis ulang dengan kata sendiri dari sumber terbuka: ai-ad-prompt-guide (Creatify AI, MIT), palmier-skills/ugc-video-prompts (Apache-2.0), dan aplikasi veo3-prompter (ssushant0011).

File karakter (Kak Rara, Bang Dika) tersimpan terpisah di folder `video-affiliate` milik Muse, tidak ikut repo ini.

---
name: stickman-3d
description: Bikin video vertikal 9:16 (Shorts/Reels/TikTok) dari voice-over + naskah, dengan tokoh stickman 2D berkepala kacang (kartu tokoh bergaris tinta ungu tua) yang hidup di dunia 3D berwarna bergaris tinta hitam, langit cerah, blur latar, kamera meluncur halus dan guncangan saat benturan. Dibuat dengan three.js di dalam Remotion. Pakai skill ini setiap kali user menyebut stickman, tokoh kepala kacang, kartun 3D, video cerita kartun, animasi dari naskah + voice-over, atau minta video kartun yang bisa dirender tanpa bug (termasuk dari hp), walau tidak menyebut Remotion atau three.js.
---

# Stickman 3D (9:16)

Mesin gambar, karakter, dan contoh ada di `template/` (turunan skill kartun-3d). Panduan gaya dan struktur kode yang detail: lihat bagian "Referensi cepat" di bawah.

## Gaya (tetap, jangan diubah tanpa diminta)

- **Tokoh:** stickman 2D, kepala bulat seperti kacang, tinggi ±3,5 kepala, anggota badan stik. Garis tinta ungu tua `#241726`. Tanpa blush dan tanpa kilau mata. Digambar sebagai kartu (`Sprite`) yang selalu menghadap kamera, dan tidak ikut diberi tinta dunia (layer `NOINK`).
- **Dunia:** 3D berwarna jenuh sedang, shading dua nada, garis tinta hitam `#030303`, langit biru cerah, kabut warna horizon.
- **Kamera:** meluncur halus (smootherstep 18-40 frame), potong keras hanya untuk lompatan besar, shot diam tetap merayap (push-in 0,15-0,35 %/frame), guncangan saat benturan meredam dalam 7 frame.
- **Blur latar (depth of field):** close-up `cInf` 12-16, medium 8-12, wide 0. Fokus ke mata tokoh depan.
- **Format:** 1080x1920, 30 fps. Teks di area aman, 25 % bawah layar kosong.

## Alur kerja

1. **Siapkan proyek.** Salin `template/` ke folder kerja, lalu `npm install`.
2. **Naskah + voice-over.** Kalau user hanya punya naskah, tulis 75-90 kata (±2,8 kata/detik), tunjukkan dulu, tunggu oke. Voice-over ditaruh di `public/vo_k/<ID>.mp3`. Catat waktu kata kunci dari file asli.
3. **Tabel shot, dunia, karakter, overlay.** Ikuti struktur `src/cartoon/` (engine, toon, critters, props3d, overlay). Reaksi visual muncul 0-3 frame sebelum katanya.
4. **Cek still** tiap shot: `npx remotion still src/index.tsx <ID> out/s.png --frame=N --gl=angle`. Cari karakter terpotong, tinta berantakan, properti < 2 m dari kamera yang jadi gumpalan.
5. **Render aman:** `npm run preflight -- <ID>` lalu `npm run render -- <ID>` (tambah `--lite` untuk mode ringan tanpa blur latar, bloom, dan bayangan lembut; `--fast` untuk pratinjau 720p; `--concurrency=1` kalau mesin lemah). Mode ringan mempertahankan tinta dan warna, jadi gaya stickman tetap terbaca.

## Render tanpa bug (hp)

Hp tidak bisa menjalankan Remotion + Chrome + WebGL secara langsung. Cara yang andal dari hp: render di cloud, kontrol dari hp.

1. Taruh isi `template/` sebagai repo GitHub pribadi (sekali saja, bisa dari web di hp).
2. Buka tab **Actions** di app/web GitHub, pilih **Render kartun**, isi ID (mis. `K1`), tekan Run.
3. Setelah selesai, unduh MP4 dari **Artifacts** di halaman run itu.

Aturan penyebab bug yang sering muncul (sudah ditangani `render-safe.mjs`):
- Versi `@react-three/postprocessing` dikunci 3.0.4 dan ada `package-lock.json` (versi terbaru bentrok dengan fiber 9.1.2 dan `npm install` gagal).
- Font Google diunduh saat render. Di mesin tanpa internet render macet di "Fetching font"; pakai `--offline-fonts`.
- Mode ringan tanpa anti-aliasing: tekstur garis jauh (mis. alur tanah) bisa terlihat bergaris. Itu wajar; untuk hasil akhir pakai render penuh.
- Selalu `--gl=angle` (WebGL software, hasil sama di semua mesin).
- `--concurrency=2` maksimal. Naik = RAM habis = render macet.
- `--timeout=180000` supaya aset berat tidak memicu error delayRender.
- Bersihkan `remotion-webpack-bundle-*` di temp sebelum render (disk penuh).
- Jangan render di sandbox chat: tidak ada Chrome dan hanya 1 CPU. Pakai still untuk cek, render penuh di cloud atau komputer.
- `finish.mjs` menormalkan audio ke -14 LUFS dan memperingatkan frame beku.

## Jebakan visual

- Properti < 2 m dari kamera jadi gumpalan raksasa. Semak terpotong tepi frame terbaca "bola hijau".
- Shot diam ≥ 12 frame terbaca beku. Selalu beri push-in.
- Lelucon harus dari fakta nyata dan bersumber.

## Referensi cepat

| File | Isi |
|---|---|
| `src/cartoon/engine.tsx` | `ToonCanvas`, `Story`, `Sprite`, `Poses`, `shotAt` (tabel shot + kamera) |
| `src/cartoon/lib/toon.ts` | API gambar karakter `Pen`, `bodyFront`, `bodySide`, ekspresi, kostum |
| `src/cartoon/critters.ts` | hewan dan efek (debu, kilat, percikan), `blinkAt` |
| `src/cartoon/props3d.ts` | properti dunia (tanah, pohon, rumah, dll.) |
| `src/cartoon/overlay.tsx` | hook, tag, penghitung, outro, `Sound` |
| `tools/` | `audio.mjs` (SFX/musik), `finish.mjs`, `preflight.mjs`, `render-safe.mjs` |

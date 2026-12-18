# Triage 20 Repo Animasi Stickman

Dibuat: 2026-12-18 (Asia/Jakarta) - Mesin: sandbox Linux (Debian 12, 3 vCPU, 5 GB RAM, **tanpa GPU**) - Akun: Donyrisma

Semua angka star/bahasa/lisensi/tanggal commit diambil langsung dari GitHub API pada tanggal di atas, bukan perkiraan. Tes render di bawah benar-benar dijalankan di mesin ini (file MP4-nya ada di repo ini).

## Bucket

- **A** = framework/library yang bisa kupakai bikin animasi di sandbox ini
- **B** = aplikasi desktop GUI -> tidak jalan headless, tidak bisa dipakai di sini
- **C** = repo kecil berlabel "skill/template stickman" -> perlu review format + keamanan
- **D** = tidak jelas / repo mati / tidak ada

## Tabel

| # | Repo | Bucket | * | Lisensi | Bahasa | Push terakhir | Bisa dipakai di sini? | Rekomendasi |
|---|------|--------|---|---------|--------|---------------|----------------------|-------------|
| 1 | doorlessai/stickman-video-director | **C** | 12.329 | MIT | Python (+md/mjs) | 2026-12-17 (aktif) | Ya sebagai skill, tapi berat: repo 973 MB, folder skill 752 MB / 2571 file, 103 script | **Konfirmasi dulu** (butuh npm @napi-rs/canvas + sharp, pip Pillow/numpy; ada script API berbayar) |
| 2 | i-amraj/free_stick_man_video_skill | **C** | 5 | **TIDAK ADA** | HTML | 2026-11-10 | Format skill ada (SKILL.md valid), repo 168 MB | **Lewati** - tanpa lisensi = tidak ada hak pakai/redistribusi |
| 3 | atharv01h/Stickman-Studio | **B/C** | 43 | MIT | Python | 2026-12-15 | Tidak - app desktop + butuh model lokal (Ollama/FLUX/ComfyUI) | **Lewati** di mesin ini |
| 4 | krishnagoswami52/stickman-skill | **C** | 120 | MIT | Python | 2026-11-10 | Ya (format skill Claude), tapi renderer butuh Chromium/Playwright | **Konfirmasi dulu** - skripnya auto-pip-install, auto npm i three, unduh model TTS ~350 MB |
| 5 | white-shadow-hash/Stickmen | **C/D** | 2 | **TIDAK ADA** | Python | 2026-10-26 | Tidak - FastAPI + Ollama server | **Lewati** - kecil, tanpa lisensi |
| 6 | tahiep2012/Stickman-Video | **C** (duplikat) | 2 | MIT | JavaScript | 2026-11-29 | Isi = salinan aset doorlessai (ukuran file identik), repo 370 MB | **Lewati** -> pakai upstream #1 |
| 7 | XQMecho/huocairen-skill | **C** (fork) | 1 | MIT | - | 2026-11-03 | Fork basi dari #1 (196 file) | **Lewati** -> pakai upstream #1 |
| 8 | blixvip/stick | **B** (duplikat) | 13 | GPL-3.0 | JavaScript | 2026-11-14 | Tidak - struktur identik StykAnimate (package.json, vendor/resvg, web/, workflow desktop-release) | **Lewati** -> #9 |
| 9 | filippocalippo/StykAnimate-App | **B** | 1.658 | GPL-3.0 | JavaScript/TS | 2026-12-14 | Tidak - app desktop (Electron/Tauri + web), perlu display | Install di PC kalau mau GUI |
| 10 | MvRicciutelli/SAM-Stickman-Animation-Maker | **B** | 9 | **TIDAK JELAS** (berkas LICENSE tidak terbaca teks) | C++/Qt | 2026-12-16 | Tidak - GUI Qt, butuh build + display | **Lewati** |
| 11 | motion-canvas/motion-canvas | **A** | 21.299 | MIT | TypeScript | 2026-07-02 | Sebagian: library terpasang (3.17.2), tapi **tidak ada CLI export** | **Terpasang**, render headless belum bisa (lihat catatan) |
| 12 | remotion-dev/remotion | **A** | 80.072 | Remotion License (gratis untuk individu / perusahaan <=3 orang, hasil komersial boleh) | TypeScript | 2026-12-17 | **Ya** | **PASANG** - terpasang 4.0.550, tes render LULUS |
| 13 | greensock/GSAP | **A** | 32.456 | Lisensi khusus "Standard no charge" (bukan open-source) | JavaScript | 2026-11-04 | Ya (library, jalan di browser/Remotion) | **PASANG** - gsap 3.15.1 |
| 14 | juliangarnier/anime | **A** | 76.054 | MIT | JavaScript | 2026-12-16 | Ya (library DOM/canvas/SVG) | **PASANG** - animejs 5.1.0 |
| 15 | ManimCommunity/manim | **A** | 44.364 | MIT | Python | 2026-12-17 | **Ya, paling andal tanpa GPU** | **PASANG** - manim 0.22.1 di /workspace/venv-anim, tes render LULUS |
| 16 | pencil2d/pencil | **B** | 1.967 | GPL-2.0 | C++ | 2026-12-17 | **Tidak bisa dipasang di sini** (GUI, butuh X11) | Install di desktop |
| 17 | opentoonz/opentoonz | **B** | 8.513 | BSD-3 + campuran pihak ketiga | C++ | 2026-12-14 | **Tidak bisa dipasang di sini** (GUI) | Install di desktop |
| 18 | synfig/synfig | **B** | 2.540 | GPL-3.0 | C++ | 2026-12-14 | **Tidak bisa dipasang di sini** - ada CLI renderer (synfig-command) tapi tidak ada paket Debian 12 headless; harus build sendiri | Tidak dipaksa |
| 19 | MvRicciutelli/frameweaver | **D** | - | - | - | - | **Repo tidak ada (HTTP 404)** - akun MvRicciutelli cuma punya 4 repo, search GitHub frameweaver juga tidak menemukannya | Tidak bisa ditriage (mungkin nama/akun salah) |
| 20 | FFmpeg/FFmpeg | **A** | 69.754 | LGPLv2.1+/GPLv2+ (tergantung build) | C | 2026-12-17 | **Sudah ada**: ffmpeg 5.1.9 (Debian) di PATH | Pakai yang sistem, tidak perlu build |

Catatan: star/lisensi/bahasa dari GET /repos/{owner}/{repo} + /{license}. Kosong di kolom lisensi berarti GitHub tidak mendeteksi berkas LICENSE - untuk #2 dan #5 memang tidak ada; untuk GSAP lisensinya tertulis di package.json.

## Hasil setup nyata (bucket A)

Semua dipasang di workspace persisten, bukan /tmp.

| Komponen | Versi | Lokasi | Status |
|----------|-------|--------|--------|
| Manim (venv) | 0.22.1 | /workspace/venv-anim | render CPU-only jalan |
| Remotion + CLI + bundler | 4.0.550 | /workspace/build/remotion-test | render jalan (Chrome Headless Shell 158.0.8127.2 terunduh sendiri) |
| Motion Canvas | 3.17.2 | /workspace/build/mc3 | library + vite terpasang, **belum bisa render MP4 otomatis** |
| GSAP / anime.js | 3.15.1 / 5.1.0 | /workspace/build/libs | library terpasang |
| FFmpeg | 5.1.9 | sistem | sudah ada, dipakai semua pipeline |
| Dep Manim (apt) | pango/cairo/fonts-noto | sistem | sudah terpasang |

## Tes render (bukti nyata, bukan klaim)

Satu desain identik dibuat dua kali: stickman walk-cycle prosedural (rig FK: kepala, torso, 2 lengan, 2 kaki), 9:16 **1080x1920 @30fps, 144 frame = 4,8 detik**, latar kertas #F6F2E9, tinta #161616, ground line, judul, watermark "Semua Tentang Dunia" (opacity 0,28, di belakang karakter, tengah-layar sesuai preferensi).

| Metrik | Manim | Remotion |
|--------|-------|----------|
| Waktu render total | **6 detik** | **14 detik** (~6 s bundling webpack) |
| Throughput | ~24 frame/s | ~10-15 frame/s |
| Output | 205 KB, 342 kbps | 295 KB, 499 kbps |
| Resolusi/fps/durasi (ffprobe) | 1080x1920, 30/1, 4,800 s, 144 frame | 1080x1920, 30/1, 4,800 s, 144 frame |
| Tinggi karakter (pixel) | 752 px (39% frame) | 753 px |
| Pixel tinta per frame | 64.330 | 67.446 |
| Rata-rata luminansi | 234,5 (terang) | 234,2 |
| Gerak terverifikasi (selisih antar frame) | 4,92 | 4,92 |
| Mux audio (VO) | belum diuji (Manim pakai add_sound/ffmpeg) | **LULUS**: h264 + aac 48 kHz stereo, 210 KB, 13 s |

Verifikasi dilakukan dengan ffprobe + analisis piksel frame (mean luminansi, bounding box, selisih antar frame), bukan dengan mata, karena model ini tidak menerima piksel gambar. Dua angka "gerak" yang sama (4,92) artinya kedua framework menghasilkan motion yang setara, bukan frame diam.

**Pemenang untuk mesin ini: Manim** - 2x lebih cepat, output lebih kecil, nol dependensi browser, langsung python + ffmpeg. **Remotion** tetap paling fleksibel untuk reel (JSX, kontrol timing presisi, komponen Audio untuk VO, dan ini yang dipakai skill toon-shorts-pack punyamu).

### Yang belum/tidak tercapai (jujur)

- **Motion Canvas**: tidak ada paket CLI export di versi 3 (paket motion-canvas/cli 404 di npm, tidak ada field bin di paket 2d/ui/player/vite-plugin). Exporter-nya hidup di dalam editor browser: event motion-canvas:export dikirim lewat websocket vite, frame dikirim base64, FFmpeg dipanggil dari sisi UI. Jadi render otomatis tanpa display butuh otomasi browser tambahan - belum kupakai untuk tes ini.
- **Remotion concurrency**: dipaksa 1, karena Remotion melihat hanya **1 core yang tersedia** (kuota CPU), walaupun nproc=3. Jangan harap parallel render kencang di sini.
- **GPU**: tidak ada (no nvidia-smi, tidak ada /dev/dri) -> semua render CPU/software.
- **Akses jaringan repo**: proxy egress memblokir git clone/git ls-remote ke github.com serta codeload dan raw.githubusercontent.com. Semua berkas repo kuunduh lewat api.github.com (zipball & contents API). Ini membatasi cara "install" repo C.
- Bucket C **belum ada yang kupasang** (sesuai aturan: tidak install tanpa izin).

## Review keamanan bucket C

Scan yang kujalankan: daftar seluruh file tiap repo (via Git tree API), cek symlink, executable bit, grep pola berbahaya di SKILL.md (curl|sh, rm -rf, sudo, eval, baca .ssh/token/env, POST ke URL asing), dan baca sebagian script.

- **Symlink: 0 di semua repo.** Tidak ada path traversal (../) di path file.
- **Executable bit**: doorlessai 1 file, XQMecho 1, filippocalippo 2, sisanya 0.
- **Tidak ada** pola curl|sh, rm -rf, pembacaan .ssh, atau pencurian credential di tiga SKILL.md yang kubaca.
- **Yang perlu restumu:**
  1. doorlessai/stickman-video-director -> scripts/apimart-image.mjs memanggil https://api.apimart.ai/v1 dengan process.env.APIMART_API_KEY dan membawa tautan referral https://go.apimart.ai/tw-stickman-video-director. Jadi jalur "Model Engine A"-nya = API gambar/video **berbayar** lewat endpoint afiliasi. Jalur B3/B7/B9 (pure-code, nol API) aman dari biaya. Dep: @napi-rs/canvas, sharp (native), Pillow, numpy. 752 MB aset.
  2. krishnagoswami52/stickman-skill -> scripts/doctor.py meng-install pip (numpy scipy pillow playwright imageio-ffmpeg) dan menjalankan playwright install chromium tanpa bertanya; new_film.py menjalankan npm i three@0.169.0; tts.py mengunduh model Kokoro-ONNX ~350 MB dari GitHub releases (weight Apache-2.0, kokoro-onnx MIT). Tidak ada pola exfiltration, tapi ini "install-on-run" -> perlu restumu.
  3. i-amraj/free_stick_man_video_skill & white-shadow-hash/Stickmen -> **tanpa lisensi**. Secara hukum tidak ada izin pakai/modify/redistribute. Aku tidak akan memasang atau menyalin isinya.
  4. MvRicciutelli/SAM-Stickman-Animation-Maker -> berkas LICENSE tidak terbaca sebagai teks (encoding aneh) -> status lisensi tidak jelas, plus app GUI.

## Rekomendasi berikutnya

1. **Langkah cepat**: pakai **Manim** (sudah terpasang + lolos tes) untuk reel stickman pendek, atau **Remotion** kalau mau pipeline yang sama dengan toon-shorts-pack (VO, caption karaoke, SFX). Dua-duanya sudah terbukti render di mesin ini.
2. GSAP + anime.js sudah tersedia sebagai library untuk micro-motion di dalam komposisi Remotion/HTML (mereka butuh browser, jadi dipakai lewat Remotion, bukan berdiri sendiri).
3. Kalau kamu mau, aku pasang skill **doorlessai/stickman-video-director** (bucket C terbaik: format skill beneran, MIT, aktif, 12,3 ribu star) - tapi ambil subset: SKILL.md + references/ + gaya pure-code (B3/B7/B9) supaya tidak nyeret 752 MB aset dan tidak menyentuh API berbayar. Bilang saja "pasang" / "lewatkan".
4. Bucket B (pencil2d, opentoonz, synfig, StykAnimate, SAM, Stickman-Studio) tidak bisa dipakai headless. Kalaupun mau, itu dipasang di komputermu sendiri.
5. MvRicciutelli/frameweaver tolong dicek lagi nama/akunnya - repo itu 404.

## Isi repo ini

- triage-20-repo.md - laporan ini
- stickman-manim.mp4, stickman-remotion.mp4 - hasil tes render (1080x1920, 4,8 s)
- poster-manim.png, poster-remotion.png - frame t=2,0 s
- contact-manim.png, contact-remotion.png - contact sheet 6 frame
- side_by_side.png - Manim vs Remotion berdampingan
- remotion-audio-test.mp4 - bukti Remotion bisa mux track audio (untuk VO reel)

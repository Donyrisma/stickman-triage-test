# Stickman Animation - Triage 20 Repo + Render Test

Hasil triage 20 repo GitHub (animasi stickman) + tes render nyata di sandbox Linux **tanpa GPU** (3 vCPU, kuota efektif 1 core untuk headless browser, 5 GB RAM).

Laporan lengkap: [triage-20-repo.md](triage-20-repo.md)

## Ringkas

| Framework | Status di mesin ini | Render tes 1080x1920 30fps 4,8 s |
|-----------|--------------------|---------------------------------|
| Manim 0.22.1 | terpasang + LULUS | 6 detik, 205 KB |
| Remotion 4.0.550 | terpasang + LULUS (audio mux juga LULUS) | 14 detik, 295 KB |
| Motion Canvas 3.17.2 | library terpasang, belum ada jalur export tanpa display | tidak diuji |
| GSAP 3.15.1 / anime.js 5.1.0 | library terpasang (dipakai lewat Remotion/HTML) | tidak berdiri sendiri |
| FFmpeg 5.1.9 | sudah ada di sistem | dipakai semua pipeline |
| pencil2d / opentoonz / synfig / StykAnimate / SAM | app GUI desktop, tidak headless | tidak dipasang |
| MvRicciutelli/frameweaver | HTTP 404, repo tidak ada | - |

## Berkas

- `triage-20-repo.md` - tabel 20 repo: bucket, star, lisensi, bahasa, bisa dipakai di sini, rekomendasi
- `stickman-manim.mp4` / `stickman-remotion.mp4` - tes render (rig FK yang sama, dua framework)
- `remotion-audio-test.mp4` - bukti mux audio (aac 48 kHz stereo) di Remotion
- `poster-*.png` - frame t=2,0 s
- `contact-*.png` - contact sheet 6 frame
- `side_by_side.png` - Manim vs Remotion berdampingan

Dibuat otomatis oleh asisten Today untuk Donyrisma, 2026-12-18.

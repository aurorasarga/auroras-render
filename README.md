# auroras-render

Pipeline render video SARGAVERSE lewat GitHub Actions + FFmpeg.

## Cara pakai

1. Buka tab **Actions** → workflow **Render Video** → **Run workflow**.
2. Isi judul, subtitle, durasi, dan resolusi.
3. Setelah selesai, unduh MP4 dari bagian **Artifacts** (`hasil-render`).

## Struktur

- `.github/workflows/render.yml` — workflow render (manual trigger).
- `scripts/render.sh` — perintah FFmpeg yang dijalankan runner.
- `assets/` — tempat gambar/musik untuk template berikutnya.

Render berjalan di runner GitHub (CPU), bukan di perangkat lokal.

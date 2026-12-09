# FeedCore 3D — Extracted Source Code

Paket ini berisi hasil ekstraksi struktur terpisah dari file `FeedCore3D.html`.

## Struktur Direktori
- `index.html` — Dokumen utama HTML yang sudah dipisahkan dari inline CSS, inline JS, dan data Base64.
- `css/style.css` — Stylesheet Tailwind CSS v4.3.5 dan aturan tampilan kustom (`btn-3d`, `panel-3d`, `custom-scroll`).
- `js/app.bundle.js` — Kode aplikasi JavaScript utama (React + Three.js bundle) dengan referensi aset gambar yang sudah diarahkan ke folder lokal `./assets/aistudio/`.
- `assets/aistudio/` — Aset gambar PNG yang diekstrak dari encoding Base64 (`image_b5d40768.png`, `image_2a157044.png`, `image_7a584ffd.png`, `image_5711ff93.png`).
- `original/FeedCore3D.html` — Salinan file HTML asli sebelum diekstrak.

## Cara Menjalankan
Buka `index.html` langsung di browser atau jalankan melalui local web server (misalnya `npx serve .` atau `python -m http.server`).

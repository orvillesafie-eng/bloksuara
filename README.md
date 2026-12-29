# bloksuara® — Website Jasa Short Video Promosi Server Minecraft

Website portofolio & informasi layanan pembuatan **short video vertikal 9:16** (Instagram Reels, YouTube Shorts, TikTok) untuk promosi server Minecraft, digarap oleh tim dua orang: **Lanser** (Editor Video) dan **Fayllora** (Voice Actor).

## Fitur Utama
- **Hero 3D Blue Grass Block Gapura:** Model 3D gapura terbelah bergaya *Minecraft Grass Block* bertekstur biru yang dimodelkan dengan **Sculta (`sculta-3d`)** dan dirender secara real-time di WebGL (**Three.js + GLTFLoader**) dengan animasi kamera *fly-through* saat scroll.
- **Portofolio Short Video 9:16:** 5 kartu video murni *autoplay muted loop* dengan pemutar modal `<dialog>` berfitur audio penuh, navigasi sebelumnya/berikutnya, dan keyboard (`←` / `→` / `Esc`).
- **Aset Lokal Mudah Diganti:** Semua gambar (`images/`) dan video (`videos/`) tersimpan rapi di folder lokal.
- **Mode Terang & Gelap:** Transisi lingkaran (*View Transition*) dan dukungan penuh `prefers-reduced-motion`.
- **Siap Deploy Langsung:** Statis murni (`index.html` di root), langsung kompatibel dengan **GitHub Pages**, **Vercel**, maupun **Netlify**.

## Struktur Folder
```text
.
├── index.html          # Halaman utama (font Host Grotesk & model 3D .glb tertanam)
├── images/             # 21 file gambar lokal (lihat images/README-GANTI-GAMBAR.txt)
├── videos/             # 5 file video short 9:16 (lihat videos/README-GANTI-VIDEO.txt)
└── assets/
    └── 3d/
        ├── gapura_biru.sculta     # Source script Sculta 3D
        ├── gapura_biru.glb        # Model 3D hasil kompilasi Sculta
        └── gapura_biru_quad.png   # Render preview 4 sudut
```

## Cara Mengganti Gambar & Video
- **Gambar:** Timpa file di folder `images/` dengan nama file yang sama (panduan lengkap di `images/README-GANTI-GAMBAR.txt`).
- **Video Short:** Timpa file `.mp4` di folder `videos/` (`short-01-unggulan.mp4` s.d. `short-05-lokacraft.mp4`, panduan di `videos/README-GANTI-VIDEO.txt`).
- **Edit Model 3D Gapura (opsional):** Edit `assets/3d/gapura_biru.sculta`, lalu kompilasi ulang dengan:
  ```bash
  npx -y sculta-3d eval --strict --critique --profile visual --scene --out assets/3d/gapura_biru.glb assets/3d/gapura_biru.sculta
  ```

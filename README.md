# QUIZ BAVANA

Mini quiz interaktif statis (HTML + Tailwind CDN + Vanilla JS) dengan musik latar berkelanjutan yang tidak putus atau mengulang saat pindah halaman.

## Cara Pasang & Jalankan di VS Code
1. Ekstrak folder `Quiz_Bavana` ke `D:\VisCode\Quiz_Bavana` (folder `images/` tidak ikut di zip ini agar `image_1.png`, `image_2.png`, dan `stiker-akhir.webp` milikmu tidak tertimpa).
2. Taruh file lagu `.mp3` kamu di `D:\VisCode\Quiz_Bavana\audio\bgm.mp3`.
3. Buka `D:\VisCode\Quiz_Bavana` di VS Code.
4. Klik kanan `index.html` -> **Open with Live Server** (port `5500`).

> Membuka lewat Live Server atau hosting HTTP/HTTPS (GitHub Pages / Cloudflare Pages / Netlify) membuat klik atau sentuhan pertama di dalam kuis (mis. foto di halaman awal) langsung menyalakan musik secara otomatis jika browser memblokir autoplay murni. Jika dibuka langsung lewat `file://`, klik tombol **Putar musik** di pojok kanan bawah sekali.

## Pengaturan Cepat
- Lagu latar: `audio/bgm.mp3` (ganti `src` pada `<audio id="bgm">` di `index.html` jika memakai nama/format lain).
- Volume awal: `DEFAULT_VOLUME = 0.35` (skala `0.0` - `1.0`) di `index.html`.
- Aset gambar yang digunakan: `images/image_1.png`, `images/image_2.png`, `images/stiker-akhir.webp`.

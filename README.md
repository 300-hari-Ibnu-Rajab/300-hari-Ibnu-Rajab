# 300 Hari Bersama Ibnu Rajab: simulasi web app

Simulasi statis (HTML + JavaScript, tanpa server). Isi = draf murajaah v5, pelengkap Ibnul Qayyim/Ibnul Jauzi, dan redaksi "Pesan dari Renungan Hari Ini" revisi 11 Des 2026. Semua masih draf.

## Isi folder
- `index.html`: halaman dan gaya
- `app.js`: logika tiga layar (Beranda, Baca, Pekan), penyimpanan progres, milestone
- `data.js`: data 300 hari (ayat, terjemah Kemenag, kutipan, renungan, pesan, pelengkap)
- `.nojekyll`: supaya GitHub Pages menyajikan file apa adanya

## Coba di komputer (tanpa GitHub)
Buka `index.html` dengan klik dua kali. Progres tersimpan di browser tersebut.

## Taruh di GitHub Pages
1. Buat repo baru di github.com (tombol New). Untuk akun GitHub Free, Pages hanya bisa dari repo **publik**.
2. Di halaman repo: Add file > Upload files. Seret keempat file (`index.html`, `app.js`, `data.js`, `README.md`) **dan** `.nojekyll` bila terlihat, lalu Commit changes. Jangan memakai terminal di folder home.
3. Settings > Pages > Source: Deploy from a branch > Branch: `main`, folder `/ (root)` > Save.
4. Tunggu ±1–2 menit; alamat tampil di halaman yang sama (bentuk `https://<nama-akun>.github.io/<nama-repo>/`).

## Penting sebelum dibagikan
- Situs Pages bisa dibuka siapa pun yang tahu alamatnya, walaupun repo-nya privat (menurut dokumentasi GitHub, kecuali paket Enterprise Cloud).
- Isinya memuat terjemah ayat Kemenag (izin sedang diurus) dan draf yang belum disetujui Ustadz. Halaman ini sudah memakai `noindex` dan banner draf, tetapi itu bukan pengaman akses.
- Teks religius (toast selesai, milestone, pekan selesai) berasal dari dokumen review UX, bukan Ustadz. Di `app.js` bagian `CONFIG`: `religius: false` memakai teks netral; `bannerDraf: false` menghilangkan banner.

## Menguji di ponsel
Buka alamat Pages di ponsel. Hal yang perlu dicek: navigasi bawah, Tandai selesai lalu muat ulang (progres harus bertahan), Pelengkap bisa dilipat, tombol "Kembali ke Hari Ini", ukuran teks A−/A+, Hari 58 (ayat panjang).

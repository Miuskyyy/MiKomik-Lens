# MiKomik Lens

Aplikasi web untuk OCR komik, penerjemahan, dan penyuntingan teks/gambar.

## Website

Setelah workflow GitHub Pages selesai dengan status sukses:

https://miuskyyy.github.io/MiKomik-Lens/

## Deploy

Repository ini menggunakan GitHub Actions. Workflow `.github/workflows/deploy-pages.yml` menerbitkan file `index.html` secara otomatis saat ada perubahan di branch `main`. Workflow juga meminta GitHub mengaktifkan Pages secara otomatis.

Untuk pengaturan manual, buka **Settings → Pages** dan pilih **GitHub Actions** sebagai source jika opsi tersebut tersedia.

## Gemini API Key

1. Buka aplikasi lalu buka tab **Pengaturan**.
2. Tempel Gemini API Key pada bagian **Gemini API Key**.
3. Tekan **Simpan**.

Key disimpan di `localStorage` browser, tidak ditulis ke repository. Key dikirim langsung dari browser ke Google Gemini API saat AI digunakan. Gunakan key pribadi dan hindari menyimpan key pada perangkat bersama.

Mode **CTD + Manga OCR** dan inpainting LaMa lokal tetap membutuhkan server Python lokal sesuai panduan di dalam aplikasi. Mode Gemini dapat digunakan setelah API key diisi.

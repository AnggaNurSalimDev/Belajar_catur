# Belajar Catur ♘

Web latihan catur React + TypeScript + chess.js, disiapkan untuk Vercel.

## Fitur
- Papan interaktif dengan validasi gerakan legal, rokade, promosi, dan en passant.
- Latihan Level 1: perubahan lawan, tujuan, keuntungan, dan kelemahan.
- Ekspor laporan langkah dan FEN ke chat ChatGPT.
- Masukkan skor dan langkah hitam dari ChatGPT secara manual.
- Penyimpanan otomatis sesi dan progres di browser dengan localStorage.
- Tema gelap responsif.

## Jalankan lokal
```bash
npm install
npm run dev
npm run build
```

## Deploy Vercel
Import repo `AnggaNurSalimDev/Belajar_catur` di https://vercel.com/new; gunakan Vite, build command `npm run build`, output directory `dist`. Tidak perlu API key atau environment variable.

## Alur
1. Gerakkan bidak putih di papan.
2. Isi empat aspek analisis.
3. Klik **Salin laporan untuk ChatGPT**, tempel di percakapan.
4. Setelah dievaluasi, catat nilai dan masukkan langkah hitam dalam SAN, misalnya `5... Bxc5`.
5. Lanjutkan sampai lima langkah putih dalam satu sesi.

**Catatan:** Web belum tersambung otomatis ke akun ChatGPT. Integrasi API berbayar tidak digunakan. Data sesi disimpan di perangkat saja; menghapus storage browser menghapus progres.

Posisi awal versi ini melanjutkan sesi kedua setelah `1. e3 d5 2. d4 Nf6 3. Nc3 c5 4. dxc5 e6`, sehingga giliran putih pada langkah kelima.

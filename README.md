# Eternal Bloom ♡ — A Love That Never Fades

Website ulang tahun interaktif untuk Adel. Tanpa build, tanpa install: tinggal buka atau unggah foldernya.

## Struktur
```
eternal-bloom/
├─ index.html   (kerangka)
├─ config.js    ← SEMUA isi: password, caption, makna bunga, surat, lagu
├─ app.js       (halaman, animasi, bunga SVG)
├─ style.css    (tampilan pink-putih)
├─ qr.html      (pembuat QR + frame "Scan Me, My Love ♡")
└─ assets/
   ├─ photos/1.jpg … 8.jpg
   └─ music/my-love-mine-all-mine.mp3
```

## Ganti konten
- **Foto**: timpa `assets/photos/1.jpg … 8.jpg` (atau ubah `src` di `config.js`).
- **Musik**: timpa file MP3 atau ubah `song.src`.
- **Password / caption / makna bunga / surat**: edit `config.js`.

## 1. Menjalankan di komputer
Website harus dibuka lewat server (bukan klik dua kali). Salah satu cara:
- VS Code → ekstensi **Live Server** → klik kanan `index.html` → *Open with Live Server*, atau
- Terminal di folder ini: `python3 -m http.server 8000` lalu buka `http://localhost:8000`.

## 2. Mengunggah ke Netlify (paling mudah)
1. Buka **app.netlify.com/drop** dan login.
2. Seret **seluruh folder `eternal-bloom`** ke halaman itu.
3. Tunggu selesai → kamu dapat link seperti `https://nama-acak.netlify.app`.
4. (Opsional) *Site configuration → Change site name* agar linknya lebih cantik.

**Vercel**: login di vercel.com → *Add New → Project* → unggah folder (atau `npx vercel` di terminal) → ambil link `.vercel.app`.

## 3. Membuat QR Code
1. Buka `qr.html` (lewat link online atau Live Server).
2. Tempel link website → **Buat QR Code** → **Unduh PNG**.
3. QR berisi link asli websitemu, dengan frame pink "Scan Me, My Love ♡".

## 4. Kirim lewat WhatsApp
Buka chat Adel → ikon klip/＋ → **Galeri/Dokumen** → pilih `scan-me-my-love.png` → kirim.
Tips: kirim sebagai *Dokumen* agar kualitas QR tidak turun, dan **tes scan sendiri dulu** dari HP lain.

## Catatan
- Musik tidak diputar otomatis; Adel harus menekan Play.
- Jangan unggah MP3 ke tempat publik kalau tidak punya izin distribusi. Link Netlify/Vercel bisa dibuka siapa saja yang tahu alamatnya, jadi file MP3 ikut bisa diunduh.
- Password hanya pengaman ringan (ada di `config.js`), bukan keamanan sungguhan.
- Font cantik dimuat dari Google Fonts, jadi perlu internet saat dibuka.

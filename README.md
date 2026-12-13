# APK Sentinel

Pemindai APK Android di browser: analisis statis plus pencarian VirusTotal.

## Cara pakai
1. Buka `index.html` di browser. Perlu internet untuk memuat JSZip dari cdnjs.
   Lebih andal lewat server lokal: `python3 -m http.server 8000`, lalu buka http://localhost:8000
2. Jatuhkan berkas APK. Analisis berjalan lokal, berkas tidak diunggah.
3. Untuk VirusTotal: buat akun gratis di virustotal.com, salin API key, tempel di kartu VirusTotal.
   Batas gratis: 4 permintaan per menit, 500 per hari. Unggah dibatasi 32 MB dan membagikan berkas ke VirusTotal.

## Fitur
Hash SHA-256/SHA-1/SHA-512, parser AndroidManifest, izin berbahaya, indikator kode DEX,
URL dan IP tertanam, deteksi packer dan entropi, status tanda tangan, skor risiko,
cari hash dan unggah ke VirusTotal, riwayat, mode terang dan gelap.

## Catatan
Heuristik statis, bukan pengganti antivirus. Jika browser memblokir permintaan ke VirusTotal (CORS),
pakai tombol Buka di VirusTotal.

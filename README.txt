KLEZCAR OWNER PWA – V1.0

KANDUNGAN
- index.html             PWA shell / paparan aplikasi
- manifest.webmanifest   Maklumat pemasangan PWA
- sw.js                  Service worker untuk cache shell
- offline.html           Paparan apabila tiada internet
- icons/                 Ikon aplikasi 192px dan 512px
- code.gs                Salinan backend semasa V4.21 (tidak diubah)
- logo.webp              Logo asal

CARA PASANG
1. Buka repository GitHub Pages untuk Owner (folder/repository Owner).
2. Muat naik/gantikan index.html di root folder Owner.
3. Muat naik manifest.webmanifest, sw.js dan offline.html di root folder yang sama.
4. Muat naik folder icons bersama icon-192.png dan icon-512.png.
5. Commit changes dan tunggu GitHub Pages dikemas kini.
6. Buka https://penangkeretasewa.github.io/Owner/ menggunakan Chrome Android.
7. Pilih menu Chrome > Install app / Add to Home screen. Jika butang Pasang App muncul di bar atas, boleh gunakan butang itu.

NOTA PENTING
- Google Apps Script kekal sebagai backend. code.gs tidak perlu diganti atau diubah.
- Google Sheets kekal sebagai database.
- PWA ini ialah shell pemasangan yang memaparkan Web App Apps Script dalam iframe.
- Sambungan internet diperlukan untuk semua fungsi dashboard dan data Google Sheets.
- Banner/notis Google Apps Script mungkin masih kelihatan di dalam kandungan iframe. PWA tidak boleh membuang banner yang dikawal oleh Google.
- Fail code.gs dalam ZIP hanya salinan rujukan V4.21; jangan upload/replace jika tiada perubahan backend.

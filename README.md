# CBT Online (frontend GitHub Pages + backend Google Apps Script)

Struktur:

    index.html
    css/style.css
    js/config.js   <- isi GAS_URL di sini
    js/app.js

Backend: `Kode.gs` di proyek Apps Script (deploy sebagai Web App: Execute as "Me", akses "Anyone").
Frontend ini TIDAK berisi file .gs. Setelah mengisi `js/config.js`, jalankan:

    git add .
    git commit -m "Update"
    git push

Aktifkan GitHub Pages: Settings > Pages > Deploy from a branch > main > / (root).

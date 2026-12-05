# CBT Online

Arsitektur: **Vercel/GitHub (halaman web)** → **Google Apps Script (`Kode.gs`, logika)** → **Supabase (database)**.

    index.html
    css/style.css
    js/config.js   <- GAS_URL (alamat /exec) sudah terisi, jangan ditimpa
    js/app.js
    vercel.json
    Kode.gs        <- salinan backend untuk arsip; TIDAK dipublikasikan Vercel (.vercelignore)

Backend dipasang di proyek Apps Script (bersama `Supabase.gs`), deploy sebagai Web App: Execute as "Me", akses "Anyone".
Kunci Supabase hanya ada di Script Properties Apps Script, tidak pernah di repo ini.

Update:

    git add .
    git commit -m "Update"
    git push

Vercel membangun ulang otomatis setelah push.

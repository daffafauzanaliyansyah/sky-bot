# SKY BOT — personal AI chat

Project chatbot untuk SKY BOT dengan kepribadian berdasarkan gaya chat Sky. Frontend bisa di-host gratis di GitHub Pages; backend berjalan di Vercel dan menghubungkan chat ke Groq.

## Isi folder
- `index.html` — tampilan chat responsif dan riwayat chat di browser (localStorage).
- `api/chat.js` — backend Vercel yang memanggil Groq Chat Completions API.
- `vercel.json` — konfigurasi deployment.

## 1. Buat API key Groq
1. Buka https://console.groq.com/ dan buat/login akun.
2. Buat API key di dashboard Groq.
3. Jangan kirim API key ke siapa pun dan jangan pernah menaruhnya di `index.html` atau repository GitHub.

Groq menyediakan free plan dengan rate limit. Batas dapat berubah dan bisa dilihat pada dashboard/halaman rate limits. Jika batas tercapai, chatbot akan meminta pengguna mencoba lagi nanti.

## 2. Deploy backend ke Vercel
1. Upload seluruh isi folder project ini ke repository GitHub.
2. Import repository tersebut ke https://vercel.com/.
3. Di Vercel → Project Settings → Environment Variables, tambahkan:
   - `GROQ_API_KEY` = API key dari Groq.
   - `GROQ_MODEL` = `openai/gpt-oss-120b` (opsional; ini default project).
   - `ALLOWED_ORIGIN` = origin GitHub Pages, misalnya `https://USERNAME.github.io` atau `https://USERNAME.github.io/NAMA-REPO`? Untuk CORS origin, gunakan hanya scheme + hostname + port, tanpa path: `https://USERNAME.github.io`.
4. Deploy backend. URL API akan berbentuk `https://NAMA-PROJECT.vercel.app/api/chat`.

## 3. Hubungkan frontend GitHub Pages
1. Buka `index.html`.
2. Cari `const API_URL = ...`.
3. Ganti `https://YOUR-VERCEL-PROJECT.vercel.app/api/chat` dengan URL API Vercel milikmu.
4. Upload `index.html` ke repository GitHub Pages dan aktifkan Pages melalui Settings → Pages.
5. Pastikan `ALLOWED_ORIGIN` di Vercel sama dengan origin situs GitHub Pages. Jika mengubah environment variable, redeploy backend.

## 4. Personalisasi SKY BOT
Instruksi karakter berada pada konstanta `SKY_PERSONA` di `api/chat.js`. Tambahkan hanya fakta yang benar-benar kamu berikan. Jangan masukkan password, alamat rumah, data sensitif, atau rahasia pribadi.

## Catatan penting
- GitHub Pages dan Vercel memiliki batas/ketentuan paket gratis yang dapat berubah.
- Free plan Groq memiliki rate limit. Bukan jaminan layanan gratis tanpa batas atau selalu tersedia.
- Riwayat chat disimpan di browser/perangkat pacar, bukan tersinkron otomatis antarperangkat.
- SKY BOT adalah AI dan dapat salah memahami konteks. Ia tidak mengetahui aktivitas/kenangan Sky kecuali diberi informasinya.

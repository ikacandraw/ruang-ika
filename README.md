# Ruang Ika

Dashboard pribadi untuk agenda International Office, akademik, riset, dan pengabdian. Zona waktu Asia/Makassar.

## Menjalankan aplikasi

Jalankan `python -m http.server 8000` dari direktori ini dan buka http://localhost:8000 untuk mode lokal. Tidak perlu build.

## Produksi

- https://ruang-ika.vercel.app/
- Vercel menyajikan index.html dan membaca vercel.json.
- Google Login memakai Supabase Auth dengan redirect ke domain produksi. Agenda lokal tersimpan di browser. Agenda akun disimpan terpisah di Supabase dengan kebijakan akses per pengguna.
- Untuk deployment terpisah, gunakan proyek Supabase sendiri, konfigurasi OAuth dan kebijakan RLS sendiri, serta ganti URL, publishable key dan redirect di index.html. Jangan menyimpan secret di repositori.
- Repositori ini menyimpan kode aplikasi saja. Cadangkan data pengguna secara terpisah.

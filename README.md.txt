# Backend Multi-User — Jurnal Kepengawasan

Fitur:
- Registrasi & Login (JWT)
- Simpan/ambil/hapus **jurnal per pengguna**
- Upload lampiran gambar via **base64 dataURL**
- Database **SQLite** (file `jurnal.db`)

## Cara Menjalankan
1. Buat folder `jurnal-multiuser-backend`.
2. Simpan `index.js`, `package.json`, `.env.example`, `README.md` ke dalamnya.
3. Jalankan:
```bash
npm install
cp .env.example .env
npm start

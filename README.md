# E-Brosur PMB 2027/2028 – STMIK Triguna Dharma

Situs flipbook statis (tanpa build). Isi folder ini:

- `index.html` – halaman flipbook
- `pages/` – 6 halaman brosur + gambar mini
- `Brosur-PMB-2027-STMIK-Triguna-Dharma.pdf` – PDF untuk tombol "Unduh PDF"
- `og-image.jpg` – gambar pratinjau saat link dibagikan (WhatsApp, Facebook, dll.)
- `vercel.json` – pengaturan cache & unduhan PDF

## Deploy ke Vercel (lewat GitHub, tanpa coding)

1. Buat repository baru di github.com (misalnya `e-brosur-pmb-2027`).
2. Pada repository itu pilih **Add file → Upload files**, lalu seret SEMUA isi folder ini
   (termasuk folder `pages`) dan klik **Commit changes**.
3. Masuk ke vercel.com → **Add New… → Project** → pilih repository tadi → **Import**.
4. Framework Preset: **Other**. Kosongkan Build Command dan Output Directory → **Deploy**.
5. Selesai: situs aktif di alamat `https://<nama-proyek>.vercel.app`.

Setiap kali file di GitHub diganti (misalnya halaman brosur baru), Vercel otomatis memperbarui situsnya.

### Alternatif: Vercel CLI (butuh Node.js)

```
npm i -g vercel
cd e-brosur
vercel --prod
```

## Setelah deploy

- **Pratinjau link (WhatsApp/FB):** ganti baris `og:image` di `index.html` menjadi alamat lengkap,
  misalnya `https://<nama-proyek>.vercel.app/og-image.jpg`, lalu upload ulang.
- **Domain kampus (opsional):** Vercel → Project → Settings → Domains → tambahkan misalnya
  `ebrosur.trigunadharma.ac.id`, lalu buat record DNS sesuai yang ditampilkan Vercel.
- **Link ke halaman tertentu:** tambahkan `#hal-4` (dst.) di akhir alamat, misalnya untuk langsung ke halaman biaya.

# Teliv

Website direktori UMKM makanan dan minuman di sekitar Telkom University.

**Demo:** https://teliv-kampus.netlify.app

## Fitur

- Pencarian berdasarkan nama, deskripsi, dan lokasi usaha.
- Filter makanan, minuman, dan buka sekarang.
- Halaman detail usaha dan tautan WhatsApp jika nomor tersedia.
- Pendaftaran usaha dengan foto dan validasi formulir.
- Dashboard admin untuk moderasi pengajuan dan pengelolaan layanan.

## Teknologi

Next.js, React, TypeScript, Tailwind CSS, dan Supabase (PostgreSQL, Auth, Storage).
Formulir juga mendukung Cloudflare Turnstile dan Upstash Redis.

## Source code

Seluruh 89 file proyek tersedia di [teliv-source.zip](teliv-source.zip). Unduh lalu ekstrak ZIP terlebih dahulu; struktur folder proyek dipertahankan.

## Menjalankan secara lokal

1. Pasang Node.js 22 dan npm.
2. Jalankan `npm ci`.
3. Salin `.env.example` menjadi `.env.local`, lalu isi konfigurasi layanan milik sendiri.
4. Ikuti petunjuk database di `supabase/README.md` serta panduan `FORM_SECURITY_SETUP.md` dan `SECURITY_ENV.md`.
5. Jalankan `npm run dev`, lalu buka http://localhost:3000.

Jangan unggah `.env.local` atau kunci rahasia ke repositori.

## Perintah

```bash
npm run dev
npm run build
npm run start
npm run lint
npm run typecheck
npm run security:env
```

## Struktur utama

| Folder | Isi |
| --- | --- |
| `src/app` | Halaman website dan API |
| `src/components` | Komponen antarmuka |
| `src/lib` | Utilitas, validasi, dan koneksi layanan |
| `public` | Aset publik |
| `supabase` | SQL dan panduan konfigurasi database |
| `scripts` | Pemeriksaan konfigurasi dan RLS |

## Catatan data contoh

Data seed merupakan contoh, dengan nomor WhatsApp kosong agar tidak mengarah ke nomor yang belum diverifikasi. Implementasi saat ini menetapkan Rice Bowl Anak Kos sebagai tutup di `src/lib/service-hours.ts`. Konfigurasi dan layanan eksternal diperlukan untuk mengaktifkan seluruh fitur.

Repositori ini disiapkan dari source code lokal Teliv. Kesamaan persis dengan artefak deploy Netlify belum diverifikasi.

# Geoportal Dashboard (Vue 3 + Bootstrap)

Dashboard frontend statis untuk dipasang sebagai subpath `/dashboard/` pada Apache HTTPD existing.

## Stack
- Vue 3 + Vite
- Bootstrap 5.3.9 (stable)
- Bootstrap Icons
- Chart.js

## Jalankan di lokal
```bash
npm install
npm run dev
```

## Build production
```bash
npm run build
```
Hasil build ada di folder `dist/`. Karena `base` Vite diset ke `/dashboard/`, asset akan dipanggil dari `/dashboard/assets/...`.

## Deploy ke Apache HTTPD existing
Salin **isi folder `dist/`** ke document root subfolder dashboard, misalnya:
`/usr/local/apache2/htdocs/dashboard/`

Contoh jika container memakai bind mount:
```bash
mkdir -p ./httpd/html/dashboard
cp -r dist/. ./httpd/html/dashboard/
```
Pastikan konfigurasi VirtualHost existing tidak memblokir akses subpath tersebut.

### Jika aplikasi menggunakan Vue Router di masa depan
Dashboard contoh ini belum memakai Vue Router. Jika nanti ditambahkan routing history mode, tambahkan fallback khusus `/dashboard/` ke `/dashboard/index.html` tanpa mengganggu routing aplikasi utama.

## Catatan integrasi
- Angka, grafik, aktivitas, dan status layanan saat ini adalah **data contoh/mock**.
- Ganti data pada `src/App.vue` dengan response API Geoportal/ArcGIS REST/GeoServer.
- Jangan menaruh token admin ArcGIS Server atau kredensial database di frontend.
- Jika API berbeda origin, atur CORS di API atau gunakan reverse proxy Apache.
- Tanggal pada header saat ini contoh statis; sesuaikan dengan kebutuhan.

## Struktur
```text
geoportal-dashboard/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── App.vue
│   ├── main.js
│   └── style.css
└── README.md
```

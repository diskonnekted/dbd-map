# GIS Dashboard DBD Kabupaten Banjarnegara

Dashboard interaktif **satu halaman statis** (arSITEKTUR identik dengan
https://gisdbskh.vercel.app/) untuk Kabupaten Banjarnegara — 20 kecamatan.
Menampilkan data DBD, curah hujan, dan kependudukan per kecamatan dengan peta
Leaflet, grafik Chart.js, dan tab korelasi.

## File

| File | Isi |
|---|---|
| `index.html` | Aplikasi utama (Leaflet + Chart.js + Tailwind, ~1.5 MB, tanpa backend API) |
| `data.json` | Panel data per kecamatan (20 kecamatan × 3 tahun) — sumber data riil |
| `sukoharjo_template.html` | Template referensi asli (gisdbskh.vercel.app) |
| `data_kecamatan_template.json` | Contoh struktur data dari template |

## Cara menjalankan

Buka `index.html` langsung di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Sumber data (RIIL)

- **Kasus DBD** — DINKES Banjarnegara 2023–2024 (2025 = proxy 2024)
- **Curah Hujan** — BMKG kabupaten 2017–2024 (tahunan, konstan antar-kecamatan)
- **Penduduk & Luas Wilayah** — KEMENAG (Jumlah Penduduk Sesuai Agamanya)
  per-kecamatan 2023–2024 (2025 = proxy 2024); luas wilayah dari InaGeo/BPS
- **Kepadatan & IR** — dihitung otomatis (bervariasi antar-kecamatan)

## Catatan

- Data DBD terbuka tersedia pada resolusi **tahunan** — efek jeda bulanan
  (time-lag) belum dapat diuji.
- `meninggal dunia` (DBD) tidak tersedia di DINKES → ditampilkan 0.
- Hujan kabupaten-level: pada mode korelasi *within-kecamatan*, residu hujan
  hanya 2 nilai (karena konstan antar-kecamatan dalam satu tahun) —
  interpretasikan dengan hati-hati.

## Georeferensi

GeoJSON kecamatan & desa tertanam langsung di `index.html` (konstanta
`BANJARNEGARA_GEOJSON`). Pusat peta Banjarnegara ≈ `[-7.3577, 109.6555]`.

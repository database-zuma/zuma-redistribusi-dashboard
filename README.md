# Zuma Stock Redistribution

Stock redistribution analysis standalone — identifies surplus/deficit per store × SKU and recommends transfer moves (RO Protol / RO Box / Mutasi ke WH).

## URL
- Production: https://database-zuma.github.io/zuma-redistribusi-dashboard/

## Stack
- Vanilla HTML + CSS + JS (single-file)
- `xlsx-js-style` via CDN (untuk Excel export)
- Backend: shared API `srv1346756.hstgr.cloud`

## Features

### Detail tab
- Per store × kode_mix: target (stok ideal), on hand, gap, status (🟡 Surplus · 🔴 Restock · 🟢 Aman)
- Filter: store, status, series, gender, tier
- Status chip: toggle cepat Surplus/Restock/Aman
- Side panel: Grade Toko (A/B/C/D)

### Transfer tab
- Grouped transfer recommendation by source_type:
  - **RO Protol** (WH Protol → Store) — restock dari gudang protol
  - **RO Box** (WHS Pusat → Store) — order baru full assortment
  - **Mutasi ke WH** (Store Surplus → WHS Protol) — tarik surplus toko
- Kolom: Tipe, Grade, Asal, Tujuan, Kode Mix, Kode Kecil, Kode Barang, Size, Version, Gender, Series, Tipe, Tier, Qty, Satuan
- Filter: store, series, gender + type chip

### Export XLSX
- Detail: 1 sheet SUMMARY + per-store sheets dengan status color coding
- Transfer: sheet per type (RO Protol / RO Box / Mutasi ke WH) dengan sort by version

## API endpoints used
- `/api/redistribution` — pre-computed detail + transfers + summary + store_grades
- `/api/stock` — untuk kode_barang lookup (size × kode_kecil → kode_kecil mapping di export)

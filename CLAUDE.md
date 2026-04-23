# Zuma Stock Redistribution — Agent Context

Standalone redistribution dashboard (spawned dari `stock-inventory-dashboard`).

## Key constants
- `API_BASE` = `https://srv1346756.hstgr.cloud`
- `API_KEY` = `97d25067-a2ca-44ba-ac5b-61539b627271`
- Deploy: `https://database-zuma.github.io/zuma-redistribusi-dashboard/`

## API endpoints used

- `/api/redistribution?t=<timestamp>` → primary data. Returns:
  ```
  {
    snapshot_date: 'YYYY-MM-DD',
    summary: { surplus_count, deficit_count, ok_count, ... },
    detail: [{ store, kode_mix, artikel, ukuran, gender, series, tipe, tier, target, on_hand, gap, status }, ...],
    transfers: [{ source_type, dari, ke, kode_mix, kode_kecil, artikel, ukuran, version, qty, priority, store_grade, assortment }, ...],
    store_grades: [{ store, grade }, ...]
  }
  ```
- `/api/stock` → allData. Digunakan untuk build kode_kecil lookup di export (size+kode → kode_kecil) — kalau gagal load, export tetap jalan tapi kolom "Kode Barang" kosong.

## State machine

```
loadData() → rdData, allData
  → populateRdFilters() (isi dropdown store/series/gender)
  → renderGradeList()
  → renderRdTable()

User actions:
  - Tab switch (detail/transfer)  → switchRdTab() → renderRdTable()
  - Status chip (semua/surplus/deficit/ok) → rdSetStatus() → renderRdTable()
  - Type chip (semua/protol/box/mutasi)    → rdSetType() → renderRdTable()
  - Filter dropdown change → renderRdTable()
  - Export button → exportCurrent() → exportRdDetail() or exportRdTransfer()
```

## Transfer source_type labels (penting — jangan ubah tanpa konfirmasi backend)

- `'WH Protol → Store'` — RO Protol restock
- `'RO Box'` — order baru full assortment box
- `'Store Surplus → WH'` — mutasi kembali ke WH

Diff dari master: pakai arrow unicode (→) plain, bukan escape `→` — lebih bersih.

## Safe edit rules
- Vanilla JS + xlsx-js-style CDN
- Test di browser sebelum commit
- Jangan ubah source_type string labels tanpa koordinasi backend API

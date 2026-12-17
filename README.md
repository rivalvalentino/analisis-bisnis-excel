# Analisis Bisnis Excel

Aplikasi web analisis bisnis dari file Excel/CSV: pre-processing, ETL ringan, auto dashboard, dan cetak laporan A4. Semua diproses di browser pengunjung; data tidak diunggah ke server dan tidak tersimpan setelah halaman ditutup.

## Fitur

- Unggah `.xlsx`, `.xls`, `.ods`, `.csv` (seret-letakkan atau klik), pilih sheet bila banyak
- Profil kolom dan kualitas data: tipe, nilai kosong, nilai unik, duplikat
- Pembersihan otomatis: hapus duplikat, isi nilai kosong numerik dengan median, normalisasi angka format Rupiah
- Auto dashboard: KPI total/rata-rata, grafik batang per kategori, tren bulanan, tabel ringkasan berporsi
- Pilihan kolom nilai, kategori, dan tanggal
- Ekspor data bersih ke CSV dan cetak laporan (Ctrl+P / simpan PDF)

## Menjalankan lokal

Buka `index.html` di browser, atau jalankan server statis:

```bash
npx serve .
```

## Deploy

Situs statis murni (satu file `index.html`, pustaka SheetJS dari CDN). Di Vercel: import repository ini sebagai proyek baru, framework preset "Other", tanpa build command, output directory root.

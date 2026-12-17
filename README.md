# Analisis Bisnis Excel

Aplikasi web analisis bisnis dari file Excel/CSV dengan tampilan dan fitur mendekati versi Muse: sidebar Data, Pre-processing, ETL, Dashboard, dan Laporan. Satu file `index.html` mandiri (pustaka SheetJS dari CDN), semua grafik digambar sendiri dengan canvas.

Semua diproses di browser pengunjung: data tidak diunggah ke server, dataset hanya hidup di memori sesi dan hilang saat halaman ditutup. Unduh hasil olahan sebelum menutup halaman.

## Fitur

- **Data**: unggah beberapa file `.xlsx`, `.xls`, `.ods`, `.csv` sekaligus (klik atau seret-letakkan), pilih sheet per file atau impor semua sheet; daftar dataset di sesi ini, ganti dataset aktif, hapus dataset; profil kolom dan kualitas data (tipe, nilai kosong, unik, duplikat, outlier IQR); pratinjau tabel.
- **Pre-processing**: pembersihan otomatis (hapus duplikat, isi nilai kosong numerik dengan median dan teks dengan modus, normalisasi angka format Rupiah dan tanggal Indonesia termasuk nama bulan, hitung ulang kolom turunan perkalian seperti Total = Jumlah × Harga), plus manual hapus duplikat, isi kosong, ganti nama kolom, ubah tipe kolom. Setiap langkah tercatat dan bisa diurungkan.
- **ETL**: filter baris (kolom, operator, nilai), kolom hitungan dari dua kolom numerik (+ − × ÷), urutkan, grouping/agregasi (jumlah, rata-rata, banyak baris, minimum, maksimum), pivot sederhana baris × kolom, join left/inner dengan dataset lain berdasarkan kolom kunci, sambung tabel (append). Langkah tercatat sebagai alur, bisa diurungkan, dan alur bisa disimpan lalu dijalankan ulang di dataset lain pada sesi yang sama.
- **Auto dashboard**: pilihan kolom nilai/kategori/tanggal, filter kategori, kartu KPI (total, baris, rata-rata, teratas), temuan terhitung (kategori terlaris dan porsinya, tren naik/turun), grafik batang per kategori, donat komposisi, tren bulanan garis, tabel ringkasan berporsi.
- **Laporan**: unduh laporan A4 siap cetak sebagai file HTML (buka lalu Ctrl+P untuk cetak atau simpan PDF) berisi ringkasan KPI, tabel per kategori, dan tren bulanan; cetak langsung; ekspor data aktif ke CSV dan Excel `.xlsx`.

Nilai dari file spreadsheet selalu di-escape sebelum ditampilkan, sehingga isi sel tidak bisa menyuntikkan HTML/script ke halaman.

## Menjalankan lokal

Buka `index.html` di browser, atau jalankan server statis:

```bash
npx serve .
```

## Deploy

Situs statis murni. Di Vercel: import repository ini sebagai proyek baru, framework preset "Other", tanpa build command, output directory root. `vercel.json` sudah disertakan.

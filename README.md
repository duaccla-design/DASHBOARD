# Dashboard Pending CCLA Commercial 2

Website statis untuk GitHub Pages.

## Deploy ke GitHub Pages
1. Buat repository baru, misalnya `dashboard-pending-comm2`.
2. Upload `index.html`, `README.md`, dan `.nojekyll` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. URL biasanya:
   `https://USERNAME.github.io/dashboard-pending-comm2/`

## Isi dashboard
- Filter Tim WCO, status pekerjaan, kolom status, dan PIC WCO.
- Pencarian debitur/notaris/rincian.
- Ringkasan KPI, grafik pending per tim, dan komposisi status.
- Tabel rincian, pagination, reset filter, dan ekspor CSV hasil filter.

## Catatan data dan privasi
Dashboard menggunakan snapshot data yang sudah tertanam di `index.html`; bukan koneksi live ke NOTICE atau sumber data lain. Perubahan data memerlukan pembaruan file HTML dan commit ulang ke repository.
File ini memuat rincian pekerjaan dan informasi debitur/notaris/PIC. **Jangan publikasikan repository atau GitHub Pages secara public sebelum memperoleh persetujuan dan memastikan sesuai kebijakan keamanan informasi serta klasifikasi data perusahaan.** Untuk data internal, gunakan repository private dan pastikan pengaturan akses serta kebijakan organisasi memang mengizinkan GitHub Pages.

# SOP Deploy Website Klien: Repo → Cloudflare Pages

Alur: **ubah kode → push ke GitHub → Cloudflare Pages deploy otomatis → revisi live.**
Tidak ada langkah upload manual. Riwayat revisi tercatat sebagai commit.

## Repo demo ini (bukti alur)
1. Repo publik `jasa-website-umkm` berisi `index.html` statis, tanpa build.
2. Di Cloudflare: Workers & Pages → Create → Pages → Connect to Git → pilih repo ini.
3. Build command: kosong. Build output directory: `/` (root).
4. Deploy. Alamat demo: `*.pages.dev`.
5. Uji bukti: ubah satu kata di `index.html`, push, tunggu ±1 menit, refresh alamat demo — perubahan harus tampil. Itu bukti push = live.

## Tambah klien baru (jasa web UMKM Rp50.000/bulan)
1. **Repo private per klien** — jangan pakai repo template/demo untuk klien. Buat repo private baru, misalnya `web-<nama-usaha>`, salin isi dari repo private `template-web-umkm` (contoh saiqu/durandi) lalu sesuaikan isi, foto, harga, dan nomor WA klien.
2. **Sambungkan ke Cloudflare Pages** — Create → Pages → Connect to Git → pilih repo klien. Situs statis: build command kosong, output `/`.
3. **Domain** — belikan domain `.my.id` (gratis untuk klien, IDCloudHost hanya untuk beli domain), arahkan DNS ke Cloudflare, tambahkan sebagai custom domain di proyek Pages klien. Hosting tetap Cloudflare, jangan pasang ke cPanel.
4. **Revisi bulanan (3×)** — edit file di repo klien, commit dengan pesan jelas (mis. `revisi: ganti harga produk A`), push. Pages deploy sendiri. Catat tanggal revisi di commit agar jatah 3×/bulan mudah dihitung.
5. **Berhenti berlangganan** — putuskan custom domain dan nonaktifkan proyek Pages klien; repo private tetap disimpan sebagai arsip.

## Aturan aman
- **Jangan sentuh proyek Pages live saiqu.shop dan durandi.shop** untuk uji coba. Uji alur Git hanya di repo/proyek demo atau repo klien baru.
- Secret/API key tidak pernah masuk repo. Situs katalog statis tidak butuh secret.
- Foto produk klien boleh masuk repo private klien; jangan taruh data pribadi klien (KTP, password, token) di repo mana pun.
- Satu klien = satu repo private + satu proyek Pages. Jangan campur beberapa klien dalam satu repo.

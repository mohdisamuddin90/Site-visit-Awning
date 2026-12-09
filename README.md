# Site Visit Awning

App borang **lawatan tapak (site visit)** untuk kerja awning. Ia berjalan terus dalam browser telefon, boleh dipasang seperti app (PWA) dan **boleh guna tanpa internet**.

## Kandungan borang
1. **Maklumat pelanggan**: tarikh, staf, nama, telefon, alamat, lokasi GPS (📍) dan sumber pelanggan
2. **Rumah & keadaan tapak**: jenis bangunan, tingkat, struktur sokongan, lantai, halangan (wayar, paip, longkang…), akses lori
3. **Butiran awning**: boleh ada **banyak awning** dalam satu lawatan (porch, dapur, tepi…)
   - Rekaan (C-roof, flat, gable, curve, retractable…)
   - Bumbung (polycarbonate, kaca laminated, ACP, metal deck…), ketebalan, warna
   - Rangka, saiz hollow, kemasan, warna, tiang, cara pemasangan
   - Siling (aluminium, PVC, woodgrain…)
   - Ukuran (kaki / meter / mm), dengan **kiraan kps & m² automatik**
   - Gutter, downpipe dan flashing
   - Harga seunit kps atau harga lump-sum
4. **Item tambahan**: lampu, kipas, bidai, buang awning lama…
5. **Harga & terma**: pengangkutan, diskaun, deposit %, tempoh, waranti
6. **Status & susulan**: status, peluang jadi, tarikh follow-up
7. **Ringkasan harga** yang dikira automatik (jumlah, deposit, baki)
8. **Gambar tapak** dari kamera atau galeri, dengan keterangan setiap gambar
9. **Lakaran pelan** atas grid: pen, padam, teks ukuran dan undo
10. **Tandatangan pelanggan**

## Fungsi lain
- Simpan automatik dalam peranti (IndexedDB)
- Senarai rekod dengan carian dan tapisan status
- **PDF / Cetak** laporan A4 lengkap dengan gambar, lakaran dan tandatangan
- **WhatsApp** ringkasan lawatan
- Salin rekod sebagai lawatan baru
- Backup / restore (JSON) dan export ke Excel (CSV)
- Tetapan nama syarikat, SSM, alamat, staf default, no. WhatsApp dan harga default

## Cara guna
Buka `index.html` dalam browser. Untuk guna di telefon dan pasang sebagai app, hidupkan **GitHub Pages**
(Settings → Pages → Branch: `main` / root). Kemudian buka link itu di telefon dan pilih **Add to Home Screen**.

> Data disimpan dalam telefon sahaja. Buat **Backup** selalu, terutama sebelum tukar telefon atau padam data browser.

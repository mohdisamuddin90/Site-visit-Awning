# Site Visit Awning

App borang **lawatan tapak (site visit)** untuk kerja awning. Ia berjalan terus dalam browser telefon, boleh dipasang seperti app (PWA) dan **boleh guna tanpa internet**.

## Kandungan borang
1. **Maklumat pelanggan**: tarikh, staf, nama, telefon, alamat, lokasi GPS (📍) dan sumber pelanggan
2. **Rumah & keadaan tapak**: jenis bangunan, tingkat, struktur sokongan, lantai, halangan (wayar, paip, longkang…), akses lori
3. **Butiran awning**: boleh ada **banyak awning** dalam satu lawatan (porch, dapur, tepi…)
   - **Jenis awning**: C-roof, flat, gable, curve, lean-to, skylight, pergola, retractable…
   - **Roof**: bahan, ketebalan, arah air, **color roof**
   - **Frame**: bahan, kemasan, **color frame**
   - **Saiz besi**: wall support, rafter, beam, pillar (saiz × tebal × kuantiti)
   - **Main support**: pillar, cross support, tieback (dengan bilangan)
   - **Ceiling**: aluminium ceiling, plaster ceiling, PVC, woodgrain, **color ceiling**
   - **Gutter**: mahu atau tidak, jenis gutter, panjang, downpipe
   - **Glass**: mahu tambah atau tidak, jenis, ketebalan, warna dan **senarai saiz panel** (lebar × tinggi × qty), dengan kps glass dikira automatik
   - Ukuran dalam kaki, meter atau mm, dengan **kiraan kps dan m² automatik**
   - Harga seunit kps atau lump-sum, serta harga glass
4. **Kotak lukis ukuran**: pen, garis lurus, kotak, teks ukuran, padam dan undo, atas kertas grid
5. **Upload gambar site** dari galeri atau kamera; gambar dipaparkan dengan keterangan
6. **Item tambahan**: lampu, kipas, bidai, buang awning lama…
7. **Harga dan terma**: pengangkutan, diskaun, deposit %, tempoh, waranti
8. **Status dan susulan**
9. **Ringkasan harga** yang dikira automatik (jumlah, deposit dan baki)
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

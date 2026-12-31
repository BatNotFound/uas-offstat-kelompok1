# Belanja Kesehatan Daerah dan Umur Harapan Hidup: Peran Pendidikan dan Polusi Udara

Repository ini berisi data, code, dan hasil yang kami pakai untuk paper pengganti UAS mata kuliah Official Statistika (Kelompok 1).

Di paper ini kami melihat hubungan belanja kesehatan pemerintah daerah dengan umur harapan hidup di 508 kabupaten/kota dan DKI Jakarta, tahun 2017-2019. Metodenya regresi data panel dengan efek wilayah dan efek tahun.

## Cara menjalankan

Buka [notebook utama di Google Colab](https://colab.research.google.com/github/BatNotFound/uas-offstat-kelompok1/blob/main/UAS_offstat_kelompok1.ipynb), lalu klik Runtime > Run all. Datanya langsung diambil dari repository ini, jadi tidak perlu upload apa-apa.

Data PM2.5 sudah ada di `data_mentah/pm25_kabkota.csv`. Kalau mau melihat cara mengambilnya, buka `ambil_pm25.ipynb`.

## Isi repository

- `UAS_offstat_kelompok1.ipynb`: code untuk menggabungkan data sampai regresi dan uji ulangnya
- `ambil_pm25.ipynb`: code untuk mengambil PM2.5 dan menghitung rata-ratanya per kabupaten/kota
- `data_mentah/`: data yang dipakai
- `hasil/`: data gabungan, tabel, dan gambar yang ada di paper

## Sumber data

- Umur harapan hidup, kemiskinan, dan rata-rata lama sekolah dari BPS
- Belanja kesehatan dari DJPK Kementerian Keuangan
- Jumlah penduduk DKI Jakarta dari Profil Kesehatan Indonesia (Kementerian Kesehatan)
- PM2.5 dari [SatPM V6.GL.03](https://www.satpm.org/v6-gl-03)
- Batas kabupaten/kota dari [geoBoundaries](https://www.geoboundaries.org)

## Catatan

Jumlah penduduk kabupaten/kota kami perkirakan dari jumlah penduduk miskin dibagi persentase penduduk miskin. PM2.5 adalah estimasi dari satelit, model, dan stasiun pemantau. Data belanja Kabupaten Buton Utara tahun 2018 kosong, jadi observasi yang dianalisis ada 1.526.

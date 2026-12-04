# Registri Data

Proyek: Dari Hujan ke Harga: Sistem Peringatan Dini Lonjakan Harga Pangan Strategis di Lampung pada Era El Niño 2026

Prinsip pengelolaan data:
1. Data mentah disimpan apa adanya pada folder Data/Mentah dan tidak diubah.
2. Seluruh pembersihan dilakukan pada salinan dan dicatat pada log pembersihan (Notebook 3).
3. Tidak ada data pribadi pada seluruh sumber. Seluruh data bersifat agregat dan publik.
4. Setiap sumber dicatat dengan alamat, tanggal akses, dan ketentuan penggunaan.

## Sumber 1: PIHPS Nasional (harga pangan)

| Atribut | Keterangan |
|---|---|
| Penyedia | Bank Indonesia |
| Alamat | https://www.bi.go.id/hargapangan |
| Isi | Harga harian komoditas pangan strategis di pasar tradisional |
| Cakupan wilayah | Provinsi Lampung dan DKI Jakarta |
| Cakupan komoditas | 10 komoditas strategis, 21 varian |
| Cakupan waktu | Hari kerja, 2017 sampai 25 November 2026 |
| Cara akses | Unduh Excel dari situs PIHPS, satu berkas per provinsi per tahun (batas rentang unduhan 1 tahun) |
| Berkas | Data/Mentah/harga_pangan_lampung dan Data/Mentah/harga_pangan_jakarta (masing-masing 10 berkas, pola nama: tabel_harga_pangan_wilayah_tahun.xlsx) |
| Format | Excel, format lebar (varian pada baris, tanggal pada kolom), angka berformat koma sebagai pemisah ribuan, tanda "-" untuk kosong |
| Catatan kualitas | Data 2017 hanya terisi rutin sejak pertengahan tahun. Perlakuan hari libur belum seragam antartahun. Diperiksa pada Notebook 2 dan 3 |
| Status verifikasi | Audit Notebook 2 selesai: 20 berkas terbaca, 21 varian konsisten, periode 2018 sampai 2026 tanpa hari sebagian, 58 lompatan harga lebih dari 30 persen ditelusuri, dan perlakuan hari libur tidak seragam antartahun (ditangani pada Notebook 3). Satuan pelaporan setiap komoditas masih perlu dikonfirmasi dari halaman sumber |

## Sumber 2: NASA POWER (cuaca)

| Atribut | Keterangan |
|---|---|
| Penyedia | NASA Langley Research Center, proyek POWER |
| Alamat | https://power.larc.nasa.gov |
| Isi | Curah hujan terkoreksi (PRECTOTCORR, mm per hari) dan suhu udara 2 meter (T2M, derajat Celsius), harian |
| Cakupan wilayah | Satu titik: lintang -5,43 dan bujur 105,26 (Bandar Lampung), elevasi 148,41 m |
| Cakupan waktu | 1 Januari 2017 sampai 20 November 2026 (3.611 hari) |
| Cara akses | Permintaan API titik harian, format JSON |
| Alamat permintaan | https://power.larc.nasa.gov/api/temporal/daily/point?parameters=PRECTOTCORR,T2M&community=AG&longitude=105.26&latitude=-5.43&start=20170101&end=20261120&format=JSON |
| Berkas | Data/Mentah/NASA_POWER/data_iklim_terbaru.json (1 Januari 2017 sampai 25 November 2026, sumber iklim utama), data_iklim_klimatologi_1991_2020.json (acuan anomali), dan data_iklim.json (awal, sampai 20 November 2026, diarsipkan setelah rekonsiliasi) |
| Alamat permintaan berkas pembaruan | https://power.larc.nasa.gov/api/temporal/daily/point?parameters=PRECTOTCORR,T2M&community=AG&longitude=105.26&latitude=-5.43&start=20170101&end=20261125&format=JSON |
| Alamat permintaan berkas klimatologi | https://power.larc.nasa.gov/api/temporal/daily/point?parameters=PRECTOTCORR,T2M&community=AG&longitude=105.26&latitude=-5.43&start=19910101&end=20201231&format=JSON |
| Catatan kualitas | Berasal dari reanalisis (bukan stasiun pengamatan). Satu titik belum tentu mewakili sentra produksi |
| Status verifikasi | Audit Notebook 2 selesai: ketiga berkas memiliki koordinat sama, tanpa tanggal hilang atau duplikat, dan tanpa nilai isian. Berkas pembaruan identik dengan berkas awal pada 3.611 hari yang beririsan |

## Sumber 3: RONI (indeks ENSO)

| Atribut | Keterangan |
|---|---|
| Penyedia | NOAA Climate Prediction Center |
| Alamat | https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt |
| Isi | Relative Oceanic Niño Index (RONI), anomali suhu permukaan laut Niño 3.4 yang disesuaikan, nilai musiman tiga bulanan |
| Cakupan waktu | 1950 sampai ASO 2026 |
| Cara akses | Unduh berkas teks |
| Berkas | Data/Mentah/NOAA_ENSO/RONI.ascii.txt |
| Catatan | Nilai musiman dipetakan ke bulan tengah musim. Nilai terbaru berakhir di ASO 2026, sehingga bulan setelahnya dipakai melalui jeda waktu |
| Status verifikasi | Audit Notebook 2 selesai: 921 baris (DJF 1950 sampai ASO 2026), tanpa duplikat dan tanpa nilai kosong. Tahun 2026 baru memuat 9 musim |

## Sumber rujukan konteks (bukan data analisis)

| Sumber | Alamat |
|---|---|
| Antara (2026), BPS: Kenaikan harga cabai rawit dan cabai merah meluas | https://www.antaranews.com/berita/5750597/bps-kenaikan-harga-cabai-rawit-dan-cabai-merah-meluas |
| Antara (2026), BPS: Harga cabai merah dan rawit masih di atas HAP pada awal November | https://www.antaranews.com/berita/5840755/bps-harga-cabai-merah-dan-rawit-masih-di-atas-hap-pada-awal-november |
| Katadata (2026), Mendag sebut harga cabai naik karena faktor cuaca | https://katadata.co.id/berita/industri/6ad060153be55/mendag-sebut-harga-cabai-naik-karena-faktor-cuaca |

## Log perubahan data mentah

Tidak ada perubahan. Seluruh berkas pada Data/Mentah disimpan sebagaimana diunduh.

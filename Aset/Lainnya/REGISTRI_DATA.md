# Registri Data

Proyek: Dari Hujan ke Harga: Sistem Peringatan Dini Lonjakan Harga Pangan Strategis di Lampung pada Era El Niño 2026

Prinsip pengelolaan data:
1. Data mentah disimpan apa adanya pada folder Data/Mentah dan tidak diubah.
2. Seluruh pembersihan dilakukan pada salinan dan dicatat pada Dokumen/Log_Pembersihan.csv.
3. Tidak ada data pribadi pada seluruh sumber. Seluruh data bersifat agregat dan publik.
4. Setiap sumber dicatat dengan alamat, tanggal akses, dan ketentuan penggunaan.

Catatan pengisian: kolom "Ketentuan penggunaan" dan tanggal yang bertanda (isi) perlu dilengkapi dari halaman sumber masing-masing sebelum pengumpulan.

## Sumber 1: PIHPS Nasional (harga pangan)

| Atribut | Keterangan |
|---|---|
| Penyedia | Bank Indonesia |
| Alamat | https://www.bi.go.id/hargapangan |
| Isi | Harga harian komoditas pangan strategis di pasar tradisional |
| Cakupan wilayah | Provinsi Lampung dan DKI Jakarta |
| Cakupan komoditas | 10 komoditas strategis, 21 varian |
| Cakupan waktu | Hari kerja, 2017 sampai 25 November 2026 (periode pemodelan: 1 Januari 2018 sampai 25 November 2026) |
| Cara akses | Unduh Excel dari situs PIHPS, satu berkas per provinsi per tahun (batas rentang unduhan 1 tahun) |
| Berkas | Data/Mentah/harga_pangan_lampung dan Data/Mentah/harga_pangan_jakarta (masing-masing 10 berkas, pola nama: tabel_harga_pangan_wilayah_tahun.xlsx) |
| Format | Excel, format lebar (varian pada baris, tanggal pada kolom), angka berformat koma sebagai pemisah ribuan, tanda "-" untuk kosong |
| Satuan | Rupiah per kilogram (berdasarkan tangkapan layar halaman harga; belum dikonfirmasi pada dokumentasi PIHPS) |
| Tanggal akses | 29 November 2026 (konfirmasi) |
| Ketentuan penggunaan | (isi dari halaman sumber) |
| Catatan kualitas | Data 2017 terisi sekitar separuh sehingga hanya dipakai untuk audit. Sejak 2023 sebagian hari libur terisi salinan hari sebelumnya. Jakarta memiliki 108 hari stagnan (identik penuh, bukan hari libur) sedangkan Lampung tidak ada |
| Status verifikasi | Audit Notebook 2 dan 3 selesai: 20 berkas terbaca (108.486 baris), 2018 sampai 2026 tanpa hari sebagian, 58 lompatan harga lebih dari 30 persen ditelusuri, 172 hari libur dikosongkan per wilayah, 2 nilai janggal diubah menjadi kosong |

## Sumber 2: NASA POWER (cuaca)

| Atribut | Keterangan |
|---|---|
| Penyedia | NASA Langley Research Center, proyek POWER |
| Alamat | https://power.larc.nasa.gov |
| Isi | Curah hujan terkoreksi (PRECTOTCORR, mm per hari) dan suhu udara 2 meter (T2M, derajat Celsius), harian |
| Cakupan wilayah | Satu titik: lintang -5,43 dan bujur 105,26 (Bandar Lampung), elevasi 148,41 m |
| Sumber data | Reanalisis MERRA-2 dan GEOS-IT (bagian terkini berasal dari produk near real time yang dapat direvisi; latensi 2 sampai 3 hari) |
| Cara akses | Permintaan API titik harian, format JSON |
| Tanggal akses | 29 November 2026 (konfirmasi) untuk tiga berkas pertama; (isi) untuk berkas IMERG dan UTC |
| Ketentuan penggunaan dan sitasi | (isi dari halaman sumber) |
| Catatan kualitas | Satu titik reanalisis belum tentu mewakili sentra produksi cabai. Sumber hujan 2026 tidak sepakat antara MERRA-2/GEOS-IT dan IMERG (Notebook 3) |

Berkas pada Data/Mentah/NASA_POWER:

| Berkas | Isi | Peran |
|---|---|---|
| data_iklim_terbaru.json | PRECTOTCORR dan T2M, 1 Januari 2017 sampai 25 November 2026 (3.616 hari) | Sumber iklim utama |
| data_iklim_klimatologi_1991_2020.json | PRECTOTCORR dan T2M, 1 Januari 1991 sampai 31 Desember 2020 (10.958 hari) | Acuan klimatologi dan persentil |
| data_iklim.json | Berkas awal sampai 20 November 2026 | Diarsipkan; identik dengan berkas terbaru pada 3.611 hari yang beririsan |
| data_iklim_imerg.json | IMERG_PRECTOT (komunitas SB, standar waktu UTC), 2017 sampai 14 September 2026 (72 nilai kosong setelahnya) | Uji silang hujan (bukan fitur model) |
| data_iklim_utc.json | PRECTOTCORR standar waktu UTC, 2017 sampai 25 November 2026 | Pembanding IMERG pada standar waktu yang sama |

Alamat permintaan:
- Berkas terbaru: https://power.larc.nasa.gov/api/temporal/daily/point?parameters=PRECTOTCORR,T2M&community=AG&longitude=105.26&latitude=-5.43&start=20170101&end=20261125&format=JSON
- Klimatologi: https://power.larc.nasa.gov/api/temporal/daily/point?parameters=PRECTOTCORR,T2M&community=AG&longitude=105.26&latitude=-5.43&start=19910101&end=20201231&format=JSON
- IMERG: https://power.larc.nasa.gov/api/temporal/daily/point?parameters=IMERG_PRECTOT&community=SB&longitude=105.26&latitude=-5.43&start=20170101&end=20261125&format=JSON&time-standard=UTC
- UTC: https://power.larc.nasa.gov/api/temporal/daily/point?parameters=PRECTOTCORR&community=AG&longitude=105.26&latitude=-5.43&start=20170101&end=20261125&format=JSON&time-standard=UTC

Status verifikasi: seluruh berkas memiliki koordinat sama, tanpa tanggal hilang atau duplikat. IMERG hanya memiliki nilai sampai 14 September 2026. Pada jendela 1 Juli sampai 14 September, total hujan 2026 adalah 8,2 mm (MERRA-2/GEOS-IT) dan 64,5 mm (IMERG) dibandingkan rata-rata 2017 sampai 2025 sekitar 207,5 dan 201,4 mm.

## Sumber 3: RONI (indeks ENSO)

| Atribut | Keterangan |
|---|---|
| Penyedia | NOAA Climate Prediction Center |
| Alamat | https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt |
| Isi | Relative Oceanic Niño Index (RONI), anomali suhu permukaan laut Niño 3.4 yang disesuaikan, nilai musiman tiga bulanan |
| Cakupan waktu | DJF 1950 sampai ASO 2026 (921 baris) |
| Cara akses | Unduh berkas teks |
| Berkas | Data/Mentah/NOAA_ENSO/RONI.ascii.txt |
| Jadwal pembaruan | Diperbarui setiap tanggal 5 (https://www.coralreefwatch.noaa.gov/satellite/analyses_guidance/enso_current_conditions.php). Penelitian ini memakai tanggal 10 sebagai tanggal tersedia nilai musiman |
| Tanggal akses | 29 November 2026 (konfirmasi) |
| Ketentuan penggunaan | (isi dari halaman sumber) |
| Status verifikasi | Tanpa duplikat dan tanpa nilai kosong. Nilai ASO 2026 (1,97) di atas maksimum pada 2017 sampai 2025 (1,42) |

## Sumber 4: Kalender hari libur nasional dan cuti bersama

| Atribut | Keterangan |
|---|---|
| Penyedia | Pustaka terbuka holidays (Indonesia), versi 0.110, kategori public dan government |
| Alamat | https://pypi.org/project/holidays/ |
| Berkas | Data/Mentah/kalender_libur/kalender_libur_2018_2026.csv (213 entri) dan Data/Mentah/kalender_libur/kalender_libur_tambahan_2017_2027.csv (50 entri: 24 untuk 2017 dan 26 untuk 2027) |
| Acuan peraturan | Keputusan Bersama Tiga Menteri tahunan beserta revisi, misalnya 2018: https://jdih.kemnaker.go.id/peraturan/detail/1545/skb-3-menteri-nomor-46-tahun-2018 ; 2020: revisi 9 Maret 2020 (https://setkab.go.id/pemerintah-revisi-skb-3-menteri-terkait-penambahan-4-hari-cuti-bersama-tahun-2020/), 9 April 2020 (https://setkab.go.id/tindak-lanjuti-hasil-ratas-pemerintah-revisi-hari-libur-dan-cuti-bersama-2020/), dan 1 Desember 2020 (https://setkab.go.id/pemerintah-keluarkan-skb-3-menteri-hapus-tiga-hari-cuti-bersama-2020/) |
| Tanggal akses | (isi) |
| Catatan kualitas | Entri 2027 belum diverifikasi pada keputusan bersama yang berlaku. Idul Fitri 13 Mei 2021 bernama gabungan dengan Kenaikan Yesus Kristus pada pustaka (ditangani dengan pencocokan dari awal teks). Tanggal 22 Mei 2020 kosong pada data harga kedua wilayah tetapi tidak ada pada kalender (dicatat sebagai tanggal koreksi) |
| Status verifikasi | Validasi terhadap data harga: 77 dari 78 hari kosong Lampung dan 82 dari 88 hari kosong Jakarta berada pada kalender. Kalender 2018 sama dengan keputusan bersama (16 libur nasional dan 8 cuti bersama setelah revisi, ditambah hari pemilihan), dan kalender 2020 sesuai revisi April dan Desember 2020 |

## Sumber 5: Pembanding pengamatan hujan

| Atribut | Keterangan |
|---|---|
| Penyedia | Stasiun Klimatologi Lampung, BMKG |
| Alamat | https://staklim-lampung.bmkg.go.id/uploads/publikasi/buletin202607.pdf |
| Isi | Buletin edisi Juli 2026: curah hujan Juni 2026 pada pos hujan Bandar Lampung (Panjang 55 mm; Sumber Rejo 122 mm) dan prakiraan hujan Agustus sampai Oktober 2026 |
| Peran | Pembanding pengamatan untuk Juni 2026 saja (tidak ada pengamatan stasiun untuk Juli sampai September) |
| Tanggal akses | (isi) |

## Berkas turunan

| Berkas | Isi |
|---|---|
| Data/Bersih/dataset_terpadu_mingguan.csv | Dataset terpadu mingguan: 2.325 baris, 51 kolom, lima varian, 5 Januari 2018 sampai 25 November 2026 |
| Dokumen/Kamus_Data.csv | Kamus variabel sumber (13 variabel; satuan harga diperbarui menjadi rupiah per kilogram) |
| Dokumen/Kamus_Data_Dataset_Terpadu.csv | Kamus 51 kolom dataset terpadu |
| Dokumen/Log_Pembersihan.csv | Log pembersihan 15 butir |

## Sumber rujukan konteks (bukan data analisis)

| Sumber | Alamat |
|---|---|
| Antara (2026), BPS: Kenaikan harga cabai rawit dan cabai merah meluas | https://www.antaranews.com/berita/5750597/bps-kenaikan-harga-cabai-rawit-dan-cabai-merah-meluas |
| Antara (2026), BPS: Harga cabai merah dan rawit masih di atas HAP pada awal November | https://www.antaranews.com/berita/5840755/bps-harga-cabai-merah-dan-rawit-masih-di-atas-hap-pada-awal-november |
| Katadata (2026), Mendag sebut harga cabai naik karena faktor cuaca | https://katadata.co.id/berita/industri/6ad060153be55/mendag-sebut-harga-cabai-naik-karena-faktor-cuaca |
| Okezone (2026), Waspada! 1.637 Wilayah Alami Hari Tanpa Hujan Lebih 60 Hari Berturut-turut | https://news.okezone.com/read/2026/09/15/337/3242153/waspada-nbsp-1-637-wilayah-alami-hari-tanpa-hujan-lebih-60-hari-berturut-turut |

## Log perubahan data mentah

Tidak ada perubahan pada berkas harga, iklim, dan RONI. Berkas kalender dan kalender tambahan dibangkitkan dari pustaka pada Notebook 3 dan disimpan sebagai acuan tetap.

# Contoh Pengolahan Tugas Menjadi Skill dan Reference

File ini menunjukkan satu contoh utuh bagaimana satu tugas teknik energi diolah menjadi skill/reference, bukan hanya dijawab. Tugas di bawah ini fiktif, dibuat untuk contoh. Angkanya sederhana dan bisa dicek ulang. Ikuti pola ini setiap ada tugas nyata masuk, mengikuti protokol di `references/pembelajaran-dari-tugas.md`.

## 1. Input tugas fiktif

Mata kuliah: Refrigerasi dan Tata Udara.

Soal: Sebuah ruangan kantor kecil berukuran 4 m x 5 m dengan tinggi plafon 3 m dilayani AC split 1,5 PK. Beban pendinginan total ruangan hasil perhitungan awal adalah 3,2 kW. AC tersebut mempunyai kapasitas pendinginan nominal 5.000 W dan daya listrik masukan 1.450 W pada kondisi rating. Hitunglah:

1. COP AC pada kondisi rating.
2. Apakah kapasitas AC cukup untuk beban ruangan, dan berapa persen marginnya.
3. Perkiraan konsumsi listrik bila AC bekerja 8 jam per hari selama 22 hari kerja, dengan asumsi kompresor bekerja penuh selama jam operasi.
4. Jelaskan dua cara menurunkan konsumsi listrik tanpa mengganti AC.

Ketentuan dosen pada contoh ini: jawaban ditulis dengan langkah, satuan SI, dan asumsi disebutkan.

## 2. Cara Muse membaca tugasnya

- Tugas dibaca utuh, termasuk ketentuan satuan SI dan kewajiban menyebut asumsi.
- Mata kuliah: Refrigerasi dan Tata Udara. Topik: beban pendinginan ruangan, kapasitas AC split, COP, dan konsumsi energi listrik.
- Kompetensi yang dilatih: menghitung COP, membandingkan beban dengan kapasitas, menghitung energi dari daya dan waktu, dan memberi rekomendasi efisiensi yang masuk akal.
- Deadline dan format pengumpulan dicatat untuk pengingat H-1 dan untuk bentuk jawaban.

## 3. Jawaban tugasnya, ringkas

### COP pada kondisi rating

COP adalah perbandingan efek pendinginan yang diperoleh dengan kerja listrik yang dimasukkan.

COP = Q pendinginan / W listrik = 5.000 W / 1.450 W = 3,45.

COP tidak bersatuan. Artinya, setiap 1 W listrik memindahkan sekitar 3,45 W kalor dari ruangan pada kondisi rating.

### Kecukupan kapasitas

Kapasitas nominal 5.000 W dibandingkan beban 3.200 W.

Margin = (5.000 - 3.200) / 3.200 x 100 persen = 56,25 persen.

Kapasitas cukup, bahkan cenderung berlebih untuk beban hasil hitungan awal. AC yang terlalu besar bisa sering hidup-mati, menurunkan kemampuan mengurangi kelembapan, dan membuat suhu ruangan tidak stabil. Kesimpulan ini bergantung pada kebenaran beban 3,2 kW; bila beban belum memasukkan beban laten, infiltrasi, atau radiasi matahari puncak, margin sebenarnya lebih kecil.

### Konsumsi listrik per bulan

Energi = daya x waktu = 1,45 kW x 8 jam/hari x 22 hari = 255,2 kWh per bulan.

Ini batas atas dengan asumsi kompresor bekerja penuh terus. Pada pemakaian nyata, kompresor AC non-inverter hidup-mati mengikuti beban, dan AC inverter menurunkan putaran, sehingga konsumsi nyata biasanya lebih rendah.

### Dua cara menurunkan konsumsi tanpa mengganti AC

1. Naikkan setelan suhu ke kisaran nyaman yang lebih tinggi, misalnya 24 sampai 25 derajat Celsius, dan pastikan tidak ada kebocoran udara dingin dari pintu atau jendela. Beban yang harus dilawan AC turun, jam kerja kompresor ikut turun.
2. Bersihkan filter dan unit outdoor secara berkala, serta jangan halangi aliran udara unit indoor. Penukar kalor yang kotor menurunkan kapasitas dan COP, sehingga AC bekerja lebih lama untuk hasil yang sama.

## 4. Ekstraksi pembelajaran utuh

Bagian inilah yang disimpan menjadi reference. Jawaban akhir saja tidak cukup.

### Konsep inti

- Beban pendinginan adalah laju kalor yang harus dibuang dari ruangan agar suhu dan kelembapan target tercapai, satuannya W atau kW.
- Kapasitas pendinginan adalah laju kalor maksimum yang bisa dibuang AC pada kondisi rating tertentu, satuannya W atau kW.
- COP, coefficient of performance, adalah ukuran kinerja siklus refrigerasi: efek yang diinginkan dibagi kerja yang dimasukkan. Untuk pendinginan, efeknya kalor yang dibuang dari ruang dingin.
- Daya listrik, satuannya W atau kW, berbeda dari energi listrik, satuannya kWh. Tagihan listrik membayar energi, bukan daya sesaat.
- Margin kapasitas menunjukkan seberapa besar kapasitas melebihi beban. Margin terlalu kecil membuat AC tidak mencapai suhu target saat beban puncak; margin terlalu besar membuat AC sering hidup-mati.

### Rumus, variabel, dan satuan

- COP pendinginan = Q_L / W_masuk. Q_L adalah laju kalor yang dibuang dari ruangan dalam W, W_masuk adalah daya listrik dalam W. Hasilnya tidak bersatuan.
- Margin kapasitas = (kapasitas - beban) / beban x 100 persen. Kapasitas dan beban harus dalam satuan yang sama, W dengan W atau kW dengan kW.
- Energi listrik E = P x t. P dalam kW dan t dalam jam menghasilkan E dalam kWh. Bila P dalam W, hasilnya Wh dan harus dibagi 1.000 menjadi kWh.
- Konversi yang sering dipakai: 1 PK pada AC split di Indonesia kira-kira setara kapasitas pendinginan 9.000 BTU/h atau sekitar 2,64 kW, tetapi angka pastinya mengikuti spesifikasi pabrikan, bukan konversi kasar. 1 TR sama dengan 3,517 kW. 1 kWh sama dengan 3.600 kJ.

### Asumsi dan batas berlaku

- Beban 3,2 kW dianggap sudah mencakup beban sensibel dan laten pada kondisi desain. Bila belum, kesimpulan kecukupan kapasitas belum aman.
- Kapasitas dan daya nominal berlaku pada kondisi rating pabrikan. Suhu luar yang lebih panas, pipa refrigeran yang panjang, atau unit kotor menurunkan kapasitas nyata.
- Konsumsi 255,2 kWh mengasumsikan kompresor bekerja penuh 8 jam. Asumsi ini cocok untuk batas atas, tidak cocok untuk memperkirakan tagihan nyata tanpa faktor beban atau data pengukuran.
- COP rating tidak sama dengan COP musiman. Untuk perbandingan efisiensi jangka panjang, gunakan indikator musiman dari standar atau label energi yang berlaku dan terverifikasi.

### Metode langkah demi langkah

1. Pisahkan yang diketahui dan yang ditanyakan. Tandai mana beban, mana kapasitas, mana daya listrik.
2. Samakan satuan lebih dulu: W dengan W, kW dengan kW, jam untuk energi.
3. Hitung COP dari kapasitas dibagi daya listrik. Cek COP masuk akal untuk AC split, umumnya di atas 1 dan sering di kisaran 3 sampai 5 pada kondisi rating; angka di luar itu perlu dicurigai.
4. Bandingkan kapasitas dengan beban dan hitung marginnya. Tafsirkan marginnya, jangan berhenti di angka.
5. Hitung energi dari daya dikali waktu, lalu sebutkan asumsinya secara eksplisit.
6. Beri rekomendasi yang terhubung ke beban atau COP, bukan saran umum yang tidak berhubungan dengan hitungan.
7. Lakukan cek akhir memakai `references/checklist-verifikasi-tugas.md`: satuan, neraca energi, orde besaran, asumsi, referensi, dan keselamatan.

### Pola soal dan variasi

- Pola dasar: diberi kapasitas dan daya, ditanya COP. Variasi: diberi COP dan beban, ditanya daya listrik yang dibutuhkan.
- Pola kecukupan: diberi beban ruangan dan kapasitas AC, ditanya cukup atau tidak. Variasi: beban naik karena jumlah penghuni atau peralatan bertambah, ditanya apakah AC yang sama masih cukup.
- Pola energi dan biaya: diberi daya, jam operasi, dan tarif listrik, ditanya kWh dan biaya. Variasi: kompresor hanya bekerja sebagian waktu, sehingga perlu faktor beban.
- Pola rekomendasi: ditanya cara hemat energi. Jawaban yang baik selalu menyebut mekanisme fisiknya: menurunkan beban, menaikkan COP, atau mengurangi jam kerja.

### Kesalahan umum

- Menukar kapasitas pendinginan dengan daya listrik. AC 5.000 W pendinginan bukan berarti mengonsumsi 5.000 W listrik.
- Menghitung COP terbalik, daya dibagi kapasitas, sehingga hasilnya di bawah 1 dan tidak ditafsirkan.
- Menghitung energi dalam kW, bukan kWh, karena lupa mengalikan waktu.
- Memakai PK sebagai satuan pasti tanpa melihat spesifikasi. PK adalah sebutan dagang; kapasitas nyata ada di label atau datasheet.
- Menyimpulkan AC cukup hanya dari margin besar, tanpa menanyakan apakah beban sudah termasuk beban laten dan beban puncak.
- Menganggap konsumsi hasil asumsi kompresor penuh sebagai tagihan pasti.

### Daftar istilah

- Beban pendinginan, cooling load: laju kalor yang harus dibuang dari ruangan.
- Beban sensibel, sensible load: bagian beban yang mengubah suhu udara.
- Beban laten, latent load: bagian beban yang berhubungan dengan kelembapan udara.
- COP, coefficient of performance: perbandingan efek pendinginan dengan kerja masukan.
- Kondisi rating, rating condition: kondisi uji baku pabrikan untuk menyatakan kapasitas dan daya.
- Infiltrasi, infiltration: udara luar yang masuk ke ruangan melalui celah.
- Faktor beban, load factor: perbandingan beban rata-rata terhadap beban maksimum pada periode tertentu.

### Sumber dan referensi

- Angka beban, kapasitas, dan daya pada contoh ini berasal dari soal fiktif di file ini, bukan dari pengukuran atau datasheet nyata.
- Untuk tugas nyata, sumber yang dicatat harus yang benar-benar ada di tugas atau diverifikasi: buku teks mata kuliah, datasheet pabrikan AC yang dipakai, dan standar atau label energi yang berlaku. Tulis penulis atau lembaga, tahun, judul, dan edisinya.
- Bila sumber belum bisa diverifikasi, tulis statusnya belum terverifikasi di reference dan di indeks pembelajaran. Jangan mengarang nomor standar, nilai COP produk, atau tarif listrik.

## 5. File yang dibuat atau diperbarui dari contoh ini

Pada tugas nyata dengan pola seperti contoh ini, Muse wajib:

1. Membuat atau memperbarui `references/topik-beban-pendinginan-cop.md` berisi ekstraksi pembelajaran di atas, digabung tanpa duplikasi bila topiknya sudah ada.
2. Memperbarui `references/indeks-pembelajaran.md`: baris topik beban pendinginan dan COP, file reference-nya, statusnya, tugas sumber terakhir, tanggal terakhir diperbarui, dan catatan perubahan.
3. Menyimpan catatan tugas memakai `templates/catatan-pembelajaran-tugas.md`, berisi tanggal, mata kuliah, bentuk tugas, dan ringkasan pembelajaran.
4. Menjalankan `references/checklist-verifikasi-tugas.md` sebelum jawaban dan reference dianggap selesai.

Pada contoh fiktif ini, file topik nyata tidak dibuat karena tugasnya bukan tugas pemilik. Yang ditunjukkan adalah bentuk file dan isi yang wajib dihasilkan pada tugas nyata.

## 6. Laporan ke user, contoh bunyinya

"Tugas refrigerasinya selesai. COP AC pada kondisi rating 3,45, kapasitas 5.000 W cukup untuk beban 3.200 W dengan margin 56,25 persen, dan konsumsi batas atasnya 255,2 kWh per bulan dengan asumsi kompresor bekerja penuh. Aku juga membuat atau memperbarui references/topik-beban-pendinginan-cop.md berisi konsep beban dan COP, rumus beserta satuan, asumsi rating, metode langkah demi langkah, pola soal, dan kesalahan umum seperti menukar kapasitas dengan daya listrik. Indeks pembelajaran sudah diperbarui untuk topik ini. Nanti kalau ada soal AC, beban ruangan, atau audit energi, aku baca reference ini dulu sebelum menghitung."

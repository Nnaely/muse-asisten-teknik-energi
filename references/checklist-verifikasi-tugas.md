# Checklist Verifikasi Tugas Teknik Energi

Checklist ini wajib dijalankan sebelum jawaban tugas dan reference hasil pengolahan dianggap selesai. Tujuannya menangkap kesalahan yang paling sering dan paling mahal di teknik energi: satuan tertukar, neraca tidak tutup, hasil tidak masuk akal, asumsi disembunyikan, referensi karangan, dan rekomendasi yang tidak aman.

Cara memakainya: periksa satu per satu. Bila ada butir yang gagal, perbaiki dulu atau tulis kegagalannya secara jujur di jawaban dan di reference. Jangan menandai tugas selesai bila ada butir kritis yang belum lolos, terutama satuan, neraca energi atau massa, dan keselamatan.

## 1. Satuan dan konversi

- [ ] Setiap besaran ditulis dengan satuannya: W atau kW untuk daya dan laju kalor, kWh atau kJ untuk energi, Pa, kPa, atau bar untuk tekanan, kg/s atau m3/s untuk laju aliran.
- [ ] Besaran yang dibandingkan atau dijumlahkan sudah dalam satuan yang sama.
- [ ] Daya dan energi tidak tertukar. kW dikali jam menjadi kWh; kW saja bukan konsumsi.
- [ ] Tekanan absolut dan tekanan ukur, gauge, tidak tertukar, terutama pada soal termodinamika dan siklus.
- [ ] Suhu untuk rumus yang menuntut suhu absolut sudah dalam kelvin, bukan derajat Celsius.
- [ ] Konversi rawan salah sudah dicek: 1 kWh = 3.600 kJ, 1 bar = 100 kPa, 1 TR = 3,517 kW, 1 kal = 4,186 J. Konversi PK ke kapasitas AC mengikuti datasheet, bukan tebakan.
- [ ] Awalan satuan konsisten: kilo, mega, mili tidak hilang saat pindah langkah.
- [ ] Hasil akhir satuannya sesuai yang ditanyakan soal.

## 2. Neraca massa dan energi

- [ ] Batas sistem atau volume atur disebutkan dengan jelas: apa yang masuk, apa yang keluar, dan apa yang disimpan di dalam sistem.
- [ ] Neraca massa tutup: massa masuk dikurangi massa keluar sama dengan perubahan massa di dalam sistem; untuk aliran tunak, laju massa masuk sama dengan laju massa keluar.
- [ ] Neraca energi tutup: energi masuk dikurangi energi keluar sama dengan perubahan energi di dalam sistem, termasuk kalor, kerja, dan energi yang dibawa aliran massa.
- [ ] Tanda kalor dan kerja konsisten dengan perjanjian tanda yang dipakai, dan perjanjian itu disebutkan bila rawan membingungkan.
- [ ] Efisiensi tidak lebih dari 100 persen, COP pendinginan dan pemanasan tidak tertukar, dan COP pemanasan sama dengan COP pendinginan ditambah satu untuk siklus yang sama.
- [ ] Tidak ada energi yang muncul atau hilang tanpa penjelasan. Bila ada rugi-rugi, rugi itu disebutkan tempatnya.
- [ ] Untuk pembangkit dan siklus, kalor masuk, kerja bersih, dan kalor buang hubungannya konsisten.

## 3. Orde besaran dan kewajaran

- [ ] Hasil akhir dibandingkan dengan patokan kasar: COP AC split umumnya di atas 1, efisiensi pembangkit termal di bawah batas Carnot dan jauh di bawah 100 persen, beban pendinginan ruangan kecil umumnya dalam orde kW, bukan MW.
- [ ] Angka yang sangat besar atau sangat kecil dicurigai dulu sebagai kesalahan satuan atau koma desimal.
- [ ] Perbandingan dengan data soal masuk akal: kapasitas terhadap beban, daya terhadap energi, debit terhadap ukuran pipa atau saluran.
- [ ] Hasil antara juga wajar, bukan hanya hasil akhir. Satu langkah yang tidak wajar biasanya menandakan rumus atau satuan yang salah.
- [ ] Bila hasil berbeda jauh dari contoh dosen atau tugas sebelumnya, penyebabnya dicari dan dijelaskan, bukan dibiarkan.

## 4. Asumsi dan batas berlaku

- [ ] Semua asumsi ditulis eksplisit: aliran tunak, gas ideal, adiabatik, kompresor bekerja penuh, beban sudah termasuk laten, dan sejenisnya.
- [ ] Setiap asumsi disebutkan kapan tidak boleh dipakai.
- [ ] Nilai sifat fluida, efisiensi peralatan, dan faktor koreksi disebutkan sumbernya dan kondisi berlakunya.
- [ ] Kondisi rating tidak diperlakukan sebagai kondisi operasi nyata tanpa penjelasan.
- [ ] Kesimpulan tidak lebih kuat daripada asumsinya. Batas atas disebut batas atas, perkiraan disebut perkiraan.
- [ ] Data yang hilang tidak ditebak diam-diam. Bila terpaksa memakai nilai anggapan, nilai itu ditandai sebagai anggapan dan pengaruhnya ke hasil dijelaskan.

## 5. Referensi dan sumber

- [ ] Setiap referensi benar-benar ada di tugas atau sudah diverifikasi: penulis atau lembaga, tahun, judul, edisi atau penerbitnya jelas.
- [ ] Tidak ada judul jurnal, DOI, nomor standar, atau nilai datasheet yang dikarang.
- [ ] Standar disebut dengan nomor dan tahun yang terverifikasi, misalnya SNI, ASHRAE, ASME, IEC, atau IEEE yang relevan.
- [ ] Tarif listrik, harga bahan bakar, dan faktor emisi memakai sumber dan tanggal yang jelas karena mudah berubah.
- [ ] Materi berhak cipta diringkas dengan bahasa sendiri dan sumbernya disebutkan, bukan disalin mentah dalam jumlah besar.
- [ ] Referensi yang belum terverifikasi ditandai belum terverifikasi di jawaban, di reference topik, dan statusnya di indeks pembelajaran menjadi perlu verifikasi.

## 6. Keselamatan dan kelayakan

- [ ] Rekomendasi tidak menyuruh pemilik membuka sistem bertekanan, sistem refrigeran, instalasi listrik bertegangan, atau peralatan berputar tanpa kompetensi dan izin yang sesuai.
- [ ] Pekerjaan refrigeran, kelistrikan, dan tekanan tinggi diarahkan ke teknisi bersertifikat atau prosedur kampus dan perusahaan yang berlaku.
- [ ] Batas aman peralatan dihormati: tekanan, suhu, arus, dan putaran tidak dilampaui demi mengejar hasil hitungan.
- [ ] K3 praktikum dan magang disebutkan bila tugas menyentuh pengukuran atau pengoperasian alat: APD, prosedur, dan izin kerja.
- [ ] Rekomendasi hemat energi tidak mengorbankan ventilasi, kualitas udara, atau keselamatan penghuni.
- [ ] Bila tugas meminta memalsukan data pengukuran, screenshot, atau hasil simulasi, permintaan itu ditolak dan ditawarkan jalan yang jujur.

## 7. Penutup sebelum laporan ke pemilik

- [ ] Jawaban tugas selesai dengan langkah, rumus, satuan, dan asumsi yang bisa dicek ulang.
- [ ] Pembelajaran utuh sudah diekstrak: konsep, rumus, satuan, asumsi, metode, pola soal, kesalahan umum, istilah, dan sumber.
- [ ] File reference topik dibuat atau diperbarui tanpa duplikasi, konflik dengan materi lama ditandai bila ada.
- [ ] `references/indeks-pembelajaran.md` diperbarui: topik, file, status, tugas sumber, tanggal, dan catatan perubahan.
- [ ] Laporan ke pemilik menyebutkan hasil kunci tugas, file yang dibuat atau diperbarui, isi pembelajarannya, dan cara materi itu dipakai lagi nanti.

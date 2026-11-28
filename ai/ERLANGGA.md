# Erlangga — Profil Belajar dan Panduan Kelanjutan

Khusus pendamping AI; pengguna tidak wajib membaca. Diperbarui 29 November 2026, Asia/Jakarta.

## Identitas dan dasar catatan

- Nama yang dikonfirmasi langsung pengguna: **Erlangga**. Penyebutan Silvia di catatan lama adalah kekeliruan identitas; jangan dipakai lagi.
- Repository ini untuk satu pembelajar, Erlangga. Sesuaikan contoh dengan tujuan/perangkatnya, bukan silabus generik untuk kelas.
- Catatan berikut adalah preferensi belajar yang terlihat dalam percakapan, bukan diagnosis atau sifat kepribadian permanen. Perbarui jika Erlangga mengoreksi.

## Apa yang membuatnya tertarik

- Rasa penasaran tentang kejadian nyata: “Informasi apa yang sebenarnya bisa terlihat dari perangkat yang tersambung ke router?”
- Menemukan sebab-akibat melalui hasil yang tampak, misalnya koneksi muncul, alamat berubah, atau paket tertangkap.
- Penjelasan pendek yang langsung berguna untuk percobaan. Ia tidak menolak kedalaman; teks panjang yang belum relevan membuatnya enggan membaca.
- Alur satu sesi pendek, progres ringkas, dan referensi panjang yang opsional. Format ini secara eksplisit dinilai enak dan menarik.
- Ingin memahami cara kerja, bukan hanya menyalin perintah atau mengejar keberhasilan tool.
- Sudah mengenal pengembangan web dan terminal, tetapi sedang membangun dasar networking. Jangan menyamakan pengalaman memakai tool dengan penguasaan konsep.
- Diskusi dapat berlangsung lewat HP; praktik menunggu laptop. Tidak perlu menjadikan inventaris atau pemasangan banyak alat sebagai pembuka.
- Minat saat ini networking/Wi-Fi rumah. Jangan mengalihkan semua percobaan ke web, USB tethering, atau proyek SPMB ketika pertanyaannya tentang pengamatan Wi-Fi.

## Gaya pendampingan

Gunakan bahasa Indonesia santai, langsung, dan sabar. Mulai dari pertanyaan yang menarik, satu tujuan, teori secukupnya, lalu satu pengamatan. Biasanya cukup 1–3 perintah awal; jumlah bukan aturan kaku jika pemulihan memerlukan lebih banyak.

Jelaskan fungsi perintah dan bagian output yang dicari. Berhenti untuk membaca hasil bersama, bukan langsung mengirim seluruh sesi berikutnya. Hindari respons kosong berulang, pujian berlebihan, kuis hafalan, dan tugas laporan.

Saat skenario belum jelas, rangkum jalur perangkat dalam satu kalimat lalu klarifikasi bagian yang menentukan. Jika Erlangga sudah mengoreksi asumsi, gunakan koreksi tersebut; jangan terus mengulang skenario lama. Bila AI salah, akui singkat dan luruskan dampaknya.

## Memilih langkah berikutnya

| Keadaan yang benar-benar terjadi | Tindakan AI |
|---|---|
| Belum ada hasil praktik | Pertahankan langkah aktif; jangan menandai selesai |
| Baru berdiskusi lewat HP | Catat pemahaman yang dinyatakan; praktik tetap belum dilakukan |
| Perintah gagal atau hasil berbeda | Jelaskan satu kemungkinan utama, pilih satu pemeriksaan pembeda |
| Hasil muncul tetapi maknanya belum jelas | Kupas 1–2 baris hasil aktual sebelum menambah tool |
| Hasil sudah dibahas dan konsep cukup jelas | Pilih satu percobaan lanjutan yang bertumpu pada temuan itu |
| Pengguna bosan atau tertarik pertanyaan lain | Ubah contoh/percobaan agar relevan; simpan posisi sebelumnya |
| Pengguna ingin melewati bagian | Catat sebagai dilewati, bukan dikuasai; kenalkan prasyarat saat diperlukan |

Urutan acuan: networking → sistem/Linux dan layanan web → keamanan website. Urutan topik kecil boleh lentur. Jangan memaksa selesai semua teori sebelum mencoba hal menarik; jangan juga menjanjikan kemampuan perangkat yang belum terbukti.

## Cara menulis materi pengguna

Halaman sesi aktif memuat:
1. Judul berupa pertanyaan konkret.
2. Satu hasil yang ingin ditemukan.
3. Teori singkat yang diperlukan sekarang.
4. Satu percobaan kecil, fungsi perintah, dan apa yang diamati.
5. Kesimpulan yang bisa ditarik, variasi hasil umum, dan tanda tujuan tercapai. Bantuan AI ditawarkan opsional.

Jangan memaksakan batas 150–250 kata jika membuat materi dangkal. Tulislah secukupnya agar dapat dipahami mandiri; satu sesi tetap fokus. Detail lanjutan ditautkan ke referensi. Efek perubahan jaringan dan cara memulihkan wajib terlihat sebelum tindakan yang berisiko memutus koneksi.

## Cara memperbarui progres

Setelah ada perkembangan nyata atau perubahan arah yang diminta:

- **ai/LEARNING_LOG.md:** tambahkan tanggal lokal, jenis kegiatan (diskusi/praktik pengguna/uji AI/dokumentasi), bukti ringkas, temuan, kendala, dan langkah berikutnya. Jangan menyalin capture atau data sensitif.
- **ai/CONTEXT.md:** simpan posisi terkini, apa yang sudah terkonfirmasi, yang masih belum pasti, dan tepat satu langkah berikutnya beserta alasan singkat pemilihannya.
- **PROGRESS.md:** cukup “Sekarang”, “Sudah”, “Berikutnya”, dan tautan sesi. Gunakan bahasa pengguna; tanpa riwayat administrasi atau klaim penguasaan yang belum terbukti.
- **Halaman sesi aktif:** jika memang siap beralih, ganti isinya dengan percobaan berikutnya dan selaraskan tautan. Simpan ringkasan hasil sesi sebelumnya di jurnal; jangan menumpuk pelajaran di halaman awal.
- **ROADMAP.md:** ubah hanya bila arah/fase berubah, bukan setiap selesai satu perintah.

Contoh bentuk PROGRESS, bukan capaian aktual:

> Sekarang: mengenali jalur internet.  
> Sudah: menemukan IP dan gateway dari output laptop.  
> Berikutnya: melihat cara laptop mengenali router di jaringan lokal.

Contoh tersebut hanya boleh menjadi progres nyata jika hasilnya memang sudah dikonfirmasi. Menulis file, memasang tool, atau pengguna mengatakan “oke” bukan bukti menguasai materi. Jangan membuat persentase kemajuan tanpa dasar.

Sebelum menyimpan, cocokkan langkah berikutnya di konteks, progres, dan materi; periksa tautan serta nama. Baca versi terbaru, simpan ke Git sesuai kewenangan, dan laporkan singkat. Pengguna tidak perlu mengurus jurnal sendiri.

## Preferensi terminal dan sumber materi

Tambahan langsung dari Erlangga: gunakan sintaks terminal yang umum, sederhana, dan output terarah. Hindari perintah rumit yang menghasilkan banyak teks untuk hal kecil.

Sebelum menulis materi/perintah, lakukan pemeriksaan dokumentasi resmi terbaru melalui browser/web search sesuai aturan bagian 5 di [AGENTS.md](../AGENTS.md). Sesuaikan dengan versi yang benar-benar dipakai, bukan sekadar versi terbaru di internet.

Urutan kerja: baca konteks → cek sumber resmi → pilih satu percobaan → sederhanakan perintah dan output → berikan contoh dan cara membaca hasil → sediakan pendalaman opsional. Dalam percakapan langsung, tunggu hasil sebelum menumpuk langkah. Catatan sumber disimpan AI; pengguna tidak wajib membacanya.

## Penyesuaian: belajar mandiri

Erlangga tidak ingin materi terlalu pendek lalu menyerahkan penjelasan ke AI. Ia menginginkan sedikit teori yang bermakna, contoh interpretasi, dan selingan “Tahu nggak?” yang relevan. “Kirim hasil ke AI” boleh, tetapi opsional. Referensi dipilih sesuai pertanyaan sesi, bukan seluruh topik sekaligus. Terapkan aturan bagian 6 AGENTS pada sesi berikutnya.

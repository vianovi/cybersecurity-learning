# Referensi Networking — Bacaan Opsional

Untuk mencari detail saat diperlukan. Mulai belajar dari [sesi singkat](../MODUL-01-BASIC-NETWORKING.md).

[Beranda](../README.md) · [Roadmap](../ROADMAP.md) · [Progres](../PROGRESS.md)

Disusun 28 November 2026. Ini panduan beberapa sesi, **bukan perintah untuk dijalankan sekaligus**. Setiap sesi cukup satu percobaan kecil. Baca penjelasan hasilnya dahulu; bantuan AI boleh dipakai jika diperlukan.

## Pendalaman sesi pertama

Bagian ini melengkapi [sesi aktif](../MODUL-01-BASIC-NETWORKING.md). Pilih pertanyaan yang membuatmu penasaran; materi sesi utama sudah cukup untuk mulai.

### Kenapa alamat berakhiran /24?

Itu panjang prefix jaringan dalam penulisan CIDR, bukan port. Pada contoh 192.168.1.20/24, jaringan IPv4-nya 192.168.1.0/24; perangkat menilai tujuan dalam subnet itu sebagai jaringan yang terhubung langsung jika rutenya tersedia. Kita belum perlu menghitung subnet lain sekarang.

### Kenapa ada rute selain default?

Rute yang lebih spesifik dapat dipakai untuk jaringan tertentu, misalnya jaringan rumah atau VPN. Default adalah pilihan ketika tidak ada rute lebih spesifik yang cocok dalam proses pemilihan rute. Jadi “default lewat Wi-Fi” tidak berarti setiap tujuan selalu lewat Wi-Fi.

### Kalau metric lebih kecil, pasti menang?

Dalam pemilihan di tabel yang sama, untuk rute dengan prefix yang sama dan kondisi sebanding, metric lebih rendah biasanya lebih disukai. Jangan membandingkan metric tanpa melihat tujuan dan aturan routing. VPN atau policy routing bisa melibatkan tabel lain. Untuk satu tujuan, gunakan contoh route get di sesi utama.

### Kenapa hasilnya belum membuktikan internet normal?

Tabel routing menunjukkan ke mana sistem akan mengarahkan paket. Gateway, koneksi ISP, atau DNS masih bisa bermasalah. Melihat rute adalah langkah memahami jalur, bukan pengujian seluruh koneksi.

### Apakah HP dan laptop selalu lewat jalur sama?

Tidak. Keduanya memiliki interface dan rute sendiri. Jika HP membagikan Wi-Fi router melalui USB dan laptop memakai jalur itu, trafik laptop memang melewati HP lalu Wi-Fi router. Jika laptop memilih jalur lain, ceritanya berbeda. Periksa hasil nyata, jangan menyimpulkan dari ikon koneksi saja.

**Rujukan:** [manual ip](https://man7.org/linux/man-pages/man8/ip.8.html) dan [manual ip-route](https://man7.org/linux/man-pages/man8/ip-route.8.html).

## Referensi untuk sesi mendatang

Bagian di bawah merupakan cadangan setup dan eksperimen lanjutan. Tidak perlu dikerjakan untuk menyelesaikan sesi pertama. Langkah yang mengubah mode Wi-Fi menyertakan pemulihan; baca satu bagian lengkap sebelum mencobanya.

## 1. Pertanyaan yang ingin dijawab

“Kalau HP tersambung ke router rumah, informasi apa tentang komunikasinya yang bisa kita amati, dan bagaimana caranya?”

Targetnya memahami jaringan melalui penemuan nyata: perangkat, alamat, tujuan koneksi, port, waktu, ukuran paket, dan batas enkripsi. Tidak perlu memulai dari website atau tunnel.

### Gambaran lab

- **Fedora + AX210:** perangkat pengamat, dapat dipakai untuk capture trafiknya sendiri atau eksperimen monitor Wi-Fi.
- **HP:** perangkat sendiri untuk membuat aktivitas yang bisa dibandingkan.
- **Router/AP rumah:** menghubungkan Wi-Fi ke jaringan rumah dan internet. Router rumahan sering sekaligus AP, switch, DHCP server, dan NAT.
- **Kali VM:** opsional untuk lab IP/layanan; adapter NAT/bridge virtual tidak memberikan frame radio AX210 secara langsung.

Skenario yang dibicarakan sebelumnya benar **jika HP membagikan koneksi Wi-Fi lewat USB**: Fedora → USB → HP → Wi-Fi → router → ISP. Aktivitas Fedora ikut melintasi Wi-Fi HP–router. Dukungan berbagi Wi-Fi melalui USB perlu diperiksa pada HP, jangan diasumsikan selalu memakai data seluler.

USB bukan fokus modul dan tidak wajib dipakai. Internet terpisah hanya membantu saat AX210 dilepas dari Wi-Fi normal.

## 2. Siapa bisa melihat apa?

| Titik pengamatan | Yang mungkin terlihat | Batasnya |
|---|---|---|
| Capture pada Fedora yang terhubung biasa | IP/port koneksi Fedora, DNS biasa, waktu/ukuran, TLS terenkripsi | Tidak otomatis menerima unicast perangkat lain |
| AX210 mode monitor di kanal target | Frame Wi-Fi yang tertangkap, alamat MAC/BSSID, jenis frame; kanal/sinyal bila dilaporkan driver | IP/port di dalam data WPA terlindungi sampai dekripsi berhasil; bukan salinan lengkap data router |
| Capture pada router/gateway yang dilewati trafik | IP/port, volume dan waktu; DNS biasa atau beberapa petunjuk domain | Panel admin belum tentu menyediakan capture; isi HTTPS tetap terenkripsi |
| ISP pada jalur internet | IP tujuan yang melintasinya, waktu/volume, port transport; petunjuk domain bergantung protokol | Tidak otomatis melihat MAC/IP privat setiap perangkat atau URL/isi HTTPS |
| Capture di endpoint dengan akses yang sesuai | Paket sebelum/sesudah perlindungan link; aplikasi dapat punya log lebih rinci | Wireshark sendiri tidak otomatis membuka TLS |

Domain kadang terlihat dari DNS tanpa enkripsi atau SNI tanpa ECH. DNS terenkripsi/ECH membatasi petunjuk itu; IP tujuan saja tidak selalu mengidentifikasi satu website. VPN biasanya membuat pengamat di luar tunnel melihat koneksi ke server VPN, sementara kepercayaan berpindah sebagian ke operator VPN.

**Capture, scan port, dan injection berbeda:**
- Capture pasif mengamati paket yang lewat.
- Scan aktif mengirim probe untuk memeriksa layanan yang dapat dijangkau.
- Injection mengirim frame Wi-Fi buatan; tidak diperlukan untuk memahami atau merekam trafik.
- Port tujuan dalam koneksi bukan daftar seluruh port terbuka. Nomor port juga bukan bukti pasti nama aplikasinya.

## 3. Setup ringan di Fedora

Mulai dengan koneksi normal. Jalankan satu per satu, lalu baca hasilnya:

```bash
cat /etc/fedora-release
uname -r
ip -br address
nmcli device status
ip route
```

Fungsi: mengenali OS/kernel, interface dan alamatnya, status koneksi, serta jalur keluar. Jangan menebak nama interface dari contoh; AX210 sering bernama seperti wlo1 tetapi bisa berbeda.

Perintah dasar di modul bisa dijalankan dari Bash/Fish. Blok konfigurasi Wi-Fi di bagian 9 memakai Bash secara eksplisit.

Pasang alat seperlunya:
```bash
sudo dnf install iproute iputils bind-utils tcpdump iw pciutils nmap wireshark wireshark-cli
```

DNF akan meminta persetujuan pemasangan. Nama paket/ketersediaan mengikuti repository Fedora setempat; bila satu nama tidak ditemukan, cari lewat `dnf search wireshark` dan baca hasilnya bersama AI. Tidak perlu upgrade kernel, mematikan firewall, atau memasang driver acak.

Wireshark GUI dibuka sebagai pengguna biasa. Cara awal yang sederhana: capture terbatas memakai sudo tcpdump, kemudian buka file hasilnya dengan Wireshark. Jangan menjalankan GUI Wireshark sebagai root.

Simpan capture lokal di folder yang sudah diabaikan Git:
```bash
mkdir -p .local-labs
```

File capture dapat berisi domain, alamat, dan data privat. Jangan unggah capture mentah ke repository public.

## 4. Sesi pertama — Laptopku keluar lewat mana?

**Tujuan:** mengenali satu interface aktif, IP, dan gateway.

```bash
ip -br address
ip route
ip route get 1.1.1.1
```

Perintah terakhir hanya meminta keputusan routing lokal, bukan mengirim ping ke alamat itu. Baca `dev` (interface), `src` (alamat sumber), dan `via` bila ada.

Contoh ilustrasi: alamat 192.168.1.20/24 dan gateway 192.168.1.1. Pada subnet /24 ini, 192.168.1.0 adalah alamat jaringan dan 192.168.1.255 broadcast; alamat host umumnya .1–.254. Ini contoh, bukan hasil laptop Erlangga.

**Obrolan:** jika Wi-Fi dan USB aktif bersama, dari mana kamu tahu jalur yang benar-benar dipilih? Nama interface atau urutan ikon jaringan saja belum membuktikannya.

Cleanup: tidak ada; semua perintah hanya membaca keadaan.

## 5. Sesi alamat — Kenapa IP dan MAC sama-sama ada?

**Tujuan:** membedakan alamat jaringan dan alamat link lokal.

IP digunakan untuk pengiriman antarnetwork. MAC digunakan pada link lokal; bukan identitas global yang pasti tetap. DHCP lazimnya membagikan konfigurasi IPv4. ARP mencari MAC tetangga IPv4; IPv6 memakai NDP.

```bash
ip neighbour
ip -6 address
ip -6 route
```

Bila ingin melihat satu tetangga muncul, ping gateway sendiri sebanyak tiga kali. Ganti IP contoh dengan gateway hasil sesi pertama:
```bash
ping -c 3 192.168.1.1
ip neighbour
```

Cache tetangga bukan daftar lengkap semua perangkat router. Tidak muncul atau tidak menjawab ping bukan bukti perangkat mati. Router/firewall dapat mengabaikan ICMP.

**Obrolan:** mengapa perangkat di internet tidak muncul satu per satu di tabel ARP laptop?

Cleanup: ping berhenti sendiri. Tidak perlu menghapus cache.

## 6. Sesi DNS dan port — Browser sebenarnya menghubungi apa?

**Tujuan:** membedakan nama domain, IP, koneksi aktif, dan layanan yang menunggu.

```bash
dig example.com A
dig example.com AAAA
ss -tun
ss -lnt
```

- `dig`: meminta alamat IPv4/IPv6 lewat resolver yang dikonfigurasi. Browser bisa memakai resolver/DoH berbeda.
- `ss -tun`: socket TCP/UDP dengan alamat numerik.
- `ss -lnt`: TCP yang sedang listening, termasuk alamat bind.
- Bila perlu mengenali proses milik sendiri: `ss -tunp`; beberapa detail proses memerlukan izin tambahan.

Buka satu situs di browser, lalu amati ulang. Koneksi dapat cepat hilang, dipakai bersama, atau berjalan sebagai QUIC di UDP/443. Tidak setiap halaman menghasilkan koneksi TCP baru.

Listening di 127.0.0.1 hanya untuk loopback IPv4. 0.0.0.0 berarti semua alamat IPv4 lokal, tetapi firewall dan jalur jaringan tetap menentukan akses dari luar. IPv6 perlu diperiksa tersendiri.

**Obrolan:** apakah port 443 pada alamat tujuan berarti port 443 laptopmu juga sedang menerima koneksi masuk? Tidak; peran endpoint dan port sumber/tujuan berbeda.

Cleanup: tutup tab percobaan bila selesai.

## 7. Sesi capture — Melihat percakapan jaringan

**Tujuan:** membaca sumber, tujuan, protokol, waktu, dan panjang satu paket.

Ganti NAMA_INTERFACE dengan interface aktif hasil sesi pertama. Dari folder repository:
```bash
sudo tcpdump -i NAMA_INTERFACE -nn -s 0 -c 200 -w .local-labs/sesi-01.pcap
```

`-nn` mencegah resolusi nama/port, `-s 0` merekam paket penuh, `-c 200` membatasi jumlah paket. Di terminal lain jalankan `dig example.com A` atau ping gateway sendiri. Tekan **Ctrl+C** bila paket belum mencapai 200; file tetap dapat dibuka.

Buka file lewat Wireshark → File → Open. Bila tidak bisa dibaca karena pemilik file root:
```bash
sudo chown "$USER" .local-labs/sesi-01.pcap
```

Display filter untuk dicoba satu per satu:

| Filter | Yang dicari |
|---|---|
| `arp` | Pertanyaan/jawaban alamat link IPv4 |
| `icmp || icmpv6` | Pesan kontrol dan ping |
| `dns` | DNS yang dikenali dissector, bukan seluruh DNS terenkripsi |
| `tcp.flags.syn == 1` | Awal pembentukan koneksi TCP |
| `tls || quic` | Trafik yang dikenali sebagai TLS/QUIC |
| `ip.addr == 192.168.1.20` | Trafik IPv4 alamat contoh; ganti sesuai hasil |
| `tcp.port == 443 || udp.port == 443` | Trafik pada port 443, bukan bukti isi aplikasi |

Capture filter diterapkan saat merekam; display filter hanya menyaring tampilan sesudah paket tersedia. Statistik **Conversations**, **Endpoints**, dan **I/O Graphs** membantu melihat pasangan komunikasi dan aktivitas per waktu.

**Obrolan:** ketika download dimulai, apakah jumlah/ukuran paket berubah? Capture yang kehilangan paket atau dibatasi filter tidak sama dengan meter tagihan ISP.

Cleanup: hentikan capture dengan Ctrl+C. Hapus file lokal lewat pengelola berkas bila tidak diperlukan.

## 8. Sesi perangkat lain — Tiga cara, tiga hasil berbeda

**Tujuan:** memilih titik pengamatan sesuai pertanyaan.

### A. Mengamati udara Wi-Fi

AX210 mendengarkan kanal router, HP membuat aktivitas. Dapatkan frame Wi-Fi dan pola aktivitas yang tertangkap. Lanjutkan bagian 9. Ini jalan yang paling dekat dengan rasa penasaran awal.

### B. Mengamati koneksi IP HP

Untuk IP/port HP secara langsung, capture harus berada di jalur trafiknya, atau frame Wi-Fi harus berhasil didekripsi. Pilihan sesi lanjutan:
- Fitur capture resmi router, jika tersedia.
- Fedora menjadi gateway/AP lab untuk HP dengan koneksi upstream terpisah. Perlu mengecek kemampuan AP, konfigurasi forwarding/NAT, dan firewall terlebih dahulu; belum diaktifkan oleh modul ini.
- Capture udara WPA2-Personal dengan password sendiri dan handshake lengkap yang sesuai sesi. Sambungkan ulang HP sendiri secara manual saat capture berjalan, bukan memutus perangkat lain. WPA3-Personal tidak cukup hanya password dan capture handshake; membutuhkan material kunci sesi yang sesuai.

Dekripsi Wi-Fi yang berhasil tetap tidak menghapus TLS pada HTTPS. Tidak perlu mengubah keamanan router utama hanya untuk percobaan.

### C. Memeriksa layanan HP sendiri

Scan bukan monitor mode. Saat Fedora terhubung normal ke LAN dan IP HP sudah diketahui dari pengaturan HP:
```bash
nmap -sT -Pn -p 80,443,8000,8080 IP_HP_SENDIRI
```

Ganti placeholder dahulu. Ini mengirim koneksi aktif ke **empat port satu perangkat sendiri**, bukan memindai seluruh subnet. Hasil:
- `open`: ada layanan menerima koneksi.
- `closed`: target terjangkau tetapi port tidak menerima koneksi.
- `filtered`: probe terhalang/tidak cukup bukti menentukan terbuka atau tertutup.

HP bisa tidak membuka keempat port; itu hasil yang sah. Client isolation atau firewall dapat membatasi hasil. Tidak ada port terbuka bukan berarti HP tidak sedang internetan.

**Obrolan:** pertanyaan mana yang dijawab capture, dan mana yang dijawab scan? Cleanup: proses berhenti sendiri, Ctrl+C bila ingin membatalkan.

## 9. Eksperimen Wi-Fi — AX210 sebagai pengamat

**Tujuan:** membuktikan apa yang benar-benar dapat ditangkap pada setup sendiri.

Linux iwlwifi mendokumentasikan monitor mode dan mencantumkan AX210 sebagai perangkat didukung. **Monitor mode bukan jaminan injection.** Pernyataan sebelumnya bahwa injection AX210 pasti berjalan perlu dikoreksi: belum ada hasil uji pada laptop Erlangga. Kernel baru saja tidak membuktikannya.

### 9.1 Cek sebelum mengubah apa pun

```bash
lspci -nnk
iw dev
iw list
iw reg get
nmcli -f IN-USE,SSID,BSSID,CHAN,FREQ device wifi list
```

Cari kartu Intel dan driver yang digunakan; pada `iw list` cari `monitor` di Supported interface modes. Catat nama interface, BSSID router sendiri, frekuensi/kanal, dan profil koneksi:
```bash
nmcli connection show --active
```

Jika monitor tidak tercantum, berhenti dan periksa output. Jangan mengubah regulatory domain ke negara lain atau memaksa kanal yang dinonaktifkan.

### 9.2 Capture pasif singkat

Tahap ini memutus koneksi Wi-Fi normal AX210. Simpan panduan dan blok pemulihan terlebih dahulu; jalankan dari terminal lokal, bukan SSH melalui Wi-Fi tersebut.

Masuk Bash, lalu **ubah nilai contoh** berdasarkan hasil pemeriksaan. Frekuensi 2412 hanya contoh kanal 1 pada 2,4 GHz:
```bash
bash
WIFI_IF="wlo1"
WIFI_FREQ="2412"
sudo nmcli device set "$WIFI_IF" managed no
sudo ip link set "$WIFI_IF" down
sudo iw dev "$WIFI_IF" set type monitor
sudo ip link set "$WIFI_IF" up
sudo iw dev "$WIFI_IF" set freq "$WIFI_FREQ"
iw dev "$WIFI_IF" info
sudo tcpdump -i "$WIFI_IF" -nn -s 0 -c 300 -w .local-labs/wifi-monitor.pcap
```

Jalankan **per baris**. Bila satu langkah gagal, jangan lanjut capture; lakukan pemulihan. Pengaturan frekuensi dasar belum menjamin seluruh frame kanal lebar/PHY terbaru dapat didekode. Mulai dari kanal yang benar-benar digunakan router; tidak perlu memaksa pindah band.

Saat capture, biarkan HP terhubung ke Wi-Fi rumah, diam beberapa detik, lalu buka satu situs. Hentikan dengan Ctrl+C. Setelah itu pulihkan koneksi:

```bash
sudo ip link set "$WIFI_IF" down
sudo iw dev "$WIFI_IF" set type managed
sudo ip link set "$WIFI_IF" up
sudo nmcli device set "$WIFI_IF" managed yes
nmcli connection show
nmcli connection up "NAMA_PROFIL_WIFI"
exit
```

Ganti nama profil sesuai catatan. Jika terminal tertutup, buka Bash dan isi ulang WIFI_IF dengan nama interface aktual sebelum pemulihan. Jika pemulihan gagal, simpan error dan periksa bersama AI; jangan menghapus profil jaringan atau mematikan layanan jaringan secara global.

Buka capture sebagai pengguna biasa; gunakan chown seperti sesi 7 bila perlu. Filter tampilan `wlan.bssid == aa:bb:cc:dd:ee:ff` dengan BSSID router sendiri, atau `wlan.addr == aa:bb:cc:dd:ee:ff` dengan MAC Wi-Fi HP pada jaringan itu. MAC privat HP dapat berbeda antar-SSID.

Amati:
- Frame beacon dan identitas AP yang ditangkap.
- Frame data, alamat link, waktu, dan panjang.
- Status protected; sinyal/radiotap bila tersedia.
- Perubahan aktivitas, tanpa menyimpulkan aplikasi/website tertentu hanya dari ukuran paket.

Filter tampilan tidak menghapus frame tetangga dari file asli. Jangan bagikan capture mentah.

### 9.3 Jika hasilnya kosong atau terbatas

Periksa kanal/BSSID, band, kemampuan driver menangkap format frame, jarak, izin capture, dan apakah HP benar memakai Wi-Fi tersebut. Monitor yang aktif tidak menjamin setiap frame udara berhasil diterima. Jangan menganggap filter kosong sebagai bukti HP tidak mengakses internet.

Injection ditunda sebagai eksperimen opsional terpisah: catat kernel/firmware, gunakan AP lab berizin, pilih uji terbatas, dan verifikasi transmisi dengan penerima independen. Modul dasar ini tidak perlu deauthentication, password cracking, atau injection untuk mencapai tujuan.

## 10. Routing, NAT, dan tunnel sebagai penghubung konsep

Sesudah melihat paket, hubungkan temuan dengan gambaran ini:
- Router memilih jalur antarjaringan; default route adalah jalur cadangan ketika tidak ada rute lebih spesifik.
- NAT IPv4 lazimnya mengubah alamat/port saat keluar. ISP biasanya melihat alamat sisi WAN, bukan tabel IP privat rumah. IPv6 bisa berbeda dan tidak selalu memakai NAT.
- Wi-Fi AP dan router memiliki peran berbeda meskipun berada dalam satu perangkat.
- NAT/bridge Kali VM memberi konektivitas IP; akses radio perlu mekanisme lain seperti USB Wi-Fi passthrough atau PCI passthrough yang sesuai.
- Cloudflare Tunnel membuat koneksi keluar dari connector; port lokal 8000/8080 tidak otomatis menjadi port publik domain. Mengamati domain publik tidak sama dengan memeriksa port lokal.
- Firewall dapat membatasi akses walaupun service listening. Jangan mematikannya untuk “mempermudah” diagnosis.

**Percobaan berikutnya** dipilih dari kendala nyata: DNS gagal, rute salah, port tidak listening, atau firewall memblokir. Selesaikan satu penyebab per sesi.

## Referensi resmi

- [Linux Wireless: iwlwifi dan perangkat Intel](https://wireless.docs.kernel.org/en/latest/en/users/drivers/iwlwifi.html)
- [Wireshark: capture WLAN](https://wiki.wireshark.org/CaptureSetup/WLAN)
- [Wireshark: dekripsi 802.11](https://wiki.wireshark.org/HowToDecrypt802.11)
- [Wireshark User’s Guide](https://www.wireshark.org/docs/wsug_html/)
- [NetworkManager: nmcli](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [Nmap: makna status port](https://nmap.org/book/man-port-scanning-basics.html)

**Batas validasi:** panduan disusun dengan rujukan dokumentasi; perintah jaringan, paket Fedora, capture AX210, dan injection belum diuji pada laptop Erlangga. Nama interface, profil, alamat, frekuensi, dan versi wajib mengikuti hasil perangkat aktual.

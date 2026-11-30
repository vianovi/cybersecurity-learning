# Modul 01 — Basic Networking

## Sesi 1 — Laptopku internetan lewat mana?

[Beranda](README.md) · [Progres](PROGRESS.md)

Wi-Fi sudah tersambung, tetapi laptop juga punya koneksi lain. Internetnya sebenarnya lewat mana? Kita akan mengenali **alamat laptop dan jalur keluarnya**.

## Bekal sebentar

**Interface** adalah penghubung jaringan di laptop, misalnya Wi-Fi atau Ethernet. **IP** adalah alamat pada jaringan itu. **Gateway** merupakan penghubung menuju jaringan lain, biasanya router rumah.

Bayangkan laptop sebagai rumah dengan beberapa pintu. Memiliki dua pintu tidak berarti setiap kiriman keluar lewat keduanya. Sistem memilih jalur sesuai tujuan dan pengaturan jaringan.

## Coba di Fedora

```bash
ip -br address
ip route
```

Perintah pertama menampilkan alamat secara ringkas; `-br` berarti *brief*. Perintah kedua menampilkan rute IPv4. Keduanya hanya membaca pengaturan, tidak mengubah koneksi atau membutuhkan sudo.

## Cara membaca hasil

Contoh berikut **ilustrasi**, bukan hasil laptopmu:

```text
wlo1 UP 192.168.1.20/24
default via 192.168.1.1 dev wlo1 proto dhcp metric 600
```

| Bagian | Maknanya |
|---|---|
| `wlo1` | Nama interface, dalam contoh ini Wi-Fi |
| `192.168.1.20/24` | IP laptop dan ukuran subnet; /24 bukan nomor port |
| `default` | Rute untuk tujuan yang tidak memiliki rute lebih spesifik |
| `via 192.168.1.1` | Gateway yang menjadi perantara |
| `dev wlo1` | Interface yang dipakai rute ini |

Dari contoh ini, rute default menunjuk router **192.168.1.1 melalui wlo1**. Nama dan alamat di laptopmu boleh berbeda. Baris lain belum perlu dibahas semuanya.

## Tahu nggak?

**Tersambung ke Wi-Fi belum membuktikan internet sedang lewat Wi-Fi.** VPN atau koneksi lain bisa mengubah jalurnya. Bahkan rute yang tersedia belum menjamin internet benar-benar bisa diakses.

Jika ada beberapa rute atau kamu penasaran tentang satu tujuan:

```bash
ip route get 1.1.1.1
```

Ini menanyakan keputusan routing lokal untuk alamat tersebut, **tanpa mengirim paket ke sana**. Lihat `dev` untuk interface, `src` untuk IP sumber, dan `via` jika ada. Hasilnya berlaku untuk tujuan/kondisi pemeriksaan itu, bukan jaminan semua aplikasi memakai jalur sama.

## Kalau hasilmu berbeda

- Ada `lo` dan `127.0.0.1`? Itu jalur laptop berkomunikasi dengan dirinya sendiri.
- Banyak interface? Docker, VM, atau VPN bisa menambah interface virtual.
- Tidak ada baris `default`? Periksa apakah koneksi sudah aktif. Ini belum membuktikan tidak ada jalur lain, misalnya IPv6 atau tabel routing lain.
- Muncul `Network is unreachable` saat `route get`? Tidak ditemukan rute untuk pemeriksaan tersebut; jangan langsung mengubah konfigurasi.

Sesi ini cukup ketika kamu bisa menunjuk **alamat laptop, interface, dan gateway jika ada** dari hasilmu. Tak perlu menghafal semua kolom.

**Opsional:** kalau ada bagian yang membingungkan, kirim bagian hasil itu ke AI untuk dibahas.

📖 [Masih penasaran tentang /24, metric, atau dua koneksi aktif?](referensi/NETWORKING.md#pendalaman-sesi-pertama)

## Sesi 2 — Kenapa situs tidak bisa diakses? (checkpoint aktif)

- DNS (Domain Name System): nama domain menjadi IP; `dig` untuk melihat jawaban DNS.
- TCP (Transmission Control Protocol): koneksi andal; SYN → SYN-ACK → ACK. `nc` menguji koneksi port.
- TLS (Transport Layer Security): enkripsi dan autentikasi server; SNI (Server Name Indication) menyatakan nama host pada ClientHello konvensional.
- HTTP (Hypertext Transfer Protocol): 301 berarti redirect; `curl` membantu membedakan tahapan koneksi. HTTPS melalui TCP umumnya memakai port 443; HTTP/3 berbeda.
- Filtering: DNS, IP, port, SNI, HTTP; DPI (Deep Packet Inspection); DROP vs REJECT.

**Temuan praktik:** server awal merespons 301; domain tujuan berhasil resolve, tetapi koneksi TCP 443 timeout. Penyebab belum terbukti; TLS belum terkonfirmasi. Jangan menyimpulkan ISP hanya dari timeout.

**Berikutnya:** packet capture trafik sendiri di lab dengan tcpdump; amati SYN, SYN-ACK, ACK dan retransmisi. Bahas hasil dan singkatan melalui sesi AI. Setelah itu: Wireshark, routing/traceroute, nftables dan pengujian filtering di lab berizin.

Catatan ini adalah ringkasan percakapan, bukan tutorial lengkap atau tanda seluruh materi dikuasai.

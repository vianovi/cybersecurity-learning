# Roadmap menuju Ethical Hacking

[Beranda](README.md) · [Modul aktif](MODUL-01-BASIC-NETWORKING.md)

Urutan ini menjadi arah belajar, bukan tenggat atau ujian hafalan. Mulai dari networking karena itulah rasa penasaran Silvia saat ini.

| Fase | Yang dipelajari | Hasil yang dituju |
|---|---|---|
| **1. Basic networking — aktif** | Interface, IP/subnet, gateway, DHCP, ARP/NDP, DNS, routing, NAT, TCP/UDP, port, capture, Wi-Fi, TLS | Bisa mengikuti perjalanan koneksi dan membedakan informasi terlihat/tidak terlihat |
| 2. Sistem dan layanan web | Proses Linux, permission, service, socket, firewall, log, HTTP, TLS, reverse proxy, container, tunnel | Bisa menjelaskan bagaimana layanan menerima koneksi dan mengapa bisa/tidak bisa dijangkau |
| 3. Keamanan website | Scope, autentikasi, otorisasi, session, validasi input, SQLi/XSS, pengujian dan perbaikan | Bisa menguji lab web sendiri, menjelaskan dampak, memperbaiki, lalu menguji ulang |

Fase 2–3 belum dibuat menjadi materi. SPMB menjadi calon lab setelah dasar terkait siap; domain Cloudflare bukan target uji infrastruktur penyedianya.

## Urutan fase 1

1. **Peta jaringan:** dari laptop/HP sampai router dan internet.
2. **Alamat dan tetangga:** IPv4, CIDR, DHCP, MAC, ARP; pengantar IPv6/NDP.
3. **Jalur paket:** default route, NAT, routing VM, firewall.
4. **Nama menjadi tujuan:** DNS dan batas pengamatan domain.
5. **Percakapan aplikasi:** TCP/UDP, koneksi, listening port, proses.
6. **Membaca paket:** capture dan display filter, timing, ukuran, tujuan.
7. **Wi-Fi rumah:** frame 802.11, kanal, BSSID, monitor mode AX210.
8. **Apa yang diketahui pengamat:** perbedaan endpoint, udara Wi-Fi, router, ISP; WPA, TLS, DNS terenkripsi, VPN.
9. **Pengamatan perangkat lain:** satu HP sendiri, memilih titik capture yang benar, membedakan pengamatan pasif dan scan aktif.

Praktik Wi-Fi boleh dicoba lebih awal sesudah dasar interface dan titik pengamatan dipahami. Injection merupakan eksperimen opsional sesudah capture pasif; bukan syarat lulus networking.

## Tanda siap ke fase berikutnya

Lewat percakapan/praktik, Silvia mulai bisa menerangkan penyebab koneksi gagal, membedakan IP/MAC/port, membaca satu alur paket, dan tahu batas bukti sebuah capture. AI menilai dari hasil nyata tanpa memberi tugas laporan wajib.

Langkah belajar pertama tercatat di [PROGRESS.md](PROGRESS.md).

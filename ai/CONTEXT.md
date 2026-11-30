# Konteks Terkini

Diperbarui 30 November 2026, Asia/Jakarta. Baca [AGENTS.md](../AGENTS.md).

- Fokus: basic networking → Linux/layanan web → keamanan website.
- Sesi aktif: [diagnosis DNS/TCP](../MODUL-01-BASIC-NETWORKING.md#sesi-2--kenapa-situs-tidak-bisa-diakses-checkpoint-aktif).
- Lingkungan dilaporkan: Fedora KDE 44, AX210, HP/router rumah, Kali VM; versi aktual belum diperiksa.
- Bukti: pengguna menjalankan curl (HTTP 301, koneksi awal berhasil), dig (IP ditemukan), nc (TCP 443 timeout); openssl dilaporkan error tanpa detail. Lokasi filtering belum terbukti.
- Teori dibahas: DNS, TCP handshake, TLS, SNI, HTTP, DPI, DROP/REJECT. Penguasaan belum dikonfirmasi.
- Posisi sebelumnya: IP/interface/gateway belum dipraktikkan secara terkonfirmasi; kembali bila diperlukan.
- Langkah berikutnya: satu packet capture TCP pada trafik lab sendiri dengan tcpdump; identifikasi interface dan amati flag. Belum ada capture aktual.
- Materi mendalam melalui percakapan AI; repo menyimpan ringkasan dan checkpoint. Riwayat: [jurnal](LEARNING_LOG.md).

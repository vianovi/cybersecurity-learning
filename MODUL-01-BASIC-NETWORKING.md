# 🔎 Laptopku internetan lewat mana?

[Beranda](README.md) · [Progres](PROGRESS.md)

Saat Wi-Fi dan koneksi lain sama-sama aktif, laptop sebenarnya memilih yang mana?

**Yang kita cari:** alamat laptop dan jalur keluar menuju internet.

## Coba di Fedora

Buka terminal, lalu jalankan:

```bash
ip -br address
ip route
```

Perintah ini hanya membaca keadaan jaringan, tidak mengubah pengaturan. Belum perlu memasang aplikasi tambahan.

## Lihat bagian ini

| Di hasil perintah | Artinya |
|---|---|
| Nama seperti `wlo1` | Interface: pintu koneksi jaringan |
| Alamat seperti `192.168.1.20/24` | IP laptop beserta ukuran subnet |
| Baris `default via ... dev ...` | Jalur default: lewat gateway dan interface mana |

Nama dan alamat di atas hanya contoh. Jika ada beberapa jalur default, kita baca bersama sebelum menyimpulkan jalur yang dipilih.

**Kirim hasilnya ke AI, lalu kita kupas sedikit-sedikit.** Cukup sampai sini dulu.

Belum di laptop? Bayangkan interface sebagai pintu dan gateway sebagai penghubung ke jaringan lain. Nanti kita lihat pintu mana yang dipakai.

---

[Panduan teknis lengkap](referensi/NETWORKING.md) tersedia kalau butuh detail; tidak perlu dibaca sebelum mencoba sesi ini.

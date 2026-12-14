# SIP UKM Poliwangi · Mahasiswa

Aplikasi Flutter berbahasa Indonesia berdasarkan alur mahasiswa pada proyek Laravel SIP UKM. Proyek memakai data demo lokal. Data pengajuan dan registrasi selama demo akan kembali ke kondisi awal saat proses aplikasi dihentikan atau halaman web dimuat ulang.

## Menjalankan proyek

1. Ekstrak ZIP dan buka folder `sip_ukm_mahasiswa` di VS Code.
2. Buka terminal pada folder yang berisi `pubspec.yaml`.
3. Dengan Flutter SDK terpasang, jalankan perintah berikut.

```powershell
flutter pub get
flutter run -d chrome
```

Untuk mencoba di Android, nyalakan emulator atau hubungkan perangkat yang sudah mengaktifkan USB debugging. Jalankan `flutter devices`, lalu `flutter run -d <device-id>`.

## Akun demo

Pada halaman masuk, pilih **Isi akun demo** lalu **Masuk**. Akun demo memakai email `mahasiswa@example.com` dan kata sandi `Demo1234`.

## Alur yang bisa dicoba

| Alur | Cara mencoba |
| --- | --- |
| Katalog UKM | Pilih **UKM**, cari Geniwangi, buka detail, lalu lihat daftar divisi dan kegiatan. |
| Pengajuan anggota | Dari detail **UKM Geniwangi**, pilih **Ajukan keanggotaan**, isi alasan minimal 10 karakter, lalu kirim. Statusnya muncul sebagai **Menunggu tinjauan** di riwayat pengajuan. |
| Pendaftaran kegiatan | Buka **Workshop Tari Banyuwangi** dari tab **Kegiatan**, pilih **Daftar kegiatan** dan konfirmasi. Tampilan berubah menjadi **Terdaftar** dan kuota berkurang satu. |
| Pembatalan | Buka kegiatan tadi, pilih **Batalkan pendaftaran**, lalu konfirmasi. Kuota kembali bertambah. Pendaftaran yang sudah memiliki tiket mengikuti aturan Laravel dan tidak menyediakan aksi batal. |
| Tiket & presensi | Dari tab **Tiket**, buka tiket demo **Pelatihan Dasar Pecinta Alam** untuk melihat QR dan kode tiket. **Pelatihan Pertolongan Pertama** menunjukkan contoh status **Hadir**. Tiket baru menunggu penerbitan oleh pengurus. |
| Profil | Pilih **Akun** untuk melihat nama, NIM dan email demo, membuka riwayat pengajuan, atau keluar. |

## Struktur kode

- `lib/main.dart` memuat aplikasi, navigasi dan beranda.
- `lib/screens/` memuat tampilan akun, kegiatan, katalog UKM dan tiket.
- `lib/demo_data.dart` memuat model data dan aturan simulasi. Bagian ini menjadi titik penggantian sumber data ketika kontrak REST API tersedia.
- `lib/ui.dart` memuat tema dan komponen antarmuka yang dipakai bersama.

Proyek Flutter berdiri sendiri. Login, pengajuan, registrasi, tiket dan presensi pada paket ini adalah simulasi. Logo Poliwangi berasal dari aset proyek Laravel yang diberikan.

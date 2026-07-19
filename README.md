# AetherX

Kernel manager dan performance tweak untuk Android. Aplikasi ini membantu mengatur performa perangkat secara langsung, mulai dari governor CPU, refresh rate, mode game, sampai manajemen aplikasi latar belakang, tanpa root (lewat ADB) maupun dengan akses root penuh.

> **Proprietary software, bukan open source.**
> Kode sumber ini dipublikasikan untuk keperluan build dan CI/CD pribadi. Dilarang menyalin, mendistribusikan ulang, memodifikasi, atau menggunakan sebagian maupun seluruh kode ini tanpa izin tertulis dari pemilik. Lihat bagian Lisensi di bawah.

---

## Tentang

AetherX dibuat untuk pengguna yang ingin mengoptimalkan performa Android mereka tanpa harus root perangkat, sekaligus tetap menyediakan fitur tuning yang lebih dalam untuk pengguna yang sudah root. Aplikasi ini didistribusikan lewat sideload, bukan lewat Google Play Store, sehingga update dan instalasinya dilakukan manual oleh pengguna.

Aplikasi terhubung ke database Firebase/Firestore untuk menyimpan data pengguna, status lisensi, dan status membership. Seluruh proses penerbitan lisensi, aktivasi, serta pengelolaan akun pengguna dikontrol penuh lewat bot Telegram khusus admin, tanpa perlu panel web terpisah.

## Fitur Utama

Akses privilese tanpa root lewat ADB tertanam (wireless debugging bawaan Android), atau lewat akses root penuh menggunakan Magisk, KernelSU, maupun APatch.

Tweak sistem yang tersedia untuk semua metode akses meliputi pengaturan DPI, resolusi layar, kecepatan pointer, refresh rate paksa, dan mode game yang otomatis mengaktifkan Do Not Disturb.

Tweak tambahan khusus akses root meliputi pengaturan governor CPU, swappiness memori, mode performa GPU, penggantian I/O scheduler, perbesaran heap VM, serta menonaktifkan Doze/App Standby selama sesi bermain.

Fitur Game Profile memungkinkan tweak diterapkan dan direset secara otomatis sesuai game yang sedang dibuka, tanpa perlu diatur manual setiap kali.

App Manager tersedia untuk membekukan (freeze) dan mengaktifkan kembali aplikasi pihak ketiga, menghentikan paksa aplikasi yang berjalan, serta membersihkan cache aplikasi tertentu.

Kernel Manager dan Build.prop Editor disediakan khusus untuk pengguna dengan akses root penuh, memungkinkan pengaturan yang lebih mendalam pada level sistem.

Sistem lisensi dan membership terintegrasi penuh dengan Firebase, dikelola dan dipantau lewat bot Telegram.

## Teknologi

Aplikasi ini dibangun menggunakan Kotlin dengan Jetpack Compose dan Material3 sebagai basis antarmukanya. Backend data, lisensi, dan membership memakai Firebase beserta Firestore. Koneksi ADB tertanam memakai library libadb-android, sedangkan akses root memakai libsu. Proses build dan rilis dijalankan lewat GitHub Actions.

## Status

Proyek ini dalam pengembangan aktif. Perubahan dan pembaruan terbaru dapat dilihat lewat riwayat commit pada repositori ini.

## Lisensi

Seluruh hak cipta dilindungi. Repositori ini tidak berlisensi open source dan tidak ada lisensi yang diberikan kepada pihak lain. Kode disediakan hanya untuk keperluan development dan CI/CD milik pemilik proyek. Tidak ada izin untuk menggunakan, menyalin, memodifikasi, mendistribusikan ulang, atau membuat karya turunan dari kode ini tanpa persetujuan tertulis dari pemilik.

&copy; AetherX. All rights reserved.

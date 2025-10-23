# 🚀 Tips & Trik: Agar Library Cepat Diterima di Arduino Library Manager

Contoh nyata:  
📚 [MPU6050_VibrationRMS](https://github.com/IFTAHULYUSRO/MPU6050_VIBRATIONRMS)  
🧑‍💻 Author: **Iftahul Yusro**  
⏱️ Waktu disetujui: kurang dari 24 jam sejak pull request dibuat!

---

## 🧭 1. Siapkan Struktur Repositori yang Benar
Pastikan struktur folder library kamu sesuai dengan standar Arduino agar bisa terbaca otomatis oleh Library Manager.

YourLibrary/
├── examples/
│ └── ExampleCode.ino
├── src/
│ ├── YourLibrary.cpp
│ └── YourLibrary.h
├── library.properties
├── README.md
└── LICENSE


### Catatan:
- Folder utama tidak boleh mengandung spasi.  
- File `.cpp` dan `.h` harus berada di dalam folder `src/`.  
- Folder `examples/` wajib berisi contoh `.ino` yang bisa dikompilasi.

---

## 🧾 2. Isi File `library.properties` dengan Lengkap
Isi semua metadata dengan benar dan konsisten. Contohnya:

```ini
name=MPU6050_VibrationRMS
version=1.0.0
author=Iftahul Yusro
maintainer=Iftahul Yusro <iftahulyusro@gmail.com>
sentence=Calculate vibration velocity RMS (mm/s) from MPU6050 accelerometer data.
paragraph=This library provides a simple interface to measure vibration levels using MPU6050, including RMS calculation and basic filtering, compatible with ISO 10816 vibration severity standards.
category=Sensors
url=https://github.com/IFTAHULYUSRO/MPU6050_VIBRATIONRMS
architectures=*
license=MIT
```
## 💡 Tips

- **Periksa struktur folder** sebelum submit, pastikan sesuai standar Arduino.
- **Isi metadata dengan teliti** di `library.properties`, jangan ada yang terlewat.
- **Gunakan nama repo dan library yang konsisten** (tanpa spasi).
- **Uji library** dengan contoh `.ino` agar bebas error.
- **Pilih lisensi terbuka** seperti MIT atau Apache 2.0.
- **Jangan ubah struktur repo** selama PR masih aktif.
- **Buat dokumentasi sederhana** di README, sertakan contoh penggunaan.
- **Tambahkan badge** untuk memperjelas status library dan lisensi.
- **Sebarkan ke komunitas** agar library cepat dikenal dan digunakan.
- **Tunggu verifikasi bot Arduino** sebelum melakukan update besar.

Dengan mengikuti tips di atas, proses pengajuan library akan lebih lancar dan cepat diterima!

1. **url**= harus menunjuk ke repository GitHub publik kamu.
2. **version**= harus sama dengan tag rilis GitHub.
3. **sentence**= harus ringkas (≤ 80 karakter).
4. **paragraph**= boleh lebih panjang untuk deskripsi teknis.

## 🏷️ 3. Buat Release Tag di GitHub

Tanpa release tag, bot Arduino akan menolak PR-mu dengan pesan:

❌ ERROR: The repository has no tags.

**Cara membuat release**:
1. Masuk ke tab Releases di repo kamu.
2. Klik “Draft a new release”.

Isi:
- Tag version: v1.0.0 (harus sama dengan library.properties)
- Release title: v1.0.0 Initial release
- Klik Publish release.

Setelah itu GitHub akan otomatis menandai commit kamu sebagai versi stabil.

## 🔗 4. Tambahkan ke arduino/library-registry

Untuk mengajukan library kamu agar tampil di Arduino IDE Library Manager:

- Fork repo resmi: ``arduino/library-registry``
- Buka file: ``libraries.txt``
- Tambahkan baris terakhir seperti ini:
``
https://github.com/IFTAHULYUSRO/MPU6050_VIBRATIONRMS
``
- Commit dan buat Pull Request (PR) ke arduino/library-registry.

**✳️ Pastikan repo kamu publik dan memiliki release sebelum membuat PR**.

## 🤖 5. Tunggu Verifikasi dari Bot Arduino

Setelah PR dikirim:

- Bot akan otomatis memeriksa struktur dan metadata library kamu.
- Jika ada kesalahan, bot akan menulis komentar otomatis berisi pesan error.
- Jika tidak ada komentar dari bot dan muncul label ``✅ Verified``, berarti semua sudah benar!

Contoh pesan error umum:

``ERROR: The repository has no tags.
ERROR: Cannot find library.properties file.
``

## ✅ 6. Library Diterima & Tampil di Arduino IDE

Setelah diverifikasi, library kamu akan otomatis muncul di Library Manager dalam waktu 1–2 hari.

**Langkah pengecekan:**

1. Buka Arduino IDE → Library Manager
2. Ketik nama library kamu di kolom pencarian
3. Jika muncul dan bisa diinstall — SELAMAT! 🎉

Contoh hasil:
``
MPU6050_VibrationRMS by Iftahul Yusro  Version 1.0.0  Installed``

## 🧠 7. Tips Tambahan agar Proses Lebih Lancar
**💬 Sebelum Submit**
- Uji dulu library dengan contoh .ino untuk memastikan tidak ada error.
- Gunakan lisensi terbuka seperti MIT atau Apache 2.0.
- Pastikan nama repo dan nama library sama persis (tanpa spasi).

**⚙️ Setelah Submit**

- Jangan ubah struktur repo atau hapus file selama PR masih aktif.
- Kalau perlu update, tunggu hingga PR pertama diterima, lalu buat versi baru (v1.0.1, dst).

**📢 Untuk Berbagi ke Komunitas**

- Buat dokumentasi sederhana di README dengan contoh penggunaan.
- Tambahkan badge seperti ini:

[![Arduino Library](https://img.shields.io/badge/Arduino-Library-blue)](https://www.arduino.cc/en/guide/libraries)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)


Sebarkan di forum Arduino, GitHub Discussions, atau media sosial agar banyak yang terbantu.

## 📷 8. Contoh Visual

Beberapa tampilan yang bisa kamu sertakan di repo dokumentasi ini:

- PR Terverifikasi
![PR Terverifikasi](img/verif.png)

- Library Muncul di Library Manager Hari Berikutnya
![Library Manager](img/mpu6050arduinolibrary.png)

## 🎯 Kesimpulan

Mengajukan library ke Arduino Library Manager sebenarnya mudah — asal:

- Struktur folder benar
- `library.properties` lengkap
- Ada release `tag`
- PR dibuat dengan link GitHub yang valid
- Tunggu hasil verifikasi bot Arduino
- Jika semua dilakukan dengan benar, hasilnya bisa secepat ini:

**⏰ Kurang dari 24 jam, library diterima dan langsung muncul di Library Manager!**
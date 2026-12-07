# Aplikasi Android: Manasik Haji & Umrah

Penyusun: Abu Nu'aim Assuyuti

Aplikasi ini menampilkan kitab elektronik Manasik Haji & Umrah dan berjalan
sepenuhnya tanpa internet. Semua isi dan font ada di dalam aplikasi.

## Cara termudah: APK otomatis lewat GitHub (tanpa Android Studio)

1. Buat akun gratis di github.com, lalu masuk.
2. Klik tombol + di kanan atas > New repository. Isi nama, misalnya
   manasik-app, pilih Public, lalu klik Create repository.
3. Klik tautan "uploading an existing file". Buka folder ManasikApp hasil
   ekstrak, pilih SEMUA isinya (Ctrl+A), lalu seret ke halaman GitHub.
   Klik Commit changes dan tunggu sampai selesai.
4. Pastikan file .github/workflows/build-apk.yml ikut terunggah. Folder
   berawalan titik kadang tersembunyi. Jika tidak ada: klik Add file >
   Create new file, ketik nama  .github/workflows/build-apk.yml , tempel isi
   file tersebut, lalu Commit changes.
5. Buka tab Actions. Proses "Buat APK Manasik" berjalan sendiri (sekitar
   5–10 menit) sampai muncul tanda centang hijau.
6. Buka halaman utama repository > bagian Releases di sebelah kanan > klik
   versi terbaru > unduh Manasik-Haji-Umrah.apk. Tautan ini bisa langsung
   dibuka dari HP dan dibagikan ke jamaah.

Setiap kali file diperbarui dan diunggah ulang, APK versi baru dibuat
otomatis.

## Cara lain: membangun APK dengan Android Studio (sekitar 15–30 menit)

1. Pasang Android Studio (gratis) dari developer.android.com/studio.
2. Ekstrak file ZIP ini, lalu di Android Studio pilih File > Open dan pilih
   folder ManasikApp.
3. Tunggu proses "Gradle sync" selesai (pertama kali akan mengunduh komponen;
   butuh internet).
4. Pilih menu Build > Build App Bundle(s) / APK(s) > Build APK(s).
5. Setelah selesai, klik "locate". File APK ada di:
   app/build/outputs/apk/debug/app-debug.apk
6. Kirim file APK itu ke HP (WhatsApp, kabel USB, Google Drive), buka, dan
   izinkan "Instal dari sumber tidak dikenal".

Untuk menerbitkan di Google Play Store, gunakan Build > Generate Signed App
Bundle (butuh akun Google Play Developer).

## Memakai font KFGQPC Hafs Uthmanic Script

Salin file font ke folder app/src/main/assets/fonts/ dengan nama
`kfgqpc-hafs.ttf` (atau `kfgqpc-hafs.otf`), lalu bangun ulang APK.
Jika file itu tidak ada, teks Arab otomatis memakai font Amiri.

## Memperbarui isi kitab

Isi kitab ada di app/src/main/assets/index.html. Ganti file itu dengan versi
baru, naikkan versionCode dan versionName di app/build.gradle, lalu bangun
ulang APK.

## Mengganti nama atau ikon

- Nama aplikasi: app/src/main/res/values/strings.xml
- ID aplikasi (wajib unik bila terbit di Play Store): applicationId di
  app/build.gradle
- Ikon: app/src/main/res/drawable/ic_fg.xml

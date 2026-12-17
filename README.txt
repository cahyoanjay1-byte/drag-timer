DRAG TIMER V2 — PROJECT ANDROID (SOURCE)

Status:
- Ini adalah project/source Android, BUKAN file APK yang sudah jadi.
- Lingkungan pembuatan saat ini tidak menyediakan Android SDK/Gradle untuk mengompilasi APK.
- Target perangkat: Android 8+; diuji untuk rancangan Redmi Note 10S / Android 12.

Fitur prototipe:
- GPS internal HP melalui Android LocationManager.
- Tombol START mengaktifkan GPS dan masuk status READY.
- Timer mulai otomatis setelah terdeteksi bergerak.
- Menghentikan dan menyimpan hasil saat jarak akumulasi mencapai 603 m.
- Pengujian baru harus dimulai dengan tombol START.
- Menyimpan hasil terakhir secara lokal.

Penting:
- Ini prototipe awal, belum setara RaceBox dan belum tervalidasi untuk pengukuran resmi.
- Kecepatan pembaruan GPS dipengaruhi perangkat; permintaan 200 ms tidak menjamin 5 Hz.
- Jarak saat ini dihitung dari akumulasi segmen GPS yang lolos filter. Perlu pengujian dan kalibrasi di lintasan.
- Aplikasi perlu izin lokasi presisi dan GPS aktif.
- Untuk penggunaan nyata di motor, pasang HP dengan kokoh dan jangan mengoperasikan aplikasi saat berkendara.

Membangun APK:
1. Buka project ini di Android Studio pada komputer.
2. Tunggu Gradle Sync.
3. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK debug biasanya ada di app/build/outputs/apk/debug/app-debug.apk.

Untuk membuat APK lewat GitHub Actions, project ini perlu diunggah ke repository GitHub dan workflow Android build ditambahkan.

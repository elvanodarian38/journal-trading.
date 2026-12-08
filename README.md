# Journal Trading

Aplikasi journal trading (Capacitor). APK dibuat otomatis oleh GitHub Actions.

- Mengubah aplikasi: edit `www/index.html`, lalu commit. Build berjalan otomatis di tab Actions.
- `debug.keystore`: kunci tanda tangan tetap untuk APK debug, supaya APK baru menimpa versi lama tanpa menghapus data. Jangan dipakai untuk rilis Play Store.
- `native/MainActivity.java`: dibutuhkan plugin login Google (izin Drive dan Sheets). Dicopy otomatis oleh workflow.
  Kalau ID aplikasi di `capacitor.config.json` diubah, ubah juga baris `package` di file ini dan path di workflow.
- Jangan simpan kunci rahasia lain di repository ini.

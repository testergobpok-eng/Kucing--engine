# Kucing Engine — Android source project

Proyek ini berisi kode sumber Android untuk:
- Halaman utama dengan tombol **Luncurkan** dan **Nonaktifkan**.
- Izin Android `Tampil di atas aplikasi lain`.
- Panel mengambang yang dapat dipindahkan.
- Slider Elo 100–2000 (kelipatan 50).
- Pilihan mode Fixed dan Continuous.

## Penting
Ini adalah **prototipe UI dan overlay**, belum merupakan mesin catur yang berfungsi.
Stockfish/NNUE belum disertakan dan nilai Elo saat ini hanya mengubah tampilan pengaturan,
belum membatasi kekuatan engine. Tidak ada analisis posisi atau rekomendasi langkah aktif.

## Cara membuka dan membuat APK
1. Ekstrak ZIP.
2. Buka folder `KucingEngine` melalui Android Studio.
3. Tunggu Gradle Sync selesai.
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK hasil build biasanya ada di `app/build/outputs/apk/debug/app-debug.apk`.

Perlu Android Studio dan Android SDK untuk membangun APK. Pada peluncuran pertama,
Android akan meminta izin tampil di atas aplikasi lain. Berikan izin jika ingin memakai
panel mengambang. Kamu bisa mematikannya dengan tombol Nonaktifkan atau tombol di panel.

## Identitas
Nama aplikasi: Kucing Engine
Package: `com.kucingengine.app`

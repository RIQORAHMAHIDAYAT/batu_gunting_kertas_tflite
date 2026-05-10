# Batu Gunting Kertas TFLite

Aplikasi Flutter untuk permainan Batu Gunting Kertas (Rock Paper Scissors) dengan menggunakan teknologi **TensorFlow Lite** untuk mendeteksi dan mengenali gesture tangan secara real-time.

## Deskripsi Proyek

Proyek ini memanfaatkan model machine learning yang sudah dilatih (pre-trained model) TensorFlow Lite untuk:
- Mendeteksi gesture tangan pengguna melalui kamera
- Mengklasifikasikan gesture sebagai Batu, Gunting, atau Kertas
- Bermain game secara interaktif dengan sistem yang cerdas

## Fitur Utama

- **Deteksi Real-time**: Mendeteksi gesture tangan menggunakan kamera perangkat
- **Integrasi TFLite**: Menggunakan model TensorFlow Lite untuk inferensi yang cepat dan efisien
- **Game Mode**: Bermain Batu Gunting Kertas melawan komputer
- **Image Picker**: Mendukung pemilihan gambar dari galeri untuk testing
- **Cross-platform**: Tersedia untuk Android dan iOS

## Teknologi yang Digunakan

- **Framework**: Flutter
- **Machine Learning**: TensorFlow Lite (TFLite)
- **Camera**: `camera` plugin untuk akses kamera device
- **Image Processing**: `image_picker` untuk pemilihan gambar
- **TFLite Integration**: `tflite_flutter` package

## Struktur Proyek

```
lib/
  main.dart              # Entry point aplikasi
  pages/                 # Halaman-halaman UI
  services/              # Service untuk TFLite dan logika game

assets/
  ml/
    model.tflite         # Model machine learning TensorFlow Lite
    labels.txt           # Label klasifikasi (Batu, Gunting, Kertas)
```

## Model TFLite

Proyek ini menggunakan model TensorFlow Lite yang sudah dilatih untuk mengenali 3 kelas gesture:
- **Batu (Rock)**: Kepalan tangan tertutup
- **Gunting (Scissors)**: Jari telunjuk dan jari tengah terbuka
- **Kertas (Paper)**: Semua jari terbuka

File model tersimpan di `assets/ml/model.tflite` dengan label di `assets/ml/labels.txt`

## Cara Menggunakan

### Prerequisites
- Flutter SDK (versi terbaru)
- Android SDK / Xcode untuk iOS
- Package tflite_flutter terinstal

### Instalasi

1. Clone repository ini
2. Jalankan perintah untuk mendapatkan dependencies:
   ```bash
   flutter pub get
   ```

3. Jalankan aplikasi:
   ```bash
   flutter run
   ```

### Cara Bermain

1. Buka aplikasi
2. Izinkan akses kamera
3. Arahkan tangan ke kamera
4. Aplikasi akan mendeteksi gesture (Batu, Gunting, atau Kertas)
5. Komputer akan memberikan respons
6. Lihat hasil pertandingan di layar

## Troubleshooting

Jika mengalami masalah dengan TFLite:
- Pastikan model (`model.tflite`) dan label file sudah ada di folder `assets/ml/`
- Periksa permission kamera di setting device
- Pastikan flutter pub get sudah dijalankan
- Coba bersihkan build dengan `flutter clean` sebelum rebuild

## Resources Tambahan

- [TensorFlow Lite Documentation](https://www.tensorflow.org/lite)
- [Flutter Camera Plugin](https://pub.dev/packages/camera)
- [TFLite Flutter Package](https://pub.dev/packages/tflite_flutter)
- [Flutter Documentation](https://docs.flutter.dev/)

## Lisensi

Proyek ini dibuat untuk keperluan akademik.

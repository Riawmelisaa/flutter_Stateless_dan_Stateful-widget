# Flutter Stateless & Stateful Widget

Aplikasi Flutter sederhana untuk mempelajari perbedaan **StatelessWidget** dan **StatefulWidget**. Aplikasi ini dijalankan di perangkat Android (CPH2325, Android 12).

## Deskripsi

Aplikasi menampilkan dua widget pada satu layar:

- **Heading** (`StatelessWidget`): teks "Hello world!" tebal yang tampilannya tetap.
- **BiggerText** (`StatefulWidget`): teks "Teks ini bisa diperbesar" dengan tombol **Perbesar**. Saat tombol ditekan, `setState()` mengubah ukuran teks dari 16 menjadi 32.

## Tampilan Aplikasi

### Sebelum tombol "Perbesar" ditekan

![Tampilan awal](screenshots/tampilan_awal.png)

Teks berukuran normal (16).

### Sesudah tombol "Perbesar" ditekan

![Tampilan setelah diperbesar](screenshots/tampilan_setelah.png)

Teks "Teks ini bisa diperbesar" berubah menjadi ukuran 32, sedangkan "Hello world!" tidak berubah karena merupakan StatelessWidget.

## Perbedaan Stateless dan Stateful

| | StatelessWidget | StatefulWidget |
|---|---|---|
| State | Tetap (immutable) | Bisa berubah |
| Interaksi | Terbatas | Dinamis |
| Update tampilan | Tidak ada | Lewat `setState()` |

## Kode Utama (`lib/main.dart`)

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const Scaffold(
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Heading(text: "Hello world!"),
              SizedBox(height: 24),
              BiggerText(text: "Teks ini bisa diperbesar"),
            ],
          ),
        ),
      ),
    );
  }
}

// STATELESS: tampilan statis
class Heading extends StatelessWidget {
  final String text;

  const Heading({Key? key, required this.text}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Text(
      text,
      style: const TextStyle(fontSize: 24.0, fontWeight: FontWeight.bold),
    );
  }
}

// STATEFUL: tampilan bisa berubah lewat setState()
class BiggerText extends StatefulWidget {
  final String text;

  const BiggerText({Key? key, required this.text}) : super(key: key);

  @override
  State<BiggerText> createState() => _BiggerTextState();
}

class _BiggerTextState extends State<BiggerText> {
  double _textSize = 16.0;

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        Text(widget.text, style: TextStyle(fontSize: _textSize)),
        ElevatedButton(
          child: const Text("Perbesar"),
          onPressed: () {
            setState(() {
              _textSize = 32.0;
            });
          },
        ),
      ],
    );
  }
}
```

## Cara Menjalankan

1. Pastikan Flutter SDK terpasang dan `flutter doctor` tidak bermasalah untuk Android.
2. Sambungkan HP Android dengan USB debugging aktif.
3. Cek perangkat:
   ```
   flutter devices
   ```
4. Jalankan aplikasi:
   ```
   flutter run -d <nama_atau_id_device>
   ```
5. Untuk membuat APK:
   ```
   flutter build apk
   ```
   Hasilnya ada di `build\app\outputs\flutter-apk\app-release.apk`.

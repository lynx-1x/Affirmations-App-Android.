NAMA	: ANDIKA KURNIAWAN YULIANTO
PRODI	: TI 5

	
Affirmations App 

Aplikasi Android sederhana yang menampilkan daftar afirmasi positif yang dapat di-scroll, dibangun menggunakan Jetpack Compose.

Deskripsi

Affirmations App adalah aplikasi mobile Android yang menampilkan 10 kartu afirmasi motivasi. Setiap kartu berisi gambar inspiratif dan teks afirmasi yang dapat di-scroll secara vertikal menggunakan `LazyColumn`. Aplikasi ini merupakan implementasi dari codelab "Membuat Daftar yang Dapat Di-scroll" dari Android Developers.

Teknologi

- **Bahasa**: Kotlin
- **UI Framework**: Jetpack Compose
- **Komponen Utama**: `LazyColumn`, `Card`, `Image`, `Text`
- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 35

## Struktur Proyek

```
app/src/main/
├── java/com/example/affirmations/
│   ├── MainActivity.kt          # Entry point + Composable UI
│   ├── data/
│   │   └── Datasource.kt        # Sumber data afirmasi
│   ├── model/
│   │   └── Affirmation.kt       # Data class
│   └── ui/theme/
│       ├── Color.kt
│       └── Theme.kt
└── res/
    ├── drawable/                 # Gambar (image1.jpg - image10.jpg)
    └── values/
        └── strings.xml           # Teks afirmasi
```

Demo

https://drive.google.com/file/d/17C0hpLlnAtioYsr9r0JV7HVBgBOMaYx3/view?usp=drivesdk

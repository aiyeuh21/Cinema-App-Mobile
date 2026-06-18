# 🎬 Cinema App Mobile

Aplikasi mobile berbasis Flutter yang menampilkan daftar film populer menggunakan data lokal berbentuk JSON. Pengguna dapat melihat informasi film seperti poster, judul, rating, tanggal rilis, serta membuka halaman detail untuk melihat informasi lengkap setiap film.

## 📱 Tampilan Fitur

### Home Page

Menampilkan daftar film menggunakan `ListView.builder` yang berisi:

- Poster Film
- Judul Film
- Rating Film
- Tanggal Rilis

### Detail Page

Menampilkan informasi lengkap film:

- Poster Film
- Judul Film
- Rating
- Tanggal Rilis
- Deskripsi Film (Overview)

---

## 🛠 Teknologi yang Digunakan

- Flutter
- Dart
- Material Design
- ListView.builder
- Navigator
- JSON Local Data

---

## 📂 Struktur Project

```text
lib/
│
├── data.dart
├── main.dart
│
└── pages/
    └── movie_detail_page.dart
```

---

## 🚀 Cara Menjalankan Project

### Clone Repository

```bash
git clone https://github.com/aiyeuh21/Cinema-App-Mobile.git
```

### Masuk ke Folder Project

```bash
cd Cinema-App-Mobile
```

### Install Dependency

```bash
flutter pub get
```

### Jalankan Aplikasi

```bash
flutter run
```

---

## 📋 Implementasi ListView.builder

```dart
ListView.builder(
  itemCount: Data.movieList['results'].length,
  itemBuilder: (context, i) {
    var data = Data.movieList['results'];

    return _cardItem(
      context,
      data[i],
    );
  },
)
```

Widget tersebut digunakan untuk menampilkan data film secara dinamis berdasarkan jumlah data yang terdapat pada array `results`.

---

## 🎯 Tujuan Pengembangan

Project ini dibuat untuk mempelajari:

- Widget Flutter
- Layout Mobile Application
- Navigasi Antar Halaman
- Penggunaan ListView.builder
- Pengolahan Data JSON
- State Management Dasar Flutter

---

## 👨‍💻 Developer

**Fakhri Andika**

Mata Kuliah Pemrograman Mobile

---

## 📄 License

Project ini dibuat untuk keperluan pembelajaran dan pengembangan aplikasi mobile menggunakan Flutter.

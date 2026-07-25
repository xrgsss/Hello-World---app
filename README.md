# 📱 Hello World — Aplikasi Pemrograman Mobile Android

Aplikasi Android interaktif yang dibangun menggunakan **Kotlin** dan **Jetpack Compose** (Material Design 3). Project ini dirancang sebagai materi pembelajaran dasar Pemrograman Mobile Android, mencakup pembuatan UI deklaratif, *state management*, serta animasi UI.

---

## 📸 Demo & Screenshot Aplikasi

Berikut adalah tampilan antarmuka dan hasil interaksi pada aplikasi:

| 1️⃣ Tampilan Input (Form Awal) | 2️⃣ Tampilan Respons (Sapaan Interaktif) |
| :---------------------------: | :-------------------------------------: |
| ![Tampilan Form Awal](./screenshot%20apk/1.png) | ![Tampilan Hasil Sapaan](./screenshot%20apk/2.png) |

> **Keterangan:**
> - **Gambar 1:** Halaman awal aplikasi berisi judul, deskripsi, form input nama (`OutlinedTextField`), serta tombol "Sapa Aku!" yang otomatis dinonaktifkan saat input kosong.
> - **Gambar 2:** Tampilan setelah pengguna memasukkan nama dan mengklik tombol. Card sapaan muncul secara otomatis dengan animasi transisi yang mulus (*Fade In* + *Slide In*).

---

## 📚 Isi Materi & Konsep yang Dipelajari

Project ini menerapkan berbagai modul dan konsep utama dalam pengembangan aplikasi Android modern:

### 1. 🎨 Declarative UI dengan Jetpack Compose
Membuat tampilan antarmuka secara penuh menggunakan fungsi Kotlin beranotasi `@Composable` tanpa menggunakan file XML layout tradisional.
```kotlin
@Composable
fun GreetingScreen() {
    // Membangun antarmuka secara deklaratif
}
```

### 2. ⚡ State Management (`remember` & `mutableStateOf`)
Mengelola data reaktif pada UI. State mendeteksi perubahan input teks dan status klik tombol, lalu memperbarui antarmuka secara otomatis (*recomposition*).
- `name`: Menyimpan teks input nama dari pengguna.
- `isGreeted`: Menyimpan status *boolean* untuk menampilkan pesan sapaan.
```kotlin
var name by remember { mutableStateOf("") }
var isGreeted by remember { mutableStateOf(false) }
```

### 3. 📦 Material Design 3 Components
Menggunakan komponen standar Material 3 yang modern dan responsif:
- **`Card`**: Wadah bergaya elevasi dan sudut tumpul (*RoundedCornerShape*) untuk membungkus form dan hasil sapaan.
- **`OutlinedTextField`**: Input field dengan label dan placeholder interaktif.
- **`Button`**: Tombol aksi dengan validasi kondisi (`enabled = name.isNotBlank()`).
- **`Icon` & `Text`**: Menampilkan ikon profil dan tata letak tipografi yang konsisten.

### 4. ✨ Animasi Transisi (`AnimatedVisibility`)
Memberikan pengalaman pengguna yang dinamis melalui animasi saat komponen sapaan muncul di layar.
```kotlin
AnimatedVisibility(
    visible = isGreeted && name.isNotBlank(),
    enter = fadeIn() + slideInVertically()
) {
    // Card Hasil Sapaan
}
```

---

## 🗂 Struktur File & Proyek

```
Hello World - app/
├── screenshot apk/
│   ├── 1.png                        ← Screenshot form input awal
│   └── 2.png                        ← Screenshot pesan sapaan
├── app/
│   ├── src/main/
│   │   ├── java/com/example/helloworld/
│   │   │   ├── MainActivity.kt      ← Activity utama (Entry point)
│   │   │   └── ui/
│   │   │       ├── GreetingScreen.kt ← Komponen UI & logika utama
│   │   │       └── theme/           ← Setup Tema, Warna, & Tipografi Material 3
│   │   │           ├── Color.kt
│   │   │           ├── Theme.kt
│   │   │           └── Type.kt
│   │   └── AndroidManifest.xml      ← Manifest konfigurasi aplikasi
│   └── build.gradle.kts             ← Konfigurasi dependencies module app
├── gradle/                          ← Wrappers & version catalog
├── build.gradle.kts                 ← Konfigurasi build tingkat project
└── README.md                        ← Dokumentasi project
```

---

## 🚀 Cara Menjalankan Project

### Prasyarat System & Tools
- **Android Studio** (Flamingo / Hedgehog / Ladybug atau versi terbaru)
- **JDK 11** atau **JDK 17**
- **Android SDK** (API 34/35)

### Langkah-Langkah Running:
1. Clone atau download repositori proyek ini.
2. Buka **Android Studio**, lalu pilih **Open** dan arahkan ke folder `Hello World - app`.
3. Biarkan Android Studio menyelesaikan proses **Gradle Sync**.
4. Jalankan Virtual Device (Emulator) melalui **Device Manager** (disarankan API 33+).
5. Klik tombol **Run** ▶️ (`Shift + F10`) untuk memasang dan menjalankan aplikasi.

---

## 🛠 Tech Stack

- **Bahasa:** [Kotlin](https://kotlinlang.org/)
- **UI Framework:** [Jetpack Compose](https://developer.android.com/jetpack/compose)
- **Design System:** Material Design 3
- **IDE:** Android Studio
- **Build System:** Gradle (Kotlin DSL)

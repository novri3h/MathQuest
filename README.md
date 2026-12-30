# 🧮 MathQuest — Petualangan Matematika Interaktif

<img width="958" height="485" alt="Screenshot 2026-12-30 210223" src="https://github.com/user-attachments/assets/810b9580-2d93-4d67-b31a-561241547d72" />


> Aplikasi kuis matematika adaptif untuk SD, SMP, dan SMA dengan sistem XP, streak, bonus soal, dan 9 penghargaan (badges). Soal dihasilkan secara dinamis dengan langkah penyelesaian lengkap.

🔗 **Live Demo:** https://novri3h.github.io/MathQuest/
📦 **Repo:** https://github.com/novri3h/MathQuest

## 📌 Tentang Proyek

**MathQuest** adalah web app edukasi matematika yang mengubah latihan soal menjadi "petualangan" bergaya gamifikasi. Setiap soal **dihasilkan secara otomatis** (bukan bank soal statis) sesuai jenjang, materi, dan tingkat kesulitan yang dipilih siswa. Setelah menjawab, siswa langsung mendapat **umpan balik + langkah penyelesaian** sehingga bisa belajar dari kesalahan.

- **Judul:** MathQuest
- **Tagline:** *Petualangan Matematika Interaktif 🚀*
- **Dipersiapkan oleh:** Tri Hartono · Sekolah MERDEKA
- **Target:** Siswa SD (Kelas 1–6), SMP (Kelas 7–9), SMA (Kelas 10–12)
- **Prinsip:** Belajar sambil bermain, soal tak terbatas, penjelasan langkah demi langkah.

## 🧭 Alur Aplikasi (5 Layar)

Splash → Jenjang → Materi → Pengaturan → Kuis → Hasil


### 🎬 Layar Splash (Pembuka)
- Emoji animasi: 🧮
- Judul: **MathQuest** (gradient indigo → pink → amber)
- Tagline: *Petualangan Matematika Interaktif 🚀*
- Info guru & sekolah (dari `CONFIG`):
  - 👨‍🏫 Nama Guru: **Tri Hartono**
  - 🏫 Nama Sekolah: **MERDEKA**
- Tombol utama: **🚀 MULAI PETUALANGAN**
- Latar: gradient animasi pelangi (rainbow) dengan efek blob dekoratif

### 🎓 Layar Pilih Jenjang
Tiga kartu jenjang dengan warna khas:

| Jenjang | Emoji | Warna Latar | Keterangan |
|---|---|---|---|
| 🌱 **SD** | 🌱 | Hijau (`#d1fae5`) | Kelas 1 – 6 |
| 🚀 **SMP** | 🚀 | Biru (`#dbeafe`) | Kelas 7 – 9 |
| 🏆 **SMA** | 🏆 | Ungu (`#ede9fe`) | Kelas 10 – 12 |

Header menampilkan:
- 🧮 Logo + judul **MathQuest**
- Badge XP: `⭐ 0 XP`
- Badge Level: `Lv 1`
- Tombol: **🏆 Pencapaian Saya** (modal badges)

### 📚 Layar Pilih Materi
Grid kartu materi sesuai jenjang yang dipilih.

#### 🌱 SD — 3 Materi
| ID | Emoji | Nama | Deskripsi |
|---|---|---|---|
| `addsub` | ➕ | Penjumlahan & Pengurangan | Operasi dasar bilangan |
| `muldiv` | ✖️ | Perkalian & Pembagian | Operasi perkalian dan pembagian |
| `fraction` | 🔢 | Pecahan & Desimal | Konsep pecahan dan desimal |

#### 🚀 SMP — 3 Materi
| ID | Emoji | Nama | Deskripsi |
|---|---|---|---|
| `algebra` | 📈 | Persamaan Linear | Persamaan & pertidaksamaan |
| `geometry2d` | 📐 | Bangun Datar | Luas & keliling bangun datar |
| `geometry3d` | 📦 | Bangun Ruang | Volume bangun ruang |

#### 🏆 SMA — 3 Materi
| ID | Emoji | Nama | Deskripsi |
|---|---|---|---|
| `pythagoras` | 📏 | Teorema Pythagoras | Segitiga siku-siku |
| `quadratic` | 📊 | Persamaan Kuadrat | Fungsi kuadrat & akar |
| `trigonometry` | 📐 | Trigonometri | Sin, cos, tan |

### ⚙️ Layar Pengaturan Kuis
Tiga grup pengaturan dengan tombol pilihan (chip):

| Pengaturan | Opsi | Default |
|---|---|---|
| ⚡ **Tingkat Kesulitan** | 🟢 Mudah · 🟡 Sedang · 🔴 Sulit | Mudah |
| 📝 **Jumlah Soal** | 5 · 10 · 15 · 20 | 15 |
| ⏱️ **Durasi per Soal** | 30s · 60s · 90s · 120s | 60 detik |

Tombol aksi: **🚀 MULAI KUIS**

### 📝 Layar Kuis (Quiz)

#### Header Kuis
- Judul materi + subjudul "Soal X dari Y"
- Skor real-time: `Skor: 0`

#### Panel Atas (3 Indikator)
| Indikator | Ikon | Fungsi |
|---|---|---|
| **Timer** | ⏱️ | Hitung mundur per soal (merah < 5s, kuning < 15s) |
| **Streak** | 🔥 | Muncul saat streak ≥ 2 (contoh: `3 streak`) |
| **Progress Bar** | 🌈 | Gradient hijau → biru → ungu |

#### Kartu Soal
- Badge nomor soal: `Soal 1 dari 15`
- Badge tipe: 📝 Pilihan Ganda / 🔢 Jawaban Angka
- Badge ⭐ Bonus (soal ke-5 & ke-10 pada kuis 10+ soal)
- Teks soal dengan **HTML bold** untuk angka penting
- Ilustrasi emoji (opsional, animasi bounce)

#### Tipe Jawaban
1. **Pilihan Ganda (MC)** — 4 opsi (A/B/C/D), klik untuk menjawab
2. **Jawaban Angka (Numeric)** — input number + tombol ✓, bisa Enter

#### Umpan Balik (Feedback)
Setelah menjawab, tampil:
- ✅ **Benar** — hijau, pesan "🎉 Benar! Hebat!" atau "🎉 BENAR! Bonus +2 poin!"
- ❌ **Salah** — merah, pesan "😔 Kurang Tepat" + jawaban benar
- ⏰ **Waktu Habis** — kuning, pesan "⏰ Waktu Habis!" + jawaban benar
- **📖 Langkah Penyelesaian** — box dengan nomor langkah (1, 2, 3...)

#### Navigasi
- Tombol: **Soal Berikutnya →** atau **🏆 Lihat Hasil** (soal terakhir)
- Tombol keluar: konfirmasi "Yakin ingin keluar dari kuis?"

### 🏆 Layar Hasil (Result)

#### Kartu Hasil Utama
- Emoji besar (🏆/🌟/👍/💪/📚) sesuai persentase
- Judul: **SEMPURNA!** / **HEBAT!** / **BAGUS!** / **LUMAYAN!** / **SEMANGAT!**
- Pesan motivasi
- Skor besar: `12/15 (80%)` dalam badge amber
- Info guru & sekolah

#### Statistik (6 Kartu)
| Stat | Ikon | Warna |
|---|---|---|
| ✓ Benar | Hijau | `#10b981` |
| ✗ Salah | Merah | `#ef4444` |
| ⏰ Habis Waktu | Kuning | `#d97706` |
| ⏱️ Waktu Total | Biru | `#3b82f6` |
| 🔥 Streak Tertinggi | Pink | `#ec4899` |
| ⭐ XP Diperoleh | Amber | `#f59e0b` |

#### Tombol Aksi
- 🔄 Ulangi Kuis
- ⚙️ Ubah Pengaturan
- 🏠 Ganti Jenjang/Materi

#### 📝 Rekap & Pembahasan
Daftar semua soal dengan:
- Nomor soal + badge ⭐ (jika bonus)
- Status: ✓ Benar / ✗ Salah / ⏰ Waktu Habis
- Teks soal
- Jawaban kamu (dicoret jika salah) + jawaban benar
- **Langkah penyelesaian** lengkap

## 🎨 Sistem Gamifikasi

### ⭐ Sistem XP
| Aksi | XP |
|---|---|
| Jawaban benar | +10 XP |
| Bonus benar (soal ke-5/10) | +20 XP (2×) |
| Skor 100% | +50 XP bonus |
| Streak ≥ 5 | +20 XP bonus |
| Streak ≥ 10 | +50 XP bonus |

### 🏆 9 Penghargaan (Badges)

| Emoji | Nama | Syarat | Status |
|---|---|---|---|
| 🎯 | **Pemula** | Selesaikan 1 kuis | 🔓 |
| 🔥 | **Rajin** | Selesaikan 5 kuis | 🔓 |
| 💎 | **Tekun** | Selesaikan 10 kuis | 🔓 |
| 💯 | **Sempurna** | Nilai 100% | 🔓 |
| ⭐ | **Bintang** | 100 XP | 🔓 |
| 🌟 | **Super** | 500 XP | 🔓 |
| 👑 | **Master** | 1000 XP | 🔓 |
| 🔥 | **Berturut** | Streak 5 benar | 🔓 |
| ⚡ | **Kilat** | Streak 10 benar | 🔓 |

> Badge terkunci: abu-abu + grayscale. Badge terbuka: gradient amber + centang ✓.
> Notifikasi popup saat mendapat badge baru: "🏆 Penghargaan Baru! Selamat!"

### 🔥 Sistem Streak
- Streak bertambah +1 setiap jawaban benar berturut-turut
- Streak reset ke 0 saat salah / waktu habis
- Streak ≥ 2: tampil di header kuis
- Streak tertinggi disimpan di `localStorage`

### ⭐ Soal Bonus
- Soal ke-5 dan ke-10 (pada kuis ≥ 10 soal) otomatis jadi **Soal Bonus**
- Ditandai banner gradient amber-pink: "⭐ SOAL BONUS ⭐ — Jawab benar untuk mendapatkan 2x poin!"
- Badge ⭐ di nomor soal dan rekap

## 🧠 Generator Soal (9 Materi)

Semua soal **dihasilkan secara dinamis** oleh 9 fungsi generator:

| Generator | Jenjang | Tipe | Contoh Soal |
|---|---|---|---|
| `genAddSub` | SD | MC | `Berapakah 23 + 45?` |
| `genMulDiv` | SD | MC | `Berapakah 12 × 8?` |
| `genFraction` | SD | MC | `Berapakah 1/2 + 1/4?` |
| `genAlgebra` | SMP | MC | `Tentukan x: 2x + 5 = 15` |
| `genGeometry2D` | SMP | MC | Luas/keliling persegi, segitiga, lingkaran |
| `genGeometry3D` | SMP | MC | Volume kubus, balok, tabung, bola |
| `genPythagoras` | SMA | MC | Sisi miring / sisi siku-siku dari triple Pythagoras |
| `genQuadratic` | SMA | MC | Akar persamaan kuadrat (faktorisasi) |
| `genTrigonometry` | SMA | Numeric | Nilai sin/cos/tan sudut istimewa (0°–150°) |

### Fitur Generator
- **Tingkat kesulitan** memengaruhi rentang angka:
  - Mudah: angka kecil (1–10)
  - Sedang: angka menengah (1–50)
  - Sulit: angka besar (1–100)
- **Opsi pilihan ganda** dibuat otomatis dengan distraktor cerdas (jawaban ± random)
- **Langkah penyelesaian** (3–5 langkah) dihasilkan bersamaan dengan soal
- **Triple Pythagoras** untuk soal segitiga siku-siku (3,4,5 / 5,12,13 / dst.)
- **Sudut istimewa** trigonometri: 0°, 30°, 45°, 60°, 90°, 120°, 135°, 150°
- **Toleransi jawaban numerik** untuk trigonometri (3 desimal)

## 🎨 Desain UI/UX

### Palet Warna
| Elemen | Warna |
|---|---|
| Background | Gradient `indigo-100` → `purple-50` → `pink-100` |
| Splash | Gradient animasi `#6366f1` → `#8b5cf6` → `#ec4899` |
| Primer | Indigo `#6366f1` |
| Sukses | Emerald `#10b981` |
| Bahaya | Red `#ef4444` |
| Peringatan | Amber `#f59e0b` |
| Pink | `#ec4899` |

### Tipografi
- Font: **Plus Jakarta Sans** (400, 600, 700, 800) via Fontsource CDN
- Heading: 800 (extra bold)
- Body: 600 (semibold)

### Animasi (CSS Keyframes)
| Animasi | Penggunaan |
|---|---|
| `fadeIn` | Transisi layar |
| `pop` | Kartu hasil |
| `bounce` | Emoji judul & hasil |
| `float` | Emoji jenjang |
| `shake` | Input salah |
| `glow` | Banner bonus |
| `confetti-fall` | Efek confetti saat skor tinggi |
| `timer-pulse` | Timer < 15 detik |
| `rainbow` | Latar splash |

### Efek Khusus
- **Confetti** 80 partikel warna-warni saat skor 100% atau ≥ 80%
- **Achievement popup** slide dari atas saat dapat badge baru
- **Vignette** & blob dekoratif di splash screen

## 🛠️ Tech Stack

- **HTML5** (single-page app, multi-screen via class `.active`)
- **Tailwind CSS** (via CDN) + custom CSS (animasi, layout)
- **Plus Jakarta Sans** (font via Fontsource CDN)
- **JavaScript ES6+** (vanilla, tanpa framework)
- **Penyimpanan:** `localStorage` untuk XP, badges, total kuis, skor sempurna, streak tertinggi
- **Hosting:** GitHub Pages (single-file `index.html`)


## 🚀 Cara Menggunakan

1. Buka https://novri3h.github.io/MathQuest/
2. Klik **🚀 MULAI PETUALANGAN**
3. Pilih **jenjang** (SD / SMP / SMA)
4. Pilih **materi** (3 pilihan per jenjang)
5. Atur **tingkat kesulitan**, **jumlah soal**, dan **durasi per soal**
6. Klik **🚀 MULAI KUIS**
7. Jawab soal sebelum waktu habis — perhatikan streak & soal bonus!
8. Lihat **hasil + pembahasan** di akhir
9. Kumpulkan XP dan buka **9 penghargaan**

## 🎯 Target Pengguna

- 👨‍🎓 Siswa SD–SMA yang ingin latihan matematika interaktif
- 👩‍🏫 Guru sebagai media kuis di kelas (bisa ubah `CONFIG` untuk nama guru & sekolah)
- 👨‍👩‍👧 Orang tua untuk mendampingi belajar di rumah


## MIT License
[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
  

## ⚙️ Kustomisasi untuk Guru

Guru dapat menyesuaikan aplikasi dengan mengedit bagian `CONFIG` dan `MATERI_CONFIG` di source code:

```javascript
const CONFIG = {
  guru: 'Tri Hartono',      // Ubah nama guru
  sekolah: 'MERDEKA'         // Ubah nama sekolah
};

const MATERI_CONFIG = {
  sd: [ /* tambah/hapus materi SD */ ],
  smp: [ /* tambah/hapus materi SMP */ ],
  sma: [ /* tambah/hapus materi SMA */ ]
};

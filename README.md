<div align="center">

TemanraKat# ####
— Dyslexia-Friendly Interactive Learning App

**Aplikasi skrining awal dan media belajar interaktif berbasis multisensori untuk membantu anak disleksia belajar membaca, menulis, dan memahami urutan tanpa tekana-FIGMA)
[![Prototype](https://img.shields.io/badge/Interactive-Prototype-2E6F5E?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.cohttps://www.figma.com/proto/iYkASw6FdT1fqkox5KmmDq/IMK?node-id=0-1&p=f&t=BNzBEFU5ndFs3crm-0&scaling=scale-down&content-scaling=fixed&starting-point-node-id=39%3A11ROTOTYPE)
[![Accessibility](https://img.shields.io/badge/Accessibility-Dyslexia--Friendly-1E4E79?style=for-the-badge)](#desain-aksesibilitas--ergonomi-visual)
[![Status](https://img.shields.io/badge/Status-UI%2FUX%20Ready%20for%20Code-FFB703?style=for-the-badge)](#roadmap-pengembangan)

</div>

---

## Ringkasan Proyek

Metode belajar dan identifikasi disleksia konvensional umumnya terlalu padat teks (*text-heavy*) dan terasa seperti ujian formal, sehingga memicu kecemasan serta kelelahan kognTeman pada anak. **SuraKata** dirancang dengan pendekatan *User-Centered Design* dan *Structured Literacy* untuk mengubah proses skrining dan belajar menjadi aktivitas bertahap yang tenang, visual, dan didukung audio.

Repositori ini saat ini memuat aset perancangan antarmuka (UI/UX) dari Figma sebagai fondasi sebelum masuk ke tahap implementasi kode aplikasi mobile.

---

## UI Showcase

Seluruh layar dirancang dengan target sentuh (*touch target*) besar, rasio kontras ramah mata, dan kepadatan informasi rendah agar anak tetap fokus pada satu tugas dalam satu waktu.

| 1. Menu Utama | 2. Skrining Audio-Visual | 3. Modul Belajar | 4. Daftar Latihan | 5. Umpan Balik Positif |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./design/screens/01-main-menu.png" width="165" alt="Menu Utama"/> | <img src="./design/screens/02-screening-letter.png" width="165" alt="Skrining Huruf"/> | <img src="./design/screens/03-learning-module.png" width="165" alt="Modul Belajar"/> | <img src="./design/screens/04-practice-list.png" width="165" alt="Daftar Latihan"/> | <img src="./design/screens/05-gentle-feedback.png" width="165" alt="Umpan Balik"/> |
| Navigasi ringkas tanpa distraksi visual | Pengenalan huruf dengan stimulus suara | Pembelajaran bertahap & indikator progres | Sistem *unlock* latihan berjenjang | Bahasa suportif tanpa kata menghakimi |

---

## Fitur Utama

* **Screening Test Adaptif:* yaitu Evaluasi awal pada lima aspek dasar—*Membaca, Men lis, Orientasi, Urutan,* dan *Angka*—untuk memetakan profil kemampuan anak dan menyusun rekomendasi materi.
* **Bantuan Belajar Bertahap:** Penyampaian materi dari unit terkecil (huruf → suku kata → kata → makna kata) yang dilengkapi mekanisme *resume state* agar anak bisa melanjutkan belajar kapan saja.
* **Latihan Progresif (*Progressive Unlocking*):** Soal interaktif berbasis audio dan visual dengan sistem gembok berjenjang sehingga anak tidak langsung dibebani materi yang terlalu sulit.
* **Umpan Balik *Non-Punitive*:** Menghindari label negatif seperti "Salah" dan menggantinya dengan dorongan suportif ("Kurang Tepat" + opsi "Coba Lagi" atau "Review Materi") untuk menjaga kepercayaan diri anak.
* **Personalisasi Tema & Tipografi:** Kebebasan memilih warna latar pastel dan jenis huruf (*OpenDyslexic* atau *Arial*) sesuai sensitivitas visual masing-masing pengguna.

---

## Desain Aksesibilitas & Ergonomi Visual

Keputusan visual pada antarmuka ini disusun berdasarkan prinsip *Cognitive Load Theory* dan literatur aksesibilitas disleksia:

### 1. Sistem Warna (*Low-Glare Pastel Palette*)
Menghindari warna *pure white* (`#FFFFFF`) dan *pure black* (`#000000`) untuk mengurangi *visual stress* (silau) saat membaca di layar, sambil tetap menjaga rasio kontras di atas standar WCAG AAA.

| Mode Tema | Kode Hex | Fungsi |
| :--- | :--- | :--- |
| **Off White (Default)** | `#FAFAF7` | Latar belakang utama netral rendah silau |
| **Soft Cream** | `#FFF3E2` | Latar hangat untuk sesi baca durasi panjang |
| **Soft Yellow** | `#FFF7CC` | Opsi latar kuning lembut untuk pembaca tingkat dasar |
| **Soft Blue** | `#DCEEFF` | Opsi latar sejuk untuk pengguna sensitif cahaya terang |
| **Soft Pastel Green** | `#E4F5E1` | Opsi latar relaksasi & indikator keberhasilan |
| **Primary Text** | `#333333` | Teks abu-abu gelap (*dark gray*) berkejelasan tinggi |

### 2. Tipografi & Tata Letak
* **Dual Font Support:** Menyediakan **OpenDyslexic** (karakter asimetris untuk meminimalkan tertukarnya huruf cermin `b`, `d`, `p`, `q`) dan **Arial** (sans-serif standar tanpa kait).
* **Grid Pilihan 2×2 & Pemisahan Jelas:** Opsi jawaban dibuat berukuran besar dan berjarak lebar untuk mempermudah akurasi motorik anak.

---

## Struktur Repositori

Aset desain diisolasi di dalam folder `design/` agar direktori *root* tetap bersih untuk inisialisasi kode aplikasi pada fase berikutnya.

```text
surakata-app/
├── design/
│   ├── source/          # Backup file mentah Figma (.fig)
│   ├── screens/         # Ekspor layar UI beresolusi 2x (.png)
│   └── icons/           # Aset vektor mentah siap pakai (.svg)
├── docs/                # Dokumentasi riset UX, persona, & user journey
└── README.md
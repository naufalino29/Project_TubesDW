# Hiden Spots — Website Direktori Destinasi Wisata Alam Tersembunyi

**Hiden Spots** adalah website direktori destinasi wisata alam tersembunyi (*hidden gems*) di Indonesia yang menyajikan sepuluh pilihan lokasi wisata alam beserta panduan etika lingkungan **7 Prinsip Leave No Trace** dan formulir pendaftaran serta kontak perjalanan. Website ini dikembangkan sebagai Laporan Tugas Besar Desain Web (A) menggunakan **HTML5 semantik**, **CSS3 eksternal (`CSS/style.css`, `CSS/form.css`, `Readmore/CSS/style.css`)**, serta **Bootstrap 5.3.3** tanpa JavaScript eksternal, melalui tahapan perancangan **Wireframe**, **Mockup**, hingga **Implementasi Website Responsif**.

---

## Anggota Kelompok (Kelompok 13)

| No | Nama Lengkap | NPM |
| :--: | :--- | :---: |
| 1 | M. Akbar Raffael Ridho | 4525210085 |
| 2 | El-Jordan Fathi Arrizky | 4525210115 |
| 3 | Naufalino Ahmad Saputra | 4525210139 |
| 4 | Azzahra Navisha | 4525210118 |
| 5 | Delia Veris Maureta | 4525210119 |

---

## 1. Penjelasan Website

Website **Hiden Spots** terdiri dari empat bagian/halaman utama yang saling terintegrasi untuk memperkenalkan destinasi alam Indonesia sekaligus mengedukasi pengunjung agar berwisata secara bertanggung jawab:

### A. Halaman Beranda (`index.html`)
- **Navigasi Responsif (`sticky`):** Menggunakan komponen `navbar` Bootstrap 5 (`navbar-expand-lg`) yang tetap berada di bagian atas layar dengan menu *Beranda*, *Tempat*, *Cara kerja*, *Etika Alam*, dan *Kirim tempat*, serta otomatis berubah menjadi tombol *toggle* pada layar kecil.
- **Hero Section & Modal Tips:** Menampilkan judul utama (*Dismals Canyon*), kutipan cerita perjalanan, serta dua tombol aksi: **“Jelajahi tempat”** dan **“Tips sebelum berangkat”** yang memicu jendela modal berisi tiga tips keselamatan tanpa JavaScript.
- **Katalog 10 Kartu Destinasi:** Menyajikan sepuluh destinasi pilihan (*Leuwi Hejo*, *Godong Ijo*, *Stone Garden Citatah*, *Rumah Akar*, *Green Canyon*, *Danau Labuan Cermin*, *Pantai Ora*, *Danau Weekuri*, *Bukit Holbung*, dan *Hutan Kota Srengseng*) dalam grid responsif (`col-12 col-md-6 col-lg-4`), lengkap dengan foto, label lokasi dan kategori, tombol suka (ikon hati berbasis CSS `:checked`), dan tombol *Readmore*.
- **Cara Kerja, Aturan & Ajakan Kirim Tempat:** Menampilkan tiga langkah penggunaan dalam daftar berurutan (`<ol>`), daftar *“Aturan kami”* (`<ul>`), tautan ke panduan *Leave No Trace*, serta bagian *call to action* **“Punya tempat rahasia?”**.

### B. Halaman Detail Destinasi (`Readmore/*.html`)
- **Galeri Foto Interaktif:** Menyajikan sepuluh halaman detail destinasi dengan foto utama dan tiga *thumbnail* interaktif berbasis selektor CSS (`:checked`) tanpa JavaScript.
- **Informasi Lengkap Lokasi:** Memuat nama destinasi, lokasi geografis, label kategori, deskripsi tiga paragraf, **peringkat keamanan solo** (skala bintang), waktu terbaik berkunjung, daftar tips keselamatan (`<ul>`), tagar, kredit, dan informasi pengirim.

### C. Halaman Etika Alam — 7 Prinsip Leave No Trace (`leave-no-trace.html`)
- **Panduan Kelestarian Alam:** Menampilkan tujuh kartu bernomor (*1. Rencanakan dan Persiapkan Perjalanan*, *2. Gunakan Jalur dan Area Berkemah yang Tahan Lama*, *3. Kelola Sampah dengan Benar*, *4. Biarkan Alam Tetap Seperti Semula*, *5. Minimalkan Dampak Api Unggun*, *6. Hormati Satwa Liar*, dan *7. Hormati Pengunjung Lain*) dalam grid tiga kolom beserta kotak catatan penutup dan tombol kembali ke beranda.

### D. Halaman Pendaftaran & Kontak (`form.html`)
- **Formulir Pendaftaran & Validasi HTML5:** Memuat input **Nama Lengkap** (`type="text"`), **Alamat Email** (`type="email"`), **Pilih Destinasi / Topik** (`<select>` dengan opsi petunjuk yang dinonaktifkan), **Jenis Keperluan** (`<input type="radio">`), **Preferensi Layanan Tambahan** (`<input type="checkbox">`), dan **Pesan / Catatan Tambahan** (`<textarea>`), seluruhnya dilengkapi atribut `required` dan umpan balik validasi CSS (`:user-invalid`).
- **Kartu Informasi Layanan & Modal Aturan Trip:** Menampilkan kotak *alert* informasi penting, tombol **“Lihat Aturan Trip”** serta **“Panduan Etika Alam”** yang membuka modal aturan perjalanan, dan lima kartu keunggulan layanan (*Pemandu Lokal Berpengalaman*, *Prinsip Eco-Friendly*, *Jadwal Fleksibel*, *Briefing Keselamatan*, dan *Respons Cepat*).

### E. Identitas Visual & Teknologi
- **Struktur & Aksesibilitas:** HTML5 Semantik (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<fieldset>`, `<legend>`), sistem grid Bootstrap 5.3.3, serta atribut aksesibilitas (`alt`, `aria-label`, `aria-labelledby`, `aria-modal`, `role`, dan `:focus-visible`).
- **Tipografi & Warna:** Menggunakan font serif **Playfair Display** (cadangan *Georgia*) untuk judul dan sans-serif **Inter** untuk teks isi, dengan ciri visual sudut membulat asimetris (`border-radius: 1.4rem 0 1.4rem 0`) dan palet warna pesisir: *Krem* (`#FFFBDE`), *Biru Langit* (`#91C8E4`), *Biru Keabuan* (`#749BC2`), *Biru Pesisir* (`#4682A9`), dan *Biru Tua* (`#132A3E`).

---

## 2. Wireframe (Kerangka Tata Letak)

Tahap *wireframe* (`docs/wireframe/`) menggambarkan struktur informasi, hierarki konten, dan alur navigasi berfidelitas rendah (*grayscale*) sebelum penerapan gaya visual:

| Halaman Beranda | Halaman Detail Destinasi | Halaman Formulir | Halaman Leave No Trace |
| :---: | :---: | :---: | :---: |
| <img src="docs/Wireframe Dashboard.png" alt="Wireframe Halaman Beranda" width="220"> | <img src="docs/" alt="Wireframe Halaman Detail Destinasi" width="220"> | <img src="docs/Wireframe Registrasi.png" alt="Wireframe Halaman Formulir" width="220"> | <img src="docs/Wireframe Leave No Trace.png" alt="Wireframe Halaman Leave No Trace" width="220"> |

---

## 3. Mockup (Desain Visual Akhir)

Tahap *mockup* (`docs/mockup/`) menerapkan palet warna pesisir, tipografi *Playfair Display* & *Inter*, serta komponen desain akhir pada tampilan **Desktop** dan **Mobile**:

### A. Mockup Tampilan Desktop

| Beranda (Desktop) | Detail Destinasi (Desktop) | Formulir Pendaftaran (Desktop) |
| :---: | :---: | :---: |
| <img src="docs/mockup/01-beranda-desktop-mockup.png" alt="Mockup Beranda Desktop" width="280"> | <img src="docs/mockup/02-detail-destinasi-desktop-mockup.png" alt="Mockup Detail Destinasi Desktop" width="280"> | <img src="docs/mockup/03-formulir-desktop-mockup.png" alt="Mockup Formulir Desktop" width="280"> |

### B. Mockup Tampilan Mobile

| Beranda (Mobile) | Detail Destinasi (Mobile) | Formulir Pendaftaran (Mobile) |
| :---: | :---: | :---: |
| <img src="docs/mockup/01-beranda-mobile-mockup.png" alt="Mockup Beranda Mobile" width="220"> | <img src="docs/mockup/02-detail-destinasi-mobile-mockup.png" alt="Mockup Detail Destinasi Mobile" width="220"> | <img src="docs/mockup/03-formulir-mobile-mockup.png" alt="Mockup Formulir Mobile" width="220"> |

---

## 4. Hasil Implementasi Website & Pengujian Responsif

Berikut ringkasan dokumentasi hasil implementasi kode HTML5, CSS3, dan Bootstrap 5 (`docs/bukti-pengujian/`):

### A. Tampilan Hasil Implementasi Halaman Beranda & Modal
<table>
  <thead>
    <tr>
      <th align="center">Beranda: Hero &amp; Kartu Atas</th>
      <th align="center">Beranda: Cara Kerja &amp; Footer</th>
      <th align="center">Modal Tips Sebelum Berangkat</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/01-beranda-atas.png" alt="Hasil Beranda Atas">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/02-beranda-bawah.png" alt="Hasil Beranda Bawah">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/03-modal-tips.png" alt="Hasil Modal Tips Sebelum Berangkat">
      </td>
    </tr>
  </tbody>
</table>

### B. Tampilan Hasil Implementasi Halaman Detail, Leave No Trace & Formulir
<table>
  <thead>
    <tr>
      <th align="center">Detail Destinasi (Leuwi Hejo)</th>
      <th align="center">7 Prinsip Leave No Trace</th>
      <th align="center">Halaman Formulir &amp; Kontak</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/04-detail-destinasi.png" alt="Hasil Halaman Detail Destinasi">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/05-leave-no-trace.png" alt="Hasil Halaman 7 Prinsip Leave No Trace">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/06-formulir-kontak.png" alt="Hasil Halaman Formulir dan Kontak">
      </td>
    </tr>
  </tbody>
</table>

### C. Pengujian Responsivitas Mobile & Validasi Formulir HTML5
<table>
  <thead>
    <tr>
      <th align="center">Tampilan Responsif (Mobile)</th>
      <th align="center">Modal Aturan Trip</th>
      <th align="center">Validasi HTML5 (Required &amp; Email)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/07-responsif-mobile.png" alt="Bukti Responsif Mobile">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/08-modal-aturan-trip.png" alt="Hasil Modal Aturan Trip">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/09-validasi-formulir.png" alt="Bukti Validasi Formulir HTML5">
      </td>
    </tr>
  </tbody>
</table>

---

## 5. Link Figma
[Link Figma](https://www.figma.com/design/2vdBX8iKDaACpSek00SLqV/Untitled?node-id=101-73&t=yE9NZ10LpkISA1jR-0)

## 6. Struktur Direktori Proyek

```text
Tubes_Prak-DW-A_Hiden-Spots_Kelompok-13/
├── CSS/
│   ├── style.css                          # Stylesheet utama (halaman beranda & Leave No Trace)
│   └── form.css                           # Stylesheet halaman formulir pendaftaran & kontak
├── Readmore/
│   ├── CSS/
│   │   └── style.css                      # Stylesheet halaman detail destinasi & galeri foto
│   └── *.html                             # 10 halaman detail destinasi wisata alam
├── docs/
│   ├── bukti-pengujian/                   # Screenshot hasil implementasi, responsif & validasi
│   ├── mockup/                            # Desain visual akhir (Desktop & Mobile)
│   └── wireframe/                         # Kerangka tata letak grayscale 4 halaman utama
├── img/                                   # Aset foto destinasi wisata alam
├── index.html                             # Halaman utama (Beranda)
├── leave-no-trace.html                    # Halaman edukasi 7 Prinsip Leave No Trace
├── form.html                              # Halaman formulir pendaftaran perjalanan & kontak
└── README.md                              # Dokumentasi laporan tugas besar
```
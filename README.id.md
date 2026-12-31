[English](README.md) · **Bahasa Indonesia**

![Blok Aksara: bikin font, kotak demi kotak](images/banner-id.png)

# Blok Aksara: Aplikasi Pembuat Font Kotak

**Blok Aksara adalah aplikasi pembuat font (font maker) untuk Windows dan Android, tanpa internet.** Gambar huruf kotak, bergaya piksel, atau modular di atas grid, haluskan dengan pena vektor, lalu ekspor sebagai SVG atau font OTF. Bisa untuk huruf Latin, aksara Sunda, Arab, dan aksara buatanmu sendiri.

<a href="BlokAksara-Windows.zip?raw=true"><img src="images/download-windows-id.png" width="300" alt="Unduh untuk Windows"></a> <a href="BlokAksara-Android.apk?raw=true"><img src="images/download-android-id.png" width="300" alt="Unduh untuk Android"></a>

> [!IMPORTANT]
> **Yang membuatnya berbeda**
> - **Balok dan vektor di satu kanvas.** Bangun hurufnya dari balok, lalu haluskan dengan garis bebas, pena dua gagang, dan potongan bebas.
> - **Tanpa akun, tanpa internet.** Gambarmu tersimpan di perangkatmu sendiri.
> - **Bukan cuma Latin.** Daftar huruf Sunda, Arab, dan Tarya Awa sudah tersedia. Bisa juga mulai dari kosong untuk aksara buatanmu.
> - **Ekspor SVG untuk semua aksara**, ditambah empat font `.otf` dari satu set gambar huruf Latin.

| Windows | Android |
|---|---|
| <img src="images/windows-id.png" width="560" alt="Blok Aksara di Windows, menggambar huruf ga"> | <img src="images/android-id.png" width="200" alt="Blok Aksara di Android, menggambar huruf da"> |

## Cara memasang

### Windows 10 dan 11 (64-bit)

1. [Unduh ZIP-nya](BlokAksara-Windows.zip?raw=true), klik kanan, lalu pilih **Extract All**.
2. Buka folder `BlokAksara`, lalu klik dua kali **Open Blok Aksara.bat**. Browser terbuka sendiri.
3. Biarkan jendela hitamnya terbuka selama aplikasi dipakai. Tutup jendela itu untuk berhenti.

Tidak ada yang perlu dipasang lagi. Bila muncul "Windows protected your PC", klik **More info**, lalu **Run anyway**. Peringatan itu muncul karena aplikasinya belum punya tanda tangan digital.

### Android 8 ke atas

1. [Unduh APK-nya](BlokAksara-Android.apk?raw=true) di HP, lalu buka filenya.
2. Izinkan pemasangan dari sumber ini bila Android memintanya.

Bila aplikasi memberi tahu bahwa Android System WebView terlalu lama, perbarui lewat Play Store.

## Fitur

**Menggambar**
- Balok penuh, miring, lengkung, cekung, dan titik. Tiap sudut boleh berbeda bentuk
- Balok terbagi: sampai empat bentuk di dalam satu kotak
- Lubangi: pakai bentuk untuk memotong, bukan mengisi
- Celah antargoresan yang lurus, diagonal, atau dipotong bebas ke segala arah
- Kanvas sampai 1.024 kotak (misalnya 32 × 32), persegi atau persegi panjang

**Vektor**
- Garis bebas dengan tebal dalam persen kotak
- Pena dengan dua gagang per titik
- Balok bisa diubah menjadi garis, lalu dipindah, diubah ukurannya, diputar, atau dimiringkan
- Titik menempel ke grid secara bawaan, dan bisa dilepas bila perlu

**Font dan berkas**
- Ekspor ke SVG, PDF, ZIP, atau `.blok`. SVG dan PDF buatan aplikasi ini bisa diimpor lagi dan diedit
- Impor SVG dari program lain, yang diubah menjadi balok dengan bentuk mendekati aslinya
- Pratinjau font langsung untuk dokumen Latin, dengan koreksi jarak per pasangan huruf
- Ekspor `.otf` dalam empat gaya jarak: Regular, Tight, Optical, dan Optical Grid

**Dokumen**
- Jiplakan di belakang kanvas, ditambah garis bantu buatanmu sendiri
- Ganti nama, ganti aksara, atau hapus lewat ikon pensil. Dokumen terhapus bisa dikembalikan
- Tampilan dalam bahasa Inggris dan Indonesia

> [!NOTE]
> Pratinjau font dan ekspor `.otf` saat ini **hanya untuk dokumen Latin**. Aksara lain bisa diekspor sebagai SVG atau PDF, lalu dirakit di editor font.

## Pembaruan

### 1.2 · 31 Desember 2026 · terbaru
- **Ganti aksara dokumen**, misalnya dari Latin ke Sunda. Tidak ada gambar yang hilang: huruf tanpa padanan pindah ke kelompok tersendiri.
- **Hapus dokumen dan kembalikan kapan saja.** Di Android, ini menggantikan hapus permanen.
- Nama, aksara, dan hapus sekarang ada di satu jendela di balik ikon pensil.

### 1.1 · 31 Desember 2026
- Tata letak baru untuk layar PC dan HP
- Pena dengan dua gagang per titik
- Potongan bebas, tebal garis dalam persen, dan titik yang bisa lepas dari grid
- Ganti nama dokumen langsung dari aplikasi

### 1.0 · 30–31 Desember 2026
- Rilis pertama untuk Windows, lalu Android
- Editor balok, balok terbagi, celah, lubangi, transform, jiplakan, impor dan ekspor, serta keluarga font Latin

Nomor versi mengikuti aplikasi Android. ZIP Windows di folder ini fiturnya sama dengan 1.2.

## Memperbarui tanpa kehilangan gambar

- **Android:** pasang APK baru langsung di atas yang lama. **Jangan hapus aplikasinya dulu**, karena dokumennya ikut terhapus.
- **Windows:** ekstrak ZIP baru ke folder baru, lalu salin `blok-aksara\dokumen` dari versi lama ke versi baru.

Untuk memindahkan gambar antara PC dan HP, pilih **Ekspor → Blok (.blok)**, lalu buka filenya lewat **Impor** di perangkat satunya.

## Pertanyaan

**Font seperti apa yang bisa dibuat?** Font judul yang tebal dan kotak, font bergaya piksel, huruf modular dan geometris, logo, sampai aksara untuk bahasa atau dunia fiksi buatanmu.

**Bisa membuat font aksara Sunda atau Arab?** Semua hurufnya bisa digambar karena daftarnya sudah tersedia, lalu diekspor sebagai SVG. Untuk menjadikannya font yang bisa dipasang, saat ini masih perlu editor font lain. Huruf Latin bisa langsung diekspor ke OTF.

**Apakah ini daftar aksara Nusantara atau blok Unicode?** Bukan. Blok Aksara adalah nama aplikasi untuk membuat font dari susunan balok.

## Kredit

Dibuat oleh **@bethapup**. Tampilannya memakai huruf [Archivo](https://github.com/Omnibus-Type/Archivo) (SIL Open Font License). Versi Windows menyertakan [Node.js](https://nodejs.org). Lisensi keduanya ada di `blok-aksara\licenses` di dalam ZIP.

[English](README.md) · **Bahasa Indonesia**

![Blok Aksara: bikin font, kotak demi kotak](images/banner-id.png)

# Blok Aksara: Aplikasi Pembuat Font Kotak

**Blok Aksara adalah aplikasi pembuat font (font maker) untuk Windows, Linux, dan Android, tanpa internet.** Gambar huruf kotak, bergaya piksel, atau modular di atas grid, haluskan dengan pena vektor, lalu ekspor sebagai SVG atau font OTF. Bisa untuk huruf Latin, aksara Sunda, Jawa, Bali, Lampung, Arab, Thai, dan aksara buatanmu sendiri.

<a href="BlokAksara-Windows.zip?raw=true"><img src="images/download-windows-id.png" width="300" alt="Unduh untuk Windows"></a> <a href="#linux-64-bit"><img src="images/download-linux-id.png" width="300" alt="Unduh untuk Linux"></a> <a href="BlokAksara-Android.apk?raw=true"><img src="images/download-android-id.png" width="300" alt="Unduh untuk Android"></a>

> [!IMPORTANT]
> **Yang membuatnya berbeda**
> - **Balok dan vektor di satu kanvas.** Bangun hurufnya dari balok, lalu haluskan dengan garis bebas, pena dua gagang, dan potongan bebas.
> - **Tanpa akun, tanpa internet.** Gambarmu tersimpan di perangkatmu sendiri.
> - **Bukan cuma Latin.** Daftar huruf Sunda, Jawa, Bali, Lampung, Arab, Thai, dan Tarya Awa sudah tersedia. Bisa juga mulai dari kosong untuk aksara buatanmu.
> - **Empat font `.otf` dalam satu ZIP** dari satu set gambar, untuk Latin dan enam aksara lain. Tanda menempel, pasangan tersusun, dan huruf Arab bersambung dengan sendirinya.

| Windows | Android |
|---|---|
| <img src="images/windows-id.png" width="560" alt="Blok Aksara di Windows, menggambar huruf ga"> | <img src="images/android-id.png" width="200" alt="Blok Aksara di Android, menggambar huruf da"> |

## Cara memasang

### Windows 10 dan 11 (64-bit)

1. [Unduh ZIP-nya](BlokAksara-Windows.zip?raw=true), klik kanan, lalu pilih **Extract All**.
2. Buka folder `BlokAksara`, lalu klik dua kali **Open Blok Aksara.bat**. Browser terbuka sendiri.
3. Biarkan jendela hitamnya terbuka selama aplikasi dipakai. Tutup jendela itu untuk berhenti.

Tidak ada yang perlu dipasang lagi. Bila muncul "Windows protected your PC", klik **More info**, lalu **Run anyway**. Peringatan itu muncul karena aplikasinya belum punya tanda tangan digital.

### Linux (64-bit)

| Sistemmu | Unduhan | Cara memasang |
|---|---|---|
| Debian, Ubuntu, Mint | [BlokAksara-Debian.deb](BlokAksara-Debian.deb?raw=true) | `sudo apt install ./BlokAksara-Debian.deb` |
| Arch, Manjaro, EndeavourOS | [BlokAksara-Arch.pkg.tar.zst](BlokAksara-Arch.pkg.tar.zst?raw=true) | `sudo pacman -U BlokAksara-Arch.pkg.tar.zst` |
| Fedora | [BlokAksara-Fedora.rpm](BlokAksara-Fedora.rpm?raw=true) | `sudo dnf install ./BlokAksara-Fedora.rpm` |
| openSUSE | [BlokAksara-Fedora.rpm](BlokAksara-Fedora.rpm?raw=true) | `sudo zypper install ./BlokAksara-Fedora.rpm` |
| Distro lain | [BlokAksara-Linux.tar.xz](BlokAksara-Linux.tar.xz?raw=true) | Tidak perlu dipasang. Ekstrak, lalu jalankan `./open-blok-aksara.sh` di folder `BlokAksara` |

1. Unduh file untuk sistemmu, lalu buka terminal di folder tempat file itu disimpan.
2. Jalankan perintah dari tabel.
3. Buka **Blok Aksara** dari menu aplikasi, atau ketik `blok-aksara` di terminal. Browser terbuka sendiri.
4. Biarkan jendela terminalnya terbuka selama aplikasi dipakai. Tutup jendela itu untuk berhenti.

Paketnya belum punya tanda tangan digital. Di openSUSE, pilih abaikan (ignore) bila `zypper` bertanya. Di Fedora, tambahkan `--nogpgcheck` ke perintahnya bila `dnf` menolak.

Butuh komputer x86_64 dengan glibc 2.28 atau lebih baru. Perangkat ARM seperti Raspberry Pi dan Alpine Linux belum didukung.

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
- Pratinjau font langsung dengan koreksi jarak per pasangan huruf, ditambah tombol untuk menyisipkan huruf yang tidak ada di keyboard
- Ekspor `.otf` dalam empat gaya jarak sekaligus di satu ZIP: Regular, Tight, Optical, dan Optical Grid
- Siap untuk Latin, Sunda, Jawa, Bali, Lampung, Arab, dan Thai

**Dokumen**
- Jiplakan di belakang kanvas, ditambah garis bantu buatanmu sendiri
- Ganti nama, ganti aksara, atau hapus lewat ikon pensil. Dokumen terhapus bisa dikembalikan
- Tampilan dalam bahasa Inggris dan Indonesia

> [!NOTE]
> - **Aksara Lampung belum ada di Unicode.** Font-nya memakai kode pribadi, jadi teks Lampung hanya terbaca dengan font buatan aplikasi ini. Jiplakannya juga belum ada.
> - Dokumen Tarya Awa dan dokumen kosong belum punya pratinjau font dan ekspor `.otf`. Keduanya bisa diekspor sebagai SVG atau PDF, lalu dirakit di editor font.

## Pembaruan

### 1.3 · 2 Januari 2027 · terbaru
- **Daftar huruf baru:** Jawa, Bali, Lampung, dan Thai.
- **Pratinjau font dan ekspor `.otf` untuk Sunda, Jawa, Bali, Lampung, Arab, dan Thai**, keempat gayanya dalam satu ZIP. Tanda, pasangan, dan sambungan huruf Arab diatur otomatis.
- **Sisipkan huruf:** tombol di jendela pratinjau untuk mengetik tanpa keyboard khusus.
- Jiplakan bawaan untuk Jawa, Bali, Sunda, dan Thai.

### Linux · 1 Januari 2027
- **Paket pertama untuk Linux:** Debian dan Ubuntu, Arch, Fedora dan openSUSE, serta versi portabel. Fiturnya sama dengan 1.2.

### 1.2 · 31 Desember 2026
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

Nomor versi mengikuti aplikasi Android. ZIP Windows dan paket Linux di folder ini fiturnya sama dengan 1.3.

## Memperbarui tanpa kehilangan gambar

- **Android:** pasang APK baru langsung di atas yang lama. **Jangan hapus aplikasinya dulu**, karena dokumennya ikut terhapus.
- **Windows:** ekstrak ZIP baru ke folder baru, lalu salin `blok-aksara\dokumen` dari versi lama ke versi baru.
- **Linux, versi yang dipasang:** pasang paket baru langsung di atas yang lama. Gambarmu ada di `~/.local/share/blok-aksara/dokumen` dan tetap di sana, bahkan bila aplikasinya dihapus.
- **Linux, versi portabel:** ekstrak arsip baru ke folder baru, lalu salin `blok-aksara/dokumen` dari versi lama ke versi baru.

Untuk memindahkan gambar antara PC dan HP, pilih **Ekspor → Blok (.blok)**, lalu buka filenya lewat **Impor** di perangkat satunya.

## Pertanyaan

**Font seperti apa yang bisa dibuat?** Font judul yang tebal dan kotak, font bergaya piksel, huruf modular dan geometris, logo, sampai aksara untuk bahasa atau dunia fiksi buatanmu.

**Bisa membuat font aksara Jawa, Bali, Sunda, atau Arab?** Bisa. Gambar hurufnya, buka **Simulasi font**, lalu pilih **Unduh keluarga font (ZIP)**. Hasilnya empat file `.otf` yang siap dipasang. Thai dan Lampung caranya sama.

**Apakah ini daftar aksara Nusantara atau blok Unicode?** Bukan. Blok Aksara adalah nama aplikasi untuk membuat font dari susunan balok.

## Kredit

Dibuat oleh **@bethapup**. Tampilannya memakai huruf [Archivo](https://github.com/Omnibus-Type/Archivo), dan jiplakannya memakai [Noto Sans](https://github.com/notofonts) Jawa, Bali, Sunda, dan Thai (semuanya SIL Open Font License). Versi Windows dan Linux menyertakan [Node.js](https://nodejs.org), dan versi portabel Linux juga menyertakan libatomic dari Debian. Lisensinya ada di folder `blok-aksara/licenses` di tiap unduhan (`/opt/blok-aksara/blok-aksara/licenses` setelah dipasang di Linux).

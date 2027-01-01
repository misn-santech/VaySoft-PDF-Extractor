# VaySoft PDF Extractor

Aplikasi Windows untuk **mengekstrak kembali file PDF asli** dari file `.exe` yang dibuat dengan **VaySoft PDF to EXE Converter** (termasuk versi trial). Biasa saya gunakan untuk export file materi .exe dari dosen.

File `.exe` tersebut sebenarnya adalah *self-extracting executable*: PDF disisipkan di akhir file (overlay) dalam bentuk terenkripsi sederhana, lalu ditampilkan lewat kontrol Adobe Reader saat dijalankan. Aplikasi ini memulihkan PDF-nya **tanpa menjalankan file `.exe` input sama sekali**.

## Fitur

- Pilih **satu file** atau **beberapa file sekaligus**, atau **semua `.exe` dalam satu folder**
- Klik **Export PDF** → hasil langsung tersimpan di **folder yang sama** dengan file `.exe`, bernama `<nama_file>.pdf`
- Dialog konfirmasi bila PDF tujuan sudah ada: **Timpa / Nama Baru (`_1`) / Lewati / Batal** (opsi *terapkan ke semua* untuk batch)
- Log status per file (ukuran, versi PDF, jumlah objek, atau alasan kegagalan)
- Tombol **Buka Folder Hasil**
- Berjalan mandiri (**standalone `.exe`**), tidak membutuhkan Python, pustaka tambahan, atau koneksi internet
- Aman: hanya membaca biner secara *read-only*, tidak mengeksekusi file target, tidak mengubah file `.exe`

## Cara Pakai
Unduh disini: <a href="https://github.com/misn-santech/VaySoft-PDF-Extractor/raw/refs/heads/main/VaySoft_PDF_Extractor.exe">VaySoft_PDF_Extractor.exe</a>
1. Unduh `VaySoft_PDF_Extractor.exe` ke komputer Windows.
2. Jalankan dengan **double-click**.
3. Klik **Pilih File…** (bisa multi-select) atau **Semua .exe di Folder…**
4. Klik **Export PDF**.
5. File `.pdf` akan muncul di folder tempat file `.exe` berada.

> **Catatan:** Aplikasi ini hanya menangani file hasil VaySoft PDF to EXE Converter. File `.exe` lain akan ditandai gagal tanpa membuat file sampah. Watermark versi trial milik VaySoft ditambahkan saat *viewer* ditampilkan, bukan disisipkan ke dalam PDF asli sehingga PDF yang diekstrak bersih.

## Mode Command-Line

Untuk pemrosesan otomatis tanpa GUI:

```powershell
.\VaySoft_PDF_Extractor.exe --selftest "D:\Folder\file.exe" --out-dir "D:\Folder\hasil"
```

Argumen `--selftest` juga menerima path folder (memproses semua `*.exe` di dalamnya). Jika `--out-dir` tidak diisi, hasil disimpan ke folder temporary sistem. Ringkasan proses ditulis ke `extract_log.txt` di folder hasil.

## Cara Kerja Singkat

1. Membaca tabel section PE untuk menemukan awal data *overlay* di akhir file.
2. Memverifikasi tanda tangan overlay VaySoft dan rantai blok metadata terkompresi (`zlib`).
3. Mendekripsi payload PDF: XOR **4 bit rendah** tiap byte secara berulang dengan kunci 12 byte `@;LD-sdklsfb` (4 bit tinggi tidak berubah).
4. Memverifikasi header `%PDF-` dan penanda akhir `%%EOF`, membuang byte padding, lalu menyimpan PDF.

## Persyaratan

- Windows (32/64-bit)
- Tanpa instalasi tambahan

## Kredit

Dibuat oleh **Ikhsan**  
Kunjungi: [https://ikhsan.santech.id](https://ikhsan.santech.id)

## Disclaimer

Aplikasi ini ditujukan untuk memulihkan dokumen sendiri / yang memiliki izin akses. Gunakan secara bertanggung jawab dan sesuai ketentuan hak cipta yang berlaku.

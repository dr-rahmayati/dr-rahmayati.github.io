# Panduan menerbitkan ke GitHub Pages

Situs ini memakai tema [al-folio](https://github.com/alshedivat/al-folio) v1. GitHub membangun situsnya secara otomatis, jadi Ruby tidak perlu dipasang di komputer.

## Sebelum mulai

Alamat di `_config.yml` sudah diisi untuk akun `dr-rahmayati`. Bila nama akunnya lain, ubah baris `url:`. Biarkan `baseurl:` kosong, jangan dihapus.

## 1. Unggah ke GitHub

Cara termudah memakai [GitHub Desktop](https://desktop.github.com/):

1. Masuk dengan akun GitHub.
2. Pilih **File → Add Local Repository**, pilih folder ini, lalu klik **create a repository** saat ditawarkan.
3. Beri nama persis `dr-rahmayati.github.io`.
4. Klik **Publish repository** dan hilangkan centang **Keep this code private**. GitHub Pages pada akun gratis memerlukan repositori publik.

Isi repositori publik bisa dibaca semua orang. Jangan menaruh CV asli, NIDN, nomor HP, atau alamat rumah di folder ini.

## 2. Izinkan pembangunan otomatis

1. Di GitHub, buka **Settings → Actions → General → Workflow permissions**.
2. Pilih **Read and write permissions**, lalu **Save**.
3. Buka tab **Actions → Deploy site → Run workflow**. Tunggu sampai bertanda centang hijau, sekitar empat menit.

## 3. Aktifkan Pages

1. Buka **Settings → Pages**.
2. **Source**: *Deploy from a branch*.
3. **Branch**: `gh-pages` (bukan `main`), folder `/ (root)`, lalu **Save**.
4. Sekitar satu menit kemudian situs tersedia di `https://dr-rahmayati.github.io`.

Setelah itu, setiap perubahan yang di-*push* ke `main` akan terbit sendiri.

## Mengubah isi

| Yang diubah | Berkas |
|---|---|
| Biografi, foto, alamat | `_pages/about.md`, `assets/img/foto-rahmayati.jpg` |
| Garis waktu karier, pendidikan, sertifikasi, organisasi | `_pages/karier.html` |
| Hibah dan pengabdian | `_pages/penelitian.html` |
| Publikasi dan buku | `_bibliography/papers.bib` |
| Jumlah karya dan angka sitasi | `_pages/publications.md` |
| Ikon Scholar dan Scopus, email | `_data/socials.yml` |
| Warna tema | `_sass/_themes.scss` (cari `#0b5a6b` dan `#e3ba8b`) |

**Menambah publikasi:** salin BibTeX dari Google Scholar atau penerbit ke `papers.bib`. Tambahkan `selected = {true}` bila ingin tampil di halaman profil. Periksa dulu penulis, tahun, dan DOI-nya.

## Melihat hasil di komputer (opsional)

Lakukan ini setelah langkah 1. Bila folder belum menjadi repositori Git, skrip bawaan al-folio menghapus `Gemfile.lock`, padahal berkas itu dibutuhkan GitHub.

Nyalakan Docker Desktop, lalu jalankan perintah ini dari folder ini:

```bash
docker compose up
```

Buka <http://localhost:8080>. Unduhan pertama cukup besar. Tekan Ctrl+C untuk berhenti.

## Bila gagal

- **Tampilan berantakan tanpa gaya:** `url` atau `baseurl` di `_config.yml` keliru.
- **Workflow gagal saat deploy:** langkah 2 belum dilakukan.
- **Halaman 404:** cabang Pages masih `main`, seharusnya `gh-pages`.

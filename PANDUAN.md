# Panduan Situs Profil (HugoBlox)

Situs statis Hugo + HugoBlox, diterbitkan lewat GitHub Pages dengan GitHub Actions.

## Mengubah isi
| Yang diubah | Berkas |
|---|---|
| Nama, jabatan, pendidikan, karier, tautan Scholar/Scopus/SINTA | `data/authors/me.yaml` |
| Beranda | `content/_index.md` |
| Halaman Karier / Penelitian | `content/karier.md`, `content/penelitian.md` |
| Publikasi | `content/publications/<nama>/index.md` + `cite.bib` |
| Foto | `assets/media/authors/me.jpg` |

Tambah publikasi: salin satu folder di `content/publications/`, ubah judul, tahun, dan penulis. Isi hanya data yang benar-benar ada.

## Menerbitkan
1. Simpan perubahan, buka GitHub Desktop, tulis ringkasan, **Commit to main**, lalu **Push origin**.
2. Tunggu proses "Build and deploy" di tab Actions selesai (±2-3 menit).

## Catatan teknis
- Hugo dikunci ke 0.161.1 di `hugoblox.yaml` karena 0.162.0 gagal membangun templat ini.
- Pengaturan GitHub: Settings → Pages → Source = **GitHub Actions**.
- Jangan masukkan NIDN, nomor HP, alamat rumah, atau CV asli ke repositori (publik).

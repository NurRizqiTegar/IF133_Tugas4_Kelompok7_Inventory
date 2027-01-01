# Contribution Log

Dokumen ini memenuhi bagian Q (Tabel Kontribusi Anggota) dan bagian K (Kolaborasi dan Git Workflow) Tugas 4. Setiap bukti dapat ditelusuri di riwayat commit dan Pull Request repository ini (`git log`, tab *Pull requests*).

## Anggota dan peran

| Anggota | NIM | Peran |
|---|---|---|
| Nur Rizqi Tegar Wibawa | 1003240021 | Coordinator, backend, frontend, build, dokumentasi |
| Hammam Abdul Muqsith | 1003240042 | Testing dan verifikasi |

## Tabel kontribusi

| Anggota | Area / fitur | Bukti kontribusi | Status |
|---|---|---|---|
| Nur Rizqi Tegar Wibawa | Backend: entity, DbContext, migration, CRUD produk, DTO, validasi, error handling, login JWT, role Admin/User, CORS | Commit `dddca01` (`api/`: `Controllers/`, `Data/`, `Dtos/`, `Middleware/`, `Migrations/`, `Services/`) | Done |
| Nur Rizqi Tegar Wibawa | Frontend: login, interceptor JWT, route guard, daftar/detail/tambah/ubah/hapus produk, reactive form, pesan sukses dan error | Commit `e9113db` dan `16ce699` (`client/src/app/core/`, `features/`) | Done |
| Nur Rizqi Tegar Wibawa | Security: password seed tidak di-hardcode, perbaikan dependensi rentan | Commit `ba460ae` (branch `fix/seed-password`); BUG-04 dan BUG-05 di [DEFECT_REPORT.md](DEFECT_REPORT.md) | Done |
| Nur Rizqi Tegar Wibawa | Build dan publish: konfigurasi Production, `dotnet publish`, production build Angular, smoke test | Commit `7045736`, `78411c2`, `b110457` (branch `chore/build-publish`) | Done |
| Nur Rizqi Tegar Wibawa | Dokumentasi: README, diagram arsitektur dan ERD, API contract, test matrix, defect report, bukti pengujian | Commit `ee61086`, `2fd1f79`, `c243c37`, `2178e8a`, `b25e764`; folder `docs/` | Done |
| Hammam Abdul Muqsith | Testing: menjalankan ulang skenario pada [TEST_MATRIX.md](TEST_MATRIX.md) dan mencatat hasilnya | [isi setelah Pull Request Hammam ter-merge] | In Progress |
| Hammam Abdul Muqsith | Review silang Pull Request dan verifikasi bukti | [isi: nomor PR yang di-review] | In Progress |

## Git workflow yang dipakai

| Praktik | Penerapan |
|---|---|
| Branching | Perubahan dikerjakan di branch terpisah (`fix/seed-password`, `chore/build-publish`, `docs/...`), bukan langsung di `main` |
| Commit | Commit kecil dengan pesan berprefiks (`api:`, `client:`, `docs:`, `security:`, `build:`) |
| Review | Pull Request ke `main`, ditinjau anggota lain sebelum merge |
| Merge | Project dicek masih dapat build/run setelah merge |
| Task tracking | Tabel defect ([DEFECT_REPORT.md](DEFECT_REPORT.md)) dan test matrix dengan status per skenario |

## Catatan

- Repository ini berasal dari repository milestone Tugas 5. Riwayat commit awal (backend, frontend, README) sama dengan repository tersebut.
- Bagian Hammam diisi sesuai pekerjaan yang benar-benar dilakukan dan tercatat lewat commit atau Pull Request atas namanya. Jangan menambahkan nomor commit atau PR yang tidak ada.
- Seluruh anggota dapat menjelaskan arsitektur, alur login, dan fitur yang tercatat di atas.

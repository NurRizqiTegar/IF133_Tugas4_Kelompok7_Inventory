# Test Matrix

Dokumen ini memenuhi bagian L (Pengujian Wajib) Tugas 4. Setiap skenario dipetakan ke bukti (screenshot) di folder [`screenshots/`](screenshots/).

**Environment pengujian**

| Item | Nilai |
|---|---|
| Frontend | `http://localhost:4200` (Angular 22, `ng serve`) dan hasil `ng build` |
| Backend | `http://localhost:5274` (development) dan `http://localhost:5290` (hasil `dotnet publish`, Production) |
| Database | SQLite (`inventory.db`, dibuat otomatis oleh migration) |
| Browser | Firefox (DevTools Network tab) |
| Alat bantu | Swagger (development), `curl`, `jq` |

**Penguji:** Nur Rizqi Tegar Wibawa. Kolom *Verifikasi ulang* diisi oleh Hammam Abdul Muqsith setelah ia menjalankan ulang skenario yang sama dengan hasil ujinya sendiri.

## Hasil pengujian

| No | Skenario | Langkah singkat | Expected result | Hasil | Bukti | Verifikasi ulang |
|---|---|---|---|---|---|---|
| 1 | Frontend dan backend dijalankan dari clean start | Hapus database, atur user-secrets, jalankan backend hasil `dotnet publish` (Production) dan frontend hasil `ng build` | Keduanya start tanpa error kritis | Lulus (backend siap setelah 16 detik) | [T5_20](screenshots/T5_20_publish_backend.png), [T5_21](screenshots/T5_21_smoke_test_backend.png), [T5_22](screenshots/T5_22_build_frontend_production.png), [T5_23](screenshots/T5_23_smoke_test_frontend.png) | [ ] |
| 2 | Login dengan credential valid | Login sebagai Admin lewat UI | Token diterima, navbar menampilkan nama dan role, tombol kelola muncul | Lulus | [T5_04](screenshots/T5_04_ui_login_admin.png), [T5_21](screenshots/T5_21_smoke_test_backend.png) (token terbit) | [ ] |
| 3 | Login dengan credential salah | Login dengan password salah | Ditolak `401`, pesan jelas, tidak ada sesi | Lulus | [T5_03](screenshots/T5_03_ui_login_gagal.png), [T5_01](screenshots/T5_01_auth_curl_test.png) | [ ] |
| 4 | Protected endpoint tanpa auth | `POST /api/products` tanpa token; buka `/products/new` tanpa login; `DELETE` dengan token User | Backend menolak `401` (tanpa token) dan `403` (role tidak cukup); UI dialihkan ke login | Lulus | [T5_01](screenshots/T5_01_auth_curl_test.png), [T5_11](screenshots/T5_11_ui_guard_redirect.png), [T5_10](screenshots/T5_10_ui_role_user.png) | [ ] |
| 5 | List resource utama | Buka `/products` tanpa login | Data nyata dari API dan database | Lulus | [T5_02](screenshots/T5_02_ui_list_publik.png) | [ ] |
| 6 | Create data valid | Isi form tambah dengan data valid | `201`, data tersimpan, UI menampilkan pesan sukses dan data terbaru | Lulus | [T5_05](screenshots/T5_05_ui_create.png), [T5_15](screenshots/T5_15_ui_success_create.png), [T5_12](screenshots/T5_12_db_setelah_crud.png) | [ ] |
| 7 | Create/update invalid | Kosongkan Kode, harga 0, stok negatif; Code duplikat | Form menolak tanpa request; duplikat ditolak `409`; database tidak menyimpan data tidak valid | Lulus | [T5_06](screenshots/T5_06_ui_validasi.png), [T5_07](screenshots/T5_07_ui_duplikat_409.png) | [ ] |
| 8 | Update data valid | Ubah stok lewat form edit | `204`, perubahan terlihat di daftar dan tetap ada setelah refresh | Lulus | [T5_08](screenshots/T5_08_ui_update.png), [T5_16](screenshots/T5_16_ui_success_update.png), [T5_12](screenshots/T5_12_db_setelah_crud.png) | [ ] |
| 9 | Delete data valid | Hapus produk sebagai Admin, konfirmasi dialog | `204`, data hilang dari server dan UI | Lulus | [T5_09](screenshots/T5_09_ui_delete.png), [T5_12](screenshots/T5_12_db_setelah_crud.png) | [ ] |
| 10 | ID tidak ditemukan | `GET /api/products/9999` | `404` ditangani tanpa merusak UI | API: lulus. UI (`/products/9999`): **belum ada screenshot** | [T5_21](screenshots/T5_21_smoke_test_backend.png) (baris 6) | [ ] |
| 11 | Backend unavailable | Hentikan backend, refresh `/products` | UI menampilkan pesan error dan keluar dari loading | Lulus | [T5_18](screenshots/T5_18_ui_error_backend_mati.png) | [ ] |
| 12 | Regression setelah bug fix | Ulangi login, proteksi endpoint, dan publish setelah perbaikan BUG-04 dan BUG-05 | Skenario terkait tetap lulus | Lulus | [T5_21](screenshots/T5_21_smoke_test_backend.png) (dijalankan setelah perbaikan), [T5_20](screenshots/T5_20_publish_backend.png) | [ ] |

## Ringkasan

| Kategori | Jumlah |
|---|---|
| Skenario positif | 1, 2, 5, 6, 8, 9 |
| Skenario negatif | 3, 4, 7, 10, 11 |
| Regression | 12 |
| Lulus penuh | 11 dari 12 |
| Perlu melengkapi bukti | 1 (skenario 10, sisi UI) |

## Catatan

- Skenario 10 sisi UI: buka `http://localhost:4200/products/9999` (backend berjalan) dan pastikan muncul pesan "Data tidak ditemukan." (bukan halaman kosong), lalu simpan screenshot sebagai `T5_24_ui_detail_tidak_ditemukan.png` dan perbarui baris ini.
- Bukti API terproteksi lengkap (`401`, `403`, `201`, `204`, CORS preflight) ada pada [T5_01](screenshots/T5_01_auth_curl_test.png).
- Celah yang belum diuji secara otomatis dicatat di bagian *Known Issues* pada README (belum ada automated test).

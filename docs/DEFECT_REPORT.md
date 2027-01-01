# Defect Report

Dokumen ini memenuhi bagian M (Defect Report Minimum) Tugas 4. Semua defect di bawah benar-benar ditemukan selama pengembangan dan sudah diperbaiki. Bukti berupa cuplikan log atau output terminal (tanpa secret).

**Environment umum:** Firefox, frontend `http://localhost:4200`, backend `http://localhost:5274`, .NET SDK 10, Angular 22, Linux.

## Ringkasan

| ID | Judul | Kategori | Severity | Status |
|---|---|---|---|---|
| BUG-01 | Restore paket gagal: EF Core 11 tidak kompatibel dengan net10.0 | Build/dependensi | Tinggi | Selesai |
| BUG-02 | Konflik versi Microsoft.OpenApi antara Swashbuckle 11 dan template | Build/dependensi | Tinggi | Selesai |
| BUG-03 | Build Angular gagal: `TS2554` pada `.pipe(finalize(...))` di form produk | Frontend | Tinggi | Selesai |
| BUG-04 | Password akun demo tertulis di source code (`DbSeeder.cs`) | Security | Tinggi | Selesai |
| BUG-05 | Peringatan NU1903: `Microsoft.Bcl.Cryptography` 10.0.2 rentan | Security/dependensi | Tinggi | Selesai |
| BUG-06 | Smoke test hasil publish gagal (`000` pada semua request) | Pengujian | Sedang | Selesai |
| BUG-07 | Uji `curl` menghasilkan token kosong dan status 405 | Pengujian | Sedang | Selesai |

---

## BUG-01 - Restore paket gagal: EF Core 11 tidak kompatibel dengan net10.0

| Field | Isi |
|---|---|
| Environment | Backend, .NET SDK 10.0, branch awal |
| Steps to reproduce | `dotnet add package Microsoft.EntityFrameworkCore.Sqlite` tanpa menyebut versi |
| Expected vs actual | Expected: paket terpasang. Actual: `error NU1202: Package Microsoft.EntityFrameworkCore.Sqlite 11.0.0 is not compatible with net10.0` |
| Evidence | Output `dotnet add package` (pesan NU1202 untuk paket Sqlite dan Design) |
| Root cause | Tanpa versi, NuGet mengambil rilis terbaru (11.0.0) yang hanya mendukung net11.0, sedangkan project menargetkan net10.0 |
| Fix & regression | Paket dipasang dengan versi tetap `--version "10.0.*"`. Restore berhasil, migration dan build berjalan normal (lihat T5_13) |

## BUG-02 - Konflik versi Microsoft.OpenApi

| Field | Isi |
|---|---|
| Environment | Backend, .NET SDK 10.0 |
| Steps to reproduce | `dotnet add package Swashbuckle.AspNetCore` tanpa versi pada project template `webapi` |
| Expected vs actual | Expected: paket terpasang. Actual: `error NU1107: Version conflict detected for Microsoft.OpenApi` |
| Evidence | Output `dotnet add package` (Swashbuckle 11.0.1 membutuhkan Microsoft.OpenApi 3.x, `Microsoft.AspNetCore.OpenApi` bawaan template membutuhkan 2.x) |
| Root cause | Dua paket membutuhkan rentang versi Microsoft.OpenApi yang saling bertentangan |
| Fix & regression | Swashbuckle dipasang pada versi 10.x (`10.3.1`) yang memakai Microsoft.OpenApi 2.x. Restore dan build berhasil, Swagger tampil saat development |

## BUG-03 - Build Angular gagal: TS2554 pada form produk

| Field | Isi |
|---|---|
| Environment | Frontend, Angular 22.3, `npx ng build` |
| Steps to reproduce | Jalankan `npx ng build` dengan `ProductFormComponent` yang memilih `update()` atau `create()` lewat operator ternary |
| Expected vs actual | Expected: build berhasil. Actual: `TS2554: Expected 0 arguments, but got 1`, ditambah `TS2349` dan `TS7006` sebagai akibat turunan |
| Evidence | Output build pada `product-form.component.ts` baris `.pipe(finalize(...))` |
| Root cause | `update()` mengembalikan `Observable<void>` (PUT dibalas 204), `create()` mengembalikan `Observable<Product>`. Variabel hasil ternary bertipe gabungan sehingga `.pipe()` dan `.subscribe()` tidak dapat dipanggil |
| Fix & regression | Variabel diberi tipe eksplisit `Observable<unknown>`. Build berhasil (T5_14, T5_22); tambah dan ubah produk diuji ulang (T5_15, T5_16) |

## BUG-04 - Password akun demo tertulis di source code

| Field | Isi |
|---|---|
| Environment | Backend, `api/Data/DbSeeder.cs`, repository publik |
| Steps to reproduce | Buka `DbSeeder.cs`; password admin dan user tertulis sebagai nilai default |
| Expected vs actual | Expected (Tugas 4 bagian H dan R): tidak ada password/credential di source code atau repository. Actual: password default ada di kode dan terlihat publik |
| Evidence | Diff perubahan pada branch `fix/seed-password` (commit `ba460ae`) |
| Root cause | Seeder memakai operator `??` dengan password literal sebagai fallback agar aplikasi mudah dijalankan |
| Fix & regression | Password wajib diatur lewat `Seed:AdminPassword` dan `Seed:UserPassword` (user-secrets atau environment variable), minimal 8 karakter; aplikasi menolak start bila belum diatur. Regression: login dengan password baru berhasil dan password salah ditolak `401` pada smoke test Production (T5_21). Catatan: password lama masih ada di riwayat Git, tetapi hanya untuk akun demo lokal dan sudah diganti |

## BUG-05 - Dependensi rentan: Microsoft.Bcl.Cryptography 10.0.2

| Field | Isi |
|---|---|
| Environment | Backend, `dotnet build`/`restore` |
| Steps to reproduce | Jalankan `dotnet build` |
| Expected vs actual | Expected: tanpa peringatan keamanan. Actual: `warning NU1903: Package 'Microsoft.Bcl.Cryptography' 10.0.2 has a known high severity vulnerability (GHSA-jhxf-6qff-p2jg)` |
| Evidence | Output `dotnet build` dan advisory GHSA-jhxf-6qff-p2jg (denial of service pada pemrosesan JSON/CBOR khusus; versi 10.0.0 sampai 10.0.15 terdampak, 10.0.16 sudah diperbaiki) |
| Root cause | Paket terbawa secara transitif dari dependensi lain pada versi lama |
| Fix & regression | `Microsoft.Bcl.Cryptography` dipasang langsung pada versi 10.0.16. Peringatan NU1903 tidak lagi muncul; publish dan smoke test berhasil (T5_20, T5_21) |

## BUG-06 - Smoke test hasil publish gagal (000)

| Field | Isi |
|---|---|
| Environment | Hasil `dotnet publish` dijalankan dengan `ASPNETCORE_ENVIRONMENT=Production`, port 5290 |
| Steps to reproduce | Jalankan aplikasi di background, tunggu 8 detik, lalu kirim request `curl` |
| Expected vs actual | Expected: `200`, `401`, `401`, token, `404`, `404`. Actual: semua `000` (tidak ada respons) dan token kosong |
| Evidence | Output terminal smoke test percobaan pertama |
| Root cause | Start pertama butuh waktu lebih lama dari jeda tetap 8 detik (migration, seeding, dan hash password); aplikasi baru siap setelah 16 detik. Level log Production (`Warning`) juga membuat log start kosong sehingga tidak terlihat bahwa aplikasi masih menyala |
| Fix & regression | Skrip uji diganti dengan loop yang menunggu sampai server menjawab (maksimal 60 detik). Hasil: siap setelah 16 detik dan keenam skenario lulus (T5_21) |

## BUG-07 - Uji curl menghasilkan token kosong dan status 405

| Field | Isi |
|---|---|
| Environment | Terminal zsh, skrip uji auth dengan `read -rsp` |
| Steps to reproduce | Jalankan skrip uji yang meminta password dengan `read -rsp "prompt" VAR` |
| Expected vs actual | Expected: token berukuran ratusan karakter, `POST` user `201`, `DELETE` user `403`, `DELETE` admin `204`. Actual: panjang token 4 (isinya `null`), `POST` `401`, `DELETE` `405` |
| Evidence | Screenshot uji pertama (tidak dipakai sebagai bukti) |
| Root cause | Sintaks `read -rsp` milik bash; di zsh opsi `-p` punya arti lain sehingga password tidak terbaca, login gagal, dan `id` produk bernilai `null` (`DELETE /api/products/null` menghasilkan 405) |
| Fix & regression | Memakai sintaks zsh `read -rs "VAR?prompt"`. Hasil uji ulang sesuai harapan (T5_01: `200`, `401`, `401`, token 487 dan 484, `201`, `403`, `204`, CORS `204`) |

---

## Defect terbuka

Tidak ada defect fungsional terbuka. Keterbatasan yang diketahui (bukan defect) dicantumkan di bagian *Known Issues* README.

# Test Scenario: FR-PD-05 — Pengiriman Data Donasi Terkonfirmasi ke Subsistem Hilir

## 0. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| ID Test Scenario | TS-PD-05 |
| FR yang diuji | FR-PD-05 |
| Endpoint / Kontrak | `GET /api/v1/donations` (OpenAPI v1.1) |
| Proyek | BMT Connect — Baitulmal Tazkia (K1 - Penerimaan Donasi) |
| Dokumen requirement | `01-requirements/functional/K01-penerimaan-donasi/FR-PD-05-pengiriman-data-donasi-terkonfirmasi-ke-subsistem-hilir/` (`bpmn.xml`, `field-validation.md`, `user-story.md`) |
| Fokus Pengujian | Cross-check payload (UU PDP & reversal), retry/backoff konsumen hilir, idempotensi polling/query |
| Prioritas Pengujian | Must Have / Tinggi |
| Versi Dokumen | 1.1 |
| Tanggal | 20 Desember 2026 |
| Status Dokumen | Draft |
| Penyusun / Reviewer | [Nama Anggota] / [Nama Reviewer] |

## 1. Metodologi Testing

Pengujian memverifikasi `GET /api/v1/donations` sesuai `bpmn.xml`, `field-validation.md`, dan `user-story.md` (`AC-PD-05.1` s.d. `AC-PD-05.5`), dengan pendekatan **RIGHT BICEP** dan verifikasi silang:
- **Right:** respons `HTTP 200`, validasi header/query, serta pemfilteran scope (`K2`, `K4`, `K11`, `K12`).
- **Inverse / Error:** penolakan `401`/`403` pada auth/scope dan `400` pada parameter tidak valid.
- **Boundary:** batas rentang `from`–`to` (31 hari), `page >= 1`, `limit` (1–100), `X-Request-ID` (64 karakter), dan UUID v7.
- **Cross-check:** pencocokan payload API terhadap DB transaksi, aturan UU PDP/anonimitas, dan `reversal_reference_id`.

Klasifikasi hasil saat eksekusi:
- **Pass** — hasil aktual sesuai *expected result*.
- **Fail** — hasil aktual menyimpang dari *expected result*.
- **Blocked** — pengujian terhambat dependensi/lingkungan.

## 2. Prasyarat & Data Uji

- Endpoint `GET /api/v1/donations` aktif dengan `Content-Type: application/json`.
- Token uji tersedia untuk tiap scope: `donations:read:full` (K2), `donations:read:summary` (K4/K11), `donations:read:public` (K12), `donations:read`/`donations:read:anonymized`, token kedaluwarsa, dan token tanpa scope.
- Data uji donasi mencakup status `CONFIRMED`, `REVERSED` (berpasangan dengan `reversal_reference_id`), `PENDING`, dan `FAILED`, termasuk transaksi `is_anonymous = true`, kanal `WEB`/`TRANSFER_DIRECT`/`BOOTH`/`RECURRING`/`PAYMENT_LINK`, serta `reference_id` UUID v7.
- Klien/simulator subsistem hilir mendukung pencatatan `X-Request-ID`, pengukuran jeda *retry/backoff* saat `429`/`5xx`/timeout, dan pengecekan deduplikasi berbasis `reference_id`.

## 3. Cross-Check Checklist (Payload, Retry/Backoff, Idempotensi)

1. **Cross-check payload:** cocokkan `reference_id` (UUID v7), nominal, peruntukan, `channel`, waktu konfirmasi, `is_reversed`, dan `reversal_reference_id` dengan DB; pastikan `donor_email`/`donor_phone` hilang pada scope `summary`/`public` dan `donor_name` menjadi `"Hamba Allah"` atau `null` sesuai scope/anonimitas.
2. **Cross-check retry/backoff:** pada klien hilir (atau gateway di depan API), verifikasi jeda antar-percobaan meningkat saat menerima `429`/`503`/timeout dan tidak memicu *retry* pada `400`/`401`/`403`.
3. **Cross-check idempotensi:** pastikan pemanggilan ulang `GET /api/v1/donations` dengan parameter atau `reference_id` yang sama mengembalikan himpunan data yang konsisten dan tidak menggandakan pencatatan/rekap di hilir.

## 4. Skenario Pengujian

| ID Test Case | Teknik / Tipe | Tujuan Pengujian | Langkah Pengujian | Expected Result | Referensi | Actual Result | Status | Catatan |
|---|---|---|---|---|---|---|---|---|
| TC-PD-05-01 | Right | Ambil daftar donasi `CONFIRMED` (`<= 500 ms`) | 1. Kirim `GET /api/v1/donations` dengan Bearer token sah dan `from`/`to` valid.<br>2. Ukur waktu respons dan periksa isi data. | `HTTP 200 OK` dalam `<= 500 ms` (maks. 100 data/halaman); hanya `CONFIRMED` (dan `REVERSED` terkait); `PENDING`/`FAILED` tidak muncul. | AC-PD-05.1, Task_PD05_03 | | Belum diuji | |
| TC-PD-05-02 | Cross-check | Scope `donations:read:full` (K2) & konsistensi reversal | 1. Panggil API dengan token K2.<br>2. Bandingkan `donor_name`, `donor_email`, `donor_phone`, `is_reversed`, dan `reversal_reference_id` dengan DB. | Kontak lengkap tampil; transaksi reversal wajib memuat `is_reversed = true` dan `reversal_reference_id` non-null; nominal asal tidak berubah diam-diam. | AC-PD-05.5, §3.1, §3.2, §3.3 | | Belum diuji | |
| TC-PD-05-03 | Cross-check | Pembatasan UU PDP & anonimitas (K4, K11, K12) | 1. Panggil API dengan token `summary`/`public` atau data `is_anonymous = true`.<br>2. Periksa JSON respons. | `donor_email` dan `donor_phone` dihilangkan; `donor_name` menjadi `"Hamba Allah"` atau `null` sesuai scope; tidak ada PII bocor. | AC-PD-05.2, §3.2, Task_PD05_04 | | Belum diuji | |
| TC-PD-05-04 | Inverse | Tolak token kosong, kedaluwarsa, atau scope kurang | 1. Kirim `GET /api/v1/donations` tanpa `Authorization`, token expired, atau scope tidak sesuai. | Ditolak sebelum query DB dengan `HTTP 401` atau `403` dan format JSON error standar. | AC-PD-05.3, §1, Task_PD05_01 | | Belum diuji | |
| TC-PD-05-05 | Boundary | Validasi header `X-Request-ID` & UUID v7 | 1. Uji `X-Request-ID` 64 vs 65 karakter.<br>2. Uji `reference_id` UUID v7 valid vs tidak valid. | 64 karakter dan UUID v7 valid diterima; 65 karakter atau UUID tidak valid mengembalikan `HTTP 400` (`INVALID_QUERY_PARAMETER`). | §1, §2, §4, Task_PD05_02 | | Belum diuji | |
| TC-PD-05-06 | Boundary | Rentang `from`/`to` (31 hari), `channel`, `page`, `limit` | 1. Uji selisih `from`–`to` 31 vs 32 hari dan `from > to`.<br>2. Uji `channel` di luar enum, `page = 0`, `limit = 0` & `101`. | 31 hari, `page >= 1`, `limit` 1–100, dan enum sah lolos; pelanggaran mengembalikan `HTTP 400` dengan detail field. | AC-PD-05.4, §2, §4, Task_PD05_02 | | Belum diuji | |
| TC-PD-05-07 | Error | Retry & backoff konsumen hilir saat `503`/timeout/`429` | 1. Simulasikan API/proxy mengembalikan `503`, `429`, atau timeout.<br>2. Jalankan klien hilir dengan kebijakan retry/backoff dan catat stempel waktu tiap percobaan. | Percobaan berulang dengan jeda meningkat (*backoff*), tidak membanjiri server; sukses/gagal akhir tercatat beserta `X-Request-ID`. | §1, MsgFlow_ResponseSuccess | | Belum diuji | |
| TC-PD-05-08 | Inverse | Tanpa retry pada error `400`/`401`/`403` | 1. Kirim permintaan dengan parameter/token tidak valid melalui klien hilir.<br>2. Cek jumlah request yang masuk ke K1. | Tidak ada *retry* otomatis untuk `400`/`401`/`403`; error standar langsung dicatat untuk perbaikan kontrak/kredensial. | §1, §2, §4 | | Belum diuji | |
| TC-PD-05-09 | Cross-check | Idempotensi polling ulang & deduplikasi `reference_id` | 1. Panggil `GET /api/v1/donations` dua kali dengan filter/periode yang sama atau `reference_id` identik.<br>2. Bandingkan respons dan hasil ingest di hilir. | Payload konsisten; konsumen hilir melakukan *upsert*/deduplikasi berbasis `reference_id` tanpa *double-count* saldo/laporan. | AC-PD-05.1, §3.1, §3.3 | | Belum diuji | |

## 5. Hasil Ringkasan Pengujian

| Keterangan | Hasil |
|---|---|
| Total Skenario | 9 |
| Lulus (Pass) | - |
| Gagal (Fail) | - |
| Diblokir (Blocked) | - |
| Kesimpulan Umum | - |

## 6. Persetujuan (Sign-off)

| Peran | Nama | Tanggal | Persetujuan |
|---|---|---|---|
| QA / Tester | | | |
| Reviewer / PIC K01 | | | |
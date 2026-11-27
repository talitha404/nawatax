# NawaTax — To Do List Pengembangan

Daftar tugas untuk menyelesaikan pengembangan NawaTax, disusun dari hasil review kode.
Kerjakan berurutan per fase. Usahakan satu item (atau satu kelompok kecil) = satu PR.

Keterangan prioritas: 🔴 tinggi · 🟡 sedang · 🟢 rendah

---

## Fase 0 — Persiapan

- [ ] 🔴 **Validasi aturan pajak dengan konsultan/praktisi pajak**
  - [ ] Tarif PPN yang berlaku (11% vs 12% / DPP nilai lain) — saat ini `VAT_RATE = 0.11`
  - [ ] PPh 15 agen: apakah benar dasar pengenaannya freight bruto?
  - [ ] PPh 21 sub-broker individu: DPP 50% × tarif progresif Pasal 17 (atau skema TER)
  - [ ] PPh 23 tanpa NPWP: 4% (atau sudah diganti aturan NIK/NPWP)
  - [ ] Tarif PPh 15 WPLN (2,64%) dan PPh 26 (20%) beserta mekanisme tax treaty
  - [ ] Apakah status PKP Shipper (`pkp_shipper`) memengaruhi perhitungan?
- [ ] 🔴 **Kumpulkan 5–10 contoh kasus nyata** lengkap dengan angka hasil yang benar
      (Undisclosed, Pure Brokerage, dengan/tanpa split, berbagai status shipowner) → jadi test acuan
- [ ] 🟡 **Tentukan satu target deploy**: Railway (`nixpacks.toml`) **atau** Vercel (`vercel.json`); hapus konfigurasi yang tidak dipakai
- [ ] 🟡 **Buat GitHub Issues** untuk setiap item di dokumen ini, beri label `bug` / `feature` / `chore`
- [ ] 🟢 Perbarui `.env.example` (`APP_NAME=NawaTax`, `APP_LOCALE=id`)

## Fase 1 — Fondasi (testing & keamanan)

- [ ] 🔴 **Unit test untuk `app/Services/ProfitCalculatorService.php`** (belum ada sama sekali)
  - [ ] Skema Undisclosed: input nominal dan input rate × kuantitas
  - [ ] Skema Pure Brokerage: `freight_total` dan `freight_rate × cargo_quantity`
  - [ ] PPh agen: PPh 23 (NPWP / non-NPWP) dan PPh 15
  - [ ] PPh shipowner untuk keempat status + tarif tax treaty
  - [ ] PPN: kombinasi status PKP agen/shipowner, PPN on/off
  - [ ] Split sub-broker: persentase & nominal, entitas badan (PPh 23) & individu (PPh 21 per lapisan)
  - [ ] Pembulatan: PPh dibulatkan ke bawah, PPN dibulatkan ke terdekat
  - [ ] Kasus error: input negatif, split > komisi, skema tidak valid
- [ ] 🔴 **Feature test** untuk `POST /calculate` dan `POST /generate-pdf`
- [ ] 🔴 **Matikan debug di produksi**: ubah `APP_DEBUG` menjadi `false` di `vercel.json` / env Railway
- [ ] 🔴 **Rapikan error handling `app/Http/Controllers/PdfController.php`**
  - [ ] Jangan kirim `$e->getMessage()` mentah ke user, ganti dengan pesan umum
  - [ ] Jangan log seluruh payload (`Log::info('PDF REQUEST:', $data)`)
- [ ] 🟡 **Setup CI (GitHub Actions)**: jalankan `composer install`, `php artisan test`, `vendor/bin/pint --test` di setiap PR
- [ ] 🟢 Hapus `tests/Unit/ExampleTest.php` & `tests/Feature/ExampleTest.php` bila tidak relevan; pindahkan `tests/CalculateRequestTest.php` ke `tests/Feature/` dan rapikan testsuite di `phpunit.xml`

## Fase 2 — Perbaikan bug

- [ ] 🔴 **B1 — Opsi pajak tidak bisa diatur dari UI**
  Engine sudah mendukung `agent_tax_type`, `agent_has_npwp`, `vat_enabled`, `withholding_tax_enabled`,
  `shipowner_tax_treaty_rate`, tapi:
  - [ ] Tambahkan rules-nya di `app/Http/Request/CalculateRequest.php` (sekarang dibuang oleh `validated()`)
  - [ ] Normalisasi boolean-nya di `prepareForValidation()`
  - [ ] Tambahkan input/toggle di `resources/views/calculator/index.blade.php`
  - [ ] Input tarif treaty hanya muncul bila status shipowner = `asing_non_but`
  - [ ] Test: nilai yang dikirim benar-benar sampai ke engine
- [ ] 🔴 **B2 — Desimal hilang di input angka**
  `replace(/\D/g, '')` di `index.blade.php` (baris ±146 & ±150) menghapus koma/titik, `12,5` → `125`
  - [ ] Dukung desimal untuk `freight_rate*`, `cargo_quantity`, `split_value` (format id-ID: koma sebagai desimal)
  - [ ] Pastikan nilai yang dikirim ke server memakai titik desimal
- [ ] 🔴 **B3 — Error 500 saat split nominal > komisi bruto**
  - [ ] Tangkap `InvalidArgumentException` di `CalculatorController::calculate()` dan kembalikan sebagai error validasi (`back()->withErrors(...)->withInput()`)
  - [ ] Atau tambahkan pengecekan ini di `withValidator()` pada `CalculateRequest`
- [ ] 🟡 **B4 — `shipowner_status` wajib untuk semua skema**
  Ubah menjadi `required_if:transaction_scheme,undisclosed` agar konsisten dengan engine
- [ ] 🟡 **B5 — PDF tidak sesuai skema Pure Brokerage**
  Di `resources/views/pdf/report.blade.php`, tampilkan skema transaksi, freight total / rate × kuantitas, dan % komisi; sembunyikan baris yang tidak relevan
- [ ] 🟡 **B6 — Angka PDF berasal dari browser**
  Ubah `/generate-pdf` agar menerima input mentah lalu menghitung ulang lewat `ProfitCalculatorService` (pakai `CalculateRequest`)
- [ ] 🟢 **B7 — `pkp_shipper` tidak dipakai**: implementasikan sesuai hasil validasi Fase 0, atau hapus dari form & request
- [ ] 🟢 Rapikan `routes/web.php`: route `/` dan `/calculator` duplikat, hapus salah satu atau redirect

## Fase 3 — Fitur baru

- [ ] 🔴 **Tarif pajak dipindah ke file config** (`config/tax.php`) agar perubahan regulasi tidak perlu ubah kode
- [ ] 🟡 **Perhitungan real-time di sisi klien** (sesuai klaim README) — atau pakai `fetch` ke endpoint JSON tanpa reload halaman
- [ ] 🟡 **Multi-mata uang**: input freight dalam USD + kurs (mis. kurs pajak KMK), hasil tetap dalam IDR
- [ ] 🟡 **Rincian PPh 21 per lapisan tarif** di halaman hasil dan PDF
- [ ] 🟡 **Simpan & bandingkan skenario** (localStorage dulu, tetap tanpa login)
- [ ] 🟢 **Ekspor Excel/CSV** hasil perhitungan
- [ ] 🟢 **Identitas transaksi di PDF**: nama kapal, voyage, nama pihak, nomor referensi
- [ ] 🟢 Pilihan bahasa (ID/EN) untuk label dan laporan

## Fase 4 — Rilis & dokumentasi

- [ ] 🟡 Perbarui `README.md`: daftar fitur sesuai kondisi terbaru, satu link live demo, cara menjalankan test
- [ ] 🟡 Tambahkan disclaimer di aplikasi & PDF: hasil bersifat estimasi, bukan nasihat pajak
- [ ] 🟡 Uji manual di produksi: hitung semua skema + unduh PDF
- [ ] 🟢 Buat `CHANGELOG.md` dan tag rilis (mis. `v1.1.0`)

---

### Definition of Done untuk tiap item
1. Ada test yang mencakup perubahan, dan semua test lulus di CI
2. `pint --test` bersih
3. Sudah dicoba manual di lokal (`composer dev`)
4. PR di-merge ke `main` dan issue terkait ditutup

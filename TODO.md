# NawaTax — To Do List Pengembangan

Daftar tugas untuk menyelesaikan pengembangan NawaTax, disusun dari hasil review kode,
hasil validasi aturan pajak, dan kebutuhan klien.
Kerjakan berurutan per fase. Usahakan satu item (atau satu kelompok kecil) = satu PR.

Keterangan prioritas: 🔴 tinggi · 🟡 sedang · 🟢 rendah · 👤 kebutuhan klien

---

## Kebutuhan Klien (acuan utama)

- [ ] 👤🔴 **Hasil perhitungan disajikan sebagai tabel angka yang jelas dalam dokumen PDF**
  - [ ] PDF berisi teks dan tabel asli (bisa diseleksi/disalin), **bukan gambar/screenshot**
  - [ ] Setiap baris menampilkan dasar pengenaan, tarif, dan hasil, sehingga perhitungan bisa dicek ulang manual
        (contoh: `DPP Rp110.000 × 12% = Rp13.200`)
  - [ ] Angka rata kanan, format Rupiah id-ID, ada subtotal dan total
- [ ] 👤🔴 **Menampilkan nilai awal dan rincian pos-pos aliran uang**
  - [ ] Bagian "Nilai Awal": freight owner/shipper atau freight total, kuantitas, rate, % komisi, biaya operasional
  - [ ] Bagian "Rincian Pos": kas masuk dari shipper, kas keluar ke shipowner, biaya operasional,
        pembayaran ke sub-broker, hingga net profit
- [ ] 👤🔴 **Penanda khusus untuk transaksi yang berhubungan dengan kantor pajak**
  - [ ] Tandai pos **setor PPN kurang bayar** (PPN keluaran − PPN masukan)
  - [ ] Tandai pos **PPh yang dipotong pihak lain** (PPh agen dipotong shipper) → agen menerima bukti potong
  - [ ] Tandai pos **PPh yang dipotong & disetor agen** (PPh shipowner, PPh 21/23 sub-broker) → agen menerbitkan bukti potong
  - [ ] Bedakan visual & keterangan: "Disetor ke negara" vs "Bukti potong diterima" vs "Bukti potong diterbitkan"
  - [ ] Tampilkan juga sifat pajak (final / tidak final)
  - [ ] Ringkasan "Total kewajiban ke kantor pajak" di halaman hasil dan PDF
  - [ ] Penanda tetap terbaca di PDF hitam-putih (ikon/label teks, jangan hanya warna)

## Fase 0 — Persiapan

- [x] ~~Validasi aturan pajak~~ — keputusan:
  - [x] **PPN**: tarif 12% × DPP Nilai Lain 11/12 (setara 11%); hasil & PDF **wajib menampilkan DPP Nilai Lain dan tarif 12%** seperti faktur Coretax
  - [x] **PPh 15 pelayaran dalam negeri**: 1,2% × peredaran bruto, final
  - [x] **PPh 15 untuk agen**: hanya boleh di skema **Undisclosed**, saat agen bertindak sebagai pengangkut
  - [x] **PPh 21 sub-broker individu**: 50% × tarif progresif Pasal 17, **dihitung per transaksi** (belum kumulatif)
  - [x] **PPh 23**: 2%; **pilihan 4% tetap ada** untuk penerima tanpa NPWP/NIK valid
  - [x] **PPh 15 WPLN (BUT)**: 2,64%, final · **PPh 26**: 20%, bisa turun/bebas dengan tax treaty (SKD/DGT)
  - [x] **PKP Shipper**: hanya keterangan di hasil & PDF, tidak mengubah angka
  - [ ] Konfirmasi metode pembulatan PPN: DPP 11/12 dibulatkan dulu lalu × 12%, atau langsung 11% (bisa beda Rp1)
- [ ] 🔴 **Kumpulkan 5–10 contoh kasus nyata** lengkap dengan angka hasil yang benar
      (Undisclosed, Pure Brokerage, dengan/tanpa split, berbagai status shipowner) → jadi test acuan
- [ ] 🟡 **Tentukan satu target deploy**: Railway (`nixpacks.toml`) **atau** Vercel (`vercel.json`); hapus konfigurasi yang tidak dipakai
- [ ] 🟡 **Buat GitHub Issues** untuk setiap item di dokumen ini, beri label `bug` / `feature` / `chore` / `client`
- [ ] 🟢 Perbarui `.env.example` (`APP_NAME=NawaTax`, `APP_LOCALE=id`)

## Fase 1 — Fondasi (testing & keamanan)

- [ ] 🔴 **Unit test untuk `app/Services/ProfitCalculatorService.php`** (belum ada sama sekali), sesuai keputusan Fase 0
  - [ ] Skema Undisclosed: input nominal dan input rate × kuantitas
  - [ ] Skema Pure Brokerage: `freight_total` dan `freight_rate × cargo_quantity`
  - [ ] PPh agen: PPh 23 (2% / 4%) dan PPh 15 (hanya Undisclosed)
  - [ ] PPh shipowner untuk keempat status + tarif tax treaty (termasuk 0%) + flag final
  - [ ] PPN: DPP Nilai Lain 11/12 × 12%, kombinasi status PKP agen/shipowner, PPN on/off
  - [ ] Split sub-broker: persentase & nominal, entitas badan (PPh 23) & individu (PPh 21 per lapisan)
  - [ ] Pembulatan: PPh dibulatkan ke bawah, PPN sesuai metode yang dikonfirmasi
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
  - [ ] Label NPWP: "Punya NPWP/NIK valid" (tidak dicentang → PPh 23 4%)
  - [ ] Input tarif treaty hanya muncul bila status shipowner = `asing_non_but`
  - [ ] Test: nilai yang dikirim benar-benar sampai ke engine
- [ ] 🔴 **B2 — Desimal hilang di input angka**
  `replace(/\D/g, '')` di `index.blade.php` (baris ±146 & ±150) menghapus koma/titik, `12,5` → `125`
  - [ ] Dukung desimal untuk `freight_rate*`, `cargo_quantity`, `split_value` (format id-ID: koma sebagai desimal)
  - [ ] Pastikan nilai yang dikirim ke server memakai titik desimal
- [ ] 🔴 **B3 — Error 500 saat split nominal > komisi bruto**
  - [ ] Tangkap `InvalidArgumentException` di `CalculatorController::calculate()` dan kembalikan sebagai error validasi (`back()->withErrors(...)->withInput()`)
  - [ ] Atau tambahkan pengecekan ini di `withValidator()` pada `CalculateRequest`
- [ ] 🔴 **B8 — PPh 15 WPLN (BUT) tidak ditandai final**
  Di `calculateShipownerTax()`, `'is_final' => $data['shipowner_status'] === 'siupal'` → ubah agar `asing_but` juga final
- [ ] 🔴 **B9 — PPh 15 agen bisa dipakai di skema Pure Brokerage**
  - [ ] Tolak `agent_tax_type = pph15` bila skema `pure_brokerage` (di `CalculateRequest` dan `normalizeInput()`)
  - [ ] Sembunyikan/nonaktifkan opsi PPh 15 di form saat skema Pure Brokerage
- [ ] 🟡 **B4 — `shipowner_status` wajib untuk semua skema**
  Ubah menjadi `required_if:transaction_scheme,undisclosed` agar konsisten dengan engine
- [ ] 🟡 **B5 — PDF tidak sesuai skema Pure Brokerage**
  Di `resources/views/pdf/report.blade.php`, tampilkan skema transaksi, freight total / rate × kuantitas, dan % komisi; sembunyikan baris yang tidak relevan
- [ ] 🟡 **B6 — Angka PDF berasal dari browser**
  Ubah `/generate-pdf` agar menerima input mentah lalu menghitung ulang lewat `ProfitCalculatorService` (pakai `CalculateRequest`)
- [ ] 🟡 **B7 — `pkp_shipper` tidak dipakai**
  Jadikan keterangan di hasil & PDF (mis. "Shipper PKP: PPN dapat dikreditkan shipper"), tanpa mengubah angka
- [ ] 🟢 Rapikan `routes/web.php`: route `/` dan `/calculator` duplikat, hapus salah satu atau redirect

## Fase 3 — Fitur baru

- [ ] 🔴 **Tampilan PPN format Coretax** (keputusan Fase 0)
  - [ ] Engine mengembalikan `dpp_nilai_lain` (11/12 × dasar), `rate` 12%, dan nominal PPN
  - [ ] Halaman hasil & PDF menampilkan: Harga Jual/Penggantian → DPP Nilai Lain (11/12) → PPN 12%
- [ ] 🔴 **Tarif pajak dipindah ke file config** (`config/tax.php`) agar perubahan regulasi tidak perlu ubah kode
- [ ] 🔴 **Redesign halaman hasil & PDF** sesuai bagian *Kebutuhan Klien* (tabel nilai awal, rincian pos, penanda pajak)
- [ ] 🟡 **Rincian PPh 21 per lapisan tarif** di halaman hasil dan PDF
- [ ] 🟡 **Perhitungan real-time di sisi klien** (sesuai klaim README) — atau pakai `fetch` ke endpoint JSON tanpa reload halaman
- [ ] 🟡 **Multi-mata uang**: input freight dalam USD + kurs (mis. kurs pajak KMK), hasil tetap dalam IDR
- [ ] 🟡 **Simpan & bandingkan skenario** (localStorage dulu, tetap tanpa login)
- [ ] 🟢 **Ekspor Excel/CSV** hasil perhitungan
- [ ] 🟢 **Identitas transaksi di PDF**: nama kapal, voyage, nama pihak, nomor referensi
- [ ] 🟢 Pilihan bahasa (ID/EN) untuk label dan laporan

> Di luar cakupan saat ini: PPh 21 kumulatif per sub-broker dalam satu tahun (sementara dihitung per transaksi).

## Fase 4 — Rilis & dokumentasi

- [ ] 🟡 Perbarui `README.md`: daftar fitur sesuai kondisi terbaru, satu link live demo, cara menjalankan test
- [ ] 🟡 Tambahkan disclaimer di aplikasi & PDF: hasil bersifat estimasi, bukan nasihat pajak
- [ ] 🟡 Review PDF bersama klien menggunakan contoh kasus nyata dari Fase 0
- [ ] 🟡 Uji manual di produksi: hitung semua skema + unduh PDF
- [ ] 🟢 Buat `CHANGELOG.md` dan tag rilis (mis. `v1.1.0`)

---

### Definition of Done untuk tiap item
1. Ada test yang mencakup perubahan, dan semua test lulus di CI
2. `pint --test` bersih
3. Sudah dicoba manual di lokal (`composer dev`)
4. Untuk item 👤: sudah dicek terhadap kebutuhan klien
5. PR di-merge ke `main` dan issue terkait ditutup

# ChainlyParkir

Parkir tanpa kasir demo ekosistem Chainly — live di https://zmsg.my.id/chainlyparkir/

- Masuk: ambil tiket QR (lokasi, jenis kendaraan, plat)
- Keluar: scan QR tiket (kamera BarcodeDetector / kode manual), durasi & tarif per jam dihitung otomatis
- Tarif: grace period gratis, jam pertama + jam berikutnya dibulatkan ke atas, cap per 24 jam, motor/mobil beda tarif, 5 lokasi
- Bayar QRIS saldo ChainlyBank / ChainlyPay pakai PIN (debit persis sebesar tarif, mutasi otomatis), lalu palang terbuka otomatis
- Langganan bulanan parkir Rp0, riwayat parkir, simulasi waktu untuk mencoba tarif
- Satu akun ChainlySSO, status ChainlyVerify, ID/EN, iOS-style bottom nav

Demo fiktif untuk portofolio. Semua data hanya di localStorage browser; QR tiket/QRIS adalah QR demo.

## Menjalankan
Buka `public/index.html` lewat server statis apa pun, atau `npm run dev`.

## Tes
`npm test` — mengekstrak `calcFee` dari bundle dan memeriksa tarif persis (grace, pembulatan jam, cap 24 jam, multi-hari).

# TxExplain — jurnal progres

Bahan video update Winter Challenge (progres 30% + pembelajaran 30% + refleksi 20%).
Ditulis jujur, termasuk yang gagal.

## 14 Des 2026 — Hari 1: MVP jadi

**Masalah yang mau dipecahkan**
Log transaksi Solana dan error Anchor (`custom program error: 0x1771`,
"simulation failed") tidak bisa dibaca pemula. Builder baru membuang waktu
berjam-jam menebak kenapa transaksinya gagal. Saya mau alat yang menerjemahkan
satu signature transaksi jadi bahasa manusia — Inggris dan Indonesia, karena
saya builder dari Indonesia dan hampir semua penjelasan yang ada berbahasa Inggris.

**Yang dibangun hari ini**
- Satu file HTML statis (vanilla JS, tanpa build, tanpa API key, tanpa konek wallet).
- Input cerdas: signature → jelaskan transaksi; alamat wallet → daftar 10 transaksi
  terakhir; kode error mentah (`0x1771`, `6001`) → terjemahkan.
- Penjelasan: status sukses/gagal, fee, penandatangan, efek bersih untuk
  penandatangan (bayar/terima apa), daftar transfer, perubahan saldo SOL & token,
  program yang terlibat (kamus 24 program populer), dan untuk yang gagal:
  instruksi mana yang gagal, program apa, kode error + artinya, saran perbaikan.
- Kamus error: Anchor framework (100–3014), SPL Token (0–19), runtime Solana
  (BlockhashNotFound, InsufficientFundsForFee, dll.), Jupiter 6001, plus parser
  baris `AnchorError` dari log.
- Toggle EN/ID penuh, desain gelap mobile-friendly, 3 contoh transaksi mainnet
  nyata siap klik untuk demo.

**Tantangan nyata yang ditemui (dan pelajarannya)**
1. **Rate limit RPC publik itu nyata.** Saat memindai transaksi contoh,
   `getSignaturesForAddress` di RPC publik Solana membalas HTTP 429
   ("Too many requests for a specific RPC call") setelah beberapa puluh
   panggilan cepat. Pelajaran: aplikasi yang bergantung pada RPC publik harus
   punya endpoint cadangan dan pesan error yang jujur — sekarang TxExplain
   fallback ke publicnode dan tidak berpura-pura berhasil.
2. **Transaksi versi 1.** Transaksi pertama yang saya ambil ditolak dengan
   "Transaction version (1) is not supported" karena saya set
   `maxSupportedTransactionVersion: 0`. Solana sudah punya format transaksi
   lebih baru dari yang saya kira. Fix: set ke 1.
3. **Instruksi transfer SPL "polos" tidak membawa mint/desimal.**
   `transferChecked` lengkap, tapi `transfer` inner di dalam swap Jupiter
   hanya berisi jumlah mentah. Awalnya UI menampilkan "? token" — memalukan.
   Solusi: cocokkan akun sumber/tujuan ke tabel `pre/postTokenBalances` untuk
   mengambil mint + desimalnya. Pelajaran: data paling bisa dipercaya di
   transaksi Solana adalah diff saldo, bukan instruksi.
4. **Mencari contoh transfer SOL sederhana ternyata susah.** Memindai ratusan
   transaksi dari feed System Program dan satu blok penuh: hampir semuanya
   bot/DeFi, transfer SOL polos ≥0,01 SOL dengan ≤2 instruksi tidak ketemu.
   Contoh ketiga akhirnya transfer USDC sederhana — yang justru mengajarkan
   hal menarik: pengirim juga membayar 0,001886 SOL rent untuk token account
   penerima. Itu detail yang pemula tidak tahu dan TxExplain menampilkannya.
5. **Kode error 6001 tidak universal.** 6001 di Jupiter = slippage, tapi
   program Anchor lain bebas memakai 6001 untuk arti lain (error kustom mulai
   dari 6000). Kalau user menempel kode tanpa konteks, TxExplain sekarang
   bilang "kalau dari Jupiter…" dan menyarankan tempel signature-nya —
   tidak mengarang kepastian.

**Verifikasi**
- Logika inti diuji di Node terhadap RPC mainnet live: 3 contoh di atas
  menghasilkan penjelasan yang benar di EN dan ID (swap 1.932 USDC →
  1.932,867 USDT; gagal slippage 6001 hanya bayar fee 0,000009401 SOL;
  transfer 0,154598 USDC).
- UI di-screenshot headless (Chromium) dengan data transaksi asli yang
  disuntikkan — render bersih di lebar 900px. Catatan jujur: fetch langsung
  dari Chromium di VM ini gagal karena proxy egress VM (sertifikat MITM tidak
  dipercaya Chromium), jadi jalur fetch browser belum terverifikasi di VM;
  jalur yang sama terverifikasi lewat Node. Di browser biasa user, fetch ke
  RPC publik adalah pola standar.
- Belum di-deploy ke hosting publik, belum diposting/disubmit apa pun.

**Refleksi**
Yang paling saya pelajari hari ini bukan soal UI, tapi soal kejujuran data:
diff saldo tidak berbohong, instruksi bisa menyesatkan, dan kode error tanpa
konteks program tidak punya arti tunggal. Alat penerjemah yang mengarang
penyebab lebih berbahaya daripada explorer mentah.

**Langkah berikutnya**
1. Deploy publik gratis (GitHub Pages/Vercel) setelah persetujuan.
2. Ikut sesi online Winter Challenge pertama (15 Des: Privacy on Solana with
   Helius) + tanya eligibility peserta Indonesia ke STVN.
3. Rekam video update 1: masalah → demo 3 contoh → yang dipelajari.
4. Tambah kamus program/token dari transaksi gagal nyata; mode tempel log
   simulasi; toggle devnet.

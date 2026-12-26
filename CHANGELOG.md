# Changelog

## 1.0.2 — 2026-12-26
- **Keselamatan:** alamat IP dalam jejak audit tidak lagi boleh dipalsukan melalui header `CF-Connecting-IP`. Tetapan baharu **Sumber alamat IP** (pentadbir laman sahaja).
- **Tindakan diperlukan jika laman anda di belakang Cloudflare:** pilih *Cloudflare* di Tetapan selepas kemas kini. Jika tidak, jejak audit akan merekod IP Cloudflare, bukan IP pengguna.
- Pautan `?tab[]=…` yang tidak sah tidak lagi menyebabkan ralat 500.

## 1.0.1 — 2026-10-02
- Penyata: baki awal akaun yang bermula pada hari pertama tempoh kini dikira dalam "Baki awal tempoh" (sebelum ini dipaparkan sebagai "akaun baharu").
- Butang Simpan dalam borang Tetapan tidak lagi melebar penuh.
- Tangkapan skrin README.

## 1.0.0 — 2026-10-02
- Keluaran pertama: lejar penerimaan/pembayaran/pindahan, berbilang akaun dengan baki awal, kategori boleh ubah, dokumen sokongan peribadi.
- Ringkasan dengan carta bulanan, Penyata Penerimaan & Pembayaran (bulanan/tahunan/julat) boleh cetak + CSV.
- Tutup bulan, pembatalan bersebab, jejak audit penuh.
- Peranan Bendahari dan akses "Lihat sahaja" per pengguna.
- Integrasi pilihan dengan plugin Kariah & Khairat Masjid.
- Pengemas kini automatik melalui GitHub Releases.

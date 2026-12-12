# Kasirin

Prototipe aplikasi kasir untuk UMKM anak muda: warung, kopi kekinian, thrift, jastip, sampai jualan di TikTok Shop. Dibikin super simpel, tulisan besar, dan ditemani maskot **Momo** si bakpao.

Semua jalan di browser HP, tanpa server. Datanya tersimpan di HP (localStorage).

<p align="center"><img src="promo/01.png" width="13%"> <img src="promo/02.png" width="13%"> <img src="promo/03.png" width="13%"> <img src="promo/04.png" width="13%"> <img src="promo/05.png" width="13%"> <img src="promo/06.png" width="13%"> <img src="promo/07.png" width="13%"></p>

## Fitur

> **Kasir gratis, jualan makin laris.** Gratis 100% buat UMKM.

- **Foto barang → langsung jadi Story**: ambil foto, pilih barang dan gaya (Ready hari ini, Menu baru, Promo, Tinggal dikit, Udah buka), Momo bikinin gambar Story 1080x1920 lengkap harga, nama toko, dan QR order. Sekali ketuk posting ke IG/WA (Web Share), caption otomatis disalin.
- **Video tutorial ala Story** (sekitar 50 detik) dengan suara Momo yang natural (dibuat pakai ElevenLabs, file di `audio/`), jadi nggak perlu banyak baca. Kalau audionya gagal dimuat, otomatis pakai suara bawaan HP.
- **Mulai gampang**: layar sambutan pilih jenis usaha (kopi, warung, makanan, thrift, jastip), mulai dari nol atau pakai data contoh, tur singkat bareng Momo, dan misi pertama ala game.
- **Kasir cepat**: ketuk barang atau ketik/ngomong santai ("jual 2 kopsu sama roti, bayar qris"). Bayar Tunai (kembalian otomatis), QRIS, GoPay, DANA, atau Kasbon. Struk dikirim lewat WhatsApp atau dicetak ke printer thermal Bluetooth 58mm (ESC/POS lewat Web Bluetooth).
- **Asisten AI Momo**: paham singkatan dan salah ketik, bisa jawab "minggu ini paling laku apa?", kasih ide promo dan caption. Kalau AI tidak tersedia, ada parser sederhana sebagai cadangan.
- **Dashboard sapaan**: Momo nyapa pakai nama kamu, omzet, laba bersih, dan jumlah transaksi hari ini langsung kelihatan.
- **Foto produk & scan barcode**: foto langsung dari kamera, scan barcode pakai kamera HP (BarcodeDetector) atau alat scanner USB/Bluetooth.
- **Pengeluaran & laba bersih**: catat biaya (bisa lewat ketik santai: "keluar 20rb beli plastik"), laba bersih otomatis.
- **Ekspor ke Excel** (.xlsx): ringkasan, transaksi, barang terjual, pengeluaran, stok. Cocok buat pengajuan KUR.
- **Status Lunas / Belum lunas** di riwayat transaksi.
- **Suara "cring", getar, mode ringkas, tema musiman** (17-an, Ramadan, Lebaran, akhir tahun).
- **Stok otomatis**: berkurang tiap terjual, ada peringatan stok menipis.
- **Buku kasbon**: catat utang, bayar sebagian, tagih lewat WhatsApp sekali ketuk.
- **Laporan**: omzet, untung kotor, terlaris, jam paling rame, cara bayar, grafik 7 hari.
- **Studio konten**: kartu rekap ala Wrapped plus caption + hashtag siap posting dari data jualan (bisa dibikinin AI).
- **Struk estetik**: tampilan struk ala receipt dengan QR untuk pesan lagi lewat WhatsApp.
- **Target harian**: progress bar omzet, ada perayaan kecil kalau tembus.
- **Backup & pulihkan**: salin kode atau simpan file backup. Ada pengingat mingguan "Amanin data jualanmu" buat simpan ke Excel, karena Kasirin gratis tanpa server dan data cuma ada di HP.
- **Gamifikasi**: streak harian dan badge pencapaian.
- **Toko online tanpa website**: profil toko (foto, bio, alamat, jam buka, IG/TikTok, warna), foto produk, pilihan pembayaran (QRIS, GoPay, DANA, OVO, transfer, bayar di tempat). Satu link yang beneran bisa dibuka pembeli (data toko dikompres di dalam link, tanpa server), pesanan masuk lewat WhatsApp. Ada tombol bagikan ke WA dan kartu Story IG dengan QR.
- **QRIS di kasir**: upload gambar QRIS, tunjukin ke pelanggan langsung dari layar kasir.
- Mode gelap otomatis mengikuti setelan HP.

## Link tetap (selalu versi terbaru)

| Apa | URL |
|---|---|
| Halaman web (landing) | https://maliknazif123.github.io/Kasirin/download/ |
| Buka aplikasi di browser | https://maliknazif123.github.io/Kasirin/ |
| Download APK terbaru | https://github.com/Maliknazif123/Kasirin/releases/download/android-tes/kasirin-tes.apk |
| Halaman rilis (APK + video) | https://github.com/Maliknazif123/Kasirin/releases/tag/android-tes |
| Video demo tegak (Story/Reels) | https://maliknazif123.github.io/Kasirin/promo/video/kasirin-demo-9x16.mp4 |
| Video demo landscape (YouTube) | https://maliknazif123.github.io/Kasirin/promo/video/kasirin-demo-16x9.mp4 |
| Video tutorial cara pakai (tegak) | https://maliknazif123.github.io/Kasirin/promo/video/kasirin-tutorial-9x16.mp4 |
| Video tutorial cara pakai (landscape) | https://maliknazif123.github.io/Kasirin/promo/video/kasirin-tutorial-16x9.mp4 |
| Kebijakan privasi (Play Store) | https://maliknazif123.github.io/Kasirin/privacy/ |
| Kode sumber | https://github.com/Maliknazif123/Kasirin |

## Aplikasi Android (Play Store)

Folder [`android/`](android/) berisi proyek Android Studio (Trusted Web Activity) buat build AAB ke Play Store. Panduan lengkap di [android/README.md](android/README.md). Bahan promosi dan teks Play Store ada di [promo/PROMOSI.md](promo/PROMOSI.md).

## Coba langsung

Demo: https://maliknazif123.github.io/Kasirin/

Buka di Chrome HP, lalu ketuk **Pasang di HP** (atau menu ⋮ → Instal aplikasi) supaya Kasirin muncul di layar utama dan tetap jalan offline.

## Cara mencoba dari kode

Buka `index.html` di browser (paling pas di Chrome HP). Data awal adalah contoh, bisa dikosongkan dari tab Laporan.

Catatan: fitur AI dan mic memakai kemampuan halaman artifact Claude, jadi aktif saat dibuka sebagai artifact. Di link demo, Momo memakai mode biasa (parser kalimat sederhana). Printer Bluetooth butuh Chrome di Android/desktop dan halaman yang dibuka langsung (bukan di dalam iframe yang memblokir Bluetooth).

## Teknologi

HTML, CSS, dan JavaScript murni dalam satu file, plus PWA (manifest + service worker) supaya bisa di-install dan offline. Font Plus Jakarta Sans. Maskot digambar dengan SVG.

## Gambar promosi

Folder `promo/` berisi 6 gambar 1290×2796 siap pakai untuk App Store / Play Store.

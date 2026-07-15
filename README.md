# RaisGarage — Business Overview

## 1. Nama Bisnis, Deskripsi, dan Value Proposition

**Nama bisnis:** RaisGarage
**Deskripsi:** RaisGarage adalah toko online yang menjual sparepart motor original — oli, kampas rem, v-belt, aki, coolant, ban, dan lampu — dengan fokus pada kepercayaan (produk asli, bukan KW) dan kecepatan (stok siap kirim 1–2 hari).

**Value proposition:**
> "Sparepart asli, dicek satu-satu, siap pasang hari ini."

Tiga pilar yang membedakan RaisGarage dari toko sparepart online lain:
1. **Keaslian terverifikasi** — setiap produk punya kode part dan sebagian dilengkapi QR code pabrikan untuk cek keaslian.
2. **Kecepatan** — estimasi kirim 1–2 hari untuk kota-kota besar di Jawa.
3. **Kejelasan kecocokan** — deskripsi produk mencantumkan spesifikasi teknis (ukuran, tipe, kompatibilitas), bukan sekadar foto dan harga.

## 2. Target Market & Segmentasi Pelanggan

| Segmen | Karakteristik | Kebutuhan utama |
|---|---|---|
| Pemilik motor harian (retail) | Usia 20–45, motor matic/bebek, melek belanja online | Harga jelas, part yang benar-benar cocok, panduan pemasangan |
| Bengkel kecil & mekanik lepas | Beli rutin/berkala, sensitif harga & ketersediaan stok | Harga grosir, stok konsisten, kecepatan restock |
| Pemula/perempuan pengendara | Awam soal spesifikasi teknis | Deskripsi produk yang mudah dipahami, bantuan chat/CS |

Segmentasi geografis awal difokuskan ke Bandung dan Jawa Barat, lalu diperluas ke kota besar lain di Pulau Jawa setelah proses logistik stabil.

## 3. Analisis Pasar Singkat & Kompetitor

Pasar sparepart motor online di Indonesia tumbuh seiring populasi motor yang besar dan kebiasaan servis mandiri (DIY) yang meningkat, terutama pasca-pandemi. Pembeli makin nyaman membeli part non-mesin (kampas rem, oli, lampu, aki) secara online karena risikonya rendah dan harga lebih transparan dibanding di bengkel.

**Kompetitor:**
- **Marketplace besar (Tokopedia/Shopee toko sparepart)** — jangkauan luas, tapi kualitas & keaslian produk bervariasi antar penjual, ulasan sering jadi satu-satunya jaminan.
- **Toko resmi AHM/dealer online** — keaslian terjamin, tapi harga cenderung lebih tinggi dan pilihan merek terbatas ke satu brand.
- **Toko sparepart lokal offline** — cepat untuk kebutuhan mendadak, tapi tidak ada histori harga/stok yang bisa dicek dari rumah.

**Posisi RaisGarage:** di antara ketiganya — kurasi seketat toko resmi, harga sekompetitif marketplace, dan kejelasan info produk yang biasanya hanya didapat dari toko offline langganan.

## 4. Strategi Manajemen Produk & Katalog

- **Kategori:** Mesin, Kelistrikan, Ban & Velg, Oli & Filter, Rem, Transmisi/CVT — dipilih berdasarkan bagian motor yang paling sering diganti berkala, memudahkan pelanggan mencari sesuai kebutuhan servis.
- **Kode part (mis. `RG-014`)** dicantumkan di setiap produk agar pelanggan bengkel bisa cepat referensi ulang saat repeat order.
- **Deskripsi menarik:** setiap produk memuat deskripsi manfaat singkat + daftar spesifikasi teknis (ukuran, tipe, kompatibilitas kendaraan), bukan hanya nama dan harga.
- **Visual konsisten:** foto produk latar putih, proporsi seragam, agar katalog terasa rapi walau berasal dari sumber gambar berbeda-beda.
- **Indikator stok:** label "stok terbatas" muncul otomatis saat stok < 15 unit, mendorong urgensi beli tanpa perlu diskon berlebihan.

## 5. Model Bisnis & Revenue Stream

RaisGarage menjalankan **model retail online (buy low, sell higher — reseller/distributor sparepart)**:

- **Penjualan langsung (utama):** margin dari selisih harga beli grosir ke distributor/APM dan harga jual ke konsumen.
- **Ongkos kirim berjenjang:** gratis ongkir di atas Rp 300.000 untuk mendorong nilai keranjang lebih besar (upsell alami).
- **Potensi jangka menengah:** harga grosir khusus untuk bengkel mitra yang order rutin (B2B), dan paket bundling (mis. "paket servis CVT": v-belt + oli gardan).

## 6. Strategi Harga, Promosi, dan Diskon

- **Penetapan harga:** cost-plus dengan acuan harga pasar marketplace sejenis, dijaga tetap kompetitif tanpa menekan margin agar keaslian produk tetap terjamin.
- **Promosi peluncuran:** gratis ongkir untuk pembelian pertama dan minimum belanja tertentu (sudah tercermin di aturan ongkir gratis ≥ Rp 300.000).
- **Diskon musiman:** potongan harga menjelang musim mudik (servis motor sebelum perjalanan jauh) dan hari belanja nasional (12.12, Harbolnas).
- **Bundling:** paket hemat kombinasi part yang sering diganti bersamaan (oli + oli gardan, atau kampas depan + belakang).

## 7. Proses Checkout & Simulasi Payment Gateway

Alur checkout pada website (implementasi vanilla JS, tanpa backend nyata):

1. Pelanggan menambah produk ke keranjang (`localStorage`, bertahan walau tab ditutup).
2. Klik **Checkout** membuka halaman/step checkout berisi form data pengiriman (nama, telepon, alamat, kota) dengan validasi sederhana (format nomor telepon, panjang minimum alamat).
3. Pelanggan memilih metode pembayaran: **QRIS** atau **Virtual Account** (disimulasikan sebagai representasi integrasi **Midtrans**), atau **COD**.
4. Submit form men-generate **nomor pesanan (order ID)** dan menampilkan ringkasan total sebagai simulasi konfirmasi pembayaran — tidak ada transaksi uang sungguhan karena ini adalah prototipe front-end.

**Catatan integrasi production:** pada implementasi nyata, tombol "Buat Pesanan" akan memanggil endpoint backend yang membuat transaksi di **Midtrans Snap API**, menerima callback status pembayaran, lalu memperbarui status pesanan — bagian ini di luar cakupan prototipe statis saat ini.

## 8. Rencana SEO, Keamanan, dan Pemeliharaan

**SEO:**
- Judul & meta description halaman menyebutkan kategori produk utama (oli, kampas rem, aki motor, dst.) agar cocok dengan kata kunci pencarian umum.
- Struktur heading (`h1` hero, `h2` per seksi) konsisten untuk keterbacaan mesin pencari.
- Rencana lanjut: halaman detail produk sebagai URL terpisah (bukan hanya modal) agar setiap part bisa diindeks individual, plus sitemap.xml dan schema.org `Product` markup.

**Keamanan:**
- Karena saat ini murni front-end statis, tidak ada data sensitif tersimpan di server. Data keranjang hanya ada di `localStorage` milik browser pelanggan sendiri.
- Saat backend & pembayaran nyata ditambahkan: gunakan HTTPS wajib, validasi input di server (bukan hanya di JS client), serta tidak pernah menyimpan data kartu/pembayaran langsung — didelegasikan penuh ke payment gateway (Midtrans/Xendit) yang sudah PCI-DSS compliant.

**Pemeliharaan:**
- Update data produk & stok dilakukan lewat file `products.js` (untuk versi statis) atau CMS/dashboard admin (untuk versi production).
- Review berkala harga vs kompetitor tiap bulan.
- Backup rutin data pesanan begitu backend nyata tersedia.

## 9. Rencana Penggunaan Data Analytics untuk Pengambilan Keputusan

Website mengintegrasikan placeholder **Google Analytics (gtag.js)** dengan event kustom berikut, dipicu langsung dari interaksi pelanggan di `app.js`:

| Event | Kapan terpicu | Insight yang didapat |
|---|---|---|
| `search` | Pelanggan mengetik di kolom pencarian | Kata kunci yang dicari tapi mungkin tidak ketemu → sinyal produk baru yang perlu di-stock |
| `view_item` | Membuka detail produk | Produk paling sering dilihat → kandidat dipromosikan di hero/homepage |
| `add_to_cart` | Menambah produk ke keranjang | Rasio lihat-ke-tambah per produk → efektivitas deskripsi/harga |
| `remove_from_cart` | Menghapus produk dari keranjang | Sinyal keberatan harga atau salah pilih produk |
| `begin_checkout` | Masuk ke halaman checkout | Titik awal funnel akhir |
| `purchase` | Pesanan berhasil dibuat | Conversion rate, average order value, produk terlaris |

**Metrik utama yang dipantau:**
- **Bounce rate** halaman utama — indikasi apakah hero/copy cukup menarik untuk membuat pengunjung scroll ke katalog.
- **Conversion rate** = `purchase` / total sesi — mengukur efektivitas keseluruhan funnel dari kunjungan sampai bayar.
- **Cart abandonment rate** = (`begin_checkout` − `purchase`) / `begin_checkout` — mengukur di mana pelanggan batal di tahap akhir, memicu evaluasi form checkout atau opsi pembayaran.
- **Produk terlaris & paling sering dicari** dari `view_item` dan `search` — dipakai untuk keputusan restock dan produk mana yang perlu didiskon atau dipromosikan.

---

# Dokumentasi Teknis

## Struktur Folder

```
raisgarage/
├── index.html      → halaman utama (home, checkout, success — SPA sederhana)
├── style.css        → seluruh styling
├── products.js      → data produk (sumber data katalog)
├── app.js           → logika: render katalog, filter/search, cart, checkout, analytics
├── README.md        → dokumen ini
└── images/          → foto produk
```

## Stack Teknis

**Pure HTML + CSS + JavaScript (vanilla)** — tanpa framework atau build tool. Dipilih karena:
- Skala katalog masih kecil (9 produk), tidak butuh state management framework.
- Memudahkan deploy langsung ke GitHub Pages tanpa proses build.
- Menjaga bundle size minimal untuk performa loading yang cepat di koneksi mobile.

## Fitur yang Diimplementasikan

- ✅ Navbar + hero banner responsif
- ✅ Katalog 9 produk dengan foto, harga, kode part, dan status stok
- ✅ Filter kategori + pencarian nama/kode produk secara real-time
- ✅ Modal detail produk dengan spesifikasi & pemilih kuantitas
- ✅ Keranjang belanja (add / update quantity / remove / total otomatis) tersimpan di `localStorage`
- ✅ Halaman checkout dengan form + validasi + simulasi metode pembayaran (QRIS/VA/COD)
- ✅ Halaman konfirmasi pesanan dengan nomor order
- ✅ Smooth scrolling & animasi fade-up pada kartu produk
- ✅ Placeholder integrasi Google Analytics dengan 6 custom event
- ✅ Footer lengkap dengan info kontak & tautan

## Cara Deploy ke GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: RaisGarage e-commerce site"
git branch -M main
git remote add origin <URL_REPO_ANDA>
git push -u origin main
```

Lalu di repo GitHub: **Settings → Pages → Source: branch `main`, folder `/root`** → simpan. URL live akan muncul di bagian yang sama setelah beberapa menit.

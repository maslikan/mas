# Toko Maslikan

Website katalog dan toko online berbasis [StorefrontKit](https://github.com/IAMBOYYY/storefront-kit), disiapkan untuk GitHub Pages.

## Fitur
- Katalog produk dari `products.json` tanpa backend.
- Halaman detail produk, keranjang, dan checkout.
- Checkout mengirim ringkasan pesanan ke WhatsApp **6285171090220**.
- Tampilan responsif untuk HP dan desktop.
- Deploy otomatis melalui GitHub Actions.

## Publikasi GitHub Pages
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **GitHub Actions**.
3. Pastikan workflow **Deploy to GitHub Pages** aktif.
4. Setelah workflow selesai, buka https://maslikan.github.io/mas/

## Menambah produk
Edit file `products.json` di root repository. Bentuk data:

```json
[
  {
    "id": "produk-001",
    "name": "Nama produk",
    "price": 25000,
    "category": "Kategori",
    "description": "Deskripsi produk.",
    "image": "https://alamat-gambar-produk.jpg",
    "stock": 10
  }
]
```

Harga diisi angka Rupiah tanpa titik. Gunakan URL gambar HTTPS yang dapat diakses publik. Setelah commit, katalog diperbarui otomatis.

## Keamanan dan batasan GitHub Pages
GitHub Pages adalah hosting statis. Versi ini tidak menanam GitHub Token atau password admin di repository publik. Pengelolaan produk dilakukan dengan mengedit `products.json` di GitHub. Pesanan dikirim ke WhatsApp; website statis ini tidak menyimpan database pesanan terpusat.

Template sumber: https://github.com/IAMBOYYY/storefront-kit

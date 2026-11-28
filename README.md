# Aqualux Coffee

Landing page responsif untuk UMKM **Aqualux Coffee** dengan nuansa warna hangat (*cream* dan *espresso*), katalog menu dinamis, maskot kursor interaktif berbasis **GSAP**, ikon **SVG inline**, serta alur pemesanan langsung ke WhatsApp.

## Fitur Utama

- **Maskot Kursor Interaktif (GSAP)**: Karakter mengikuti pergerakan kursor di layar desktop dengan efek transisi halus, respons saat mengarah ke elemen interaktif, dan tombol *toggle* aktif/nonaktif di *navbar*.
- **Katalog Menu Dinamis**: Data menu dikelola terpusat melalui array `MENU_ITEMS` di JavaScript dan mendukung filter kategori.
- **Alur Pemesanan WhatsApp**: Modal pemesanan menyusun ringkasan pesanan beserta catatan pembeli ke format pesan WhatsApp otomatis.
- **Ikon SVG Inline**: Seluruh ikon antarmuka dan maskot menggunakan SVG inline sehingga tidak bergantung pada CDN ikon eksternal atau ikon ganda.
- **Tata Letak Responsif**: Menyesuaikan tampilan pada perangkat *mobile*, tablet, dan desktop.

## Struktur Proyek

```text
aqualux-coffee/
├── index.html
└── README.md

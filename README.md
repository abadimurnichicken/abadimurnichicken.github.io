# Menu aMc – Abadi Murni Chicken

Menu digital Abadi Murni Chicken (aMc), Pengkolan Kendal, Cirebon.

## Struktur folder
```
menu-amc/
├── index.html            ← halaman menu
├── README.md
└── assets/
    ├── pages/            ← gambar tiap halaman menu (menu-01.webp … menu-15.webp)
    ├── thumbs/           ← gambar kecil untuk "Semua Halaman"
    ├── logo-amc.webp     ← logo di header (dipotong dari halaman Pesan Online)
    ├── Menu-aMc.pdf      ← PDF versi ringan untuk diunduh pelanggan
    └── og-image.jpg      ← gambar pratinjau saat link dibagikan di WhatsApp/IG
```

## Mengganti atau menambah halaman
1. Simpan gambar baru di `assets/pages/` dan `assets/thumbs/` (rasio 3:4, mis. 1536×2048 dan 300×400).
2. Buka `index.html`, cari `const halaman = [`, lalu tambah/ubah baris `{ file: "menu-16", judul: "Nama Halaman" }`.
3. Supaya muncul di filter utama (bar bawah, maksimal 4), tambahkan `utama: "Teks Pendek"` di baris itu.

## Link langsung ke halaman tertentu
Tambahkan `#nomor` di akhir link, contoh: `.../menu-amc/#11` langsung membuka halaman Ayam Jumbo.

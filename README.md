# Menu Kantin KVKS Kuala Selangor

## Spesifikasi aplikasi

| Medan | Nilai |
|---|---|
| Nama penuh | Menu Kantin KVKS Kuala Selangor |
| Nama pendek | Kantin KVKS |
| Warna tema | `#0175c2` |
| ID pakej Android | `io.github.mimoka17.kantin` |
| Bahasa | Melayu (`ms`) |
| URL GitHub Pages | https://mimoka17.github.io/kantin/ |

> ID pakej Android di atas menggunakan nama pengguna GitHub `mimoka17` dan nama projek `kantin`. Kekalkan ID ini apabila memilih package/application ID dalam alat pembungkusan Android.

## Struktur projek

```text
kantin/
├── index.html
├── manifest.json
├── README.md
├── css/
│   └── style.css
├── js/
│   └── app.js
└── img/
    ├── logo.png
    ├── icon-192.png
    └── icon-512.png
```

## Teknologi dan fail utama

- `index.html` ialah halaman utama dan memautkan `manifest.json`.
- `css/style.css` mengawal gaya paparan; warna tema utama ialah `#0175c2`.
- `js/app.js` memaparkan menu dan tarikh. Pemboleh ubah senarai menu dinamakan `senaraiMenu`, dan pemalar mata wang ialah `MATA_WANG`.
- `manifest.json` menyimpan nama, nama pendek, URL mula, paparan, warna dan ikon aplikasi.
- `img/icon-192.png` dan `img/icon-512.png` ialah ikon aplikasi dalam saiz yang diperlukan.

## Pengujian

1. Jalankan projek menggunakan Live Server atau pelayan web tempatan.
2. Buka Chrome DevTools dengan `F12`.
3. Pilih **Application → Manifest** dan semak nama, warna tema serta kedua-dua ikon.
4. Selepas perubahan dihantar ke GitHub, buka https://mimoka17.github.io/kantin/ dan ulang semakan.
5. Tangkap skrin bahagian Manifest sebagai bukti tugasan.

## Nota service worker

Fail `sw.js` tidak ditambah dalam versi ini. Bahan tugasan pada halaman 8 menyatakan fail tersebut akan dibina pada Minggu 8. Oleh itu, ujian mod luar talian menggunakan service worker belum termasuk dalam hasil Minggu 4 ini.

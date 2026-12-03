
# TEMPLATE PORTAL TRANSPARANSI KEUANGAN MASJID

Template website sederhana untuk menampilkan laporan keuangan masjid secara digital menggunakan GitHub Pages.

## 1. Struktur Folder

Susun file dan folder seperti berikut:

```text
portal-masjid/
│
├── index.html
├── config.json
├── profil-masjid.md
├── README.md
│
├── assets/
│   └── img/
│       ├── banner-masjid.webp
│       ├── banner-masjid-hp.webp
│       ├── aset-wakaf.png
│       └── favicon.ico
│
└── data/
    ├── kematian.json
    │
    ├── kas/
    │   ├── daftar.json
    │   ├── kas-2026-01.json
    │   └── kas-2026-02.json
    │
    └── wakaf/
        ├── daftar.json
        ├── wakaf-2026-01.json
        └── wakaf-2026-02.json
```

## 2. Mengubah Identitas Masjid

Buka file `config.json`.

Ubah bagian berikut sesuai identitas masjid:

```json
"identitas": {
    "judulBrowser": "Portal Transparansi Keuangan Masjid Anda",
    "namaPengelola": "Pengelola",
    "namaMasjid": "Nama Masjid Anda",
    "alamat": "Alamat Masjid Anda",
    "jabatanKetua": "Ketua Pengelola Masjid",
    "tempatCetak": "Kota Anda,"
}
```

Anda juga dapat mengubah:

- Nama menu navigasi.
- Judul laporan.
- Nama bendahara.
- Mata uang.
- Teks footer.
- Pesan berbagi WhatsApp.

Untuk mengubah pesan WhatsApp, edit bagian `share.pesan`.

Variabel yang dapat digunakan:

| Variabel | Fungsi |
|---|---|
| `{namaMasjid}` | Nama masjid |
| `{alamat}` | Alamat masjid |
| `{periode}` | Judul laporan aktif |
| `{url}` | Alamat website |

## 3. Mengganti Banner Masjid

Ganti gambar contoh dengan banner masjid sendiri.

Nama file harus tetap sama agar tidak perlu mengubah kode HTML.

| File | Ukuran yang disarankan |
|---|---|
| banner-masjid.webp | 2040 × 528 piksel |
| banner-masjid-hp.webp | 1080 × 450 piksel |
| aset-wakaf.png | Bebas, menyesuaikan dokumentasi |
| favicon.ico | 32 × 32 piksel |

Simpan seluruh gambar di:

`assets/img/`

Banner desktop digunakan untuk tampilan komputer, sedangkan banner HP digunakan untuk tampilan ponsel.

## 4. Menambahkan Data Kas Jum'at

Buat file `data/kas/daftar.json`.

Contoh:

```json
[
    {
        "id": "kas-2026-01",
        "judul": "Januari 2026",
        "file": "kas-2026-01.json"
    },
    {
        "id": "kas-2026-02",
        "judul": "Februari 2026",
        "file": "kas-2026-02.json"
    }
]
```

Selanjutnya buat file `kas-2026-01.json`.

Contoh isi:

```json
{
    "id": "kas-2026-01",
    "periode": "Januari 2026",
    "saldo_awal": 1000000,
    "transaksi": [
        {
            "no": 1,
            "tanggal": "02-01-2026",
            "uraian": "Kas Jum'at",
            "masuk": 250000,
            "keluar": 0
        },
        {
            "no": 2,
            "tanggal": "09-01-2026",
            "uraian": "Pembelian perlengkapan masjid",
            "masuk": 0,
            "keluar": 100000
        }
    ]
}
```

Untuk menambahkan periode baru:

1. Buat file JSON periode baru di folder `data/kas/`.
2. Tambahkan nama file tersebut ke `data/kas/daftar.json`.
3. Simpan perubahan.

Website akan membaca daftar arsip secara otomatis.

## 5. Menambahkan Data Wakaf

Gunakan struktur yang sama dengan data kas.

Lokasi:

`data/wakaf/`

Buat file `daftar.json`:

```json
[
    {
        "id": "wakaf-2026-01",
        "judul": "Januari 2026",
        "file": "wakaf-2026-01.json"
    }
]
```

Contoh `wakaf-2026-01.json`:

```json
{
    "id": "wakaf-2026-01",
    "periode": "Januari 2026",
    "saldo_awal": 0,
    "transaksi": [
        {
            "no": 1,
            "tanggal": "05-01-2026",
            "uraian": "Penerimaan dana wakaf",
            "masuk": 500000,
            "keluar": 0
        },
        {
            "no": 2,
            "tanggal": "10-01-2026",
            "uraian": "Pembelian material pembangunan",
            "masuk": 0,
            "keluar": 150000
        }
    ]
}
```

## 6. Menambahkan Data Dana Kematian

Data kematian menggunakan satu file:

`data/kematian.json`

Contoh:

```json
{
    "id": "kematian",
    "periode": "Tahun 2026",
    "saldo_awal": 2000000,
    "transaksi": [
        {
            "no": 1,
            "tanggal": "03-01-2026",
            "uraian": "Iuran anggota",
            "masuk": 300000,
            "keluar": 0
        },
        {
            "no": 2,
            "tanggal": "12-01-2026",
            "uraian": "Santunan kematian",
            "masuk": 0,
            "keluar": 500000
        }
    ]
}
```

## 7. Mengubah Profil Masjid

Edit file:

`profil-masjid.md`

File ini digunakan untuk menampilkan informasi pada menu Aset Wakaf & Info.

Anda dapat menambahkan:

- Sejarah berdirinya masjid.
- Sambutan pengurus.
- Struktur organisasi.
- Informasi tanah wakaf.
- Dokumentasi pembangunan.
- Inventaris masjid.
- Informasi kontak.

Untuk menampilkan gambar:

```markdown
![Dokumentasi Aset Wakaf](assets/img/aset-wakaf.png)
```

## 8. Memasang Website di GitHub Pages

1. Login ke akun GitHub.
2. Buat repository baru.
3. Upload seluruh file dan folder sesuai struktur di atas.
4. Buka menu **Settings** pada repository.
5. Pilih **Pages**.
6. Pada bagian Build and deployment, pilih **Deploy from a branch**.
7. Pilih branch `main` dan folder `/ (root)`.
8. Klik **Save**.
9. Tunggu proses publikasi selesai.
10. Buka alamat website yang diberikan GitHub Pages.

## 9. Catatan Penting

- Jangan mengubah nama file yang digunakan oleh sistem tanpa menyesuaikan path di `index.html`.
- Pastikan semua file JSON menggunakan format JSON yang valid.
- Gunakan angka tanpa titik atau simbol mata uang pada nilai transaksi.
- Saldo awal harus sesuai dengan saldo akhir periode sebelumnya.
- Setiap periode baru harus didaftarkan pada `daftar.json`.
- Nama file dan path memperhatikan huruf besar dan kecil.
- Gunakan GitHub Pages untuk menjalankan website karena sistem memerlukan akses `fetch()` ke file JSON dan Markdown.
- Website ini merupakan template tampilan dan publikasi laporan, bukan sistem autentikasi atau aplikasi input transaksi.

**Penting:** Seluruh file keuangan yang dipublikasikan di GitHub Pages dapat diakses oleh publik. Jangan menyimpan informasi pribadi, nomor rekening sensitif, atau data anggota yang bersifat rahasia.

---

**Template Portal Transparansi Keuangan Masjid**

Silakan sesuaikan identitas, banner, data transaksi, dan profil masjid sebelum dipublikasikan.

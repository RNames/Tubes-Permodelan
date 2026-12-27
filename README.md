# Tugas Besar Pemodelan Perangkat Lunak (DDD & Context Mapping)

**Studi Kasus:** Sistem Manajemen Perizinan Siswa Sekolah  
**Tim:** 6 Anggota (6 Bounded Context)

---

## Struktur Folder

```text
Tubes-Permodelan/
├── README.md                                          # Ringkasan proyek, struktur folder, & checklist
├── referensi/
│   └── Tugas Besar Pemodelan (Pengganti UAS).pdf      # Soal, ketentuan pengumpulan, & rubrik penilaian
├── docs/
│   └── dokumentasi_ddd_sistem_perizinan_siswa.md      # Dokumentasi final DDD (Class Diagram + Context Map Package Diagram)
└── diagrams/
    ├── vpp/                                           # File proyek Visual Paradigm (NIM_Nama_DDD.vpp)
    └── exports/                                       # Hasil ekspor gambar (PNG/PDF) diagram dari Visual Paradigm
```

---

## Ringkasan Pembagian 6 Bounded Context

| Anggota | Bounded Context (Nama Package) | Kategori Domain |
| :--- | :--- | :--- |
| Anggota 1 | `Manajemen Akses dan Admin` | Supporting Domain |
| Anggota 2 | `Manajemen Profil Sekolah` | Supporting Domain |
| Anggota 3 | `Manajemen Kesiswaan` | Supporting Domain |
| Anggota 4 | `Manajemen Perizinan` | **Core Domain** |
| Anggota 5 | `Pelaporan dan Statistik` | Supporting Domain |
| Anggota 6 | `Manajemen Notifikasi` | Generic Domain |

---

## Dokumen Utama

* **Soal & Rubrik:** [`referensi/Tugas Besar Pemodelan (Pengganti UAS).pdf`](referensi/Tugas%20Besar%20Pemodelan%20%28Pengganti%20UAS%29.pdf)
* **Dokumentasi Lengkap DDD & Context Map:** [`docs/dokumentasi_ddd_sistem_perizinan_siswa.md`](docs/dokumentasi_ddd_sistem_perizinan_siswa.md)

---

## Ketentuan Pengumpulan

* **Format File:** `diagrams/vpp/NIM_Nama_DDD.vpp`
* **Isi Proyek Visual Paradigm:**
  1. `Class Diagram DDD` *(Class Diagram dengan 6 UML Package)*
  2. `Context Map` *(Package Diagram dengan 6 UML Package yang sama + 1 External System, panah `D -> U`, 4 pola DDD, dan Note alasan pada setiap hubungan)*

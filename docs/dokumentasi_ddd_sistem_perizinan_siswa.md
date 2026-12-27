# Dokumentasi Pemodelan Perangkat Lunak (DDD & Context Mapping)
## Sistem Manajemen Perizinan Siswa Sekolah

Dokumen ini menjadi acuan lengkap Tugas Besar Pemodelan Perangkat Lunak (Pengganti UAS) untuk 6 anggota tim, mencakup studi kasus, daftar istilah bisnis (*Ubiquitous Language*), pembagian 6 Bounded Context, **Diagram 1: Class Diagram DDD**, **Diagram 2: Context Map (Package Diagram)**, serta panduan pemindahan ke Visual Paradigm.

---

## 1. Studi Kasus

**Sistem Manajemen Perizinan Siswa Sekolah** adalah sistem yang mengelola proses pengajuan, persetujuan, pemantauan, notifikasi, hingga pelaporan izin terlambat masuk (*late entry*) dan izin keluar lingkungan sekolah (*exit permit*) secara terdigitalisasi.

### Alur Bisnis Utama
1. **Pengaturan Profil Sekolah:** Pihak sekolah mendaftarkan identitas resmi sekolah, kontak, serta nama kepala sekolah sebagai data master acuan.
2. **Pengelolaan Admin & Akses:** Sekolah mendaftarkan petugas sistem (`SUPER_ADMIN` dan `ADMIN_PIKET`) yang berwenang memverifikasi dan menyetujui/menolak permohonan izin.
3. **Pendataan Kesiswaan:** Data siswa aktif beserta penempatan kelas dan tahun ajarannya dikelola untuk memvalidasi kelayakan siswa sebelum mengajukan izin.
4. **Pengajuan & Persetujuan Perizinan (Core Domain):** Siswa mengajukan permohonan izin dengan mencantumkan alasan, jenis izin (`LATE_ENTRY` / `EXIT_PERMIT`), serta jadwal waktu izin. Admin meninjau pengajuan untuk disetujui (`APPROVED`) atau ditolak (`REJECTED`) dan menerbitkan *Domain Event* keputusan izin.
5. **Pengiriman Notifikasi:** Setelah keputusan izin diterbitkan melalui `PermitDecisionEvent`, sistem secara otomatis membuat dan mengirimkan pemberitahuan ke siswa melalui Email atau WhatsApp Gateway.
6. **Pelaporan & Statistik:** Secara berkala, sekolah menyusun laporan rekapitulasi jumlah keterlambatan dan izin keluar per siswa serta total keseluruhannya untuk kebutuhan evaluasi.

---

## 2. Daftar Istilah Bisnis (*Ubiquitous Language*)

| Istilah Bisnis | Definisi dalam Domain |
| :--- | :--- |
| **School Profile** | Identitas resmi sekolah yang mencakup nama sekolah, kepala sekolah, dan informasi kontak. |
| **School Contact** | Rincian informasi kontak resmi sekolah (alamat, telepon, email). |
| **Admin User** | Petugas sekolah yang memiliki hak akses mengelola sistem dan berwenang menyetujui/menolak izin siswa. |
| **User Role** | Tingkat kewenangan admin dalam sistem, terdiri dari `SUPER_ADMIN` dan `ADMIN_PIKET`. |
| **Student** | Siswa terdaftar pada suatu sekolah beserta status keaktifannya untuk mengajukan perizinan. |
| **Class Placement** | Informasi penempatan kelas dan tahun ajaran seorang siswa. |
| **Student Permit** | Dokumen permohonan izin siswa beserta jenis, jadwal, status keputusan, dan informasi persetujuannya. |
| **Permit Type** | Kategori perizinan siswa, terdiri dari `LATE_ENTRY` (terlambat masuk) dan `EXIT_PERMIT` (izin keluar sekolah). |
| **Permit Status** | Status proses perizinan siswa: `PENDING` (menunggu), `APPROVED` (disetujui), atau `REJECTED` (ditolak). |
| **Permit Schedule** | Rincian jadwal waktu izin (tahun ajaran, waktu kedatangan untuk *late entry*, serta waktu keluar dan kembali untuk *exit permit*). |
| **Approval Info** | Catatan pengesahan izin yang memuat identitas admin penyetuju dan waktu persetujuan. |
| **Permit Decision Event** | *Domain Event* yang diterbitkan ketika status perizinan diputuskan (`APPROVED` atau `REJECTED`). |
| **Permit Report** | Dokumen laporan periodik yang merangkum data perizinan siswa pada periode tertentu. |
| **Permit Summary** | Ringkasan jumlah keterlambatan dan izin keluar yang dikelompokkan per siswa. |
| **Statistics Calculator** | *Domain Service* yang menghitung agregasi total keterlambatan dan izin keluar dari kumpulan rekap siswa. |
| **Notification** | Transaksi pengiriman pesan pemberitahuan kepada siswa terkait keputusan status izinnya. |
| **Notification Content** | Isi pesan notifikasi yang memuat kontak penerima (email/nomor WhatsApp), judul, dan isi pesan. |

---

## 3. Pembagian 6 Bounded Context untuk 6 Anggota

Sistem dibagi menjadi **6 Bounded Context bisnis murni** (total **18 class** mencakup 5 stereotype DDD: `«Aggregate Root»`, `«Value Object»`, `«Domain Service»`, `«Repository»`, dan `«Domain Event»`):

| Anggota | Bounded Context (Nama Package) | Kategori Domain | Elemen di Diagram 1 (Class Diagram DDD) | Tanggung Jawab di Diagram 2 (Context Map) |
| :--- | :--- | :--- | :--- | :--- |
| **Anggota 1** | `Manajemen Akses dan Admin` | Supporting | `AdminUser` (`«Aggregate Root»`), `UserRole` (`«Value Object»`) | Relasi `Manajemen Akses dan Admin (D)` ──> `Manajemen Profil Sekolah (U)` (`OHS / Published Language`) + Note |
| **Anggota 2** | `Manajemen Profil Sekolah` | Supporting | `SchoolProfile` (`«Aggregate Root»`), `SchoolContact` (`«Value Object»`) | Pihak Upstream master + pengecekan kesamaan nama 6 Package & integrasi akhir file `.vpp` |
| **Anggota 3** | `Manajemen Kesiswaan` | Supporting | `Student` (`«Aggregate Root»`), `ClassPlacement` (`«Value Object»`) | Relasi `Manajemen Kesiswaan (D)` ──> `Manajemen Profil Sekolah (U)` (`OHS / Published Language`) + Note |
| **Anggota 4** | `Manajemen Perizinan` | **Core Domain** | `StudentPermit` (`«Aggregate Root»`), `PermitType`, `PermitStatus`, `PermitSchedule`, `ApprovalInfo` (`«Value Object»`), `PermitDecisionEvent` (`«Domain Event»`), `StudentPermitRepository` (`«Repository»`) | 2 relasi `Customer / Supplier` ke `Manajemen Akses dan Admin (U)` & `Manajemen Kesiswaan (U)` + Note |
| **Anggota 5** | `Pelaporan dan Statistik` | Supporting | `PermitReport` (`«Aggregate Root»`), `PermitSummary` (`«Value Object»`), `StatisticsCalculator` (`«Domain Service»`) | Relasi `Pelaporan dan Statistik (D)` ──> `Manajemen Perizinan (U)` (`Conformist`) + Note |
| **Anggota 6** | `Manajemen Notifikasi` | Generic | `Notification` (`«Aggregate Root»`), `NotificationContent` (`«Value Object»`) | 2 relasi `Anticorruption Layer (ACL)` ke `Manajemen Perizinan (U)` & `Email / WhatsApp Gateway (U)` + Note |

---

## 4. Rincian Desain Domain per Bounded Context

### 4.1. Manajemen Akses dan Admin (Anggota 1)
* **Aggregate Root:** `AdminUser` (`adminId`)
* **Value Object:** `UserRole` (`SUPER_ADMIN`, `ADMIN_PIKET`)
* **Aturan Bisnis:** Mengecek status super admin (`isSuperAdmin()`), memvalidasi kewenangan menyetujui izin (`canApprovePermit()`), dan mengubah peran petugas (`changeRole()`).
* **Referensi Lintas Context (via ID):** Merujuk ke `SchoolProfile` melalui `schoolId`.

### 4.2. Manajemen Profil Sekolah (Anggota 2)
* **Aggregate Root:** `SchoolProfile` (`schoolId`)
* **Value Object:** `SchoolContact` (`address`, `phone`, `email`)
* **Aturan Bisnis:** Memperbarui informasi kontak sekolah (`updateContact()`) dan mengganti nama kepala sekolah (`updateHeadmaster()`).
* **Referensi Lintas Context (via ID):** Menjadi penyedia identitas `schoolId` bagi context lain.

### 4.3. Manajemen Kesiswaan (Anggota 3)
* **Aggregate Root:** `Student` (`studentId`)
* **Value Object:** `ClassPlacement` (`className`, `academicYear`)
* **Aturan Bisnis:** Memproses kenaikan kelas siswa (`promoteClass()`) dan memvalidasi kelayakan izin berdasarkan status siswa aktif (`isActive` melalui `isEligibleForPermit()`).
* **Referensi Lintas Context (via ID):** Merujuk ke `SchoolProfile` melalui `schoolId`.

### 4.4. Manajemen Perizinan — Core Domain (Anggota 4)
* **Aggregate Root:** `StudentPermit` (`permitId`)
* **Value Object:** `PermitType` (`LATE_ENTRY`, `EXIT_PERMIT`), `PermitStatus` (`PENDING`, `APPROVED`, `REJECTED`), `PermitSchedule` (`academicYear`, `arrivalTime`, `exitTime`, `returnTime`), dan `ApprovalInfo` (`approvedById`, `approvedByName`, `approvedAt`)
* **Domain Event:** `PermitDecisionEvent` (`eventId`, `permitId`, `studentId`, `decisionStatus`, `occurredAt`)
* **Repository:** `StudentPermitRepository` (`save()`, `findById()`, `findByStudentId()`)
* **Aturan Bisnis:** Menyetujui izin (`approve()`) dan menolak izin (`reject()`) yang masing-masing menerbitkan `PermitDecisionEvent`, memeriksa status tunggu (`isPending()`), serta menghitung durasi izin dalam menit (`getDurationMinutes()`).
* **Referensi Lintas Context (via ID):** Merujuk ke `Student` melalui `studentId` dan ke `AdminUser` melalui `approvedById`.

### 4.5. Pelaporan dan Statistik (Anggota 5)
* **Aggregate Root:** `PermitReport` (`reportId`)
* **Value Object:** `PermitSummary` (`studentId`, `studentName`, `className`, `lateCount`, `exitCount`)
* **Domain Service:** `StatisticsCalculator` (`calculateTotalLate()`, `calculateTotalExit()`)
* **Aturan Bisnis:** Menambahkan ringkasan per siswa (`addSummary()`), serta menghitung ulang total keterlambatan dan total izin keluar menggunakan `StatisticsCalculator` (`recalculateTotals()`).
* **Referensi Lintas Context (via ID):** Merujuk ke `StudentPermit` melalui daftar `permitIds` dan ke `Student` melalui `studentId`.

### 4.6. Manajemen Notifikasi (Anggota 6)
* **Aggregate Root:** `Notification` (`notificationId`)
* **Value Object:** `NotificationContent` (`recipientContact`, `title`, `messageBody`)
* **Aturan Bisnis:** Menandai pesan berhasil terkirim (`markAsSent()`), menandai kegagalan pengiriman (`markAsFailed()`), serta mencoba kirim ulang (`retry()`).
* **Referensi Lintas Context (via ID):** Merujuk ke `StudentPermit` melalui `permitId` (dikonsumsi dari `PermitDecisionEvent` melalui ACL).

---

## 5. Diagram 1: Class Diagram DDD (Mermaid)

> **Catatan DDD:** Aggregate pada Bounded Context lain hanya dirujuk melalui atribut ID (`schoolId`, `studentId`, `approvedById`, `permitIds`, `permitId`), **tanpa garis relasi objek langsung lintas Package**.

```mermaid
classDiagram
    direction TB

    %% ANGGOTA 1: MANAJEMEN AKSES DAN ADMIN
    namespace Manajemen_Akses_dan_Admin {
        class AdminUser {
            <<Aggregate Root>>
            -adminId : String
            -schoolId : String
            -name : String
            -email : String
            -role : UserRole
            +isSuperAdmin() boolean
            +canApprovePermit() boolean
            +changeRole(newRole : UserRole) void
        }

        class UserRole {
            <<Value Object>>
            SUPER_ADMIN
            ADMIN_PIKET
            +isSuperAdmin() boolean
        }
    }

    %% ANGGOTA 2: MANAJEMEN PROFIL SEKOLAH
    namespace Manajemen_Profil_Sekolah {
        class SchoolProfile {
            <<Aggregate Root>>
            -schoolId : String
            -schoolName : String
            -headmasterName : String
            -contact : SchoolContact
            +updateContact(contact : SchoolContact) void
            +updateHeadmaster(name : String) void
        }

        class SchoolContact {
            <<Value Object>>
            -address : String
            -phone : String
            -email : String
        }
    }

    %% ANGGOTA 3: MANAJEMEN KESISWAAN
    namespace Manajemen_Kesiswaan {
        class Student {
            <<Aggregate Root>>
            -studentId : String
            -schoolId : String
            -fullName : String
            -email : String
            -isActive : boolean
            -placement : ClassPlacement
            +promoteClass(newPlacement : ClassPlacement) void
            +isEligibleForPermit() boolean
        }

        class ClassPlacement {
            <<Value Object>>
            -className : String
            -academicYear : String
        }
    }

    %% ANGGOTA 4: MANAJEMEN PERIZINAN (CORE DOMAIN)
    namespace Manajemen_Perizinan {
        class StudentPermit {
            <<Aggregate Root>>
            -permitId : String
            -studentId : String
            -reason : String
            -type : PermitType
            -status : PermitStatus
            -schedule : PermitSchedule
            -approvalInfo : ApprovalInfo
            +approve(adminId : String, adminName : String) PermitDecisionEvent
            +reject(adminId : String, adminName : String) PermitDecisionEvent
            +isPending() boolean
            +getDurationMinutes() long
        }

        class PermitType {
            <<Value Object>>
            LATE_ENTRY
            EXIT_PERMIT
        }

        class PermitStatus {
            <<Value Object>>
            PENDING
            APPROVED
            REJECTED
        }

        class PermitSchedule {
            <<Value Object>>
            -academicYear : String
            -arrivalTime : long
            -exitTime : long
            -returnTime : long
            +calculateDurationMinutes() long
        }

        class ApprovalInfo {
            <<Value Object>>
            -approvedById : String
            -approvedByName : String
            -approvedAt : long
        }

        class PermitDecisionEvent {
            <<Domain Event>>
            -eventId : String
            -permitId : String
            -studentId : String
            -decisionStatus : PermitStatus
            -occurredAt : long
        }

        class StudentPermitRepository {
            <<Repository>>
            +save(permit : StudentPermit) void
            +findById(permitId : String) StudentPermit
            +findByStudentId(studentId : String) List~StudentPermit~
        }
    }

    %% ANGGOTA 5: PELAPORAN DAN STATISTIK
    namespace Pelaporan_dan_Statistik {
        class PermitReport {
            <<Aggregate Root>>
            -reportId : String
            -periodLabel : String
            -permitIds : List~String~
            -totalLateEntry : int
            -totalExitPermit : int
            -summaries : List~PermitSummary~
            +addSummary(summary : PermitSummary) void
            +recalculateTotals(calculator : StatisticsCalculator) void
        }

        class PermitSummary {
            <<Value Object>>
            -studentId : String
            -studentName : String
            -className : String
            -lateCount : int
            -exitCount : int
            +getTotalCount() int
        }

        class StatisticsCalculator {
            <<Domain Service>>
            +calculateTotalLate(summaries : List~PermitSummary~) int
            +calculateTotalExit(summaries : List~PermitSummary~) int
        }
    }

    %% ANGGOTA 6: MANAJEMEN NOTIFIKASI
    namespace Manajemen_Notifikasi {
        class Notification {
            <<Aggregate Root>>
            -notificationId : String
            -permitId : String
            -channel : String
            -status : String
            -content : NotificationContent
            +markAsSent() void
            +markAsFailed() void
            +retry() void
        }

        class NotificationContent {
            <<Value Object>>
            -recipientContact : String
            -title : String
            -messageBody : String
        }
    }

    %% RELASI INTERNAL BOUNDED CONTEXT
    AdminUser "1" *-- "1" UserRole : memiliki peran
    SchoolProfile "1" *-- "1" SchoolContact : memiliki kontak
    Student "1" *-- "1" ClassPlacement : ditempatkan di

    StudentPermit "1" *-- "1" PermitType : bertipe
    StudentPermit "1" *-- "1" PermitStatus : berstatus
    StudentPermit "1" *-- "1" PermitSchedule : memiliki jadwal
    StudentPermit "1" *-- "0..1" ApprovalInfo : disetujui dengan
    StudentPermit ..> PermitDecisionEvent : menerbitkan
    StudentPermitRepository ..> StudentPermit : menyimpan

    PermitReport "1" *-- "0..*" PermitSummary : memuat rekap
    StatisticsCalculator ..> PermitSummary : menghitung
    PermitReport ..> StatisticsCalculator : menggunakan

    Notification "1" *-- "1" NotificationContent : berisi pesan
```

---

## 6. Diagram 2: Context Map (Package Diagram)

Diagram 2 dibuat di Visual Paradigm menggunakan **Package Diagram** dengan nama diagram **`Context Map`**.

### Aturan Penting Package Diagram Context Map
* **Nama 6 Package wajib sama persis dengan Diagram 1** (tanpa tambahan `(U)`, `(D)`, `(U/D)`, atau `[Core]` di dalam nama Package). Untuk menandai Core Domain di Visual Paradigm, gunakan stereotype `«Core Domain»` atau warna kotak berbeda tanpa mengubah namanya.
* **Peran Upstream (`U`) dan Downstream (`D`)** ditempelkan pada **setiap garis hubungan** beserta nama polanya.
* **Arah panah Dependency UML (`- - - >`)** selalu menunjuk dari **Downstream (`D`) ke Upstream (`U`)**.
* **4 pola DDD berbeda** diterapkan: `OHS / Published Language`, `Customer / Supplier`, `Conformist`, dan `Anticorruption Layer (ACL)` (melebihi syarat minimal 3 pola).

### Visualisasi Alur Context Map (Mermaid)

```mermaid
flowchart BT
    PS["«Package»\nManajemen Profil Sekolah"]
    AA["«Package»\nManajemen Akses dan Admin"]
    KS["«Package»\nManajemen Kesiswaan"]
    PZ["«Package»\n«Core Domain»\nManajemen Perizinan"]
    PL["«Package»\nPelaporan dan Statistik"]
    NF["«Package»\nManajemen Notifikasi"]
    EXT["«External System»\nEmail / WhatsApp Gateway"]

    AA -. "D ──> U\n«OHS / Published Language»" .-> PS
    KS -. "D ──> U\n«OHS / Published Language»" .-> PS

    PZ -. "D ──> U\n«Customer / Supplier»" .-> AA
    PZ -. "D ──> U\n«Customer / Supplier»" .-> KS

    PL -. "D ──> U\n«Conformist»" .-> PZ
    NF -. "D ──> U\n«Anticorruption Layer (ACL)»" .-> PZ
    NF -. "D ──> U\n«Anticorruption Layer (ACL)»" .-> EXT
```

### Tabel Hubungan & Teks `Note` Siap Salin ke Visual Paradigm

Pasang elemen **Note** di Visual Paradigm dan hubungkan dengan garis **Anchor** ke masing-masing panah dependency berikut:

| No | Downstream (`D`) | Arah | Upstream (`U`) | Pola DDD | Teks `Note` Alasan Pemilihan Pola |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | `Manajemen Akses dan Admin` | `D ──> U` | `Manajemen Profil Sekolah` | **OHS / Published Language** | Profil Sekolah menyediakan data master identitas sekolah (`schoolId`) dalam format standar melalui layanan terbuka untuk diakses banyak context sekaligus. |
| 2 | `Manajemen Kesiswaan` | `D ──> U` | `Manajemen Profil Sekolah` | **OHS / Published Language** | Kesiswaan mengonsumsi referensi identitas sekolah (`schoolId`) dari layanan terbuka Profil Sekolah dengan format standar yang seragam. |
| 3 | `Manajemen Perizinan` | `D ──> U` | `Manajemen Akses dan Admin` | **Customer / Supplier** | Perizinan (Customer) sebagai Core Domain membutuhkan validasi kewenangan admin penyetuju (`approvedById`), sehingga Akses & Admin (Supplier) menyesuaikan kebutuhan tersebut. |
| 4 | `Manajemen Perizinan` | `D ──> U` | `Manajemen Kesiswaan` | **Customer / Supplier** | Perizinan (Customer) membutuhkan validasi status siswa aktif dan kelayakan izin (`studentId`), sehingga Kesiswaan (Supplier) menyediakan kontrak data sesuai kebutuhan Core Domain. |
| 5 | `Pelaporan dan Statistik` | `D ──> U` | `Manajemen Perizinan` | **Conformist** | Pelaporan langsung mengikuti struktur data perizinan (`permitIds`) apa adanya dari Core Domain tanpa negosiasi perubahan model. |
| 6 | `Manajemen Notifikasi` | `D ──> U` | `Manajemen Perizinan` | **Anticorruption Layer (ACL)** | Notifikasi memakai lapisan penerjemah terhadap `PermitDecisionEvent` agar perubahan struktur model Perizinan tidak merusak model internal `NotificationContent`. |
| 7 | `Manajemen Notifikasi` | `D ──> U` | `Email / WhatsApp Gateway` (`«External System»`) | **Anticorruption Layer (ACL)** | Notifikasi memakai ACL untuk mengisolasi dan menerjemahkan API penyedia layanan Email/WhatsApp eksternal agar perubahan API pihak ketiga tidak berdampak pada domain internal. |

---

## 7. Panduan Pemindahan ke Visual Paradigm & Checklist Pengumpulan

### Ketentuan File & Nama Diagram
* **Lokasi penyimpanan proyek:** `diagrams/vpp/NIM_Nama_DDD.vpp`
* **Lokasi ekspor gambar (opsional untuk dokumentasi/presentasi):** `diagrams/exports/`
* **Nama Diagram 1 (Class Diagram):** `Class Diagram DDD`
* **Nama Diagram 2 (Package Diagram):** `Context Map`

### Langkah Kerja di Visual Paradigm
1. Buat proyek baru di Visual Paradigm dan simpan sebagai `diagrams/vpp/NIM_Nama_DDD.vpp`.
2. **Buat Diagram 1 (`Class Diagram DDD`):**
   * Pilih **Diagram → New → Class Diagram**, beri nama `Class Diagram DDD`.
   * Buat **6 elemen UML Package** (kotak bertab di kiri atas) dengan nama persis tanpa garis bawah (`_`):
     1. `Manajemen Akses dan Admin`
     2. `Manajemen Profil Sekolah`
     3. `Manajemen Kesiswaan`
     4. `Manajemen Perizinan`
     5. `Pelaporan dan Statistik`
     6. `Manajemen Notifikasi`
   * Tambahkan seluruh class beserta **Stereotype**, atribut, method, relasi internal (*Composition* `*--` dan *Dependency* `..>`), serta **Multiplicity** (`1`, `0..1`, `0..*`).
   * Pastikan **tidak ada garis relasi lintas Package** di Diagram 1.
3. **Buat Diagram 2 (`Context Map`):**
   * Di proyek `.vpp` yang sama, pilih **Diagram → New → Package Diagram**, beri nama `Context Map`.
   * Buat **6 elemen Package** dengan nama yang **sama persis** seperti Diagram 1, ditambah 1 Package **`Email / WhatsApp Gateway`** ber-stereotype `«External System»`.
   * Tarik **7 garis Dependency (`- - - >`)** dari **Downstream (`D`) menuju Upstream (`U`)** sesuai tabel pada Bagian 6.
   * Beri label peran `D -> U` dan nama pola pada tiap garis, lalu pasangkan **7 elemen Note** berisi alasan pemilihan pola.
4. **Verifikasi Akhir:**
   * [ ] 1 file `.vpp` bernama `NIM_Nama_DDD.vpp` berisi 2 diagram (`Class Diagram DDD` dan `Context Map`).
   * [ ] Nama & jumlah 6 Bounded Context di kedua diagram sama persis.
   * [ ] Setiap Bounded Context di Diagram 1 punya minimal 1 `«Aggregate Root»` dan Core Domain punya `«Value Object»`, `«Repository»`, serta `«Domain Event»`.
   * [ ] Semua relasi internal di Diagram 1 punya multiplicity lengkap.
   * [ ] Semua panah dependency di Diagram 2 mengarah dari `D` ke `U`, memakai minimal 3 pola berbeda (terpenuhi 4 pola), dan setiap relasi memiliki `Note` alasan.
   * [ ] Tutup dan buka kembali file `.vpp` di Visual Paradigm untuk memastikan tidak korup sebelum dikirim.

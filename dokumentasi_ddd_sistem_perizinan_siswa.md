# Dokumentasi Pemodelan Perangkat Lunak (DDD)
## Sistem Manajemen Perizinan Siswa Sekolah

Dokumen ini disusun sebagai acuan tahap pertama Tugas Besar Pemodelan Perangkat Lunak, mencakup perancangan studi kasus, istilah bisnis (*Ubiquitous Language*), pembagian 6 Bounded Context untuk 6 anggota tim, serta rancangan **Class Diagram DDD**.

---

## 1. Studi Kasus

**Sistem Manajemen Perizinan Siswa Sekolah** adalah sistem yang mengelola proses pengajuan, persetujuan, pemantauan, notifikasi, hingga pelaporan izin terlambat masuk (*late entry*) dan izin keluar lingkungan sekolah (*exit permit*) secara terdigitalisasi.

### Alur Bisnis Utama
1. **Pengaturan Profil Sekolah:** Pihak sekolah mendaftarkan identitas resmi sekolah, kontak, serta nama kepala sekolah sebagai acuan data utama.
2. **Pengelolaan Admin & Akses:** Sekolah mendaftarkan petugas sistem (`SUPER_ADMIN` dan `ADMIN_PIKET`) yang berwenang memverifikasi dan menyetujui surat izin.
3. **Pendataan Kesiswaan:** Data siswa aktif beserta penempatan kelas dan tahun ajarannya dikelola untuk memastikan hanya siswa yang memenuhi syarat yang dapat mengajukan izin.
4. **Pengajuan & Persetujuan Perizinan (Inti Sistem):** Siswa mengajukan permohonan izin dengan mencantumkan alasan, jenis izin, serta jadwal waktu keluar/kembali. Admin piket atau super admin meninjau pengajuan tersebut untuk disetujui atau ditolak.
5. **Pengiriman Notifikasi:** Setelah status perizinan diputuskan, sistem secara otomatis membuat dan mengirimkan pemberitahuan ke siswa melalui email atau notifikasi aplikasi.
6. **Pelaporan & Statistik:** Secara berkala, sekolah menyusun laporan rekapitulasi jumlah keterlambatan dan izin keluar per siswa serta total keseluruhannya untuk kebutuhan evaluasi.

---

## 2. Daftar Istilah Bisnis (*Ubiquitous Language*)

| Istilah Bisnis | Definisi dalam Domain |
| :--- | :--- |
| **School Profile** | Identitas resmi sekolah yang mencakup nama sekolah, kepala sekolah, dan informasi kontak. |
| **Admin User** | Petugas sekolah yang memiliki hak akses untuk mengelola sistem atau menyetujui izin siswa. |
| **User Role** | Tingkat kewenangan admin dalam sistem, terdiri dari `SUPER_ADMIN` dan `ADMIN_PIKET`. |
| **Student** | Siswa aktif yang terdaftar pada suatu sekolah dan berhak mengajukan perizinan. |
| **Class Placement** | Informasi penempatan kelas dan tahun ajaran seorang siswa. |
| **Student Permit** | Dokumen permohonan izin siswa (terlambat masuk atau izin keluar) beserta status prosesnya. |
| **Permit Schedule** | Rincian waktu pelaksanaan izin (tahun ajaran, waktu keluar, waktu kembali) untuk menghitung durasi izin. |
| **Approval Info** | Catatan pengesahan izin yang memuat identitas admin penyetuju dan waktu persetujuan. |
| **Permit Report** | Dokumen laporan periodik yang merangkum data perizinan siswa pada periode tertentu. |
| **Permit Summary** | Ringkasan jumlah keterlambatan dan izin keluar yang dikelompokkan per siswa. |
| **Notification** | Transaksi pengiriman pesan pemberitahuan kepada siswa terkait keputusan status izinnya. |

---

## 3. Pembagian 6 Bounded Context untuk 6 Anggota

Agar beban kerja merata dan seluruh ketentuan DDD terpenuhi, sistem dibagi menjadi **6 Bounded Context bisnis murni** dengan total **14 class** (2–3 class per anggota):

| Anggota | Bounded Context | Kategori Domain | Jumlah Class | Elemen Class & Stereotype |
| :--- | :--- | :--- | :---: | :--- |
| **Anggota 1** | Manajemen Akses dan Admin | Supporting Domain | 2 | `AdminUser` (`<<Aggregate Root>>`), `UserRole` (`<<Value Object>>`) |
| **Anggota 2** | Manajemen Profil Sekolah | Supporting Domain | 2 | `SchoolProfile` (`<<Aggregate Root>>`), `SchoolContact` (`<<Value Object>>`) |
| **Anggota 3** | Manajemen Kesiswaan | Supporting Domain | 2 | `Student` (`<<Aggregate Root>>`), `ClassPlacement` (`<<Value Object>>`) |
| **Anggota 4** | Manajemen Perizinan | **Core Domain** | 3 | `StudentPermit` (`<<Aggregate Root>>`), `PermitSchedule` (`<<Value Object>>`), `ApprovalInfo` (`<<Value Object>>`) |
| **Anggota 5** | Pelaporan dan Statistik | Supporting Domain | 3 | `PermitReport` (`<<Aggregate Root>>`), `PermitSummary` (`<<Value Object>>`), `StatisticsCalculator` (`<<Domain Service>>`) |
| **Anggota 6** | Manajemen Notifikasi | Generic Domain | 2 | `Notification` (`<<Aggregate Root>>`), `NotificationContent` (`<<Value Object>>`) |

---

## 4. Rincian Desain Domain per Bounded Context

### 4.1. Manajemen Akses dan Admin (Anggota 1)
* **Aggregate Root:** `AdminUser` (`adminId`)
* **Value Object:** `UserRole` (`SUPER_ADMIN`, `ADMIN_PIKET`)
* **Aturan Bisnis:** Mengecek status super admin (`isSuperAdmin()`) dan mengubah peran petugas (`changeRole()`).
* **Referensi Lintas Context:** Merujuk ke `SchoolProfile` melalui `schoolId`.

### 4.2. Manajemen Profil Sekolah (Anggota 2)
* **Aggregate Root:** `SchoolProfile` (`schoolId`)
* **Value Object:** `SchoolContact` (`address`, `phone`, `email`)
* **Aturan Bisnis:** Memperbarui informasi kontak sekolah (`updateContact()`) dan mengganti nama kepala sekolah (`updateHeadmaster()`).
* **Referensi Lintas Context:** Menjadi penyedia identitas `schoolId` bagi context lain.

### 4.3. Manajemen Kesiswaan (Anggota 3)
* **Aggregate Root:** `Student` (`studentId`)
* **Value Object:** `ClassPlacement` (`className`, `academicYear`)
* **Aturan Bisnis:** Memproses kenaikan kelas siswa (`promoteClass()`) dan memvalidasi kelayakan siswa untuk mengajukan izin (`isEligibleForPermit()`).
* **Referensi Lintas Context:** Merujuk ke `SchoolProfile` melalui `schoolId`.

### 4.4. Manajemen Perizinan — Core Domain (Anggota 4)
* **Aggregate Root:** `StudentPermit` (`permitId`)
* **Value Object:** `PermitSchedule` dan `ApprovalInfo`
* **Aturan Bisnis:** Menyetujui izin (`approve()`), menolak izin (`reject()`), memeriksa status tunggu (`isPending()`), dan menghitung durasi izin dalam menit (`getDurationMinutes()`).
* **Referensi Lintas Context:** Merujuk ke `Student` melalui `studentId` dan ke `AdminUser` melalui `approvedById`.

### 4.5. Pelaporan dan Statistik (Anggota 5)
* **Aggregate Root:** `PermitReport` (`reportId`)
* **Value Object:** `PermitSummary`
* **Domain Service:** `StatisticsCalculator`
* **Aturan Bisnis:** Menambahkan ringkasan per siswa (`addSummary()`), serta menghitung ulang total keterlambatan dan total izin keluar menggunakan `StatisticsCalculator` (`recalculateTotals()`).
* **Referensi Lintas Context:** Merujuk ke `StudentPermit` melalui daftar `permitIds`.

### 4.6. Manajemen Notifikasi (Anggota 6)
* **Aggregate Root:** `Notification` (`notificationId`)
* **Value Object:** `NotificationContent` (`recipientEmail`, `title`, `messageBody`)
* **Aturan Bisnis:** Menandai pesan berhasil terkirim (`markAsSent()`), menandai kegagalan pengiriman (`markAsFailed()`), serta mencoba kirim ulang (`retry()`).
* **Referensi Lintas Context:** Merujuk ke `StudentPermit` melalui `permitId`.

---

## 5. Class Diagram DDD (Mermaid)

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
            -type : String
            -status : String
            -schedule : PermitSchedule
            -approvalInfo : ApprovalInfo
            +approve(adminId : String, adminName : String) void
            +reject(adminId : String) void
            +isPending() boolean
            +getDurationMinutes() long
        }

        class PermitSchedule {
            <<Value Object>>
            -academicYear : String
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
            -recipientEmail : String
            -title : String
            -messageBody : String
        }
    }

    %% RELASI INTERNAL BOUNDED CONTEXT
    AdminUser "1" *-- "1" UserRole : memiliki peran
    SchoolProfile "1" *-- "1" SchoolContact : memiliki kontak
    Student "1" *-- "1" ClassPlacement : ditempatkan di
    StudentPermit "1" *-- "1" PermitSchedule : memiliki jadwal
    StudentPermit "1" *-- "0..1" ApprovalInfo : disetujui dengan
    PermitReport "1" *-- "0..*" PermitSummary : memuat rekap
    StatisticsCalculator ..> PermitSummary : menghitung
    PermitReport ..> StatisticsCalculator : menggunakan
    Notification "1" *-- "1" NotificationContent : berisi pesan

    %% REFERENSI LINTAS CONTEXT VIA ID
    AdminUser ..> SchoolProfile : ref schoolId
    Student ..> SchoolProfile : ref schoolId
    StudentPermit ..> AdminUser : ref approvedById
    StudentPermit ..> Student : ref studentId
    PermitReport ..> StudentPermit : ref permitId
    Notification ..> StudentPermit : ref permitId
```

---

## 6. Catatan Pemindahan ke Visual Paradigm

* **Nama File Proyek:** `NIM_Nama_DDD.vpp`
* **Nama Diagram 1:** `Class Diagram DDD`
* **Penamaan Package:** Ganti tanda garis bawah (`_`) pada nama `namespace` Mermaid menjadi spasi normal (misalnya `Manajemen Perizinan`) agar konsisten dengan nama Bounded Context pada tahap Context Map berikutnya.
* **Relasi Antar Aggregate:** Gunakan garis putus-putus berpanah terbuka (*dependency*) dengan label referensi ID (`ref: schoolId`, `ref: studentId`, `ref: approvedById`, `ref: permitId`), bukan asosiasi objek langsung.
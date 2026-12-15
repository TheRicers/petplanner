# PetPlanner — Flowchart

Dokumen ini berisi flowchart alur aplikasi PetPlanner versi 1.10.2. Diagram
dirender oleh GitHub dari blok Mermaid di bawah.

## 1. Alur layar dan aksi utama

```mermaid
flowchart TD
    START(["App dibuka"]) --> LIST["JadwalListScreen<br/>Daftar jadwal hari ini"]

    LIST -- "⚙" --> SET["PengaturanScreen"]
    LIST -- "Riwayat" --> HIST["RiwayatScreen"]
    LIST -- "Hewan" --> PET["HewanScreen"]
    LIST -- "FAB + / tap kartu" --> FORM["JadwalFormScreen<br/>Tambah / edit jadwal"]

    FORM -- "Simpan / kembali" --> LIST
    PET -- "Kembali" --> LIST
    HIST -- "Kembali" --> LIST
    SET -- "Kembali" --> LIST

    LIST --> TOGGLE["Centang selesai"]
    LIST --> DELJ["Hapus jadwal"]
    TOGGLE --> DB[("AsyncStorage")]
    DELJ --> DB
    DELJ --> CANCEL["Batalkan notifikasi"]

    FORM --> PICK["Pilih hewan, jenis perawatan, jam"]
    FORM --> CUSTOM["+ Baru / Kelola<br/>jenis perawatan kustom"]
    PICK --> DUP{"Jadwal serupa<br/>sudah ada?"}
    DUP -- "Ya" --> ASK["Konfirmasi<br/>Tetap simpan / Batal"]
    ASK -- "Batal" --> FORM
    ASK -- "Tetap simpan" --> SAVE["Simpan jadwal"]
    DUP -- "Tidak" --> SAVE
    SAVE --> DB
    SAVE --> DAILY["Jadwalkan pengingat harian<br/>exact alarm Android"]
    CUSTOM --> DB

    PET --> ADDPET["Tambah / edit hewan"]
    PET --> DELPET["Hapus hewan<br/>+ jadwal & notifikasinya"]
    ADDPET --> DB
    DELPET --> DB
    DELPET --> CANCEL

    HIST --> CAL["Kalender bulanan<br/>dan detail tanggal"]
    CAL --> DB

    SET --> EXACT["Izinkan Alarms & reminders"]
    SET --> BACKUP["Ekspor / impor JSON"]
    SET --> RESET["Hapus semua data"]
    EXACT --> DAILY
    BACKUP --> DB
    RESET --> DB
    RESET --> CANCEL
```

## 2. Alur notifikasi dan izin exact alarm

```mermaid
flowchart TD
    START(["App dibuka / kembali aktif"]) --> PERM{"Izin notifikasi aktif?"}
    PERM -- "Tidak" --> BANNER["Banner: notifikasi nonaktif"]
    BANNER --> LIST["Daftar Jadwal"]

    PERM -- "Ya" --> EXACT{"Alarm tepat waktu<br/>sudah aktif?"}
    EXACT -- "Tidak" --> PROMPT["Prompt:<br/>Aktifkan alarm tepat waktu?"]
    PROMPT -- "Nanti" --> LIST
    PROMPT -- "Izinkan" --> SYSTEM["Layar Android:<br/>Alarms & reminders"]
    SYSTEM --> GRANT{"Izin diberikan?"}
    GRANT -- "Tidak" --> LIST
    GRANT -- "Ya" --> REBUILD["Kosongkan notificationId<br/>lalu rescheduleAll"]

    EXACT -- "Ya" --> SYNC["rescheduleMissing:<br/>pertahankan alarm yang valid,<br/>hapus yang yatim"]

    REBUILD --> SCHED["Setiap jadwal:<br/>scheduleDaily"]
    SYNC --> SCHED
    SCHED --> ALARM["AlarmManager.setAlarmClock<br/>delivery: alarmClock"]
    ALARM --> POST["Notifikasi diposting<br/>walau layar mati"]
    POST --> WAKE{"Layar tidak menyala?"}
    WAKE -- "Ya" --> OEM["Aktifkan Wake screen for notifications<br/>+ Battery Unrestricted"]
    WAKE -- "Tidak" --> DONE["Selesai"]
```

## 3. Alur jenis perawatan kustom

```mermaid
flowchart TD
    START["Form Jadwal"] --> ADD["+ Baru"]
    START --> MANAGE["Kelola"]

    ADD --> NAME["Modal nama"]
    NAME --> VALID{"Nama valid?<br/>wajib, maks. 30, unik, bukan bawaan"}
    VALID -- "Tidak" --> NAME
    VALID -- "Ya" --> SAVE["Simpan ke @perawatanKustom"]
    SAVE --> SELECT["Chip kustom terpilih"]

    MANAGE --> LIST2["Daftar jenis kustom"]
    LIST2 -- "Ubah" --> RENAME["Ubah nama"]
    RENAME --> SAVER["Simpan nama<br/>+ reschedule notifikasi terkait"]

    LIST2 -- "Hapus" --> USED{"Dipakai jadwal?"}
    USED -- "Ya" --> CONFIRM["Konfirmasi jumlah jadwal"]
    CONFIRM --> DETACH["Jadwal diubah ke lainnya<br/>+ reschedule notifikasi"]
    USED -- "Tidak" --> REMOVE["Hapus jenis"]
```

## 4. Data yang disimpan

| Key | Bentuk data |
|---|---|
| `@pets` | `{ id, nama, jenis }` |
| `@schedules` | `{ id, petId, perawatan, jam, notificationId, riwayat }` |
| `@perawatanKustom` | `{ id, nama }` |

`perawatan` berisi `'makan'`, `'mandi'`, `'custom:<id>'`, atau nilai lama
`'lainnya'`. Status selesai hari ini dihitung dari `riwayat.includes(YYYY-MM-DD)`.

## 5. Catatan notifikasi Android

- Pengingat dijadwalkan dengan trigger `DAILY` dan `delivery: 'alarmClock'`.
- Aplikasi mendeklarasikan `SCHEDULE_EXACT_ALARM` dan meminta izin melalui
  prompt di Daftar Jadwal atau kartu **Alarm tepat waktu** di Pengaturan.
- Tanpa izin tersebut, Android dapat menunda alarm sampai perangkat bangun.
- Pada perangkat Xiaomi/HyperOS, opsi **Wake screen for notifications** dan
  pengaturan baterai **Unrestricted** juga diperlukan agar layar menyala saat
  pengingat masuk.

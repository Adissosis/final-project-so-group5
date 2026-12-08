# Sistem Otomasi Backup dan Pemulihan Data Linux (Topik 5A)

![OS](https://img.shields.io/badge/OS-Ubuntu%2026.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-alpine%3A3.20-2496ED?logo=docker&logoColor=white)
![Topic](https://img.shields.io/badge/Topik%20Proyek-5A%20Backup%20%26%20Restore-1E3A8A)

Proyek Akhir Terintegrasi MK Sistem Operasi & Praktikum Sistem Operasi — S1 Sistem Informasi, FIK UPN Veteran Jakarta.

## Identitas Kelompok
- **Kelas & Kelompok:** PBI - Kelompok 05
- **Pilihan Proyek:** 5A — Sistem Otomasi Backup dan Pemulihan Data Linux (5 Mahasiswa)
- **Lingkungan VM Linux:** Ubuntu Desktop 26.04 LTS, 2 vCPU, 6 GB RAM

## Rancangan User, Group, & Matriks Hak Akses (Proteksi)

Sistem dirancang agar tidak dijalankan seluruhnya menggunakan akun `root`. Matriks hak akses:

| Akun / Grup | Peran | Direktori Sumber | Direktori Backup (`chmod 750`) | Arsip `.tar.gz` (`chmod 640`) | Direktori Laporan (`output/`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `operator_backup` / Owner | Menjalankan backup & restore | Read (`r-x`) | Read/Write (`rwx`) | Read/Write (`rw-`) | Read/Write (`rwx`) |
| Grup `backup_grp` (`user_auditor`) | Auditor / pembaca internal | Read (`r-x`) | Read (`r-x`) | Read (`r--`) | Read (`r-x`) |
| `user_tamu` (Others) | Pengguna luar (uji negatif) | Ditolak (`---`) | Ditolak (`---`) | Ditolak (`---`) | Ditolak (`---`) |
| Docker (`alpine:3.20`) | Pembaca laporan via container | Tidak di-mount | Tidak di-mount | Tidak di-mount | **Read-Only** (`bind,readonly`) |

## Arsitektur & Alur Kerja Sistem

    [User Operator]
           │
           ▼
    [05_manager.sh] ──(1. flock -n /tmp/backup_5a.lock)──► Tolak jika ada proses ganda (exit 6)
           │
           ├──► [01_validate.sh]  : Validasi parameter, direktori sumber & tujuan (exit 0 / 2)
           ├──► [02_archive.sh]   : Kompresi tar.gz ber-timestamp + chmod 640 (exit 0 / 3)
           ├──► [03_verify.sh]    : Generate & cek integritas sha256sum (exit 0 / 4)
           └──► [output/laporan.txt & logs/backup.log]
                        │
                        ▼ (Bind Mount Read-Only)
                [Docker Container: alpine:3.20] ──► Baca sukses (exit 0) / Tulis ditolak (exit 1)

    [Pemulihan Data]
    [04_restore.sh] ──► Panggil [03_verify.sh check] ──► Jika valid, ekstrak ke restore_test/ (exit 0 / 5)

## Pembagian Tanggung Jawab, Skenario (+/-), & Analisis SO

| No | Nama & NIM | File Script | Tanggung Jawab Teknis | Skenario Positif (+) | Skenario Negatif (-) | Fokus Analisis Teori SO |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Adis Fawaz Guspandi (2510512055) | `scripts/01_validate.sh` | Validasi sumber/parameter & uji beban CPU/RAM | Sumber valid diterima (`exit 0`) | Sumber tidak ada/kosong/param kurang ditolak (`exit 2`) | Sistem Berkas, Struktur Direktori, & Memori/CPU |
| 2 | Hafiz Muhammad Shahzaib (2510512901) | `scripts/02_archive.sh` | Pembuatan arsip `.tar.gz` & proteksi non-root | Arsip terbentuk (`chmod 640`, `exit 0`) & `user_auditor` baca (`exit 0`) | Tujuan *read-only* gagal (`exit 3`), `user_auditor` tulis & `user_tamu` ditolak | Operasi I/O & Proteksi/Permission Linux |
| 3 | Zaidan Rasyid Prihantoro (2510512088) | `scripts/03_verify.sh` | Verifikasi integritas (`sha256sum`) | Arsip asli lolos verifikasi (`exit 0`) | Salinan arsip diubah terdeteksi beda *checksum* (`exit 4`) | Integritas Sistem Berkas & Blok Data |
| 4 | Edwardus Jonathan Immanuel (2510512113) | `scripts/04_restore.sh` | Pemulihan data (*restore*) | Data pulih & `diff -r` identik (`exit 0`) | Arsip rusak ditolak sebelum *restore* (`exit 5`) | Konsistensi Data & Siklus Hidup Proses |
| 5 | Kenny Tanna Haholongan Pandia (2510512027) | `scripts/05_manager.sh` | Lock (`flock`), log, laporan, & Docker RO | Proses tunggal lancar & container baca `laporan.txt` (`exit 0`) | Eksekusi ganda ditolak (`exit 6`) & tulis via mount RO ditolak (`exit 1`) | Sinkronisasi (*Critical Section*) & *Deadlock* |

### Grafik Perbandingan Beban CPU & Memori (5 MB vs 50 MB)
![Grafik Beban CPU dan Memori](docs/images/grafik_cpu_memori.png)

## Struktur Repository
- `config/` : Konfigurasi path, lock file, dan fungsi log standar (`backup.conf`)
- `scripts/` : Lima modul *shell script* proyek (`01_validate.sh` s/d `05_manager.sh`)
- `tests/` : Generator data dummy (`setup_dummy.sh`), `data_dummy/`, & panduan skenario uji lengkap (`skenario_uji.md`)
- `docs/` : Rancangan awal (`rancangan_analisis_awal.md`) & Laporan Akhir PDF (12–18 halaman)
- `evidence/` : Bukti pengujian terminal nyata seluruh 5 anggota (`bukti_uji_h14.txt`, `bukti_01` s/d `bukti_05`)
- `logs/` : Log operasional (`backup.log`)
- `output/` : Ringkasan laporan backup terbaru (`laporan.txt`) untuk dibaca container Docker
- `.gitignore` : Aturan pengabaian arsip `.tar.gz`, hasil restore, file `.lock`, rahasia, dan berkas VM

## 1. Instalasi & Prasyarat
Pastikan paket standar Linux (`git`, `tar`, `coreutils`, `util-linux`, `time`) dan Docker telah terpasang pada VM Linux:

    sudo apt update && sudo apt install -y git time docker.io
    sudo docker pull alpine:3.20

Clone repository dan berikan izin eksekusi pada seluruh script:

    git clone https://github.com/Adissosis/final-project-so-group5.git
    cd final-project-so-group5
    chmod +x scripts/*.sh tests/*.sh

## 2. Cara Menjalankan
1. Siapkan data dummy dan jalankan rangkaian backup utama (validasi, arsip, checksum, log, laporan):

    ./tests/setup_dummy.sh
    ./scripts/05_manager.sh
    cat output/laporan.txt

2. Pulihkan (*restore*) arsip terbaru ke direktori uji `restore_test/` dan verifikasi kesamaan isi:

    ./scripts/04_restore.sh "$(ls -t backups/*.tar.gz | head -n 1)"
    diff -r tests/data_dummy/ restore_test/

## 3. Cara Menguji (Skenario Positif & Negatif)
Seluruh langkah pengujian untuk ke-5 anggota, uji proteksi akun non-root, uji konkurensi `flock`, uji beban CPU/memori (5 MB vs 50 MB), serta uji Docker terdokumentasi lengkap pada **`tests/skenario_uji.md`**.

Ringkasan kode *exit status*: `0` (Sukses), `1` (Penulisan Docker RO ditolak), `2` (Validasi sumber/parameter gagal), `3` (Pembuatan arsip gagal / tujuan *read-only*), `4` (Verifikasi *checksum* gagal), `5` (*Restore* ditolak karena arsip rusak), `6` (Konflik lock `flock` proses ganda).

## 4. Aktivitas Docker (Bind Mount Read-Only)
Image yang digunakan: **`alpine:3.20`**. Layanan utama backup tetap berjalan di Linux host; container hanya membaca direktori `output/` melalui *bind mount read-only*:

    # 1. Catat checksum berkas laporan host SEBELUM uji Docker
    sha256sum output/laporan.txt

    # 2. Uji Positif: container membaca laporan (harus exit 0)
    sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 cat /data/laporan.txt
    echo $?

    # 3. Uji Negatif: penulisan melalui mount read-only ditolak (harus exit != 0)
    sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 sh -c 'echo "uji perubahan" >> /data/laporan.txt'
    echo $?

    # 4. Bandingkan checksum berkas laporan host SESUDAH uji Docker (harus identik)
    sha256sum output/laporan.txt

## 5. Pembersihan & Pemulihan Kondisi Uji
Untuk membersihkan sisa pengujian sementara dan mengembalikan lingkungan proyek ke kondisi awal:

    rm -rf backups/*.tar.gz backups/*.sha256 restore_test/*
    rm -rf /tmp/uji_5a_kosong /tmp/uji_5a_readonly /tmp/uji_arsip_* /tmp/arsip_rusak.tar.gz /tmp/gagal /tmp/beban_* /tmp/out_beban /tmp/backup_5a.lock
    ./tests/setup_dummy.sh
    ./scripts/05_manager.sh tests/data_dummy backups
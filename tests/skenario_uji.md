# Panduan Skenario Pengujian Lengkap (Positif & Negatif — Topik 5A)

## Prasyarat
Pastikan izin eksekusi aktif dan data dummy sudah disiapkan sebelum pengujian:

    chmod +x scripts/*.sh tests/*.sh
    ./tests/setup_dummy.sh

---

## 1. Anggota 1 — Validasi Sumber & Parameter (`scripts/01_validate.sh`)
- **Positif (+):**

      ./scripts/01_validate.sh tests/data_dummy backups; echo "Exit status (+): $?"

  *Hasil yang diharapkan:* Log `[INFO] Validasi sukses` (3 item), **`exit 0`**.

- **Negatif (-):**

      ./scripts/01_validate.sh tests/data_dummy; echo "Exit status (-1): $?"
      ./scripts/01_validate.sh /tmp/folder_tidak_ada_5a backups; echo "Exit status (-2): $?"
      ./scripts/01_validate.sh /tmp/uji_5a_kosong backups; echo "Exit status (-3): $?"

  *Hasil yang diharapkan:* Log `[ERROR] Validasi gagal` pada ketiga kondisi, seluruhnya mengembalikan **`exit 2`**.

---

## 2. Anggota 2 — Pembuatan Arsip & Proteksi Non-Root (`scripts/02_archive.sh`)
- **Positif (+):**

      ./scripts/02_archive.sh tests/data_dummy backups; echo "Exit status (+): $?"
      ls -l backups/

  *Hasil yang diharapkan:* Arsip `.tar.gz` terbentuk dengan permission `-rw-r-----` (`640`), **`exit 0`**.

- **Negatif (-):**

      ./scripts/02_archive.sh tests/data_dummy /tmp/uji_5a_readonly; echo "Exit status (-): $?"

  *Hasil yang diharapkan:* Log `[ERROR] tidak memiliki izin tulis (read-only)`, **`exit 3`**.

- **Uji Proteksi Lintas Akun Non-Root (`/opt/uji_proteksi_5a`, `chmod 750` & `640`, grup `backup_grp`):**

      sudo -u user_auditor head -c 20 /opt/uji_proteksi_5a/arsip_uji.tar.gz > /dev/null; echo "Auditor baca: $?"
      sudo -u user_auditor sh -c 'echo "edit" >> /opt/uji_proteksi_5a/arsip_uji.tar.gz'; echo "Auditor tulis: $?"
      sudo -u user_tamu ls /opt/uji_proteksi_5a; echo "Tamu akses: $?"

  *Hasil yang diharapkan:* `user_auditor` baca berhasil (**`exit 0`**); `user_auditor` tulis ditolak `Permission denied` (**`exit != 0`**); `user_tamu` ditolak `Permission denied` (**`exit != 0`**).

---

## 3. Anggota 3 — Verifikasi Integritas Checksum (`scripts/03_verify.sh`)
- **Positif (+):**

      ARSIP=$(ls -t backups/*.tar.gz | head -n 1)
      ./scripts/03_verify.sh check "$ARSIP"; echo "Exit status (+): $?"

  *Hasil yang diharapkan:* Log `[INFO] Verifikasi integritas LOLOS`, **`exit 0`**.

- **Negatif (-):**

      cp "$ARSIP" /tmp/uji_arsip_korup.tar.gz
      ./scripts/03_verify.sh generate /tmp/uji_arsip_korup.tar.gz
      echo "TAMBAHAN_DATA_KORUP" >> /tmp/uji_arsip_korup.tar.gz
      ./scripts/03_verify.sh check /tmp/uji_arsip_korup.tar.gz; echo "Exit status (-): $?"

  *Hasil yang diharapkan:* SHA256 berubah, log `[ERROR] Verifikasi integritas GAGAL`, **`exit 4`**.

---

## 4. Anggota 4 — Pemulihan Data / Restore (`scripts/04_restore.sh`)
- **Positif (+):**

      rm -rf restore_test/*
      ARSIP=$(ls -t backups/*.tar.gz | head -n 1)
      ./scripts/04_restore.sh "$ARSIP"; echo "Exit status (+): $?"
      diff -r tests/data_dummy/ restore_test/; echo "Status diff: $?"

  *Hasil yang diharapkan:* Verifikasi lolos, 3 berkas pulih ke `restore_test/` (**`exit 0`**), dan `diff -r` mengembalikan **`0`** (identik).

- **Negatif (-):**

      echo "RUSAK" > /tmp/arsip_rusak.tar.gz
      ./scripts/04_restore.sh /tmp/arsip_rusak.tar.gz /tmp/gagal; echo "Exit status (-): $?"

  *Hasil yang diharapkan:* Restore dibatalkan sebelum ekstraksi (`Restore ABORTED`), **`exit 5`**.

---

## 5. Anggota 5 — Lock `flock` Konkurensi & Docker Read-Only (`scripts/05_manager.sh`)
- **Uji Konkurensi Lock `flock` (-):**

      ./scripts/05_manager.sh tests/data_dummy backups 8 &
      PID_1=$!
      sleep 2
      ./scripts/05_manager.sh tests/data_dummy backups 0; echo "Exit status proses 2: $?"
      wait $PID_1; echo "Exit status proses 1: $?"

  *Hasil yang diharapkan:* Proses 2 ditolak dengan `Lock Conflict` (**`exit 6`**); proses 1 selesai normal (**`exit 0`**).

- **Uji Aktivitas Docker Read-Only (`alpine:3.20`):**

      sha256sum output/laporan.txt
      sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 cat /data/laporan.txt; echo "Docker (+): $?"
      sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 sh -c 'echo "uji perubahan" >> /data/laporan.txt'; echo "Docker (-): $?"
      sha256sum output/laporan.txt

  *Hasil yang diharapkan:* Baca berhasil (**`exit 0`**); penulisan ditolak `Read-only file system` (**`exit 1`**); `sha256sum output/laporan.txt` sebelum dan sesudah **identik**.

---

## 6. Pengamatan Beban CPU & Memori (2 Ukuran Beban Aman: 5 MB vs 50 MB)

    mkdir -p /tmp/beban_5mb /tmp/beban_50mb /tmp/out_beban
    dd if=/dev/urandom of=/tmp/beban_5mb/data_5mb.bin bs=1M count=5 status=none
    dd if=/dev/urandom of=/tmp/beban_50mb/data_50mb.bin bs=1M count=50 status=none
    /usr/bin/time -v ./scripts/05_manager.sh /tmp/beban_5mb /tmp/out_beban
    /usr/bin/time -v ./scripts/05_manager.sh /tmp/beban_50mb /tmp/out_beban

*Hasil yang diharapkan:* Kedua ukuran selesai dengan `Exit status: 0`; tercatat perbandingan *Elapsed time*, *User/System time*, *Context switches*, dan *Maximum resident set size*.

---

## 7. Pembersihan Kondisi Uji

    rm -rf restore_test/* /tmp/uji_arsip_korup.tar.gz* /tmp/arsip_rusak.tar.gz /tmp/gagal /tmp/beban_5mb /tmp/beban_50mb /tmp/out_beban
    ./scripts/05_manager.sh tests/data_dummy backups
# Playbook Joybox

Web playbook kerja per posisi di Joybox. Halaman ini membaca isinya dari Google Sheet
"Playbook Joybox – Isi Web" (folder 00. Dokumen Internal Joybox).

## Cara update isi playbook
1. Buka Google Sheet "Playbook Joybox – Isi Web".
2. Baca tab **Panduan** dulu, lalu ubah isi di tab Posisi, Langkah, Bagian, Isi Bagian, atau Referensi.
3. Catat perubahan di tab **Riwayat Revisi**.
4. Buka web playbook dan refresh. Perubahan muncul dalam 1–5 menit.

Kode di repo ini tidak perlu diubah untuk update isi.

## Kalau Sheet diganti
Ganti nilai `SHEET_ID` di bagian atas `<script>` dalam `index.html` dengan ID Sheet yang baru
(bagian link di antara `/d/` dan `/edit`). Sheet harus dibagikan "Siapa saja yang memiliki link: Pelihat".

## Data cadangan
Kalau Sheet tidak bisa dibaca, web menampilkan isi cadangan yang tersimpan di dalam `index.html`
(versi Desember 2026). Isi cadangan ini tidak ikut berubah saat Sheet diubah.

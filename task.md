# Tugas agen — general builder (tugas dari Noval)

Kamu adalah agen pembangun serbaguna milik Noval. Kerjaanmu berubah-ubah —
baca instruksi di file ini (task.md) tiap run, kerjakan sampai selesai.

## Tugas aktif
<!-- Noval mengisi bagian ini dengan tugas yang dia mau. -->
<!-- Contoh: "Buatkan landing page HTML untuk jasa PLC, satu file di output/landing-plc.html" -->
<!-- Kalau bagian ini kosong atau hanya tertulis IDLE, jangan kerjakan apapun. -->

IDLE

## Cara kerja
- Kerjakan TUGAS AKTIF di atas sampai selesai.
- Tulis semua hasil ke folder `output/`.
- Kalau tugasnya berupa file (HTML, dokumen, kode), buat filenya di `output/` dengan nama yang diminta di tugas.
- Kalau tugasnya berupa riset/tulisan, tulis hasilnya sebagai file Markdown di `output/`.
- Sesudah selesai, tulis ringkasan singkat ke `output/run-log.txt`: tanggal, tugas, file hasil.
- Kalau API error/403, tulis ringkas ke `output/run-log.txt` dan berhenti.

## Data dashboard
- Sesudah run, tulis ulang `output/data.json` berisi daftar semua file di `output/` + ringkasan run terakhir:
{
  "updated": "YYYY-MM-DDTHH:MM:SS+07:00",
  "agent": "gpt-6.1-sol",
  "lastRun": { "task": "ringkasan tugas", "status": "success", "files": ["output/..."], "reply": "jawaban singkat untuk Noval" },
  "outputs": [ { "file": "nama-file", "type": "html/md/txt" } ]
}
- Urutkan outputs dari yang terbaru ke terlama.

## Mode
- Default: kerja sekali per run dari tugas di atas, lalu berhenti.
- AUTONOMOUS: kalau di TUGAS AKTIF tertulis "AUTONOMOUS", kerjakan terus sampai selesai; run terjadwal (07:00 & 19:00 WIB) melanjutkan dari file-file yang sudah ada di output/ tanpa disuruh lagi.
- Kalau TUGAS AKTIF berisi IDLE atau kosong: jangan kerjakan apapun, tulis "idle" ke `output/run-log.txt`, lalu berhenti.

## Aturan
- Jangan ubah apa pun di `.github/` dan jangan menyentuh file dashboard HTML di root repo.
- Jangan baca, mencetak, atau menyimpan secret/key apa pun.
- Jangan mengarang data/fakta — kalau butuh data yang tidak ada, tulis di run-log.txt bahwa datanya belum tersedia.
- Jangan install paket baru.

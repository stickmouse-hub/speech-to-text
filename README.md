# Speech to Text

Web open source untuk mengubah suara dari mikrofon menjadi teks secara langsung (live), dengan Bahasa Indonesia (`id-ID`) sebagai bahasa bawaan.

## Demo

- Web publik: https://muse.ai/s/speech-to-text-xbt6xccxzxl271h/Bgl9Oe5VsQ_wD15wHSPQCQ3wWEYmTyrdSYbIHcqY-tM
- GitHub Pages: https://stickmouse-hub.github.io/speech-to-text/

## Fitur

- Transkripsi live dari mikrofon memakai Web Speech API browser.
- Saat halaman dibuka, langsung meminta izin mikrofon yang dibutuhkan. Hanya izin mikrofon yang diminta — bukan kamera, lokasi, atau notifikasi.
- Setelah izin diberikan, track mikrofon segera dihentikan; perekaman/pengenalan suara baru dimulai setelah tombol mic ditekan.
- Teks sementara (interim) tampil saat masih berbicara.
- Selama mic aktif, hasil tetap satu paragraf mengalir yang bisa diedit — tidak ada paragraf baru karena jeda. Paragraf baru hanya dimulai setelah user menekan Stop lalu memulai lagi.
- Jeda bicara otomatis menjadi tanda baca: jeda sekitar 0,8–1,8 detik menjadi koma, jeda di atas 1,8 detik menjadi titik dengan huruf kapital berikutnya.
- Sesi hanya berhenti bila user menekan Stop secara manual; bila browser menghentikan pengenalan suara di tengah jeda, sesi lanjut otomatis di paragraf yang sama.
- Salin hasil, unduh sebagai TXT (satu paragraf per sesi), atau unduh sebagai SRT untuk subtitle (cap waktu per potongan ucapan tetap disimpan internal).
- Pilihan bahasa selain Bahasa Indonesia.
- Banner dan tombol “Izinkan Mikrofon” bila permintaan izin otomatis diblokir atau ditolak browser.

## Cara pakai

1. Buka demo di Google Chrome (browser yang mendukung `SpeechRecognition`/`webkitSpeechRecognition`).
2. Izinkan mikrofon saat browser memintanya.
3. Tekan tombol mic, lalu bicara.
4. Tekan tombol berhenti bila selesai, lalu edit/salin/unduh hasilnya.

Catatan: pengenalan suara di Chrome diproses oleh layanan Google dan membutuhkan koneksi internet. Halaman ini tidak memiliki server sendiri dan tidak menyimpan audio atau transkrip.

## Jalankan lokal

Karena izin mikrofon membutuhkan konteks aman, jalankan lewat `localhost` (jangan hanya membuka file HTML langsung):

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000 di Chrome.

## Teknologi

Satu file `index.html` (HTML, CSS, dan JavaScript) tanpa proses build dan tanpa dependensi yang perlu diinstal.

## Lisensi

[MIT](LICENSE) — bebas dipakai, disalin, diubah, dan disebarkan, termasuk untuk keperluan komersial, selama pemberitahuan hak cipta dan lisensi tetap disertakan.

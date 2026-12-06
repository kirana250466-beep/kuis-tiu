# Kuis TIU

Dua kuis, masing-masing 35 soal: **TIU 1** (soal dari buku 7 Jurus Terlarang) dan **TIU 2** (soal Seri Sukses Premium Edition Jilid 2 no. 31-65, diberi nomor ulang 1-35). Fitur sama untuk keduanya: login nama bebas, progres tersimpan per nama, umpan balik langsung benar/salah, timer per soal (no 1-5: 30 detik, no 6-30: 3,5 menit, no 31-35: 1 menit), dan mode guru (login dengan nama `Ferdi`) untuk pembahasan, mulai baru, jeda, dan matikan sesi.

Teknologi: Cloudflare Workers (static assets) + Durable Object untuk status sesi dan progres (satu Durable Object per kuis, jadi sesi, jeda, dan progres TIU 1 dan TIU 2 terpisah). Tidak butuh database terpisah.

## Deploy lewat GitHub

1. Buat repo GitHub, lalu push isi folder ini (`git init`, `git add .`, `git commit`, `git push`).
2. Di dashboard Cloudflare: **Workers & Pages > Create > Import a repository**, pilih repo tersebut.
3. Biarkan build command kosong dan deploy command `npx wrangler deploy`. Klik Deploy.
4. Buka **Settings > Variables and Secrets**, tambahkan `GURU_PIN` (disarankan) berisi PIN guru, lalu deploy ulang.
5. Alamat `https://kuis-tpa.<akun>.workers.dev` bisa dibagikan ke siswa. Domain sendiri bisa dipasang di **Settings > Domains & Routes**.

Jika `GURU_PIN` kosong, siapa pun yang mengetik nama `Ferdi` bisa mengontrol kelas. Dengan PIN, kontrol dan pembahasan hanya terbuka untuk yang memasukkan PIN.

## Uji lokal

```
npm install
npx wrangler dev
```

## Cara pakai

- Guru: masuk dengan nama `Ferdi` (plus PIN), lalu pilih tab **TIU 1** atau **TIU 2** di bagian atas. Kontrol sesi, progres siswa, dan pembahasan berlaku per kuis. **Mulai baru** membuka sesi baru dan mengosongkan progres siswa. **Jeda** menghentikan timer semua siswa. **Matikan** mengunci halaman siswa, **Aktifkan kembali** melanjutkan sesi yang sama.
- Siswa: masuk dengan nama bebas, lalu pilih kuis (TIU 1 atau TIU 2). Tombol **Ganti kuis** kembali ke pilihan kuis. Masuk lagi dengan nama yang sama untuk melanjutkan. Alamat dengan akhiran `#tiu1` atau `#tiu2` (misalnya `https://kuis-tpa.<akun>.workers.dev/#tiu2`) langsung membuka kuis tersebut setelah login.

## Catatan

- Halaman siswa mengecek status sesi tiap 3 detik, jadi jeda atau matikan terasa dalam beberapa detik. Paket gratis Cloudflare membatasi 100.000 request Worker per hari.
- Kunci jawaban ada di sisi klien (perlu untuk umpan balik instan), cukup untuk latihan kelas, bukan ujian berisiko tinggi. Pembahasan hanya dikirim server ke guru.
- Nama siswa dipakai sebagai kunci progres, jadi dua siswa dengan nama sama akan berbagi progres.
- TIU 1: soal 31-35 berupa gambar di `public/img` (`soal-31.png` dst). Lingkaran penanda jawaban pada gambar asli sudah dihapus.
- TIU 2: soal 33-35 memakai gambar `public/img/tiu2-*.png` (pilihan jawaban dan analogi gambar). Pembahasan soal 35 memakai `tiu2-35-cermin.png`.

## Berkas data kuis

| Kuis | Soal | Pembahasan (hanya guru) |
| --- | --- | --- |
| TIU 1 | `public/soal.json` | `src/pembahasan.json` |
| TIU 2 | `public/soal-tiu2.json` | `src/pembahasan-tiu2.json` |

Daftar kuis ada di dua tempat: `QZ` di `public/index.html` dan `KUIS` di `src/worker.js`.

# Work Order dan BPPB (online)

Aplikasi web statis di **GitHub Pages**, dengan login dan database di **Firebase** (Authentication + Firestore). Tidak ada server sendiri dan tidak ada proses build.

```
site/                  halaman web (index.html + firebase-config.js)
firestore.rules        aturan keamanan database
firebase.json          untuk deploy rules lewat Firebase CLI (opsional)
.github/workflows/     deploy otomatis ke GitHub Pages
```

Data awal dari Excel ada di file terpisah `seed-data-JANGAN-DIUPLOAD-KE-GITHUB.json`. Jangan masukkan file itu ke repo.

## 1. Buat proyek Firebase

1. Buka https://console.firebase.google.com lalu **Add project** (Google Analytics boleh dimatikan).
2. **Build > Firestore Database > Create database**. Pilih lokasi `asia-southeast2 (Jakarta)`. Mode awal pilih *production*.
3. **Build > Authentication > Get started > Sign-in method > Email/Password > Enable**.
4. **Project settings (ikon roda gigi) > General > Your apps > ikon Web `</>`**. Beri nama aplikasi, lalu salin objek `firebaseConfig`.
5. Tempel nilainya ke `site/firebase-config.js`.

## 2. Pasang aturan keamanan

Di **Firestore Database > Rules**, ganti seluruh isinya dengan isi `firestore.rules`, lalu **Publish**.

Peran pengguna:

| Peran | Bisa lihat | Bisa ubah data | Bisa kelola pengguna |
|---|---|---|---|
| viewer | ya | tidak | tidak |
| editor | ya | ya | tidak |
| admin | ya | ya | ya |

## 3. Buat admin pertama

1. **Authentication > Users > Add user**. Isi email dan kata sandi. Salin **User UID** pengguna itu.
2. **Firestore Database > Start collection**. Collection ID `users`, Document ID diisi UID tadi, field `role` (string) bernilai `admin`.
3. Untuk pengguna lain, ulangi langkah yang sama dengan `role` = `editor` atau `viewer`. Pengguna yang sudah login tetapi belum punya dokumen `users/<UID>` akan melihat pesan "Akun belum diberi akses" beserta UID-nya.

## 4. Taruh di GitHub dan aktifkan Pages

1. Buat repo baru di GitHub, lalu unggah isi folder ini (`site/`, `.github/`, `firestore.rules`, dan seterusnya).
2. Di repo: **Settings > Pages > Source: GitHub Actions**.
3. Push ke branch `main`. Tab **Actions** akan menjalankan deploy. Alamatnya `https://<username>.github.io/<nama-repo>/`.
4. Di Firebase: **Authentication > Settings > Authorized domains > Add domain** lalu isi `<username>.github.io`. Tanpa ini login ditolak.

## 5. Muat data awal

Login sebagai admin, buka menu **Impor data (JSON)** di sidebar, pilih `seed-data-JANGAN-DIUPLOAD-KE-GITHUB.json`, lalu konfirmasi. Isinya 85 WO, 278 pekerjaan, 26 BPPB, 222 item stok, 40 aset, dan master dropdown.

Menu **Ekspor data (JSON)** membuat cadangan dengan format yang sama. Lakukan rutin, misalnya mingguan.

## Catatan penting

- **Kode di repo publik, data tidak.** GitHub Pages pada akun gratis hanya untuk repo publik, jadi siapa pun bisa membaca `index.html`. Data tetap aman karena hanya bisa dibaca setelah login dan lolos aturan Firestore. `apiKey` Firebase memang bukan rahasia.
- **Jangan unggah data.** File seed dan hasil ekspor berisi data perusahaan. `.gitignore` sudah menolak nama `seed-data*.json`.
- **Satu tabel = satu dokumen.** Firestore membatasi dokumen 1 MiB. Tabel pekerjaan saat ini sekitar 50 KB, cukup untuk kira-kira 5.000 baris. Jika mendekati itu, tabel perlu dipecah per bulan.
- **Edit bersamaan.** Dua orang yang menyimpan tabel yang sama pada detik yang sama bisa saling menimpa. Layar semua pengguna diperbarui otomatis, jadi risikonya kecil untuk tim kecil.
- **Biaya.** Paket gratis Firebase (Spark) cukup untuk pemakaian ini.
- **Cetak.** Tombol "Unduh untuk cetak" menyimpan lembar sebagai file HTML. Buka file itu lalu cetak dari browser (A4 landscape).
- **Domain sendiri.** Bisa dipasang lewat Settings > Pages > Custom domain. Tambahkan juga domain itu ke Authorized domains Firebase.

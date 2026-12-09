# The Little Chaos
Kompleks virtual kecil untuk dua penghuni: Jace Harley (Visitor 🐰) dan Raka Ardhian Nugraha (Creator 🦊).

**Fitur:** Arcade (6 game), The Files (catatan), Gallery, Café, Cinema, Lost & Found, statistik kunjungan, skor.
**Teknologi:** HTML, CSS, JavaScript, Firebase Auth + Realtime Database (Storage opsional).

```
the-little-chaos/
├── index.html
├── README.md
├── database.rules.json
└── assets/{images,music}/
```

## 1. Firebase
1. console.firebase.google.com → **Add project**.
2. Project settings → Your apps → Web (`</>`), salin config.
3. **Authentication** → Sign-in method → aktifkan Email/Password.
4. **Realtime Database** → Create database → mode *locked*.
5. Ganti semua `ISI_...` di `firebaseConfig` (index.html). `databaseURL` ada di halaman Realtime Database.

## 2. Dua akun
Authentication → Users → Add user: `gtelepathy@sweet.id` (Jace) dan `debugk@sweet.id` (Raka), password diisi di sini saja.
UID harus `QGq0NsFDdsaLFp6wakmf9fR7LSN2` (Jace) dan `c6z95AYCtWZv542BVasxnuw6b6k1` (Raka). Kalau akun dibuat ulang, ganti UID di `index.html` dan rules.
Lalu Authentication → Settings → User actions → matikan **Enable create (sign-up)**.

## 3. Rules database
Realtime Database → Rules → tempel isi `database.rules.json` → **Publish**.
Keduanya bisa membaca catatan. Raka bisa mengubah semua, Jace hanya miliknya. Skor hanya bisa diakses pemiliknya.

## 4. Foto dan lagu
- `assets/images/foto1.jpg`, `foto2.jpg`, … lalu atur `PHOTO_COUNT` dan `CAPTIONS`.
- `assets/music/lagu1.mp3`, `lagu2.mp3`, … lalu atur `SONG_COUNT`.
- Nama file harus huruf kecil dan persis.

## 5. Coba di lokal
Jalankan `python -m http.server 8000`, buka `http://localhost:8000`.

## 6. GitHub Pages
1. Buat repository, upload semua isi folder.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. Firebase → Authentication → Settings → Authorized domains → tambahkan `USERNAME.github.io`.

## Keamanan
- `apiKey` web memang terlihat publik; yang melindungi data adalah rules. Jangan pernah menaruh service account/Admin key.
- Semua isi `index.html` (caption, lelucon, UID) dan folder `assets/` **bisa dilihat siapa pun** di GitHub Pages. Tulisan pribadi taruh di The Files.

## Foto/lagu privat (opsional)
Firebase Storage umumnya butuh paket Blaze (kartu pembayaran).
1. Aktifkan Storage, upload ke folder `images/` dan `music/`.
2. Set `USE_STORAGE=true`, dan **jangan** upload media ke GitHub.
3. Storage → Rules:
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if request.auth != null && request.auth.uid in
        ['QGq0NsFDdsaLFp6wakmf9fR7LSN2','c6z95AYCtWZv542BVasxnuw6b6k1'];
      allow write: if false;
    }
  }
}
```
Link unduhan yang sudah dibuat tetap bisa dibuka oleh siapa pun yang mendapat link itu.

## Dashboard, kabar, dan surat
- **Raka (Creator):** Studio untuk kirim teks/foto, pin, hapus, lihat reaksi dan status sudah dilihat, hapus surat.
- **Jace (Visitor):** menerima notifikasi, memberi reaksi, membalas dengan pesan atau surat.
- Foto dari Studio dikecilkan lalu disimpan di Realtime Database (privat sesuai rules, tanpa Storage).
- Notifikasi hanya muncul selama web masih terbuka. Di sebagian HP hanya tampil banner di dalam web. Push saat web tertutup butuh Cloud Messaging dan server.
- Sampul dashboard memakai `assets/images/foto1.jpg`.
- Setelah update, **Publish ulang** `database.rules.json`.

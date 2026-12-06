# عَالَمُنَا الْجَمِيلُ — Dunia Kita yang Indah

Website pembelajaran Bahasa Arab interaktif untuk siswa kelas VII SMP/MTs, tema **الْبِيئَةُ (Lingkungan)**.

## Fitur
- Desain responsif untuk laptop, komputer, tablet, dan HP.
- 65+ kosakata dengan harakat, arti, ilustrasi emoji, kategori, pencarian, dan audio.
- Kosakata ruang kelas, sekolah, luar kelas, pegunungan, kota, dan lingkungan umum.
- Hiwar dengan terjemahan, highlight kalimat, dan pemutaran percakapan.
- Qira'ah per kalimat dan terjemahan.
- Materi tarkib dan pembuat kalimat sederhana.
- Kuis interaktif dengan skor.
- Tombol musik latar opsional.

## Menjalankan secara lokal
Cara paling mudah: buka `index.html` di browser. Untuk pengalaman lebih konsisten, jalankan server lokal:
```bash
python -m http.server 8000
```
Lalu buka http://localhost:8000

## Deploy ke GitHub dan Vercel

### 1. Upload ke GitHub
1. Ekstrak ZIP ini.
2. Buat repository baru di https://github.com/new (misalnya `belajar-bahasa-arab-lingkungan`).
3. Upload seluruh isi folder hasil ekstrak ke repository. Pastikan `index.html`, `style.css`, `script.js`, dan `README.md` berada di root repository.
4. Commit perubahan.

Alternatif dengan Git:
```bash
git init
git add .
git commit -m "Website pembelajaran Bahasa Arab tema lingkungan"
git branch -M main
git remote add origin https://github.com/USERNAME/belajar-bahasa-arab-lingkungan.git
git push -u origin main
```
Ganti `USERNAME` sesuai akun GitHub dan sesuaikan URL repository.

### 2. Deploy ke Vercel
1. Masuk ke https://vercel.com dan login menggunakan GitHub.
2. Klik **Add New → Project**.
3. Import repository yang baru dibuat.
4. Framework Preset pilih **Other**.
5. Build Command dan Output Directory dapat dikosongkan (website statis).
6. Klik **Deploy**. Vercel akan memberikan URL website.
7. Setiap push/commit baru ke GitHub akan memicu deployment otomatis.

## Catatan audio pelafalan
Audio menggunakan Web Speech API browser dengan bahasa `ar-SA`. Ketersediaan dan kualitas suara Arab mengikuti voice yang terpasang pada perangkat/browser. Untuk hasil terbaik, gunakan browser modern dan pasang/aktifkan paket suara Arabic (Saudi Arabia atau Arabic) di pengaturan text-to-speech perangkat. Audio ini adalah sintesis suara browser, bukan rekaman native speaker; kualitas dapat berbeda antarperangkat.

Musik latar dibuat sebagai nada sederhana dari Web Audio API dan hanya aktif setelah tombol ditekan oleh pengguna.

## Kustomisasi
- Tambah/edit kosakata pada array `vocab` di `script.js`.
- Ubah warna dan layout di `style.css`.
- Ubah materi percakapan, bacaan, contoh, atau kuis pada bagian data terkait di `script.js`.


## Login siswa dan guru (mode demo)
Website sekarang memiliki halaman masuk, pendaftaran siswa, tombol keluar, dan dashboard guru untuk melihat akun serta skor kuis siswa.

**Akun guru demo:** username `guru` dan kata sandi `Guru123!`. Siswa dapat membuat akun melalui tab **Daftar Siswa**.

**Penting:** versi ini menyimpan akun dan kata sandi di `localStorage` browser. Ini hanya cocok untuk demonstrasi di satu perangkat/browser, bukan untuk data siswa sungguhan atau penggunaan publik yang aman. Akun yang dibuat di HP/laptop berbeda tidak saling terhubung dan guru hanya melihat akun dari browser yang sama. Untuk penggunaan sekolah sungguhan, hubungkan autentikasi dan database server (misalnya Supabase) dengan aturan keamanan/RLS; jangan gunakan akun demo ini sebagai sistem keamanan.

## Memperbarui deployment Vercel
Upload/commit file `index.html`, `style.css`, `script.js`, dan `README.md` yang baru ke repository GitHub yang sama. Vercel akan menjalankan deployment otomatis. Pastikan Framework Preset **Other** dan Build Command kosong.

# QIRA'ATI — Latihan Maharah Qira'ah

Website latihan membaca dan memahami 20 teks bahasa Arab dengan tiga tingkat kesulitan.

## Fitur
- Tampilan beranda pink dengan ikon dekoratif yang bergerak.
- Font antarmuka Indonesia menggunakan Nunito/Poppins; teks Arab tetap Times New Roman dengan ukuran bacaan dipertahankan.
- 20 bacaan dalam tiga tingkat: **Mudah, Sedang, dan Sulit**.
- Ilustrasi cerita, judul Arab dan terjemahan Indonesia.
- Lima soal pilihan ganda pada halaman bacaan yang sama.
- Setiap jawaban benar bernilai 20 poin.
- Poin kumulatif dan riwayat latihan tersimpan di browser pengguna (`localStorage`).
- Ringkasan bahasa Indonesia, harakat, dan kosakata penting.
- Musik instrumental bergaya game dan efek suara untuk interaksi.

## Menjalankan secara lokal
Buka `index.html` melalui browser atau jalankan server statis dari folder proyek:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Deploy ke Vercel melalui GitHub
1. Unggah folder `qiraati` ke repository GitHub.
2. Hubungkan repository tersebut ke Vercel.
3. Pada pengaturan proyek Vercel, pilih **Root Directory: `qiraati`** jika folder ini berada di dalam folder utama repository.
4. Framework Preset dapat dipilih **Other**. Build Command dan Output Directory tidak diperlukan untuk proyek statis ini.
5. Deploy ke **Production** dan gunakan domain Production Vercel untuk dibagikan.

## Membuat website dapat diakses publik
- Pada Vercel, buka **Settings → Deployment Protection**.
- Pastikan proteksi deployment untuk Production tidak diaktifkan jika website ingin dibuka tanpa login.
- Pastikan repository/deployment tidak memakai konfigurasi autentikasi tambahan.
- Bagikan URL Production, bukan URL Preview yang mungkin memiliki pembatasan akses.

`vercel.json` sudah disertakan untuk URL bersih dan cache aset ilustrasi. Website ini tidak membutuhkan backend atau akun pengguna.

## Catatan audio
Website langsung mencoba memulai musik saat halaman dibuka. Musik memakai melodi instrumental bergaya game yang dibuat dengan Web Audio, dilengkapi bass, harmoni, beat, serta efek klik dan jawaban. Volume musik sudah diperkuat dan tersedia tombol Musik untuk mematikan/menyalakannya.

**Penting:** Chrome, Safari, dan browser modern dapat memblokir autoplay bersuara sampai ada interaksi pengguna. Ini aturan browser, bukan kesalahan website. Jika autoplay diblokir, musik otomatis dicoba kembali saat pengunjung pertama kali menyentuh atau mengeklik halaman. Website tidak dapat memaksa browser memutar suara sebelum izin interaksi tersebut.

## Catatan penyimpanan
Poin dan riwayat disimpan secara lokal di browser/perangkat masing-masing pengguna. Data tidak otomatis tersinkron antarperangkat.

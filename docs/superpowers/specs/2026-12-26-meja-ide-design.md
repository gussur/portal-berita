# Rancangan: Meja Ide gussur.com

Status: **dibatalkan** 26 Desember 2026. Digantikan pengembangan utas menjadi artikel di repo `gussur/konten.blog`.

## Tujuan

Draf otomatis sekarang "terlalu puitis", "ide kurang menjual", dan "cuma bacaan saja". Yang diinginkan: artikel yang memberi pencerahan seperti utas di Threads @gussur. Agus memilih idenya; sistem mencari bahan dan menulis draf.

**Ukuran berhasil:** hampir setiap hari ada minimal satu kartu yang ingin dipilih, dan drafnya cukup disunting, tidak perlu ditulis ulang.

**Dianggap gagal walau jalan:** kartu cuma ringkasan berita, ada fakta atau pengalaman karangan, atau memilih ide terasa sebagai pekerjaan tambahan.

## Keadaan sekarang

- `main_gussur.py` membuat 4 draf WordPress per hari, satu per kategori, dari judul Google News pertama yang cocok kata kunci. Isi berita tidak dibaca.
- Prompt meminta gaya catatan harian, reflektif, dan subjudul puitis.
- Contoh 26 Desember 2026: siaran pers "Senior Happy Run 5K 2026" menjadi "Langkah Perlahan di Garis Finish".
- Jadwal 07.00 WIB nyatanya berjalan sekitar 10.30-12.30 WIB karena antrean GitHub.
- Repo publik: issue, berkas, dan log Actions dapat dibaca siapa saja.

## Pendekatan

| Pilihan | Untung | Rugi |
|---|---|---|
| A. Otomatis penuh | Tanpa kerja harian | Selera memilih ide di tangan mesin |
| **B. Meja ide (dipilih Agus)** | Kepekaan Agus menjadi penyaring | Beberapa menit sehari |
| C. Utas menjadi artikel | Gaya paling asli, ide teruji | Agus tetap mencari ide sendiri |

## Alur harian

1. **Pagi.** Sistem menaruh 0-5 kartu sebagai draf WordPress berjudul `[IDE] ...`, bertanda tag `meja-ide`.
2. **Agus memilih** dengan mengubah status kartu dari Draf menjadi **Tertunda** (Pending Review), dari ponsel atau komputer. Catatan boleh ditulis di bagian "Catatan Agus" pada kartu.
3. **Sistem menulis.** Pemeriksaan tiap jam menemukan kartu Tertunda, menulis artikel, dan mengganti isi kartu itu. Status kembali ke Draf, tanda `[IDE]` hilang.
4. **Versi utas** disimpan sebagai draf terpisah `[UTAS] ...`, agar tidak ikut terbit bersama artikel.
5. **Agus menyunting dan menerbitkan.** Sistem tidak pernah menerbitkan.

Workflow penulis juga dapat dijalankan manual jika tidak ingin menunggu.

## Kartu ide

```
[IDE] Batas 2 jam yang sebenarnya bukan 2 jam

Dikira     : COP km 10,5 longgar, cukup pace 11:25.
Ternyata   : melewati garis start 20 menit setelah bendera
             berarti butuh sekitar 9:31.
Karena     : jam berjalan sejak bendera start, bukan sejak
             kaki melewati garis.
Pembaca    : pelari yang baru pertama ikut half marathon.
Dapat apa  : cara menghitung batas aman sendiri.
Pembuka    : Pukul 06.30, pagar ditutup di kilometer 10,5.
Sumber     : (2-3 tautan)
Kategori   : Life
Catatan Agus:
```

### Asal ide

- **Kabar:** berita lari, maraton, jalan kaki, dan olahraga dari Indonesia dan luar negeri.
- **Arsip:** kisah lama yang bersumber kuat, karena utas Agus juga mengangkat cerita seperti Mariko Yugeta (1982-2025).

### Syarat lolos (semuanya wajib)

1. Bisa diisi "Orang mengira X, ternyata Y, karena Z", dan X memang anggapan yang masuk akal.
2. Punya kejadian atau angka konkret untuk pembuka.
3. Teks lengkap minimal dua sumber independen berhasil dibaca. Satu cukup bila itu sumber resmi, misalnya aturan panitia.
4. Memberi pembaca pemahaman atau cara yang bisa dipakai.
5. Belum pernah menjadi kartu atau artikel di gussur.com.

Siaran pers, daftar "rekomendasi terbaik", dan profil biasa gugur kecuali memenuhi kelima syarat. Yang lolos diurutkan; paling banyak lima dikirim. Jika tidak ada, tidak ada kartu. Tidak ada jatah per kategori dan tidak ada topik cadangan.

## Aturan menulis

- Artikel 500-900 kata, mengikuti kebutuhan bahan. Utas 6-10 kiriman, masing-masing maksimal 500 karakter.
- Kalimat pertama adalah kejadian atau angka. Bongkar anggapan sebelum pertengahan tulisan.
- Kalimat pendek dan lugas. Subjudul memberi tahu isi. Metafora hanya jika memperjelas.
- Tutup dengan hal yang bisa dipakai pembaca, bukan petuah.
- Nama orang biasa yang dipermalukan di internet tidak ditulis.
- AI tidak mengarang pengalaman "aku/saya". Bila cerita pribadi akan membantu, ia menulis `[CERITA AGUS: ...]`.
- Kategori Review hanya membandingkan data bersumber; tidak mengaku pernah mencoba produk.
- Sumber dicantumkan. Bila sumber berbeda, perbedaannya disebut.
- Prompt memuat 3-4 contoh pilihan dari utas dan artikel tulisan Agus sendiri, bukan hasil otomatisasi.

## Pemeriksaan sebelum draf disimpan

- Setiap angka, nama, tanggal, dan kutipan dicocokkan dengan teks sumber. Angka hasil hitungan harus disertai caranya.
- Yang tidak cocok diperbaiki sekali; bila masih tersisa, ditandai `[CEK: ...]` di draf.
- Penyunting kedua (panggilan AI terpisah) menandai kalimat puitis, petuah, dan pengalaman karangan, lalu memperbaikinya.

## Kegagalan

- Sumber tidak terbaca: ide gugur; tidak ditulis dari judul saja.
- Penulisan gagal: kartu tetap Tertunda dan dicoba lagi, maksimal tiga kali. Setelah itu kembali ke Draf dengan keterangan.
- WordPress tidak bisa dihubungi: workflow gagal terlihat, bukan diam-diam sukses.
- Kartu yang tidak dipilih selama 7 hari dan tidak pernah disunting dipindah ke Tong Sampah WordPress. Kartu yang pernah disunting tidak disentuh.
- Riwayat ide diambil dari WordPress, termasuk Tong Sampah, sehingga tidak perlu berkas di repo.

## Batasan

- Repo publik: judul ide, isi kartu, dan draf tidak boleh muncul di repo, issue, atau log Actions. Log hanya memuat jumlah dan ID.
- Memakai yang sudah ada: Python, GitHub Actions, Gemini, WordPress, dan secret yang sama.
- Jadwal pagi dimajukan ke dini hari WIB dan tidak tepat di awal jam, untuk mengimbangi antrean GitHub. Jam tiba tetap tidak bisa dijamin.

## Di luar cakupan

- Berita saham (`scraper.js`). Masalah "menulis dari judul" kemungkinan ada juga di sana; dikerjakan terpisah.
- Mengirim utas ke Threads secara otomatis.
- Mengubah draf lama yang sudah ada di WordPress.

## Peralihan

Meja ide menggantikan jadwal 4 draf harian. Jadwal lama dimatikan setelah satu putaran penuh (kartu, pilih, draf) berhasil di WordPress.

## Diserahkan kepada pelaksana

- Cara mendapat teks lengkap. Tautan Google News tidak langsung menuju artikel, jadi langkah pertama adalah membuktikan sumber mana yang bisa dibaca dari GitHub Actions. RSS langsung dari media dan pencarian Gemini adalah calon penggantinya.
- Susunan berkas, model Gemini, cara penilaian, dan cara menyimpan data sumber di kartu.
- Uji otomatis untuk syarat lolos, pencocokan fakta, dan perubahan status kartu.

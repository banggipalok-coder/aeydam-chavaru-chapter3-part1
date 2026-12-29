# Chavaru Chapter 3 Part 1: Patok yang Bergeser

| | |
|---|---|
| Durasi | 122,0 detik (voiceover 117,88 detik dipakai utuh, ditambah 4,1 detik untuk banner) |
| Jumlah frame | 3660 (30 fps, 1080 x 1920) |
| Shot | 50, kamera selalu bergerak, rata-rata 2,4 detik per gambar |
| Uji tabrakan | 3660 frame, 4203 siluet, **0 bertabrakan** |
| Suara | -14,09 LUFS, puncak -2,58 dBTP, musik 17 dB di bawah narator, nol mulai detik 116,35 (kalimat terakhir detik 116,84) |
| Subtitle | 1-2 kata, 0 tampilan menimpa wajah atau dada; di beberapa shot berdiri subtitle lewat di depan kaki |
| Tangan | putaran tercepat 303 derajat/detik, tekukan pergelangan paling besar 34 derajat |

Yang dirender hanya stills. Gerakan dan suara dinilai dari angka dan potongan frame, belum ditonton atau didengar. Waktu kata disusun dari jeda suara dan naskah, bukan dari pendengaran. Uji dulu dua potong: `node render.mjs frames 0-240` dan `node render.mjs frames 3240-3560` (Rudi berlutut sampai senter mengenai wajahnya).

## Render di GitHub (untuk Muse)
1. Unggah seluruh isi folder ini ke repo, termasuk `.github` (folder tersembunyi).
2. Actions > `render-chavaru-chapter3-part1` > Run workflow.
3. Hasil akhir ada di artefak `chavaru-chapter3-part1-mp4`.

Alurnya: periksa, lalu 60 bagian x 61 frame, lalu digabung. Bila satu bagian gagal, cukup jalankan ulang bagian itu.

## Render di komputer sendiri
```
npm install
npx playwright-core install chromium      # atau: export CHROME=/lokasi/google-chrome
node check.mjs
RESUME=1 node render.mjs frames 0-3659    # GPU=1 bila ada kartu grafis
bash gabung.sh "chavaru-chapter3-part1.mp4"
```

## Lubang cerita (baca sebelum render penuh)
1. **Terbesar: pergeseran pertama.** Beni kehilangan tiga meter, artinya patok digeser ke arah tanah Beni dan Rudi yang untung. Menurut inti cerita, yang memberi tanah ke Rudi adalah Beni sendiri. Jadi Beni marah di warung atas perbuatannya sendiri. Dua jalan keluar:
   - Tanpa rekam ulang: Part 3 menjelaskan Beni pura-pura marah supaya tidak ketahuan, dan "Berarti bukan aku" adalah kalimat orang yang menutupi sesuatu. Ini malah jadi petunjuk yang enak ditonton ulang.
   - Rekam ulang satu kalimat: "Patoknya bergeser. Tanahku bertambah tiga meter. Rudi pasti mau menghinaku." Pergeseran kedua di hari berikutnya juga harus dibalik.
2. **"Sudah kupindah tiga kali, setiap pagi berubah"** tidak cocok dengan yang diceritakan. Penonton baru mendengar dua pergeseran. "Malam ketiga" juga tidak jelas dihitung dari mana. Part 2 bisa menyebut bahwa ada pagi-pagi lain sebelum Beni ke warung.
3. **Jejak malam pertama.** Jejaknya baru, tapi patok masih di tempat, dan paginya sudah bergeser. Part 2 atau 3 perlu menjawab: jejak siapa itu, dan apakah ia kembali setelah Mada pergi. Dua penggeser seharusnya meninggalkan dua ukuran jejak. Saya menggambar satu jenis saja.
4. **"Berjalan sendiri"** adalah kiasan. Di detik 4-7 patok saya gambar bergeser tanpa ada orang. Itu hook, bukan kejadian nyata. Jangan sampai terulang masalah gerendel di Chapter 2 Part 2. Bila mau aman, ganti shot `patok-berjalan`.
5. **Tanah basah tanpa hujan, di sebelah daun kering.** Saya anggap embun dan tanah galian. Satu kata "berembun" di Part 2 cukup.
6. **Mada sendirian tengah malam** padahal Chapter 2 baru ditutup dengan janji tidak sendirian lagi. Part 2 sebaiknya menyebut ia pamit, atau Pak Dullah meronda di dekat situ.
7. **Mada mengenali Rudi**, padahal penonton belum pernah diberi tahu wajahnya. Saya menambalnya dengan memperlihatkan Rudi di hook dan di dermaga.

## Kritik jujur lainnya
- **Hook bukan larangan.** Catatan gaya meminta kalimat pembuka berupa larangan, tapi kalimatnya keterangan. Yang benar-benar menarik ada di kalimat kedua.
- **Kalimat pembuka diulang Ibu Wati** hampir kata per kata di detik 44-48. Bagian ini paling mudah dipangkas.
- **Detik 7-31 semuanya penjelasan** (kebun, warisan, batas). Ini titik rawan ditinggal penonton. Saya mempercepat gambarnya, tapi masalahnya di naskah.
- **Penutupnya kuat.** Patok, tangis, lalu "Yang katanya masih di kota" adalah penutup terbaik sejauh ini di seri Chavaru.
- **Senter:** arah cahaya di shot dari belakang Mada terlihat tipis, karena tangannya di tepi layar. Wajah Rudi tetap terang di shot berikutnya.
- **Jejak kaki dibuat sangat jelas** dengan tepi terang supaya terbaca di HP. Akibatnya sedikit lebih grafis daripada tanah sungguhan.

## Tambahan gambar yang tidak tertulis di naskah
- Kalung tempurung kelapa terbelah dua: Beni dan Rudi memakai separuh masing-masing. Di foto Pak Leman kalung itu masih utuh. Petunjuk halus bahwa keduanya masih terikat, bisa dipakai di Part 3.
- Foto Pak Leman bersama dua anaknya, peta kebun, palu kayu, papan BENI dan RUDI.
- Rudi berangkat dari dermaga. Pak Dullah hadir saat patok ditanam dan saat warga berkumpul.
- Tiga lubang bekas patok saat Rahman bilang "tiga kali".
- Jaket kuning tua Mada dan jam tangan pukul 12.07 di malam berjaga.
- Sebelum senter menyala, sosok Rudi hanya siluet gelap. Tas selempang di dermaga muncul lagi pada siluet itu.
- Tidak ada gambar Beni menggeser patok, jadi inti cerita tidak bocor.

## Library dan aset
Tidak ada library atau aset baru yang harus dicari. Semua sudah ada di dalam zip, kecuali yang ditandai *unduh*.
- three.js r160 (`web/lib`, lisensi MIT)
- Font Anton (subtitle dan papan), DejaVu Serif Bold Italic (`web/font/Tulis.ttf`)
- Dua tekstur foto lama: `web/tex/leafy_grass.jpg`, `web/tex/mossy_rock.jpg`
- *Unduh*: `playwright-core` (lewat npm install), Chrome/Chromium, Node 22, ffmpeg. Di GitHub Actions semuanya otomatis.
- Semua bunyi dan musik disintesis dari kode, tanpa sampel.

## Berkas penting
| Berkas | Isi |
|---|---|
| `web/animasi.js` | 50 shot: waktu, kamera, cahaya, akting |
| `web/peristiwa.js` | satu daftar waktu kejadian, dipakai gambar dan bunyi |
| `web/set5.js` | baru: kebun kelapa, patok, jejak kaki, rumah Pak Leman, dinding foto |
| `web/tokoh4.js` | baru: Pak Beni, Pak Rudi, jaket Mada, peta, jam, senter |
| `web/set3.js` | spanduk penutup (`SPANDUK2`) |
| `web/tokoh.js`, `sisi.js`, `gerak.js` | tokoh terkunci, tidak diubah |
| `buat-suara.mjs`, `buat-subtitle.mjs` | suara dan subtitle |
| `tabrakan.mjs`, `check.mjs` | uji tabrakan dan gerbang sebelum render |

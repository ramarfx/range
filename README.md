# Iron Sight Range

Prototipe web simulasi aiming senjata dengan kamera HP sebagai latar. Mode firing range endless, tanpa timer dan tanpa game over karena waktu. Jarak target 10, 25, 50, 75, atau 100 m, jumlah target 1 sampai 5, dan jenis target lingkaran atau siluet manusia dapat diatur. Impact mark menempel di target dan feedback menunjukkan offset dari pusat. Iron sight adalah default. Senjata eksternal yang tersedia adalah M4A1, AK-47, RPK-74, MP5A5, SCAR-L, M870, P226, dan M1911A1. Attachment optic generik dibatasi per senjata: red dot 1x, holographic sight 1x, dan scope 1x sampai 8x hanya pada senjata yang mount-nya masuk akal.

## Menjalankan

Kamera browser membutuhkan HTTPS atau localhost.

Contoh server lokal:

```bash
cd ~/workspace/scope-sim-web
python3 -m http.server 8080
```

Buka `http://localhost:8080/` di komputer yang sama. Untuk HP, sajikan folder ini lewat HTTPS, lalu buka URL dari browser HP dan izinkan kamera belakang serta sensor gerak bila diminta.

Mode demo untuk pengujian tanpa kamera:

```text
http://localhost:8080/?demo=1&view=ads
http://localhost:8080/?demo=1&view=inspect
http://localhost:8080/?demo=1&view=scope&zoom=4
http://localhost:8080/?demo=1&view=reddot
http://localhost:8080/?demo=1&view=holo
```

## Kontrol

Game dimainkan landscape di HP. Tombol mulai mencoba fullscreen dan mengunci orientasi landscape. Bila browser menolak, overlay meminta HP diputar menyamping.

- Gerakkan HP atau seret layar: membidik. Arah pandang dan arah senjata terpisah. Gerakan cepat membuat senjata tertinggal sebentar dan front post bergeser dari tengah aperture. Deadzone, damping, dan settle dibuat lebih mudah agar koreksi pelan cepat kembali pas. Tahan napas tetap membantu.
- Setiap tembakan menampilkan bullet tracer dari muzzle mengikuti arah bore, lengkap dengan drop dan impact. Kecepatan visual tracer 200 m/s agar lintasan terlihat tanpa terasa seperti laser lambat.
- FIRE: tembak. Tahan untuk auto.
- ADS: masuk atau keluar sight picture.
- RELOAD: ganti magasin.
- OPTIC: membuka sheet pilihan IRON, RED DOT, HOLO, dan SCOPE. Label tombol menunjukkan optic aktif. Sheet tertutup setelah memilih, lewat Escape, tap di luar, FIRE, atau ADS.
- Saat scope aktif, zoom diatur dengan tombol + dan - di tepi kiri atau pinch dua jari. Panel setting tidak tampil permanen.
- SET: membuka sheet sementara untuk zoom, parallax, dan turret scope. Sheet tertutup lewat tombol Tutup, Escape, tap di luar, FIRE, atau ADS.
- NAPAS: tahan untuk mengurangi sway selama stamina tersedia.
- MENU: firing range, pilihan senjata, aktifkan gyro, kalibrasi, inspect model, dan credits.
- Firing range: atur jarak, jumlah, dan jenis target, lalu Terapkan atau Reset impact. Target tunggal tetap berdiri dan impact mark menumpuk sampai reset. Pada mode banyak target, target bersih disiapkan setelah semua target kena.
- Senjata: model eksternal dimuat saat pertama dipilih, lalu disimpan di cache sesi. Statistik magasin, fire mode, recoil, sway, reload, kecepatan peluru, dan drop berbeda per senjata.
- Keyboard: WASD atau tombol panah, Shift untuk ADS, Space untuk fire, R reload, O ganti optic, G firing range, V senjata, I inspect, C kalibrasi, B tahan napas, Escape menutup sheet.

## Gyroscope

Orientasi dihitung dari quaternion perangkat relatif terhadap pose kalibrasi, dengan kompensasi sudut layar. Pitch gyro dibalik berdasarkan feedback pegangan HP nyata, sedangkan yaw tidak diubah. Drag fallback tidak dibalik: seret ke atas tetap membidik ke atas dan seret ke bawah tetap membidik ke bawah. Event `deviceorientationabsolute` dipakai bila tersedia.

Status gyro tampil di layar awal dan menu: aktif, menunggu, ditolak, atau tidak ada data. Android dan Brave tidak mempunyai `requestPermission` seperti iOS. Bila event tidak datang, browser mungkin memblokir sensor gerak. Dalam keadaan itu drag tetap bisa dipakai dan memberi lag alignment yang sama. Kalibrasi hanya memakai event valid terakhir, lalu mereset arah pandang dan alignment senjata.

Arah tembakan berasal dari bore senjata saat FIRE, bukan selalu tengah layar. Recoil mengganggu alignment, tahan napas mengurangi sway dan mempercepat settle, dan scope reticle serta eye shadow bergeser mengikuti misalignment.

Reticle red dot dan holo adalah proyeksi collimated yang menunjuk arah bore/zero. Saat housing dan window bergeser karena misalignment, reticle tampak berpindah di dalam window tetapi tetap menunjuk titik dunia yang sama. Reticle tidak terkunci di tengah window dan tidak terkunci di tengah layar. Jadi tembakan tetap mengenai target bila reticle sudah berada di target walaupun posisinya tidak di tengah window, selain pengaruh drop dan sway saat peluru keluar. Parallax residual dibuat sangat kecil pada jarak dekat dan eye angle ekstrem, lalu hampir hilang pada 25 sampai 100 m. Residual red dot sedikit lebih terasa daripada holo.

Kalibrasi ADS iron diturunkan dan dimundurkan agar front post original terlihat di dalam aperture solid saat alignment nol. Red dot memakai riser tinggi dan sempit, lalu ADS dimundurkan agar window bersih dari receiver, charging handle, dan handguard. Holo memakai bentuk compact dengan hood membulat, battery compartment melintang di depan kiri, dan panel kontrol belakang. Lingkaran reticle holo dikalibrasi sekitar 65 MOA, jadi hanya menempati sebagian kecil window, bukan memenuhi window.

## Audio

Suara tembakan, reload, dry click, dan klik optic dibuat dengan earshot dari katalog rekaman rifle generik dan bagian mekanis, lalu dipotong pendek agar auto fire tidak menumpuk echo panjang. Ini bukan rekaman M4 asli. File ada di `assets/audio/`, dengan recipe dan manifest pembuatannya.

## Bundle standalone

Publish GitHub Pages harus menyertakan `index.html` hasil bundle dan folder `assets/*.glb`. Bundle dibuat dari source ini:

```bash
cd ~/workspace/scope-sim-web
python3 tools/bundle.py
```

Hasilnya `iron-sight-range-standalone.html`: Three.js dari CDN jsDelivr versi 0.187.0, model M4A1 dan audio ter-embed sebagai data URI. Senjata lazy-load lain dimuat dari `https://ramarfx.github.io/range/assets/` agar bundle tidak menjadi raksasa. Source `index.html` tetap memakai vendor dan aset lokal agar mudah dikembangkan.

## Model dan credits

Semua model senjata berasal dari repo cktang88/3d-fps, yang menyatakan model first-person berlisensi CC BY 4.0 kecuali dicatat lain, dimodifikasi, dan AO dibakar. M4A1 oleh Firewarden, AK-47 dan RPK-74 memakai mesh AK Operation Steel Tide dengan mesh dasar CC0 menurut README upstream, MP5A5 oleh Rotuma, P226 oleh Alexcanot, M1911 oleh egorbelous, SCAR-L oleh Hitansh_3DArtist, dan shotgun M870 oleh ccransh serta tris09. Integrasi ini mengubah skala menjadi 0,5, menyembunyikan arms, mengatur pivot dari socket, menganimasikan magasin, charging handle, slide, atau pump bila node tersedia, serta menambahkan attachment optic generik dan gameplay. Front sight semua senjata memakai geometri bawaan model, tanpa objek front sight tambahan.

- Sketchfab: https://sketchfab.com/3d-models/m4a1-40d8ef818c7549a896371cbb1f64fec6
- Lisensi: https://creativecommons.org/licenses/by/4.0/
- Repo sumber file: https://github.com/cktang88/3d-fps
- Detail atribusi dan batas akurasi: `SOURCES.md`

Atribusi juga tampil pada layar awal dan tombol CREDITS di UI. Jangan hapus atribusi tersebut. PKM belum ditambahkan karena model PKM CC BY yang ditemukan di Sketchfab membutuhkan autentikasi untuk diunduh dan belum ada mirror legal yang terverifikasi. RPK-74 adalah fallback LMG dengan label benar, bukan PKM.

## Batas

Model eksternal ini high-detail dan jauh lebih akurat secara visual daripada model parametrik sebelumnya, tetapi bukan replika manufaktur identik dan bukan CAD produksi. Red dot, holo, dan scope adalah attachment generik prosedural, bukan replika merek atau model tertentu.

Target virtual dan tracer memakai arah relatif terhadap kalibrasi, bukan AR world tracking. Tracer adalah overlay 3D relatif arah pandang. Zoom scope adalah crop digital dari feed kamera, jadi ketajamannya dibatasi kamera HP.

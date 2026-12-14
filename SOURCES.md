# Sumber, atribusi, dan batas model

## Model senjata utama

Model senjata utama adalah **“M4A1” oleh Firewarden**:

- Sketchfab: https://sketchfab.com/3d-models/m4a1-40d8ef818c7549a896371cbb1f64fec6
- Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Teks lisensi: https://creativecommons.org/licenses/by/4.0/
- File lokal: `assets/m4a1-firewarden-ccby.glb`
- Repo sumber file: https://github.com/cktang88/3d-fps
- README upstream yang disalin bersama file: `assets/UPSTREAM-README.md`

README repo 3d-fps menyatakan model first-person berlisensi CC BY 4.0 kecuali dinyatakan lain, telah dimodifikasi, dan AO dibakar. Untuk M4A1, README tersebut memberi kredit kepada Firewarden dan menautkan halaman Sketchfab di atas.

Modifikasi integrasi di prototipe ini:

- Skala model diubah menjadi 0,5 karena GLB sumber panjangnya 1,68 m dan metadata `K` bernilai 2,0. Hasil normalisasi panjang senjata 0,84 m.
- Pivot digeser memakai `MuzzleSocket` agar bore berada pada y=0 dan muzzle pada z=-0,42 m.
- Node `FPArms` dan rig arms tidak ditampilkan. Hanya node `Gun_m4a1` yang dipakai.
- Node `Magazine` dianimasikan saat reload.
- Node `ChargingHandle` dianimasikan pada fase akhir reload. Charging handle tidak bergerak saat tembakan, sesuai perilaku AR.
- `MuzzleSocket` dipakai untuk posisi muzzle light dan flash.
- `EjectionPort` dipakai untuk posisi awal selongsong.
- `RearIronSightGeometry` bawaan dipakai sebagai rear sight. Front sight post dan protective ears berada pada mesh `Body`.
- Rear sight diturunkan 4 mm setelah normalisasi. ADS iron dikalibrasi lewat posisi, jarak, dan FOV berdasarkan screenshot HP agar front post original terlihat di dalam aperture solid. Kalibrasi visual ini jangan diubah tanpa screenshot crop ADS dan pengukuran NDC aperture dan front post.
- Front sight sepenuhnya memakai geometri bawaan mesh `Body` dari GLB Firewarden. Tidak ada front post, protective ears, base, atau penegas front sight prosedural tambahan.
- Rear sight selalu solid seperti logam, termasuk saat ADS. Material body, magasin, stock, dan rear sight dinormalisasi menjadi opaque dengan depth write aktif. Front post dilihat melalui aperture asli, tanpa fade atau lubang palsu.
- Rear sight bawaan disembunyikan saat red dot, holo, atau scope aktif agar housing optic tidak tumpang tindih dengan iron sight. Front sight bawaan tetap menjadi bagian model original. Hanya satu optic aktif.
- Red dot generik prosedural memakai tube terbuka, riser tinggi dan sempit, mount Picatinny dengan clamp dan baut, turret elevation/windage, battery cap, lensa coating transparan, dan dot collimated kecil. ADS dimundurkan agar window tidak tertimpa gagang bawah, receiver, charging handle, atau handguard.
- Holo generik prosedural mengikuti siluet compact dari foto referensi user: hood membulat dan miring di depan, window persegi membulat 34 x 30 mm, battery compartment melintang di depan kiri, panel kontrol belakang dengan dua tombol panah dan tombol tengah, baut sudut, adjustment screw, label peringatan kuning generik, dan lensa transparan. Tidak ada logo atau teks merek. Reticle lingkaran dikalibrasi sekitar 65 MOA pada jarak mata ADS, dengan center dot dan tick halus.
- Reticle red dot dan holo diproyeksikan collimated ke arah bore/zero. Window bergerak mengikuti misalignment, reticle bergeser di dalam window tetapi tetap menunjuk titik dunia yang sama. Residual parallax sangat kecil pada jarak dekat dan eye angle ekstrem, hampir parallax-free pada 25 sampai 100 m. Residual red dot sedikit lebih besar daripada holo.
- Attachment optic generik, target, kamera, HUD, suara, dan gameplay dibuat untuk prototipe ini. Tidak ada logo atau klaim merek/model tertentu.

Atribusi Firewarden, judul M4A1, URL Sketchfab, lisensi CC BY 4.0, modifikasi repo 3d-fps, dan modifikasi integrasi wajib dipertahankan di UI credits dan dokumen ini pada distribusi berikutnya.

## Penilaian kandidat

Render audit samping, atas, depan, hip, dan ADS menunjukkan model eksternal jauh lebih akurat dan taktis daripada model parametrik sebelumnya:

- Receiver, ejection port, forward assist, selector, trigger guard, grip, magasin melengkung, buffer tube, dan stock mempunyai kontur serta detail permukaan yang terbaca.
- Handguard quad rail, barrel step, front sight base segitiga, front post, protective ears, gas tube area, dan muzzle device terbaca sebagai M4.
- Rear sight bawaan berbentuk flip aperture ring proporsional, bukan housing carry handle raksasa.
- Tekstur base color, normal, metallic roughness, dan AO tertanam untuk mesh senjata.
- FPArms tidak dipakai karena pose arms dan dua tekstur arms eksternal tidak ikut tersalin. Menghilangkan arms lebih bersih daripada menampilkan arms tanpa tekstur yang benar.

## Dimensi dan socket terukur dari GLB

Nilai berikut dibaca dari node, bounding box, dan socket GLB sebelum normalisasi:

- Bounding box `Gun_m4a1`: x 0,1345 m, y 0,5196 m, z 1,6800 m.
- Setelah skala 0,5: panjang senjata 0,8400 m.
- `MuzzleSocket`: x 0, y 0,11006 m, z -0,84000 m.
- `EjectionPort`: x 0,06000 m, y 0,13006 m, z 0,11500 m.
- `RearIronSight`: x -0,00647 m, y 0,21096 m, z 0,23435 m.
- Bounding box rear sight sebelum normalisasi: x 0,0810 m, y 0,0977 m, z 0,1248 m.
- Bounding box magasin sebelum normalisasi: x 0,0467 m, y 0,3604 m, z 0,1706 m.
- Bounding box charging handle sebelum normalisasi: x 0,0484 m, y 0,0462 m, z 0,1951 m.
- Sight line integrasi: 0,062 m di atas bore, dihitung dari posisi aperture, front post, dan bore socket.

## Dimensi publik pembanding

- Panjang keseluruhan M4 stok terbuka: 838 mm.
- Panjang keseluruhan stok tertutup: 756 mm.
- Panjang barrel: 14.5 in atau 368 mm.
- Sight height AR sekitar 2.6 in di atas bore.
- Rail MIL-STD-1913: lebar sekitar 0.835 in atau 21.2 mm, slot 0.206 in atau 5.23 mm, pitch slot 0.394 in atau 10.01 mm.
- Magasin aluminium 30 round pembanding: tinggi sekitar 7.1 in, panjang depan belakang sekitar 2.8 in, lebar sekitar 0.9 in.
- Flash hider A2 sekitar 1.75 in, diameter luar sekitar 0.865 in.

Sumber pembanding:

- Colt M4 specification sheet: https://media.shootingsportsmedia.com/downloads/colt-2020-m4-specsheet-rnd7-web.pdf
- M4 carbine dimensions summary: https://en.wikipedia.org/wiki/M4_carbine
- Picatinny rail dimensions: https://en.wikipedia.org/wiki/Picatinny_rail
- Brownells aluminium 30 round magazine dimensions: https://www.brownells.com/gun-parts/magazines/rifle-magazines-parts/ar-15-magazines-aluminum/?sku=430102727
- Panduan sight picture AR-15: https://ozarkarmament.com/resources/ar-15-sight-picture/
- Penjelasan aperture dan sight alignment: https://ozarkarmament.com/resources/how-to-use-iron-sights-on-ar15-effectively/

## Audio

Suara dibuat dengan earshot dari katalog rekaman public domain, bukan rekaman M4A1 asli:

- Empat take tembakan 0,555 sampai 0,567 detik dari layer `gunshot/rifle` yang dipotong setelah lead-in senyapnya, `shot/pistol` untuk crack awal, `shot/heavy` lowpass untuk body, dan clack mekanik dari potongan `gun/reload`. Tail dibuat pendek agar auto fire interval 92 ms tidak menumpuk echo 2,46 detik dari rekaman rifle utuh.
- Reload dari `gun/reload` yang di-trim plus clack `switch/push`. Dry click dan klik ADS dari switch dan click katalog.
- Recipe, manifest, dan cara render ulang ada di `assets/audio/`.
- Verifikasi earshot: semua file audit clean, peak -0,8 sampai -2,2 dBFS, empat shot match kuat untuk "a single rifle gunshot" dengan z +3,9 sampai +5,4. Dua take p_real-nya uncertain karena layering dan pitch. Ini rifle generik, bukan suara M4 identik, dan tetap perlu didengar manusia.

## Batas akurasi

Ini model game high-detail dari Firewarden yang dimodifikasi repo 3d-fps dan dinormalisasi untuk prototipe. Bentuk, proporsi, komponen, socket, dan sight picture jauh lebih dekat ke M4A1 daripada model parametrik sebelumnya.

Ini tetap bukan replika manufaktur identik, bukan CAD produksi, dan tidak boleh diklaim mempunyai dimensi internal, toleransi, material, atau marking pabrikan yang identik. Red dot, holo, dan scope adalah attachment generik prosedural, bukan replika merek atau model tertentu.

Zoom scope memakai crop digital feed kamera. Ketajaman dibatasi sensor dan resolusi kamera HP. Target dan tracer memakai bearing relatif terhadap kalibrasi, bukan AR world tracking. Bullet drop memakai model sederhana kecepatan awal 880 m/s, zero 100 m, tanpa drag, suhu, tekanan, atau variasi amunisi. Kecepatan visual tracer diskalakan ke 200 m/s agar lintasan terbaca di layar HP; itu bukan kecepatan peluru sebenarnya.


## Model senjata tambahan

File first-person berikut berasal dari `public/assets/models/fp/` pada repo cktang88/3d-fps. README upstream menyatakan model CC BY 4.0 kecuali dicatat lain, dimodifikasi, AO dibakar, dan credits berikut:

- AK-47 dan RPK-74: mesh AK Operation Steel Tide, mesh dasar CC0 menurut README upstream. File lokal `assets/ak47.glb`. RPK-74 di sini memakai mesh eksternal yang sama dengan skala longitudinal dan magasin original yang diperpanjang, tanpa drum prosedural dan tanpa label PKM. Ini fallback LMG yang jujur, bukan replika RPK-74 identik.
- MP5A5 oleh Rotuma: https://sketchfab.com/3d-models/mp5-submachine-gun-a73b61932a0e4eecb5db5c63c158aa24. File lokal `assets/mp5a5.glb`.
- P226 oleh Alexcanot: https://sketchfab.com/3d-models/sig-sauer-p226-e3d4f1ab22f342f4a0891743353c114c. File lokal `assets/p226.glb`.
- M1911 oleh egorbelous: https://sketchfab.com/3d-models/m1911-pistol-80a0b8a6c4314da4a7b3a7cfe6cec1d4. File lokal `assets/m1911.glb`.
- SCAR-L oleh Hitansh_3DArtist: https://sketchfab.com/3d-models/fn-scar-l-assault-rifle-ea1823de59684fd596d9f6726382f948. File lokal `assets/scarl.glb`.
- Shotgun M870 oleh ccransh dan tris09: https://sketchfab.com/3d-models/fps-arms-remington-shotgun-e68ef617fe8a48cca8610d016ffd5881. File lokal `assets/shotgun.glb`.

Integrasi semua senjata memakai skala 0,5, pivot dari muzzle socket, arms disembunyikan, dan geometri iron sight bawaan model. Tidak ada front post, protective ears, base, atau penegas front sight prosedural tambahan pada senjata mana pun. Optic generik hanya tersedia bila mount masuk akal. Pistol dan shotgun iron saja. AK-47 dan RPK-74 boleh red dot atau holo melalui adapter original model, tanpa scope.

PKM belum ditambahkan. Pencarian menemukan kandidat PKM CC Attribution di Sketchfab, tetapi endpoint unduh Sketchfab mengembalikan HTTP 401 karena autentikasi tidak tersedia. Lisensi CC BY tidak boleh dipakai untuk melewati autentikasi. Belum ditemukan mirror PKM akurat yang legal dan terverifikasi, jadi model game bajakan dan label RPK sebagai PKM tidak dipakai.

Ukuran GLB lokal: M4A1 1.497.044 byte, AK-47 1.958.644 byte, MP5A5 1.913.500 byte, P226 1.352.876 byte, M1911 1.601.424 byte, SCAR-L 1.696.780 byte, shotgun 1.069.880 byte. Model dimuat lazy saat dipilih dan disimpan di cache sesi. Bundle standalone hanya menanam M4A1 dan audio, senjata lain dimuat dari repo eksternal sumber model.

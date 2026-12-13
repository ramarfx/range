# Iron Sight Range

Prototipe web simulasi aiming AR-15/M4 dengan kamera HP sebagai latar. Iron sight adalah sistem utama. Scope adalah attachment 1x sampai 8x yang bisa dipasang dan dilepas.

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
```

## Kontrol

- Seret layar atau gerakkan HP: membidik.
- ADS: masuk atau keluar sight picture.
- FIRE: tembak. Tahan untuk auto.
- TAHAN: tahan napas, mengurangi sway selama stamina tersedia.
- RELOAD: ganti magasin.
- OPTIC: pasang atau lepas scope.
- INSPECT: orbit model. Seret untuk memutar, roda mouse untuk zoom.
- KALIBRASI: reset arah target relatif.
- Keyboard: WASD atau tombol panah, Shift untuk ADS, Space untuk fire, R reload, O optic, I inspect, C kalibrasi, B tahan napas.

## Model dan credits

Model senjata utama adalah “M4A1” oleh Firewarden dari Sketchfab, berlisensi CC BY 4.0. File berasal dari repo cktang88/3d-fps, yang menyatakan model first-person dimodifikasi dan AO dibakar. Integrasi ini mengubah skala menjadi 0,5, menyembunyikan arms, mengatur pivot dari socket, menganimasikan magasin dan charging handle, serta menambahkan scope attachment dan gameplay.

- Sketchfab: https://sketchfab.com/3d-models/m4a1-40d8ef818c7549a896371cbb1f64fec6
- Lisensi: https://creativecommons.org/licenses/by/4.0/
- Repo sumber file: https://github.com/cktang88/3d-fps
- Detail atribusi dan batas akurasi: `SOURCES.md`

Atribusi juga tampil pada layar awal dan tombol CREDITS di UI. Jangan hapus atribusi tersebut.

## Batas

Model eksternal ini high-detail dan jauh lebih akurat secara visual daripada model parametrik sebelumnya, tetapi bukan replika manufaktur identik dan bukan CAD produksi. Scope adalah attachment generik.

Target virtual memakai arah relatif terhadap kalibrasi, bukan AR world tracking. Zoom scope adalah crop digital dari feed kamera, jadi ketajamannya dibatasi kamera HP.

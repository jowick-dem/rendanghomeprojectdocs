# Dokumentasi Smart Home Rendang

Situs dokumentasi statis berbahasa Indonesia untuk proyek RendangIoT dengan enam bab sesuai kriteria yang diberikan. Poster Smart Home IoT System disertakan pada bagian hasil dan metrik.

## Menjalankan secara lokal

```sh
python3 -m http.server 3000
```

Lalu buka `http://localhost:3000`. Untuk hosting statis, unggah `index.html`, folder `assets/`, dan `manus-routes.json` sesuai kebutuhan hosting. Situs ini tidak memiliki backend dan tidak mengendalikan perangkat secara langsung.

Bagian peran menjelaskan tanggung jawab pembuatan dashboard dan desain hardware. Metrik ringkasan mengikuti angka yang tertulis pada poster: enam komponen utama, lima keunggulan, monitoring 24/7, dan koneksi Wi-Fi. Bagian hasil juga menyertakan screenshot dashboard dengan suhu 28.0°C, jaringan dan kamera ON, 4/4 lampu ON, serta status gerbang CLOSED. Bagian “Tautan proyek & dokumentasi” berisi repository, demo, dokumentasi teknis, dan foto presentasi tim.

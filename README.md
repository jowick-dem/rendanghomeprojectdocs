# RendangIoT — GitHub Pages

Paket situs statis siap unggah. Tidak memerlukan TypeScript, Node.js, build step, backend, atau konfigurasi Manus.

## Struktur yang harus tetap utuh

```text
index.html
assets/
  css/styles.css
  js/main.js
  images/
    dashboard-monitoring-stand.png
    poster-smart-home-iot.jpg
    presentasi-smart-home-iot.png
```

## Pasang ke GitHub Pages

1. Ekstrak semua isi ZIP ini ke root repository GitHub (jangan unggah file ZIP saja). Pastikan `index.html` berada sejajar dengan folder `assets/`.
2. Commit dan push file-file tersebut ke branch yang akan dipakai untuk Pages.
3. Pada repository, buka **Settings → Pages**.
4. Di **Build and deployment**, pilih **Deploy from a branch**, pilih branch (misalnya `main`) dan folder **`/ (root)`**, lalu simpan.
5. Tunggu deployment GitHub Pages selesai; URL situs muncul di halaman Settings → Pages.

Jika memilih folder `/docs`, pindahkan **index.html dan seluruh folder assets/** bersama-sama ke dalam `docs/`.

Semua referensi CSS, JavaScript, dan gambar menggunakan path relatif agar kompatibel dengan GitHub Pages di root repository maupun subpath proyek.

# Delivery Rush 3D

![Status](https://img.shields.io/badge/status-in_development-yellow)
![Three.js](https://img.shields.io/badge/Three.js-0.170.0-black?logo=three.js&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)

Game 3D di browser: naik skuter, ambil paket di depot, lalu antar keliling **Sunny Town** sebelum waktu habis.

*A 3D game in the browser: hop on a scooter, pick up a parcel at the depot, and deliver it across **Sunny Town** before the timer runs out.*

> 🚧 **Status: masih dalam pengembangan / in development.** Misi, kota, dan sistem bintang/koin sudah bisa dimainkan, tetapi kontennya masih akan bertambah.
> *Missions, the town, and the star/coin system are already playable, but content is still being added.*

## Cara Bermain / How to Play

1. Pilih misi di menu utama. / *Pick a mission from the main menu.*
2. Dekati paket di depot lalu tekan **E** untuk mengambilnya — timer mulai berjalan. / *Approach the parcel at the depot and press **E** to pick it up — the timer starts.*
3. Ikuti cincin oranye dan panah penunjuk arah menuju tujuan. / *Follow the orange ring and the direction arrow to your destination.*
4. Serahkan paket sebelum waktu habis untuk mendapat bintang (1–3) dan koin. / *Deliver the parcel before time runs out to earn stars (1–3) and coins.*

### Kontrol / Controls

| Kontrol / Key | Fungsi / Action |
|---|---|
| `W` / `↑` | Maju / *Accelerate* |
| `S` / `↓` | Mundur / *Reverse* |
| `A` / `D` atau `←` / `→` | Belok kiri / kanan / *Steer left / right* |
| `E` | Ambil / serahkan paket / *Pick up / deliver parcel* |
| `R` | Kembali ke posisi aman / *Reset to safe position* |
| `Esc` | Pause |

## Fitur / Features

- 🗺️ **Kota data-driven** — Sunny Town (11 bangunan, 5 titik antar, jalan, dan rintangan) dibangun seluruhnya dari `game-data.json` dan divalidasi saat game dimuat. / *The whole town is built from `game-data.json` and validated on load.*
- 🎯 **5 misi berjenjang** — misi berikutnya terbuka setelah misi sebelumnya selesai. / *5 chained missions — each unlocks the next.*
- ⭐ **Bintang & koin** — rating 1–3 bintang per misi dengan hadiah koin berbeda. / *1–3 star rating per mission, with different coin rewards.*
- 💾 **Progres tersimpan otomatis** — bintang, koin, dan misi yang terbuka disimpan di `localStorage` browser. / *Progress is auto-saved in the browser's `localStorage`.*
- 🧭 **Panduan arah** — cincin oranye, panah penunjuk, dan HUD berisi timer, nama tujuan, jarak, serta status paket. / *Orange ring, direction arrow, and a HUD with timer, destination, distance, and parcel status.*

## Cara Menjalankan / Running the Game

Game ini memuat `game-data.json` lewat `fetch`, jadi **tidak bisa dibuka langsung dari file** — jalankan lewat server lokal terlebih dahulu. Diperlukan koneksi internet untuk memuat Three.js dari CDN (jsDelivr).

*This game loads `game-data.json` via `fetch`, so it **cannot be opened directly from the file** — serve it locally first. An internet connection is required to load Three.js from the CDN (jsDelivr).*

```bash
python -m http.server 8000
# lalu buka / then open http://localhost:8000
```

Server statis lain (mis. `npx serve`) juga bisa dipakai. / *Any other static server (e.g. `npx serve`) works too.*

## Teknologi / Tech Stack

- HTML + CSS + JavaScript (vanilla, tanpa build step / *no build step*)
- [Three.js 0.170.0](https://threejs.org/) via CDN jsDelivr (import map)

## Struktur Repo / Repository Structure

```text
Delivery-Rush-3D/
├── index.html      # Seluruh game: UI, kota 3D, kontrol, dan logika misi / The whole game
└── game-data.json  # Dunia, misi, kendaraan, dan pengaturan / World, missions, vehicle & settings
```

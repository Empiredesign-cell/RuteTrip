# RuteTrip

Website statis pencari rute transportasi Jabodetabek–Jawa Barat. Ketik alamat atau
tempat apa aja (mal, kampus, perumahan, kawasan industri), RuteTrip menyusun rute
door-to-door mulai dari jalan kaki, lalu membandingkan 21 moda: KRL, KA lokal,
KA jarak jauh, Whoosh, MRT, LRT Jabodebek & Jakarta, KA Bandara, Transjakarta
(BRT, Mikrotrans, Royaltrans, Transjabodetabek), bus AKAP, bus kota penyangga,
DAMRI bandara, angkot, ojol, shuttle, mobil, dan jalan kaki.

## Fitur

- Ketik bebas asal/tujuan dengan saran saat mengetik (45 stasiun/terminal/titik
  naik + tempat populer + pencarian alamat online OpenStreetMap/Nominatim),
  tombol lokasi GPS, dan contoh cepat (Galuh Mas → Monas, dll.).
- Daftar rute gaya aplikasi peta: tab Terbaik/Mobil/Motor/Transit/Jalan kaki,
  jam berangkat–tiba, urutan moda, ongkos, skor rekomendasi.
- Tiap kartu rute menampilkan rantai stasiun/titiknya (cth. Karawang → Cikarang
  → Manggarai → Jakarta Kota → Kota Tua) plus titik transitnya, jadi kelihatan
  dari stasiun mana ke stasiun mana naik apa.
- Klik **Detail** untuk timeline vertikal langkah demi langkah ala Google Maps:
  instruksi eksplisit "naik KRL Lin Cikarang arah Kampung Bandan dari Stasiun
  Cikarang, turun di Stasiun Manggarai", banner transit saat ganti lin/layanan
  (pindah peron mengikuti papan petunjuk), jam naik & turun tiap leg, daftar
  stasiun yang dilewati, jalan kaki terakhir kalau tujuan dekat stasiun,
  info tiket/operator, tombol **Tambahkan ke Kalender** (.ics), bagikan, dan
  salin itinerary (isinya sama lengkapnya).
- Salin itinerary dengan fallback berlapis supaya jalan di webview Telegram:
  cara salin lama → Clipboard API → panel salin manual/bagikan/unduh .txt.
- Prioritas tercepat/termurah/santai/minim transit, penumpang, budget,
  hindari macet, bawa koper, dan filter sembunyikan moda.
- **Jadwal berikutnya per stasiun**: papan jadwal memilih stasiun/terminal +
  jam; KA Lokal Walahar/Jatiluhur memakai jadwal Gapeka berlaku 1 Desember
  2026 (jam pasti, rute lokal di Detail ikut menunggu keberangkatan
  berikutnya), layanan lain estimasi pola dari frekuensi layanannya.
- **Panduan peron/pintu/arah transit** di Detail untuk stasiun utama
  (Manggarai peron 9–12 atas / 1–4 bawah, Cikarang jalur KRL vs KA lokal,
  Jakarta Kota ke Kota Tua, Dukuh Atas, Halim, dll.).
- **Mode gangguan**: pilih layanan yang terganggu + perkiraan delay, rute
  yang kena ditandai dan alternatif terbaik yang menghindarinya ditampilkan
  otomatis, plus tautan info resmi operator. Tidak ada feed gangguan live
  publik, jadi status resmi tetap cek ke operator.
- **Rincian tarif** per leg di Detail: total per orang, total grup sesuai
  jumlah penumpang, dan kelompok cara bayar (tap kartu / reservasi / tunai).
- **Rute favorit** tersimpan di browser dan **pengingat berangkat**.
- **PWA/offline**: bisa dipasang ke layar utama (`manifest.webmanifest` +
  `sw.js`); halaman utama tersimpan untuk dibuka tanpa internet.
- Katalog "Semua transportasi umum": 21 moda dengan estimasi tarif, jam
  layanan, cara bayar, dan cakupan, bisa dicari & difilter.
- **Peta arahan seperti Google Maps**: peta jalan asli OpenStreetMap yang bisa
  digeser/zoom, garis rute berwarna per moda (leg jalan kaki/kendaraan jalanan
  mengikuti jalan raya via OSRM, leg kereta antar-stasiun), pin bernomor
  awal/transit/tujuan, dan daftar **petunjuk arah langkah demi langkah**
  (belok-per-belok untuk jalan kaki/mobil/ojol, naik–turun–transit untuk
  kereta/bus). Ketuk langkah untuk melompat ke titiknya di peta.
- **Navigasi realtime GPS**: tombol "Mulai navigasi realtime" menampilkan
  banner arahan berikutnya, jarak + arah kompas ke titik berikutnya, posisi
  kamu bergerak di peta (mode ikuti), progres rute, estimasi jam tiba,
  peringatan 800/300/100 m sebelum transit/turun (notifikasi + getar +
  suara opsional Bahasa Indonesia), deteksi melenceng dari garis rute, dan
  layar dijaga tetap menyala (wake lock) selama navigasi. Halaman harus
  tetap terbuka dan izin lokasi diizinkan; ini bukan pelacakan kendaraan
  live — posisi yang bergerak adalah posisi HP kamu.

## Cara jalan lokal

Tidak ada build step dan tidak butuh API key. Cukup serve folder ini:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

Atau buka `index.html` langsung di browser (pencarian alamat online dan GPS
butuh koneksi internet / konteks aman).

Deploy ke Vercel sebagai situs statis biasa: import repo, framework preset
"Other", tanpa build command, output directory root.

## Catatan data

- Semua tarif, durasi, dan jam adalah **estimasi snapshot Januari 2027 (jadwal KA lokal Gapeka 1 Desember 2026)**,
  bukan jadwal resmi. Selalu cek Access by KAI / aplikasi Whoosh / operator
  terkait sebelum berangkat, terutama KA lokal, KA jarak jauh, dan Whoosh
  yang jadwalnya jarang dan perlu reservasi.
- Tarif Transjakarta disebut naik mulai 2 Januari 2027 (BRT/non-BRT
  Rp5.000/3 jam, Mikrotrans Rp2.000, Transjabodetabek Rp10.000); angka di
  hasil pencarian masih memakai tarif lama Rp3.500.
- Akses door-to-door (jalan kaki/ojol/angkot ke titik naik terdekat) dihitung
  dari jarak garis lurus, jadi durasi & ongkosnya perkiraan kasar.
- Pencarian alamat memakai Nominatim OpenStreetMap (gratis, tanpa API key);
  kalau offline/diblokir, saran lokal tetap jalan.
- Foto: Pexels. Data tempat: OpenStreetMap contributors.

Dibuat oleh [@xdaniel04](https://instagram.com/xdaniel04).

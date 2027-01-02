# RuteTrip

Website statis pencari rute transportasi Jabodetabek–Jawa Barat, live di
https://rutetrip.vercel.app (push ke `main` auto-deploy ke Vercel).

Tampilan dirombak total 2 Januari 2027 jadi simpel kayak aplikasi peta:
satu layar peta layar penuh, panel melayang di kiri (di HP jadi bottom
sheet), tanpa halaman berpindah-pindah.

## Cara pakai

1. Ketuk **Rencanakan perjalanan**.
2. Isi **Dari** dan **Ke** — ketik nama stasiun, terminal, mal, kampus,
   atau alamat; saran muncul saat mengetik. Tidak ada tombol cari:
   begitu dua-duanya terisi, pilihan rute langsung keluar.
3. Tiap kartu rute menampilkan durasi besar, jam berangkat–tiba, ongkos
   per orang, garis warna per moda, dan rantai titiknya
   (cth. Karawang → Cikarang → Manggarai → Jakarta Kota).
4. Ketuk kartu untuk detail langkah demi langkah: tunggu berapa menit,
   naik apa arah mana, turun di mana, transit di mana, rincian tarif,
   panduan stasiun, salin itinerary, dan buka di Google Maps.

Menu lain di beranda: **Stasiun & terminal terdekat** (GPS),
**Rute populer**, dan katalog **Semua transportasi** (Kereta / Bus /
Jalanan, total 21 moda dengan tarif & jam layanan perkiraan).

## Data

- 62 stasiun/terminal/pool shuttle + tempat populer + pencarian alamat
  online OpenStreetMap/Nominatim.
- Shuttle pool-to-pool dengan titik asli operator (snapshot 2 Jan 2027
  dari Traveloka/redBus/situs operator): Selamat Trans (KCP Galuh Mas,
  Melati, Klari, Grand Taruma ↔ Pasteur, Suci; Rp86–94rb), Lintas Shuttle
  (Festive Walk, Ciplaz ↔ Buah Batu, Simpang Dago; Rp85–95rb), Bhinneka
  (TechnoMart, Villaggio, Klari ↔ Buah Batu, Dipatiukur, Pasteur;
  Rp77,5–110rb), WB Trans (Ruko Broadway Galuh Mas, Lippo Cikarang ↔
  Dago, Pasteur; Rp80–95rb), Cititrans (Grand Outlet ↔ Pasteur), plus
  shuttle Jakarta–Bandung (Sudirman/Blok M ↔ Pasteur/Dipatiukur/
  Cihampelas). Jadwal keberangkatan per operator dihitung termasuk
  buffer check-in 15 menit; detail rute menampilkan alamat pool,
  jadwal, harga, dan tautan sumber/pemesanan.
- Mesin rute membandingkan KRL, KA lokal, KA jarak jauh, Whoosh, MRT,
  LRT Jabodebek & Jakarta, KA Bandara, Transjakarta (BRT, Mikrotrans,
  Royaltrans, Transjabodetabek), bus AKAP, bus kota penyangga, DAMRI
  bandara, angkot, ojol, shuttle, mobil, dan jalan kaki.
- Jadwal KA Lokal Walahar/Jatiluhur memakai Gapeka berlaku 1 Desember
  2026 (jam pasti). Moda lain perkiraan dari frekuensi layanan.
- Waktu & ongkos adalah **perkiraan snapshot Jan 2027, bukan live**.
  Cek jadwal & tarif ke operator (Access by KAI, dll.) sebelum berangkat.
- Peta OpenStreetMap; garis rute mengikuti titik stasiun/terminal,
  bukan jalan persisnya.

## Cara jalan lokal

Tidak ada build step dan tidak butuh API key:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

Deploy ke Vercel sebagai situs statis: framework preset "Other",
tanpa build command, output directory root.

## Navigasi 3D, kamera AR, suara & tiket (2 Jan 2027 malam)

Dari panel detail rute ada tombol **Navigasi 3D real-time** dan
**Mode kamera AR**:

- Peta 3D MapLibre GL + OpenFreeMap (gratis, tanpa API key): gedung
  3D, pitch/miring, zoom in/out, garis rute beranimasi per moda,
  geometri jalan asli OSRM untuk leg jalan kaki/ojol/shuttle/bus.
- Posisi GPS real-time (`watchPosition`): peta mengikuti pengguna,
  bearing mengikuti arah jalan/kompas, sisa jarak & ETA, peringatan
  suara/getar 300/100/30 m sebelum titik berikutnya, auto-lanjut
  langkah, wake lock layar.
- Mode kamera AR: kamera belakang + panah penunjuk arah besar yang
  berputar mengikuti kompas HP menuju titik berikutnya, peta mini
  di pojok. Butuh izin kamera + lokasi di browser.
- Pemandu suara Bahasa Indonesia (`speechSynthesis` id-ID): memilih
  suara paling natural yang tersedia di perangkat (Google/Microsoft/
  neural bila ada), petunjuk belok-per-belok nama jalan dari OSRM.
  Kualitas suara tergantung perangkat; tidak ada TTS cloud berbayar.
- Kartu **Tiketnya beli di mana?** di detail: rekomendasi layanan
  per langkah — reservasi kereta (Access by KAI/booking.kai.id,
  Traveloka, tiket.com), Whoosh/KCIC, KA Bandara/Railink, shuttle
  (sumber operator + Traveloka/redBus), bus/DAMRI, tap kartu
  KRL/MRT/LRT/Transjakarta, ojol. Checkout & pembayaran tetap di
  layanan resmi itu (kursi/e-ticket mereka yang pegang); RuteTrip
  mengarahkan 1 ketuk ke yang paling pas.

## Upgrade Pro (2 Jan 2027 malam)

- **Suara manusiawi**: pemandu memilih suara Bahasa Indonesia paling
  natural di perangkat (neural/Microsoft Natural/Google, menghindari
  suara robot eSpeak/compact), kalimat dibacakan per kalimat dengan
  jeda alami, kecepatan bisa diatur, dan suara bisa dipilih manual +
  dites di **Pengaturan**. Kualitas akhir tergantung suara yang
  terpasang di HP pengguna (tidak ada TTS cloud berbayar).
- **Tombol back di semua layar**: landing ↔ beranda ↔ perencana ↔
  daftar rute ↔ detail ↔ navigasi/AR ↔ pengaturan, termasuk tombol
  kembali HP/browser (popstate). Mode tes navigasi bisa keluar kapan
  aja lewat ‹ Kembali.
- **Kamera AR & 3D profesional**: cincin kaca penunjuk arah ala
  Google Maps AR, chevron lantai beranimasi, label arah
  (lurus/belok/putar balik) + sisa jarak, peta mini, dan
  **peringatan arah salah** (menghadap berlawanan >125° atau
  melenceng >110 m dari garis rute) dengan banner, suara, dan getar.
- **Dari posisi sekarang ke titik naik dulu**: membuka navigasi
  mengambil GPS; kalau pengguna belum di titik naik pertama
  (mis. di rumah, rute KCP → Bandung), leg akses jalan kaki/ojol
  menuju KCP disisipkan sebagai langkah pertama lengkap dengan
  geometri jalan OSRM dan panah AR.
- **Objek kendaraan 3D**: kereta, bus, shuttle, angkot, motor,
  mobil, dan pejalan kaki tampil sebagai objek SVG isometrik
  beranimasi di posisi pengguna pada peta 3D, berganti mengikuti
  moda langkah aktif. **Mode tes jalan** menggerakkan posisi contoh
  menyusuri rute untuk mencoba AR/3D tanpa benar-benar berangkat.
- **Download aplikasi**: PWA bisa dipasang (manifest + ikon PNG
  192/512 + service worker); tombol Download di landing, beranda,
  dan Pengaturan memicu prompt instal atau petunjuk per platform.
- **Traktir kopi**: kartu "Suka dengan app ini? Traktir kopi yuk!!"
  menuju https://saweria.co/empiredesign04 di landing, beranda, dan
  Pengaturan.
- **Pengaturan** (tersimpan di perangkat): suara on/off + pilih
  suara + kecepatan + tes, mode 3D/2D, gedung 3D, objek kendaraan
  3D, peringatan arah salah, getar, layar tetap menyala, download,
  traktir kopi, reset.

## Perbaikan AR ringkas (2 Jan 2027 malam)

- **Kamera AR tidak ketutupan kartu besar**: di mode kamera, kartu
  instruksi atas jadi chip ringkas (maks 2 baris, tanpa subjudul),
  banner arah salah jadi ramping, peta mini diciutkan jadi 96×96,
  cincin panah lebih kecil, dan bar tombol bawah lebih tipis —
  layar kamera lega buat lihat jalan.
- **Tombol back HP mundur selangkah**: back menutup lapisan teratas
  saja (pengaturan → kamera AR mati → navigasi → detail → beranda →
  landing), baru keluar website dari landing. Tombol ‹ / Kembali di
  navigasi juga mematikan kamera dulu; tombol X tetap menutup
  navigasi sepenuhnya.

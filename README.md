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

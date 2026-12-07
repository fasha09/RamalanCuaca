# Aplikasi Ramalan Cuaca

Aplikasi mobile untuk melihat kondisi cuaca terkini berdasarkan nama kota. Dibangun menggunakan React Native (Expo) dengan TypeScript dan data dari Open-Meteo API.

## Identitas

| | |
|---|---|
| Nama | Fasha Dania |
| NPM | 41155050240015 |
| Kelas | IF-A |
| Mata Kuliah | Pemrograman Mobile |

## Fitur

- Pencarian cuaca berdasarkan nama kota (kota awal: Bandung).
- Menampilkan nama kota dan negara, suhu (°C), kondisi cuaca, dan kecepatan angin (km/j).
- Kondisi cuaca ditentukan dari kode cuaca WMO: Cerah, Berawan, Berkabut, Hujan, Salju, Hujan Deras, dan Badai Petir.
- Indikator loading saat data dimuat.
- Pesan kesalahan apabila kota tidak ditemukan atau data gagal dimuat.

## Teknologi

- React Native dengan Expo (Expo Router)
- TypeScript (`.tsx`)
- Open-Meteo Geocoding API (mencari koordinat kota)
- Open-Meteo Forecast API (mengambil cuaca terkini, tanpa API key)
- @expo/vector-icons (Ionicons)

## Alur Kerja Aplikasi

1. Pengguna memasukkan nama kota, lalu menekan tombol cari atau Enter.
2. Aplikasi meminta koordinat (latitude dan longitude) kota ke Geocoding API.
3. Koordinat tersebut dipakai untuk meminta data cuaca terkini ke Forecast API.
4. Data suhu, kecepatan angin, dan kode cuaca ditampilkan dalam kartu informasi.

## Struktur Berkas Utama

```
src/
├── app/
│   └── index.tsx          # Antarmuka utama (pencarian dan kartu cuaca)
└── services/
    └── weatherApi.ts      # Pengambilan data dari Open-Meteo API
```

## Cara Menjalankan

1. Pastikan Node.js sudah terpasang.
2. Clone repositori ini, lalu masuk ke foldernya:
   ```bash
   git clone <URL-REPOSITORI>
   cd RamalanCuaca
   ```
3. Pasang dependensi:
   ```bash
   npm install
   ```
4. Jalankan aplikasi:
   ```bash
   npx expo start
   ```
5. Buka di emulator Android (tekan `a`) atau pada perangkat dengan aplikasi Expo Go (scan kode QR). Perangkat harus terhubung ke internet.

## Tangkapan Layar

| Tampilan awal (Bandung) | Pencarian kota lain | Kota tidak ditemukan |
|:---:|:---:|:---:|
| <img src="screenshots/1-tampilan-awal.png" width="220"> | <img src="screenshots/2-kota-lain.png" width="220"> | <img src="screenshots/3-kota-tidak-ditemukan.png" width="220"> |

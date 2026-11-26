# API Wisata Sulawesi Tengah (Praktikum 6 — Rekayasa API)

API REST dan GraphQL untuk data destinasi wisata Sulawesi Tengah yang mendukung **API Versioning** (URI versioning `/v1` & `/v2` serta Header versioning `x-api-version`), autentikasi berbasis API key & JWT, serta evolusi schema GraphQL tanpa nomor versi.

## Prasyarat

- **Node.js versi 20.6 atau lebih baru** (dibutuhkan untuk opsi `--env-file=.env` dan `--watch`).

## Cara Menjalankan Project dari Repository Baru

### 1. Salin repository dan pasang dependensi

```bash
git clone https://github.com/zikriadamm/Praktikum-6-API.git
cd Praktikum-6-API
npm install
```

### 2. Buat file konfigurasi & data rahasia sendiri

Demi keamanan, file berikut sengaja diabaikan oleh `.gitignore` dan **tidak tersedia di repository**, sehingga harus dibuat sendiri sebelum server dijalankan:

1. **`.env`** (di root folder project, sejajar dengan `server.js`)  
   Berisi kunci rahasia untuk menandatangani token JWT. Tulis tanpa tanda kutip dan tanpa spasi di sekitar `=`:
   ```env
   TOKEN_SECRET=ganti-dengan-kalimat-rahasia-milik-anda-sendiri
   ```

2. **`data/api-keys.json`**  
   Berisi daftar aplikasi client dan API key yang dikirim melalui header `x-api-key`:
   ```json
   [
     { "client": "Aplikasi Wisata Sulteng (Android)", "key": "kunci-api-anda-1" },
     { "client": "Website Dinas Pariwisata", "key": "kunci-api-anda-2" }
   ]
   ```

3. **`data/users.json`**  
   Berisi daftar akun pengguna (`admin`, `editor`, `viewer`) beserta `salt` dan `passwordHash`. Gunakan skrip bawaan untuk membuatnya:
   ```bash
   node buat-user.js
   ```

### 3. Jalankan server

```bash
node --watch --env-file=.env server.js
```

Server akan berjalan di `http://localhost:3000`. Jika dijalankan tanpa `--env-file=.env`, server akan otomatis berhenti untuk mencegah token dibuat tanpa `TOKEN_SECRET`.

---

## Daftar Versi API yang Tersedia

Seluruh request wajib menyertakan header `x-api-key`. Versi REST API dapat disebutkan melalui **awalan URI** (`/v1/...`, `/v2/...`) atau **header** `x-api-version: 1` / `x-api-version: 2` pada alamat tanpa awalan versi (misalnya `/destinations/1`).

| Versi / Endpoint | Format Data & Fitur | Status |
| --- | --- | --- |
| **REST `v1`** (`/v1/destinations`, atau header `x-api-version: 1`) | Format lama: memakai field `region` (nama daerah). Mendukung filter `?category=`. Resource `/regions` tidak tersedia. | **Deprecated** — menyertakan header `Sunset` |
| **REST `v2`** (`/v2/destinations`, `/v2/regions`, atau header `x-api-version: 2`) | Format aktif: memakai field `regionId` (ID numerik daerah). Mendukung filter `?category=` dan `?regionId=` pada `GET /v2/destinations`, serta endpoint `/v2/regions`. | **Aktif (Disarankan)** |
| **`POST /login`** | Autentikasi pengguna untuk memperoleh Bearer Token (JWT). | Aktif (tanpa nomor versi) |
| **`GET /me`** | Menampilkan informasi profil dan sisa masa berlaku token pengguna yang sedang login. | Aktif (tanpa nomor versi) |
| **`POST /graphql`** | Endpoint GraphQL tunggal tanpa nomor versi. Evolusi schema menggunakan direktif `@deprecated` (misalnya `Weather.windSpeed` digantikan oleh `Weather.windSpeedKmh`). | Aktif (tanpa nomor versi) |

## Jadwal Berakhirnya Layanan `v1` (Deprecation & Sunset)

- **Tanggal berakhirnya `v1`**: **30 Juni 2027 pukul 00:00:00 UTC** (`2027-06-30T00:00:00Z`).
- Setiap response dari endpoint `v1` otomatis menyertakan HTTP header:
  ```http
  Sunset: Wed, 30 Jun 2027 00:00:00 GMT
  ```
- Seluruh aplikasi client yang masih menggunakan `v1` diharapkan segera bermigrasi ke `v2` sebelum tanggal tersebut.

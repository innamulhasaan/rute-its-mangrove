# Rute ITS → Mangrove Wonorejo (Peta Interaktif + Kode QR)

Website statis (tanpa server/backend) berisi peta rute berkendara dari **Masjid Manarul Ilmi ITS** ke **Ekowisata Mangrove Wonorejo**, Surabaya (11,19 km, ±25 menit).

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Peta interaktif (Leaflet + citra satelit), tombol unduh, Kode QR otomatis |
| `poster.html` | Poster A4 siap cetak berisi peta + Kode QR ke website + QR navigasi Google Maps |
| `qrcode.min.js` | Library pembuat QR (offline, MIT) dipakai `poster.html` |
| `rute-its-mangrove.png` | Gambar peta (juga untuk pratinjau saat link dibagikan) |
| `rute-its-mangrove.geojson` / `.kml` | Data rute untuk QGIS / Google Earth |
| `qr-peta-rute-its-mangrove.png` | **QR final** ke https://innamulhasaan.github.io/rute-its-mangrove/ |
| `qr-rute-google-maps.png` | QR langsung ke navigasi Google Maps (tidak butuh hosting) |

## Cara publikasi (pilih salah satu)

### A. GitHub Pages (gratis, permanen) — disarankan
1. Login ke https://github.com → **New repository** → nama: `rute-its-mangrove` → **Public** → Create.
2. Klik **uploading an existing file** → seret semua file di folder ini (bukan foldernya) → **Commit changes**.
3. Buka **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → **Save**.
4. Tunggu ±1 menit. Website aktif di: `https://innamulhasaan.github.io/rute-its-mangrove/`

### B. Netlify Drop (paling cepat, tanpa Git)
1. Buka https://app.netlify.com/drop dan login (agar situs tidak terhapus).
2. Seret file `rute-its-mangrove-siap-publish.zip` (atau foldernya) ke halaman tersebut.
3. Website langsung aktif, mis. `https://nama-acak.netlify.app` (bisa diganti di *Site settings → Change site name*).

## Membuat Kode QR final
1. Buka URL publik + `poster.html`, contoh: `https://innamulhasaan.github.io/rute-its-mangrove/poster.html`
2. QR utama **otomatis** mengarah ke website Anda.
3. Klik **Cetak / Simpan PDF** (poster A4) atau **Unduh QR (PNG)** untuk dipakai di laporan/slide/medsos.
4. Uji scan dengan kamera ponsel sebelum dicetak.

> Tips: Jika ingin QR untuk URL lain, tambahkan `?url=` misalnya `poster.html?url=https://contoh.com`.

